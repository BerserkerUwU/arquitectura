# Arquitectura de Red Segmentada con Firewall en Linux

![VirtualBox](https://img.shields.io/badge/VirtualBox-183A61?style=for-the-badge&logo=virtualbox&logoColor=white)
![Lubuntu](https://img.shields.io/badge/Lubuntu-0068C8?style=for-the-badge&logo=lubuntu&logoColor=white)
![Linux Networking](https://img.shields.io/badge/Linux_Networking-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Apache](https://img.shields.io/badge/Apache-D22128?style=for-the-badge&logo=apache&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)

Despliegue de una infraestructura empresarial mínima compuesta por **4 máquinas virtuales** distribuidas en **3 redes internas segmentadas** (`dmz`, `desktop` y `back`) más salida al exterior, interconectadas y enrutadas a través de un firewall Linux con *IP Forwarding*.

---

## Topología de Red

```mermaid
graph TD
    EXT((Internet / External)) --- FW{Firewall<br/>4 NICs}
    FW ---|172.16.X.1/12| DMZ[Red DMZ<br/>172.16.0.0/12]
    FW ---|192.168.X.1/16| DESK[Red Desktop<br/>192.168.0.0/16]
    FW ---|10.0.X.1/8| BACK[Red Back<br/>10.0.0.0/8]

    DMZ --- APACHE[Apache / Web :80<br/>172.16.X.2]
    DESK --- USER[Cliente / User<br/>192.168.X.2]
    BACK --- MYSQL[(MySQL / DB :3306<br/>10.0.X.2)]
```

---

## Tabla de Equivalencias

> [!NOTE]
> Sustituye `X` por tu número de alumno y actualiza las direcciones MAC e interfaces reales obtenidas con `ip a` y VirtualBox.

| Máquina | Red VirtualBox | Dirección MAC | Interfaz | Dirección IP / Máscara |
| :--- | :--- | :--- | :--- | :--- |
| `fw` | `external` (NAT) | `08:00:27:XX:XX:01` | `enp0s3` | DHCP (NAT) |
| `fw` | `dmz` | `08:00:27:XX:XX:02` | `enp0s8` | `172.16.X.1/12` |
| `fw` | `desktop` | `08:00:27:XX:XX:03` | `enp0s9` | `192.168.X.1/16` |
| `fw` | `back` | `08:00:27:XX:XX:04` | `enp0s10` | `10.0.X.1/8` |
| `apache` | `dmz` | `08:00:27:XX:XX:05` | `enp0s3` | `172.16.X.2/12` |
| `user` | `desktop` | `08:00:27:XX:XX:06` | `enp0s3` | `192.168.X.2/16` |
| `mysqld` | `back` | `08:00:27:XX:XX:07` | `enp0s3` | `10.0.X.2/8` |

---

## Resumen de Configuración

### 1. Servicios LAMP (`apache` y `mysqld`)
Instalación realizada inicialmente en modo NAT antes de aislar las máquinas en redes internas:
```bash
sudo apt update
sudo apt install -y apache2 mysql-server php libapache2-mod-php
```

### 2. Enrutamiento Estático (Máquinas con 1 NIC)
Configuración de IP fija y rutas hacia las dos redes no adyacentes apuntando a la interfaz local del firewall:
* **`user` (`desktop`):** Rutas hacia `10.0.0.0/8` y `172.16.0.0/12` vía `192.168.X.1`.
* **`apache` (`dmz`):** Rutas hacia `10.0.0.0/8` y `192.168.0.0/16` vía `172.16.X.1`.
* **`mysqld` (`back`):** Rutas hacia `192.168.0.0/16` y `172.16.0.0/12` vía `10.0.X.1`.

### 3. Habilitación de IP Forwarding (`fw`)
Activación del reenvío de paquetes IPv4 entre interfaces en el firewall:
```bash
# Temporal
sudo sysctl -w net.ipv4.ip_forward=1

# Persistente (/etc/sysctl.conf)
net.ipv4.ip_forward=1
```

---

## Evidencias de Red (`ip a` e `ip route`)

<details>
<summary><strong>Ver configuración de red: user (192.168.X.2)</strong></summary>

```bash
# Salida de ip a
(pega aquí tu salida)

# Salida de ip route
(pega aquí tu salida)
```
**Comentario:** La interfaz `enp0s3` tiene asignada la IP estática en la red `desktop` y las rutas estáticas apuntan correctamente al gateway `192.168.X.1`.
</details>

<details>
<summary><strong>Ver configuración de red: apache (172.16.X.2)</strong></summary>

```bash
# Salida de ip a
(pega aquí tu salida)

# Salida de ip route
(pega aquí tu salida)
```
**Comentario:** (tu análisis breve aquí)
</details>

<details>
<summary><strong>Ver configuración de red: mysqld (10.0.X.2)</strong></summary>

```bash
# Salida de ip a
(pega aquí tu salida)

# Salida de ip route
(pega aquí tu salida)
```
**Comentario:** (tu análisis breve aquí)
</details>

<details>
<summary><strong>Ver configuración de red: fw (Firewall)</strong></summary>

```bash
# Salida de ip a
(pega aquí tu salida)

# Salida de ip route
(pega aquí tu salida)
```
**Comentario:** (tu análisis breve aquí, incluyendo si hubo colisión de rangos con la red NAT del host)
</details>

---

## Pruebas de Conectividad (`ping`)

### Desde `user` (`192.168.X.2`)

| Comando | Destino al que se ataca | Resultado |
| :--- | :--- | :--- |
| `ping -c 4 127.0.0.1` | Interfaz de *loopback* local (pila TCP/IP propia) | OK |
| `ping -c 4 192.168.X.2` | Interfaz de red propia (`enp0s3`) | OK |
| `ping -c 4 192.168.X.1` | Interfaz del firewall en la red `desktop` (misma subred) | OK |
| `ping -c 4 10.0.X.2` | Servidor `mysqld` en red `back` (a través del firewall) | OK |
| `ping -c 4 172.16.X.2` | Servidor `apache` en red `dmz` (a través del firewall) | OK |

<details>
<summary>Ver salidas completas de ping desde user</summary>

```bash
(pega aquí las salidas de consola)
```
</details>

### Desde `apache` (`172.16.X.2`)

| Comando | Destino al que se ataca | Resultado |
| :--- | :--- | :--- |
| `ping -c 4 127.0.0.1` | Loopback local | OK |
| `ping -c 4 172.16.X.2` | Interfaz propia (`enp0s3`) | OK |
| `ping -c 4 172.16.X.1` | Interfaz del firewall en `dmz` | OK |
| `ping -c 4 192.168.X.2` | Máquina `user` en `desktop` | OK |
| `ping -c 4 10.0.X.2` | Máquina `mysqld` en `back` | OK |

<details>
<summary>Ver salidas completas de ping desde apache</summary>

```bash
(pega aquí las salidas de consola)
```
</details>

### Desde `mysqld` (`10.0.X.2`)

| Comando | Destino al que se ataca | Resultado |
| :--- | :--- | :--- |
| `ping -c 4 127.0.0.1` | Loopback local | OK |
| `ping -c 4 10.0.X.2` | Interfaz propia (`enp0s3`) | OK |
| `ping -c 4 10.0.X.1` | Interfaz del firewall en `back` | OK |
| `ping -c 4 192.168.X.2` | Máquina `user` en `desktop` | OK |
| `ping -c 4 172.16.X.2` | Máquina `apache` en `dmz` | OK |

<details>
<summary>Ver salidas completas de ping desde mysqld</summary>

```bash
(pega aquí las salidas de consola)
```
</details>

### Desde `fw` (Firewall)

| Comando | Red / Destino probado | Resultado |
| :--- | :--- | :--- |
| `ping -c 4 127.0.0.1` | Loopback local | OK |
| `ping -c 4 192.168.X.2` | Red `desktop` → `user` | OK |
| `ping -c 4 172.16.X.2` | Red `dmz` → `apache` | OK |
| `ping -c 4 10.0.X.2` | Red `back` → `mysqld` | OK |

<details>
<summary>Ver salidas completas de ping desde fw</summary>

```bash
(pega aquí las salidas de consola)
```
</details>

---

## Observaciones y Resolución de Incidencias
* **Antes de habilitar `ip_forward`:** Las máquinas solo respondían a direcciones de su propia subred y a su interfaz correspondiente del firewall; los paquetes hacia redes distintas se descartaban.
* **Colisión de red con VirtualBox NAT:** *(Añade aquí si la interfaz NAT de VirtualBox —que suele entregar `10.0.2.15/24`— colisionó con la red `back` `10.0.0.0/8` y cómo ajustaste la máscara para mantener salida a Internet).*![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnu-bash&logoColor=white)
# arquitectura
Crearemos una arquitectura de una empresa mínima en la que tenemos 4 redes que se comunican a través de un firewall
> [!WARNING]
> Este script modifica la configuración de red. Haz copia de seguridad antes de ejecutarlo.
