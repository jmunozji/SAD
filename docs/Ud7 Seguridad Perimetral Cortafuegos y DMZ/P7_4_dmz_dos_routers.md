# Práctica 7.4: Arquitectura Avanzada de DMZ con Doble Cortafuegos en Cascada

!!! note "Datos de la Práctica"
    * **Módulo:** Seguridad y Alta Disponibilidad (SAD - 0378)
    * **Unidad Didáctica:** UD7 - Seguridad perimetral: cortafuegos y DMZ
    * **Entorno de trabajo:** Emulador de red **GNS3** con las siguientes máquinas y appliances:
        1. **Router MikroTik CHR 1 (Cortafuegos Frontend):** Gestiona el perímetro externo entre la WAN (Internet) y la DMZ.
        2. **Router MikroTik CHR 2 (Cortafuegos Backend):** Gestiona el perímetro interno entre la DMZ y la red interna (LAN corporativa).
        3. **Servidores en DMZ:** Nodos Debian para Servidor Web HTTP (`192.168.101.11`) y Servidor FTP (`192.168.101.12`).
        4. **Puestos de usuario y administración en LAN:** Appliance Webterm/Firefox (`PCAdmin` - `192.168.100.100`) y nodo cliente (`PCEscritorio` - `192.168.100.150`).
        5. **Cliente externo en WAN:** Estación o máquina host (`PCINET` - `192.168.122.X`).


---

## 1. Objetivos

* Diseñar e implementar en GNS3 una arquitectura perimetral de **doble cortafuegos en cascada (*Dual-Homed / Back-to-Back Firewalls*)** para aislar de forma estricta los servicios públicos y la red interna corporativa.
* Aplicar el principio de **Defensa en Profundidad (*Defense in Depth*)**, comprendiendo cómo la división de responsabilidades entre un cortafuegos perimetral externo (*Frontend*) y uno interno (*Backend*) eleva exponencialmente la resiliencia de la infraestructura.
* Configurar **enrutamiento estático bidireccional** entre múltiples saltos para permitir la visibilidad entre la LAN, la DMZ y la salida a Internet.
* Implementar directivas de **redirección de puertos (DNAT)** en el cortafuegos Frontend para publicar servicios web y FTP hacia Internet.
* Segmentar el plano de gestión aplicando control granular de acceso por dirección IP y puerto: restringir la administración SSH de servidores exclusivamente al puesto del administrador (`PCAdmin`), impidiendo el acceso a estaciones de escritorio ordinarias.
* Modificar el puerto del plano de control del cortafuegos (WebFig en TCP 8080) y blindar la cadena `input` frente a accesos procedentes de zonas no de confianza.
* Ejecutar una batería completa de pruebas de auditoría y elaborar la memoria técnica con las evidencias de validación.

---

## 2. Fundamentos Técnicos: DMZ con Doble Cortafuegos (*Back-to-Back*)

En infraestructuras corporativas críticas, la arquitectura de DMZ con un solo router (*Three-Legged Firewall*) presenta un punto único de fallo (*Single Point of Failure*): si el cortafuegos sufre una vulnerabilidad de software en su propio kernel o una mala configuración humana, tanto la DMZ como la LAN interna pueden quedar expuestas simultáneamente.

Para maximizar la seguridad perimetral se adopta el esquema de **doble cortafuegos en serie o en cascada**:

![Esquema conceptual de DMZ con dos cortafuegos](img/escenario.png)

### División de Roles entre Cortafuegos

1. **Cortafuegos Perimetral Externo (*Frontend Firewall*):**
    * Separa la red no confiable (Internet / WAN) de la zona desmilitarizada (DMZ).
    * Su misión principal es actuar como primer escudo defensivo: filtrar escaneos masivos, bloquear denegaciones de servicio y publicar de forma estricta únicamente los puertos de los servicios públicos (HTTP, FTP, DNS) mediante reglas de Destination NAT (DNAT).
    * Desconoce la topología interna en detalle; únicamente posee una ruta estática hacia la red LAN apuntando como siguiente salto al cortafuegos Backend.

