# Arquitectura de Red Segmentada con Firewall

![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Apache](https://img.shields.io/badge/Apache-D22128?style=for-the-badge&logo=apache&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Networking](https://img.shields.io/badge/Networking-0A66C2?style=for-the-badge&logo=cisco&logoColor=white)

Despliegue de una arquitectura empresarial mínima con **4 redes** (3 internas y salida al exterior) interconectadas a través de un **firewall** central.

---

## Topología

```mermaid
graph TD
    EXT((Exterior)) --- FW{Firewall<br/>4 tarjetas de red}
    FW --- DMZ[Red DMZ<br/>172.16.X.Y]
    FW --- DESK[Red Desktop<br/>192.168.X.Y]
    FW --- BACK[Red Back<br/>10.0.X.Y]

    DMZ --- APACHE[Apache :80]
    DESK --- USER[Cliente / User]
    BACK --- MYSQL[(MySQL :3306)]
```

---

## Infraestructura y Direccionamiento

### Máquinas del entorno
* **`user`**: Equipo cliente de usuario (1 tarjeta de red).
* **`apache`**: Servidor web público con puerto `80` (1 tarjeta de red).
* **`mysqld`**: Servidor de base de datos de backoffice con puerto `3306` (1 tarjeta de red).
* **`fw`**: Firewall encargado de comunicar las redes (4 tarjetas de red).

### Esquema de redes

| Red | Función | Direccionamiento |
| :--- | :--- | :--- |
| **`dmz`** | Servidores web públicos (`apache`) | `172.16.X.Y` |
| **`desktop`** | Equipos de usuarios (`user`) | `192.168.X.Y` |
| **`back`** | Servidores de backoffice (`mysqld`) | `10.0.X.Y` |
| **`external`** | Conexión al exterior | Red externa |

> [!NOTE]
> **Criterio de asignación IP:** `X` corresponde al número de alumno asignado. Para `Y` se utiliza `1` en las interfaces del firewall y numeración secuencial (`2`, `3`...) para el resto de máquinas de cada red.

---

## Fases del Despliegue

1. Instalar 3 máquinas con una tarjeta de red (`user`, `apache`, `mysqld`).
2. Instalar 1 máquina con cuatro tarjetas de red (`fw`).
3. Instalar y configurar la pila LAMP en `apache` y `mysqld`.
4. Configurar el direccionamiento y enrutamiento de las máquinas con 1 tarjeta.
5. Configurar las interfaces y el enrutamiento en la máquina del firewall.

---

## Documentación Adicional

* [Evidencias y pruebas de conectividad](docs/evidencias.md) — Tabla de equivalencias, salidas de `ip a`, `ip route` y pruebas `ping`.
* [Resolución de incidencias](docs/troubleshooting.md) — Errores encontrados durante el despliegue y cómo se resolvieron.
