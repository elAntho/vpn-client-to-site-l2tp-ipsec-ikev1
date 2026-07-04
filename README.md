# 🔐 VPN Client-to-Site (Acceso Remoto) L2TP sobre IPSec IKEv1


## 👨‍💻 Información del Proyecto
* **Autor:** Anthony de los Santos
* **Matrícula:** 2025-1335
* **Institución:** Instituto Tecnológico de Las Américas (ITLA)
* **🎥 Demostración en YouTube:** https://youtu.be/9OPFlMUDnZo 

---

## 📖 Breve Definición
Una **VPN Client-to-Site (o de Acceso Remoto / Road Warrior)** basada en **L2TP sobre IPSec** es una solución arquitectónica que permite a usuarios móviles o trabajadores remotos conectarse de forma segura a la red interna de una organización desde cualquier ubicación geográfica a través de Internet.

Esta tecnología opera combinando dos capas de protocolos:
1. **L2TP (Layer 2 Tunneling Protocol):** Se encarga de encapsular las tramas de capa 2 y gestionar la autenticación del usuario mediante sesiones PPP (Point-to-Point Protocol), pero **no ofrece cifrado por sí solo**.
2. **IPSec (Internet Protocol Security):** Se superpone en **Modo Transporte (`mode transport`)** para encriptar y autenticar el paquete L2TP completo antes de que viaje por la red pública, garantizando que las credenciales y los datos corporativos permanezcan totalmente confidenciales e inalterables.

---

## ⚙️ Descripción y Detalles de Funcionamiento en la Topología
En este laboratorio se ha configurado el enrutador perimetral de la sede central **R-1** para actuar como un servidor de terminación de túneles (**LNS - L2TP Network Server** / Servidor VPDN), permitiendo que estaciones de trabajo externas ejecutando sistemas operativos comerciales (Windows y Linux) establezcan sesiones remotas seguras. El diseño se basó en el direccionamiento de la matrícula **2025-1335**.

### 🗺️ Parámetros y Solución de Retos Técnicos en el Entorno:
* **Asignación de Direcciones Dinámicas:** Se implementó un *Local Pool* DHCP interno en el router (`POOL_REMOTO`), asignando direcciones IP privadas en el rango `192.133.10.200` al `192.133.10.220` a los usuarios que logran autenticarse con éxito.
* **Infraestructura Criptográfica Multilingüe (Fase 1):** Para asegurar una compatibilidad nativa del 100% con los diferentes clientes integrados en Windows y Linux sin requerir software de terceros, se crearon múltiples políticas ISAKMP (`policy 10, 20 y 30`) abriendo las opciones de negociación criptográfica a **AES-256, 3DES y AES-128**, respaldadas por una clave precompartida (*Pre-Shared Key*) global (`CiscoRemote123`).
* **Optimización de Interoperabilidad L2TP/PPP:** * Se deshabilitó la autenticación interna del túnel L2TP (`no l2tp tunnel authentication`) dentro del grupo VPDN, eliminando bloqueos por peticiones de contraseñas duplicadas entre el sistema operativo y el router.
  * En la plantilla virtual (`Virtual-Template 1`), se habilitó un espectro abierto de protocolos de autenticación PPP (`ms-chap-v2 chap pap`), garantizando que escritorios modernos y clientes Linux heredados puedan negociar exitosamente con la base de datos local del enrutador (`user_itla`).
* **Comprobación del Enlace:** La operatividad se verificó mediante el comando `show vpdn session` (confirmando el estado **`ESTABLISHED / UP`** del usuario) y mediante trazas ICMP desde el terminal externo hacia la red interna `192.133.10.0/24`.