2. **Cortafuegos Interno (*Backend Firewall*):**
    * Separa la zona desmilitarizada (DMZ) de la red corporativa privada (LAN).
    * Constituye la última línea de defensa encargada de custodiar la «joya de la corona»: los puestos de trabajo, bases de datos y controladores de dominio de la organización.
    * Aplica una política de aislamiento tajante: **bloquea cualquier intento de conexión originado desde la DMZ hacia la LAN**. Si un atacante compromete totalmente un servidor web en la DMZ, el cortafuegos Backend le impide pivotar (*lateral movement*) hacia los equipos de los empleados.
    * Permite que los puestos internos naveguen hacia Internet y consuman los servicios de la DMZ, aplicando a su vez privilegios mínimos para las tareas de administración (sólo `PCAdmin` puede acceder por SSH a los servidores).

```mermaid
graph TD
    subgraph WANZone ["Red Externa (WAN)"]
        WAN["INTERNET / WAN<br>(192.168.122.0/24)"]
    end

    subgraph FrontendZone ["Cortafuegos Perimetral Externo"]
        MkTkFrontend["MkTkFrontend<br>ether1: 192.168.122.2 (WAN)<br>ether2: 192.168.101.1 (DMZ)"]
    end

    subgraph DMZZone ["Zona Desmilitarizada / DMZ (192.168.101.0/24)"]
        Web["Server Web HTTP<br>192.168.101.11/24"]
        FTP["Server FTP<br>192.168.101.12/24"]
    end

    subgraph BackendZone ["Cortafuegos Interno Backend"]
        MkTkBAckend["MkTkBAckend<br>ether1: 192.168.101.2 (DMZ)<br>ether2: 192.168.100.1 (LAN)"]
    end

    subgraph LANZone ["Red Corporativa / LAN (192.168.100.0/24)"]
        Admin["PCAdmin (Gestión)<br>192.168.100.100/24"]
        User["PCEscritorio (Usuario)<br>192.168.100.150/24"]
    end

    WAN --- MkTkFrontend
    MkTkFrontend --- Web
    MkTkFrontend --- FTP
    Web --- MkTkBAckend
    FTP --- MkTkBAckend
    MkTkBAckend --- Admin
    MkTkBAckend --- User

    style WANZone fill:#ffebee,stroke:#e53935,stroke-width:1px
    style FrontendZone fill:#e1f5fe,stroke:#0288d1,stroke-width:2px
    style DMZZone fill:#fff8e1,stroke:#ffa000,stroke-width:1px
    style BackendZone fill:#e1f5fe,stroke:#0288d1,stroke-width:2px
    style LANZone fill:#e8f5e9,stroke:#43a047,stroke-width:1px
```

!!! tip "Principio de Heterogeneidad de Fabricantes"
    En auditorías y directivas de seguridad bancaria, militar y gubernamental (ENS), se recomienda expresamente que el cortafuegos Frontend y el cortafuegos Backend sean de **fabricantes distintos** (por ejemplo, un Fortinet / pfSense en el perímetro exterior y un Cisco ASA / Palo Alto o MikroTik en el interior, o viceversa). De esta manera, si se publica una vulnerabilidad crítica de día cero (0-day) que afecta al sistema operativo del cortafuegos exterior, dicha vulnerabilidad no existirá en el cortafuegos interior, evitando que el adversario vulnere ambas capas con un único exploit.

---

## 3. Topología y Direccionamiento en GNS3

El laboratorio modela el entorno corporativo con la siguiente topología en GNS3:

![Topología en GNS3 de DMZ con dos routers](img/escenario2.png)

### Tabla de Direccionamiento IP del Laboratorio

| Nodo / Dispositivo | Interfaz | Dirección IP | Máscara | Puerta de Enlace (GW) | Rol en el Laboratorio |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **MkTkFrontend** | `ether1` (WAN) | Dinámica DHCP / `192.168.122.2` | `/24` | virbr0 (`192.168.122.1`) | Conexión externa a Internet. |
| **MkTkFrontend** | `ether2` (DMZ) | `192.168.101.1` | `/24` | -- | Enlace DMZ hacia servidores y `MkTkBAckend`. |
| **MkTkBAckend** | `ether1` (DMZ) | `192.168.101.2` | `/24` | `192.168.101.1` | Enlace DMZ hacia `MkTkFrontend`. |
| **MkTkBAckend** | `ether2` (LAN) | `192.168.100.1` | `/24` | -- | Puerta de enlace de la red LAN. |
| **Server Web HTTP** | `eth0` | `192.168.101.11` | `/24` | `192.168.101.1` | Servidor Apache (puertos TCP 80 y 22). |
| **Server FTP** | `eth0` | `192.168.101.12` | `/24` | `192.168.101.1` | Servidor FTP vsftpd (puertos TCP 21 y 22). |
| **PCAdmin** | `eth0` | `192.168.100.100` | `/24` | `192.168.100.1` | Equipo autorizado de administración de red. |
| **PCEscritorio** | `eth0` | `192.168.100.150` | `/24` | `192.168.100.1` | Puesto ofimático estándar de usuario. |
| **PCINET (Host / WAN)** | `eth0` | `192.168.122.100` | `/24` | `192.168.122.1` | Simula un cliente o auditor en Internet. |

