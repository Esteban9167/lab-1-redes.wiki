# Lab #1 – Interconexión de Red
## Solución de Navegación para Pepito Pérez y Familia

🎥 **Video de presentación:**  
https://youtu.be/s3rhyPC7yEk

---

# 1. Introducción

El presente laboratorio tiene como objetivo diseñar e implementar una solución de red que permita a Pepito Pérez y su familia acceder al sitio web `disneyplus.com` desde su hogar utilizando dispositivos cableados e inalámbricos.

La solución fue desarrollada en **Cisco Packet Tracer**, integrando una red doméstica LAN/WLAN con un servidor remoto mediante la simulación de Internet utilizando el objeto **Cloud-PT**.

---

# 2. Descripción del Problema

Pepito Pérez y su familia necesitan navegar en `disneyplus.com` desde:

- PC
- Laptop
- Smartphone

Utilizando red cableada e inalámbrica y demostrando técnicamente que la comunicación es exitosa bajo el modelo **OSI** y **TCP/IP**.

---

# 3. Topología Propuesta

Se implementó una **topología en estrella extendida**.

## Estructura

- Dispositivos finales (PC, Laptop, Smartphone)
- Switch (LAN)
- Access Point (WLAN)
- Router doméstico
- Cloud-PT (Simulación WAN/Internet)
- Router ISP
- Servidor HTTP + DNS

## Justificación

- Facilidad de administración
- Escalabilidad
- Aislamiento de fallos
- Uso común en redes reales domésticas

---

# 4. Tipos de Red Utilizados

## LAN
Red cableada Ethernet dentro del hogar:

Router → Switch → PC

Se incluyó para validar conectividad por cable aunque el problema no lo exigía explícitamente.

## WLAN
Red inalámbrica mediante Access Point.

Aunque se pudo usar un Home Router con WiFi integrado, el ejercicio requería uso de switch, por lo que se decidió separar Access Point y switch.

## WAN
Simulada con Cloud-PT para interconectar redes geográficamente separadas.

---

# 5. Dispositivos y Funciones

| Dispositivo | Función |
|------------|----------|
| Router | Capa 3 – Enrutamiento entre redes |
| Switch | Capa 2 – Interconexión LAN |
| Access Point | Conectividad WiFi IEEE 802.11 |
| Servidor | Servicios HTTP y DNS |

---

# 6. Servicios Implementados

- **DNS:** Traducción de dominio a IP
- **HTTP:** Acceso web desde navegador

---

# 7. Modelos y Protocolos

## Modelo OSI
Física → Enlace → Red → Transporte → Sesión → Presentación → Aplicación

## Modelo TCP/IP
Acceso a Red → Internet → Transporte → Aplicación

## Protocolos utilizados
- IP
- TCP
- DNS
- HTTP

---

# 8. Validación Técnica

Se realizaron pruebas mediante:

## 8.1 Ping por dirección IP

```bash
ping 200.10.10.2
```

📷 Imagen:
```
foto/ping-ip.png
```
Descripción: Prueba de ping por IP desde el PC (Lab #1 – Interconexión de Red)

---

## 8.2 Ping por nombre de dominio

```bash
ping disneyplus.com
```

📷 Imagen:
```
foto/ping-dominio.png
```
Descripción: Resolución DNS y prueba de conectividad (Lab #1 – Interconexión de Red)

---

## 8.3 Navegación Web

Acceso desde Web Browser:

```
http://disneyplus.com
```

📷 Imagen:
```
foto/web-disneyplus.png
```
Descripción: Navegación exitosa al servidor HTTP (Lab #1 – Interconexión de Red)

---

# 9. Problemas y Soluciones Técnicas

## Problema: Routers no se comunicaban

### Diagnóstico

En Router_ISP:

```
Serial0/1/0.1    unassigned
```

La subinterfaz no tenía IP configurada.

---

## Solución aplicada

### Router_ISP

```bash
enable
configure terminal
interface serial0/1/0
encapsulation frame-relay
no shutdown
exit

interface serial0/1/0.1 point-to-point
ip address 10.0.0.2 255.255.255.252
frame-relay interface-dlci 102
no shutdown
```

### Router1

```bash
interface serial0/1/0
encapsulation frame-relay
no shutdown
exit

interface serial0/1/0.1 point-to-point
ip address 10.0.0.1 255.255.255.252
frame-relay interface-dlci 102
no shutdown
```

Verificación:

```bash
show frame-relay map
ping 10.0.0.2
```

---

# 10. Configuración Cloud-PT (Frame Relay)

## Paso 1 — Conexión física

- Router1 Serial → Cloud Serial0
- Router_ISP Serial → Cloud Serial1
- Solo un extremo debe ser DCE

## Paso 2 — Configurar Frame Relay en Cloud

- From Port: Serial0
- To Port: Serial1
- DLCI: 102
- Add

## Paso 3 — Verificar

```bash
show frame-relay map
```

Debe indicar:

```
status defined, active
```

---

# 11. Beneficio de Router + Access Point

| Router | Access Point |
|---------|--------------|
| Enruta tráfico | Transmite señal WiFi |
| Puede asignar IP | No asigna IP |
| Conecta redes | Extiende red inalámbrica |

## Beneficios del AP

- Permite movilidad
- No cambia arquitectura
- Escalable
- Ideal para oficinas y centros comerciales

---

# 12. Conclusiones

La topología en estrella extendida permitió integrar redes LAN, WLAN y WAN de forma funcional.

Se validó:

- Conectividad IP
- Resolución DNS
- Navegación HTTP exitosa
- Comunicación Frame Relay entre routers

---

# 13. Referencias (Formato IEEE)

[1] Cisco Systems, *Cisco Packet Tracer User Guide*, Cisco Networking Academy, 2023.  
[2] A. S. Tanenbaum & D. J. Wetherall, *Computer Networks*, 5th ed., Pearson, 2011.  
[3] J. F. Kurose & K. W. Ross, *Computer Networking: A Top-Down Approach*, 7th ed., Pearson, 2017.  
[4] IEEE, *IEEE 802.11 Standard*, 2020.

Videos consultados:

- https://www.youtube.com/watch?v=_r3fJi1s6Q4
- https://www.youtube.com/watch?v=1LhbvbPcdQE
- https://www.youtube.com/watch?v=VtY2Ak-fo0c
- https://www.youtube.com/watch?v=IQakg45Fe5Q
- https://www.youtube.com/watch?v=-_UabFPUVSo
- https://www.youtube.com/watch?v=foKHWh3cD80
- https://www.youtube.com/watch?v=YdM7yBrtAck

---

# 14. Declaración de Uso de Inteligencia Artificial

Para el desarrollo de este laboratorio se utilizó **ChatGPT (OpenAI)** como apoyo para:

- Organización del contenido
- Redacción técnica
- Explicación teórica

La información fue validada mediante:

- Material oficial Cisco Networking Academy
- Método de prueba y error en Packet Tracer

---

# Entrega Final

Se entregó en la plataforma:

- Link del video
- Link del repositorio
- Actas de reunión

Entrega realizada antes de las 23:00.