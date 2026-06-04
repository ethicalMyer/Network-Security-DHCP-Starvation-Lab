# DHCP Starvation Attack

## Autor

Myer Nathaniel Casado Medina

Matrícula: 2025-0694

## Objetivo del Laboratorio

Demostrar el funcionamiento de un ataque DHCP Starvation mediante el agotamiento del pool de direcciones IP de un servidor DHCP legítimo.

## Objetivo del Script

Automatizar el envío masivo de solicitudes DHCP utilizando direcciones MAC aleatorias para consumir las direcciones IP disponibles en el servidor DHCP objetivo.

## Descripción del Ataque

DHCP Starvation es un ataque de denegación de servicio (DoS) dirigido contra servidores DHCP. El atacante genera múltiples solicitudes DHCP utilizando direcciones MAC falsas con el propósito de consumir todas las direcciones disponibles dentro del pool de asignación.

Una vez agotadas las direcciones IP disponibles, los clientes legítimos no pueden obtener una configuración IP válida, afectando la disponibilidad de los servicios de red.

## Requisitos

* Kali Linux
* Python 3
* Scapy
* Privilegios de administrador (root)
* Conectividad hacia la red objetivo

## Parámetros Utilizados

| Parámetro | Descripción                              |
| --------- | ---------------------------------------- |
| -i        | Interfaz de red utilizada para el ataque |
| -c        | Cantidad de solicitudes DHCP a generar   |
| -t        | Intervalo de tiempo entre solicitudes    |

## Funcionamiento del Script

1. Genera direcciones MAC aleatorias.
2. Envía paquetes DHCP Discover.
3. Recibe ofertas DHCP del servidor.
4. Solicita las direcciones IP ofrecidas.
5. Consume progresivamente las direcciones disponibles del pool DHCP.
6. Impide la asignación de direcciones IP a nuevos clientes legítimos.

## Topología Utilizada

### VLAN

* VLAN 94

### Servidor DHCP

* Dirección IP: 192.168.94.1

### Atacante

* Kali Linux

### Clientes

* Equipos conectados a la VLAN 94.

## Documentación de la Red

### Direccionamiento

| Dispositivo   | Dirección IP        |
| ------------- | ------------------- |
| DHCP-Router   | 192.168.94.1        |
| Kali Linux    | 192.168.94.X        |
| Clientes DHCP | Asignación dinámica |

### VLAN

| VLAN | Descripción   |
| ---- | ------------- |
| 94   | VLAN_20250694 |

## Contramedidas

### DHCP Snooping

Permite identificar y bloquear tráfico DHCP proveniente de dispositivos no autorizados.

Ejemplo:

```cisco
ip dhcp snooping
ip dhcp snooping vlan 94

interface e0/1
 ip dhcp snooping trust
```

### Port Security

Limita la cantidad de direcciones MAC permitidas por puerto.

Ejemplo:

```cisco
interface e0/2
 switchport port-security
 switchport port-security maximum 2
 switchport port-security violation shutdown
```

### Rate Limiting

Permite limitar la cantidad de solicitudes DHCP que pueden ser enviadas por un puerto durante un período determinado.

### Control de Acceso a la Red (NAC)

Permite autenticar dispositivos antes de permitir el acceso a los recursos de la red.