---

## 4. Desarrollo Paso a Paso de la Práctica

---

### Fase 1: Despliegue del Escenario y Enrutamiento Base

1. **Apertura del Escenario en GNS3:**
    * Inicia GNS3 y abre el proyecto base descargado: [P7_4DMZ2routers](https://gvaedu-my.sharepoint.com/:u:/r/personal/j_munozjimeno_edu_gva_es/Documents/Documentos/Docencia/CompartidoAlumnado/P7_4DMZ2routers.gns3project?d=w34675c152f794a0e8b3171380f567556&csf=1&web=1&e=fqRe4G).
    * También puedes crear el escenario manualmente arrastrando dos MikroTik CHR, tres switches (WAN, DMZ, LAN), dos servidores Debian y dos clientes gráficos (Webterm o Firefox).

!!! tip "Vídeo de Referencia: Preparación del Escenario"
    Puedes revisar el montaje del escenario y el cableado de las interfaces en el siguiente vídeo:
    
    * [Vídeo: MikroTik - DMZ con dos routers - Preparación del escenario (Román Carceller)](https://youtu.be/W1brUTTIemA){target="_blank"}

2. **Configuración de Interfaces y NAT en `MkTkFrontend` mediante WebFig:**
    * Accede al entorno gráfico **WebFig** de `MkTkFrontend` desde el navegador de la máquina anfitriona o de `PCINET` apuntando a la IP asignada por DHCP a `ether1` (por ejemplo, `http://192.168.122.2`). Puedes hacer los pasos siguientes con QuickSet 

    * **Paso 1: Cliente DHCP en la interfaz WAN (`ether1`):**
        * Ve a **IP → DHCP Client** y verifica que existe un cliente activo en `ether1` (si no existe, pulsa **Add New**, selecciona `Interface:` `ether1`, asegúrate de que esté habilitado y pulsa **OK** para recibir IP y puerta de enlace de Internet).

    * **Paso 2: Asignación de IP fija en la interfaz DMZ (`ether2`):**
        * Ve a **IP → Addresses** y pulsa **Add New**:
            * **Address:** `192.168.101.1/24`
            * **Interface:** `ether2`
            * **Comment:** *IP DMZ MkTkFrontend*
            * Pulsa **OK**.

    * **Paso 3: Enmascaramiento NAT para salida a Internet (`ether1`):**
        * Ve a **IP → Firewall → NAT** y pulsa **Add New**:
            * **Chain:** `srcnat`
            * **Out. Interface:** `ether1`
            * **Action:** `masquerade`
            * **Comment:** *NAT Internet WAN*
            * Pulsa **OK**.

3. **Configuración de Interfaces, Enrutamiento y NAT en `MkTkBAckend` mediante WebFig:**

    Para poder configurar el `MkTkBAckend` tendrás que conectarlo primero a la nube NAT y acceder a él desde tu host. Después asignale IP a ether 2 y conéctate a él desde PCAdmin. Una vez tengas gestión desde PCAdmin puedes desconectarlo de la nube NAT y conectaro en su lugar. Aquí te muestro los pasos:

    * **Paso 1: Asignación de IP LAN (`IP → Addresses`):**
        * Pulsa **Add New** para la puerta de enlace de la red LAN (`ether2`):
            * **Address:** `192.168.100.1/24`
            * **Interface:** `ether2`
            * **Comment:** *Puerta de enlace LAN*
            * Pulsa **OK**.
        * Comprueba que te puedes conectar al router desde `PCAdmin` en `http://192.168.100.1` y continúa la configuración desde ahí y configura el otro interfaz, ruta por defecto y NAT.

    * **Paso 2: Asignación de IP DMZ (`IP → Addresses`):**
        * Pulsa **Add New** para la interfaz hacia la DMZ (`ether1`):
            * **Address:** `192.168.101.2/24`
            * **Interface:** `ether1`
            * **Comment:** *IP DMZ MkTkBAckend*
            * Pulsa **OK**.

    * **Paso 2: Ruta por defecto hacia Internet (`IP → Routes`):**
        * Ve a **IP → Routes** y pulsa **Add New** (el siguiente salto es `ether2` de `MkTkFrontend`):
            * **Dst. Address:** `0.0.0.0/0`
            * **Gateway:** `192.168.101.1`
            * **Comment:** *Ruta por defecto hacia Internet via MkTkFrontend*
            * Pulsa **OK**.

4. **Ruta Estática de Retorno en `MkTkFrontend` mediante WebFig:**
    * Para que `MkTkFrontend` sepa cómo reenviar tráfico hacia la red LAN interna (`192.168.100.0/24`), debemos indicarle que el siguiente salto es la interfaz DMZ de `MkTkBAckend`:
    * En WebFig de **`MkTkFrontend`**, ve a **IP → Routes** y pulsa **Add New**:
        * **Dst. Address:** `192.168.100.0/24`
        * **Gateway:** `192.168.101.2`
        * **Comment:** *Ruta hacia LAN interna via MkTkBAckend*
        * Pulsa **OK**.

5. **Verificación de Conectividad Base (Ping Bidireccional):**
    * Antes de encender los cortafuegos, comprueba que:
        * Desde `PCAdmin` (`192.168.100.100`) puedes hacer ping a `192.168.101.11` (Server Web), a `192.168.101.1` (`MkTkFrontend`) y a Internet (`8.8.8.8` o `192.168.122.1`).
        * Desde `Server Web` (`192.168.101.11`) y `Server FTP` (`192.168.101.12`) puedes hacer ping a Internet y a los routers.
    * Con el enrutamiento verificado, podemos proceder a blindar ambos dispositivos.

---

### Fase 2: Configuración del Cortafuegos Perimetral `MkTkFrontend`

!!! tip "Vídeo de Referencia: Configuración de los Routers"
    Sigue las directivas de filtrado y NAT explicadas en el siguiente vídeo:
    
    * [Vídeo: MikroTik - DMZ con dos routers (Román Carceller)](https://youtu.be/CE_jU_-GPQo){target="_blank"}

#### 1. Publicación de Servicios Públicos en `MkTkFrontend` (Destination NAT)


!!! tip **Cambio de puerto del servicio WebFig en `MkTkFrontend`:**
    * Por defecto, WebFig escucha en el puerto TCP 80. Para evitar conflictos con servidores web y dificultar escaneos automáticos, en RouterOS es buena práctica cambiar el puerto a `8080`:
    * En **WebFig** (tanto en `MkTkFrontend` ve a **IP → Services**, haz clic sobre **`www`**, cambia **`Port:`** a `8080` y pulsa **OK**.
    * A partir de este momento, el acceso a la interfaz gráfica se realizará mediante `http://<IP_ROUTER>:8080`.
    
En **WebFig** de `MkTkFrontend`, accede a **IP → Firewall → NAT** y pulsa **Add New** para redirigir las peticiones entrantes de Internet hacia los servidores de la DMZ:

* **Regla DNAT Web HTTP hacia `Server Web` (Puerto 80):**
    * **Chain:** `dstnat`
    * **In. Interface:** `ether1`
    * **Protocol:** `tcp`
    * **Dst. Port:** `80`
    * **Action:** `dst-nat`
    * **To Addresses:** `192.168.101.11`
    * **To Ports:** `80`
    * **Comment:** *DNAT Web HTTP hacia 192.168.101.11*
    * Pulsa **OK**.

* **Regla DNAT FTP hacia `Server FTP` (Puerto 21):**
    * Pulsa nuevamente **Add New**:
    * **Chain:** `dstnat`
    * **In. Interface:** `ether1`
    * **Protocol:** `tcp`
    * **Dst. Port:** `21`
    * **Action:** `dst-nat`
    * **To Addresses:** `192.168.101.12`
    * **To Ports:** `21`
    * **Comment:** *DNAT FTP hacia 192.168.101.12*
    * Pulsa **OK**.

* Comprueba desde el host que accediendo a los servicios http y ftp en `IP_MikroTikFrontend` recibes respuesta de los servidores.

#### 2. Reglas de Filtrado en `MkTkFrontend` (`Filter Rules`)

En **WebFig** de `MkTkFrontend`, accede a **IP → Firewall → Filter Rules** y añade pulsando **Add New** las siguientes directivas, respetando rigurosamente su orden para aplicar una política restrictiva (*Whitelisting*) en la cadena `forward` y securizar la cadena `input`:

1. **Regla 0 (SPI Forward - Conexiones Establecidas y Relacionadas):**
    * **Chain:** `forward`
    * **Connection State:** marca `established` y `related`
    * **Action:** `accept`
    * **Comment:** *Aceptar retorno SPI forward*
    * Pulsa **OK**.

2. **Regla 1 (SPI Input - Conexiones Establecidas y Relacionadas):**
    * **Chain:** `input`
    * **Connection State:** marca `established` y `related`
    * **Action:** `accept`
    * **Comment:** *Aceptar retorno SPI input*
    * Pulsa **OK**.

3. **Regla 2 (Permitir HTTP hacia Server Web DMZ tras DNAT):**
    * **Chain:** `forward`
    * **In. Interface:** `ether1`
    * **Out. Interface:** `ether2`
    * **Dst. Address:** `192.168.101.11`
    * **Protocol:** `tcp`
    * **Dst. Port:** `80`
    * **Action:** `accept`
    * **Comment:** *Permitir HTTP hacia Server Web DMZ*
    * Pulsa **OK**.

4. **Regla 3 (Permitir FTP hacia Server FTP DMZ tras DNAT):**
    * **Chain:** `forward`
    * **In. Interface:** `ether1`
    * **Out. Interface:** `ether2`
    * **Dst. Address:** `192.168.101.12`
    * **Protocol:** `tcp`
    * **Dst. Port:** `21`
    * **Action:** `accept`
    * **Comment:** *Permitir FTP hacia Server FTP DMZ*
    * Pulsa **OK**.

5. **Regla 4 (Permitir salida a Internet desde DMZ y LAN):**
    * **Chain:** `forward`
    * **Out. Interface:** `ether1`
    * **Action:** `accept`
    * **Comment:** *Permitir salida hacia Internet WAN*
    * Pulsa **OK**.

6. **Regla 5 (Denegación por defecto en `forward`):**
    * **Chain:** `forward`
    * **Action:** `drop`
    * **Comment:** *FORWARD DROP: Descartar resto de trafico*
    * Pulsa **OK**.

7. **Regla 6 (Gestión del router `MkTkFrontend` desde Host WAN autorizado):**
    * **Chain:** `input`
    * **Src. Address:** `192.168.122.1`
    * **Protocol:** `tcp`
    * **Dst. Port:** `8080,22`
    * **Action:** `accept`
    * **Comment:** *Permitir gestion MkTkFrontend desde Host WAN*
    * Pulsa **OK**.

8. **Regla 7 (Gestión del router `MkTkFrontend` desde `PCAdmin`):**
    * **Chain:** `input`
    * **In. Interface:** `ether2`
    * **Src. Address:** `192.168.100.100`
    * **Protocol:** `tcp`
    * **Dst. Port:** `8080,22`
    * **Action:** `accept`
    * **Comment:** *Permitir gestion MkTkFrontend desde PCAdmin*
    * Pulsa **OK**.

9. **Regla 8 (Denegación por defecto en `input`):**
    * **Chain:** `input`
    * **Action:** `drop`
    * **Comment:** *INPUT DROP: Bloquear resto de accesos al router*
    * Pulsa **OK**.

---

### Fase 3: Configuración del Cortafuegos Interno `MkTkBAckend`

El cortafuegos Backend debe custodiar de forma implacable la red LAN interna frente a cualquier tráfico procedente de la DMZ o del exterior.

#### Reglas de Filtrado en `MkTkBAckend` (`Filter Rules`)

Accede a **WebFig** de `MkTkBAckend` (desde `PCAdmin` en `http://192.168.100.1`), ve a **IP → Firewall → Filter Rules** y añade pulsando **Add New** las siguientes reglas respetando el orden:

1. **Regla 0 (SPI Forward - Conexiones Establecidas y Relacionadas):**
    * **Chain:** `forward`
    * **Connection State:** marca `established` y `related`
    * **Action:** `accept`
    * **Comment:** *SPI forward establecido/relacionado*
    * Pulsa **OK**.

2. **Regla 1 (SPI Input - Conexiones Establecidas y Relacionadas):**
    * **Chain:** `input`
    * **Connection State:** marca `established` y `related`
    * **Action:** `accept`
    * **Comment:** *SPI input establecido/relacionado*
    * Pulsa **OK**.

3. **Regla 2 (Acceso LAN al Servidor Web HTTP de la DMZ):**
    * **Chain:** `forward`
    * **In. Interface:** `ether2`
    * **Out. Interface:** `ether1`
    * **Dst. Address:** `192.168.101.11`
    * **Protocol:** `tcp`
    * **Dst. Port:** `80`
    * **Action:** `accept`
    * **Comment:** *Permitir LAN -> Server HTTP DMZ*
    * Pulsa **OK**.

4. **Regla 3 (Acceso LAN al Servidor FTP de la DMZ):**
    * **Chain:** `forward`
    * **In. Interface:** `ether2`
    * **Out. Interface:** `ether1`
    * **Dst. Address:** `192.168.101.12`
    * **Protocol:** `tcp`
    * **Dst. Port:** `21`
    * **Action:** `accept`
    * **Comment:** *Permitir LAN -> Server FTP DMZ*
    * Pulsa **OK**.

5. **Regla 4 (Gestión Exclusiva SSH: Solo `PCAdmin` puede administrar los servidores DMZ):**
    * **Chain:** `forward`
    * **In. Interface:** `ether2`
    * **Out. Interface:** `ether1`
    * **Src. Address:** `192.168.100.100`
    * **Dst. Address:** `192.168.101.11-192.168.101.12` *(en WebFig se indica como rango IP; también puedes crear dos reglas separadas, una para `192.168.101.11` y otra para `192.168.101.12`)*
    * **Protocol:** `tcp`
    * **Dst. Port:** `22`
    * **Action:** `accept`
    * **Comment:** *SSH DMZ solo permitido para PCAdmin*
    * Pulsa **OK**.

6. **Regla 5 (Salida a Internet general para los puestos de la LAN):**
    * **Chain:** `forward`
    * **In. Interface:** `ether2`
    * **Out. Interface:** `ether1`
    * **Action:** `accept`
    * **Comment:** *Permitir salida LAN hacia Internet*
    * Pulsa **OK**.

7. **Regla 6 (REGLA DE ORO DEL BACKEND: Bloquear tráfico iniciado desde DMZ hacia LAN):**
    * **Chain:** `forward`
    * **In. Interface:** `ether1`
    * **Out. Interface:** `ether2`
    * **Action:** `drop`
    * **Comment:** *REGLA DE ORO: Bloquear DMZ hacia LAN*
    * Pulsa **OK**.

8. **Regla 7 (Denegación por defecto en `forward`):**
    * **Chain:** `forward`
    * **Action:** `drop`
    * **Comment:** *FORWARD DROP: Descartar resto*
    * Pulsa **OK**.

9. **Regla 8 (Gestión del Router `MkTkBAckend` exclusiva desde `PCAdmin`):**
    * **Chain:** `input`
    * **In. Interface:** `ether2`
    * **Src. Address:** `192.168.100.100`
    * **Action:** `accept`
    * **Comment:** *Gestion MkTkBAckend exclusiva desde PCAdmin*
    * Pulsa **OK**.

10. **Regla 9 (Denegación por defecto en `input`):**
    * **Chain:** `input`
    * **Action:** `drop`
    * **Comment:** *INPUT DROP: Bloquear todo acceso no autorizado a MkTkBAckend*
    * Pulsa **OK**.

---

### Fase 4: Reto Evaluativo de Consolidación ("Configuración de un FW")

Para homologar la configuración con el estándar de evaluación del módulo, ajustaremos el puerto del servicio WebFig de ambos routers y aplicaremos las directivas específicas de la actividad evaluativa:

2. **Matriz de requerimientos finales del reto:**
    * **Desde INET (Internet):**
        * Acceso a `http://192.168.122.2:80` redirige a Apache en `192.168.101.11` (OK).
        * Acceso a `ftp://192.168.122.2:21` redirige a vsftpd en `192.168.101.12` (OK).
        * Sin acceso a la LAN ni a ningún otro puerto de la DMZ (ej. SSH 22).
    * **Desde la DMZ:**
        * Los servidores pueden acceder a Internet para actualizaciones/DNS (OK).
        * Los servidores **no pueden** acceder a la LAN bajo ningún concepto.
    * **Desde la LAN:**
        * Todos los equipos navegan por Internet y consultan HTTP y FTP en la DMZ.
        * **Sólo `PCAdmin` (`192.168.100.100`)** puede conectar por SSH al puerto 22 de los servidores de la DMZ. `PCEscritorio` (`192.168.100.150`) recibe conexión denegada.
    * **Administración de los Routers:**
        * Sólo `PCAdmin` y el host de gestión `192.168.122.1` pueden entrar a WebFig (puerto 8080) y SSH (puerto 22).

---

## 5. Batería Sistemática de Pruebas y Auditoría

Ejecuta el protocolo sistemático de pruebas desde cada uno de los nodos para auditar el cumplimiento del diseño de seguridad:

### 1. Pruebas desde `PCAdmin` (`192.168.100.100`)

| Prueba | Comando / URL | Resultado Esperado | ¿Superada? | Justificación Técnica |
| :--- | :--- | :--- | :---: | :--- |
| **P1.1** | `http://192.168.100.1:8080` | **Acceso OK a WebFig `MkTkBAckend`** | | Permitido en INPUT `MkTkBAckend` por IP de origen. |
| **P1.2** | `http://192.168.101.11` | **Página de Apache OK** | | Permitido en FORWARD `MkTkBAckend` hacia DMZ HTTP. |
| **P1.3** | `ftp://192.168.101.12` | **Acceso FTP OK** | | Permitido en FORWARD `MkTkBAckend` hacia DMZ FTP. |
| **P1.4** | `ssh admin@192.168.100.1` | **Acceso SSH OK a `MkTkBAckend`** | | Autorizado en INPUT `MkTkBAckend`. |
| **P1.5** | `ssh debian@192.168.101.11` | **Acceso SSH OK a Server Web** | | Autorizado en FORWARD `MkTkBAckend` para PCAdmin. |
| **P1.6** | `ssh debian@192.168.101.12` | **Acceso SSH OK a Server FTP** | | Autorizado en FORWARD `MkTkBAckend` para PCAdmin. |
| **P1.7** | `ping -c 3 8.8.8.8` (o `192.168.122.100`) | **Respuesta ICMP OK** | | Tráfico saliente a Internet permitido con NAT. |

### 2. Pruebas desde `PCEscritorio` (`192.168.100.150`)

| Prueba | Comando / URL | Resultado Esperado | ¿Superada? | Justificación Técnica |
| :--- | :--- | :--- | :---: | :--- |
| **P2.1** | `http://192.168.100.1:8080` | **SIN ACCESO / Bloqueado** | | INPUT `MkTkBAckend` descarta peticiones que no sean de PCAdmin. |
| **P2.2** | `http://192.168.101.11` | **Página de Apache OK** | | Tráfico web autorizado para toda la LAN. |
| **P2.3** | `ftp://192.168.101.12` | **Acceso FTP OK** | | Tráfico FTP autorizado para toda la LAN. |
| **P2.4** | `ssh admin@192.168.100.1` | **SIN ACCESO / Bloqueado** | | INPUT `MkTkBAckend` descarta intentos de administración. |
| **P2.5** | `ssh debian@192.168.101.11` | **SIN ACCESO / Bloqueado** | | Regla SSH DMZ restringe origen a 192.168.100.100. |
| **P2.6** | `ssh debian@192.168.101.12` | **SIN ACCESO / Bloqueado** | | Regla SSH DMZ restringe origen a 192.168.100.100. |
| **P2.7** | `ping -c 3 8.8.8.8` (o `192.168.122.100`) | **Respuesta ICMP OK** | | Salida a Internet autorizada. |

### 3. Pruebas desde `PCINET` (Host / Red Externa `192.168.122.X`)

| Prueba | Comando / URL | Resultado Esperado | ¿Superada? | Justificación Técnica |
| :--- | :--- | :--- | :---: | :--- |
| **P3.1** | `http://192.168.122.2:8080` | **SIN ACCESO / Bloqueado** | | Bloqueado en INPUT `MkTkFrontend`. |
| **P3.2** | `http://192.168.122.2` (puerto 80) | **Página de Apache OK** | | DNAT en `MkTkFrontend` hacia 192.168.101.11:80. |
| **P3.3** | `ftp://192.168.122.2` (puerto 21) | **Acceso FTP OK** | | DNAT en `MkTkFrontend` hacia 192.168.101.12:21. |
| **P3.4** | `ssh admin@192.168.122.2` | **SIN ACCESO / Bloqueado** | | Bloqueado en INPUT `MkTkFrontend` (salvo si coincide con IP host autorizada). |
| **P3.5** | `ssh debian@192.168.101.11` | **SIN ACCESO / Bloqueado** | | No hay DNAT para SSH en `MkTkFrontend` y forward bloqueado. |
| **P3.6** | `ping 192.168.100.100` | **SIN ACCESO / Bloqueado** | | FORWARD DROP en `MkTkFrontend` descarta paquetes hacia LAN. |

### 4. Pruebas desde los Servidores DMZ (`192.168.101.11` y `101.12`)

| Prueba | Comando / Acción | Resultado Esperado | ¿Superada? | Justificación Técnica |
| :--- | :--- | :--- | :---: | :--- |
| **P4.1** | `ping -c 3 192.168.100.100` | **¡BLOQUEADO! (0% éxito)** | | Bloqueado por regla de oro en FORWARD `MkTkBAckend`. |
| **P4.2** | `ping -c 3 192.168.100.150` | **¡BLOQUEADO! (0% éxito)** | | Bloqueado por regla de oro en FORWARD `MkTkBAckend`. |
| **P4.3** | `ssh admin@192.168.101.2` (o `MkTkFrontend`) | **SIN ACCESO / Bloqueado** | | Bloqueado en INPUT del cortafuegos. |
| **P4.4** | `ping -c 3 192.168.122.100` | **Respuesta ICMP OK** | | Salida autorizada hacia Internet a través de `MkTkFrontend`. |

---

## 6. Cuestiones Técnicas y Análisis de Seguridad

Responde con criterio profesional a las siguientes preguntas:

1. **Defensa en Profundidad frente a Compromiso Total de la DMZ:**
    * Imagina que un atacante logra comprometer con privilegios de `root` el servidor Apache (`192.168.101.11`). Analiza qué dispositivos y directivas de red evitan que dicho atacante pueda acceder o escanear los equipos de la LAN corporativa (`192.168.100.0/24`). ¿Qué tendría que conseguir vulnerar el atacante a continuación para poner un pie en la LAN?
2. **Coexistencia entre Enrutamiento y Filtrado:**
    * En el router `MkTkFrontend` existe una ruta estática explícita hacia la LAN interna (`192.168.100.0/24 via 192.168.101.2`). Si dicha ruta existe en la tabla de enrutamiento, ¿por qué un paquete ICMP procedente de Internet dirigido a `192.168.100.100` no llega a su destino? ¿Qué componente del router se procesa antes y detiene el paquete?
3. **Control Granular por Identidad y Dirección IP:**
    * En la cadena `forward` de `MkTkBAckend` hemos establecido que sólo `PCAdmin` (`192.168.100.100`) pueda conectar por SSH a los servidores de la DMZ, mientras que `PCEscritorio` (`192.168.100.150`) lo tiene denegado. ¿Qué técnicas de mitigación adicionales implementarías en un entorno real para evitar que un usuario malicioso en `PCEscritorio` se cambie manualmente su dirección IP a `192.168.100.100` para burlar el cortafuegos (*IP Spoofing*)?
4. **Resiliencia ante Vulnerabilidades del Proveedor:**
    * Explica por qué la utilización de sistemas operativos distintos para el cortafuegos exterior e interior (por ejemplo, OPNsense/pfSense en el Frontend y RouterOS en el Backend) constituye un estándar de oro en arquitecturas perimetrales de alta seguridad.

---

## 7. Entregables

Presenta los siguientes elementos para la evaluación de la práctica:

1. **Archivos de Respaldo de Configuración (desde WebFig):**
    * En **Files → Backup** de cada router, crea una copia de seguridad marcando **Don't Encrypt** y descárgala pulsando **Download**:
        * `MkTkFrontend`: `fw_frontend.backup`.
        * `MkTkBAckend`: `fw_backend.backup`.
2. **Memoria Técnica en PDF:**
    * **Portada:** Título de la práctica, datos del alumno y fecha.
    * **Captura del Escenario en GNS3:** Topología en ejecución con todas las máquinas encendidas e interfaces etiquetadas.
    * **Evidencias de Configuración:**
        * Capturas de la ventana **IP → Firewall → Filter Rules** y **NAT** de `MkTkFrontend`.
        * Capturas de la ventana **IP → Firewall → Filter Rules** y **NAT** de `MkTkBAckend`.
        * Captura del cambio de puerto de WebFig a `8080`.
    * **Resultados de las Pruebas:** Tablas de comprobación del apartado 5 debidamente cumplimentadas con las observaciones empíricas.
    * **Cuestiones Técnicas:** Respuestas detalladas y argumentadas a las cuatro cuestiones del apartado 6.
