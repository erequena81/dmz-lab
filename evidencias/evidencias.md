# 7. Capturas de evidencia (DMZ)

**Autor:** Eduard Requena  
**Fecha:** 18/12/2025  

> En esta sección dejo capturas que prueban que la DMZ funciona y que las reglas de seguridad (NAT + ACLs) están aplicadas.

---

## Evidencia 1 — Acceso web desde Internet (PC_External → IP pública/NAT)

**Objetivo:** comprobar que el servidor de la DMZ es accesible desde la red externa mediante la IP publicada.  
**Resultado esperado:** carga la página web desde `http://192.168.3.1`.

![Acceso web DMZ desde PC_External](../evidencias/acceso%20web%20dmz%20desde%20external.png)

---

## Evidencia 2 — Bloqueo de ping desde Internet (PC_External → 192.168.3.1)

**Objetivo:** comprobar que desde la red externa no se permite ICMP (ping) hacia la IP pública.  
**Resultado esperado:** el ping a `192.168.3.1` falla (puede salir como *timeout* o *Destination host unreachable*).

![Ping desde PC_External bloqueado](../evidencias/ping%20desde%20external%20a%20pe%203.png)

---

## Evidencia 3 — Bloqueo de DMZ hacia LAN (Web_DMZ → PC_Internal)

**Objetivo:** impedir que la DMZ inicie comunicación hacia la LAN interna (regla crítica de seguridad).  
**Resultado esperado:** ping desde `192.168.2.10` hacia `192.168.1.10` falla.

![Ping desde DMZ a PC interno bloqueado](../evidencias/ping%20desde%20dmz%20a%20pc%20interno.png)

---

## Evidencia 4 — ACLs aplicadas y contadores (Router_FW)

**Objetivo:** demostrar que las ACL están activas y que están “matcheando” tráfico real.  
**Resultado esperado:**  
- `ACL_EXTERNAL_IN`: permite TCP/80 hacia `192.168.3.1` y bloquea el resto.  
- `ACL_DMZ_IN`: bloquea DMZ → LAN.

![Show access-lists del router](../evidencias/access%20list%20del%20router.png)

---

## Evidencia 5 — Acceso web interno (PC_Internal → servidor en DMZ)

**Objetivo:** comprobar que desde la LAN interna se puede acceder al servidor real de la DMZ.  
**Resultado esperado:** carga la web desde `http://192.168.2.10`.

![Acceso web desde PC_Internal a Web_DMZ](../evidencias/acceso%20web%20server%20dmz%20desde%20internal.png)

---

## (Opcional) Evidencia extra — Problema detectado durante el laboratorio

**Objetivo:** dejar constancia de un error que apareció durante la configuración y que luego se corrigió.  
**Resultado observado:** “Server Reset Connection” al intentar acceder desde PC_External antes de ajustar reglas/NAT.

![Error Server Reset Connection](../evidencias/acceso%20web%20PE%203.png)
---

## Evidencia 0 — Conectividad básica (pings a gateways)

**Objetivo:** comprobar que cada zona llega a su puerta de enlace antes de aplicar/validar seguridad.

### 0.1 PC_Internal → Gateway LAN (192.168.1.1)
**Resultado esperado:** responde.

![Ping LAN interna al gateway](../evidencias/ping%20lan%20interna.png)

### 0.2 Web_DMZ → Gateway DMZ (192.168.2.1)
**Resultado esperado:** responde.

![Ping DMZ al gateway](../evidencias/ping%20lan%20dmz.png)

### 0.3 PC_External → Gateway Externo (192.168.3.1)
**Resultado esperado:** responde.

![Ping LAN externa al gateway](../evidencias/ping%20lan%20externa.png)
