# Lab 01: Red Local y Tabla de Direcciones MAC (Access Layer)

## 1. Objetivo (Objective)
Construir una red de área local (LAN) en estrella utilizando un switch Cisco Catalyst 2960 y cuatro estaciones de trabajo, configurar parámetros básicos de administración en IOS, asignar direccionamiento IPv4 estático y analizar el aprendizaje dinámico de direcciones MAC y el envío de tramas Ethernet.

## 2. Topología (Network Topology)
![Topología de red](./topology-diagram.jpg)

## 3. Tabla de Direccionamiento y Puertos (Addressing & Port Table)

| Dispositivo | Interfaz | Dirección IPv4 | Máscara de Subred | Puerto en Switch S1 | Dirección MAC Aprendida |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **PC0** | FastEthernet0 | 192.168.10.1 | 255.255.255.0 | Fa0/1 | `0060.70d7.328b` |
| **PC1** | FastEthernet0 | 192.168.10.2 | 255.255.255.0 | Fa0/2 | `0001.4397.74e8` |
| **PC2** | FastEthernet0 | 192.168.10.3 | 255.255.255.0 | Fa0/3 | `000c.cf36.7934` |
| **PC3** | FastEthernet0 | 192.168.10.4 | 255.255.255.0 | Fa0/4 | `00d0.d325.905d` |

## 4. Configuración Aplicada en Switch (`S1`)
```ios
enable
configure terminal
hostname S1
no ip domain-lookup
end
write memory
```

## 5. Verificación de Tabla MAC (`show mac address-table`)
Tras generar tráfico mediante pruebas `ping` entre los hosts, el switch registró dinámicamente las direcciones físicas en la VLAN 1:

```text
S1#show mac address-table
          Mac Address Table
-------------------------------------------

Vlan    Mac Address       Type        Ports
----    -----------       --------    -----

   1    0001.4397.74e8    DYNAMIC     Fa0/2
   1    000c.cf36.7934    DYNAMIC     Fa0/3
   1    0060.70d7.328b    DYNAMIC     Fa0/1
   1    00d0.d325.905d    DYNAMIC     Fa0/4
```

## 6. Análisis Técnico y Simulación
* **Conectividad extremo a extremo:** Pruebas ICMP (`ping`) exitosas con 0% de pérdida de paquetes entre todas las estaciones.
* **Resolución ARP y conmutación Unicast:** En modo *Simulation* se verificó que, al enviar un paquete de `PC0` hacia `PC3`, el switch primero difunde la solicitud ARP (Broadcast) y, una vez registrada la dirección MAC de destino en su tabla CAM, reenvía las tramas ICMP exclusivamente por el puerto `Fa0/4` (Unicast).
