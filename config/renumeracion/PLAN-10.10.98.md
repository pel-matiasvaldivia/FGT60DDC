# Plan de renumeración  10.10.10.0/24 → 10.10.98.0/24

**Equipo:** FT-60F-DDC (Espacio Costanera) · FortiOS 7.4.14 b2949
**VLAN:** 10 (no cambia, solo el direccionamiento IP)

---

## Advertencia previa

La evidencia recogida **no respalda** que el solapamiento con AGEA sea la
causa del `dec=0`. La prueba con la red de tránsito `10.210.20.0/24` —que
desde el punto de vista de AGEA es equivalente a renumerar— dio el mismo
resultado:

| Configuración | Origen | enc | dec |
|---|---|---|---|
| Selector 10.210.20.0/24 | 10.210.20.254 | 51 | **0** |
| Selector 10.10.10.0/24 | 10.10.10.1 | 21 | **0** |

Esta renumeración se justifica como **decisión estratégica** —salir de un
rango que choca con cada partner nuevo— no como solución al ticket de AGEA.
Lo más probable es que después de renumerar el túnel de AGEA siga igual.

---

## 1. Inventario: todo lo que cambia

### En el FortiGate (17 referencias)

| # | Qué | Valor actual | Valor nuevo |
|---|---|---|---|
| 1 | Interfaz `VL10-USERS` | 10.10.10.1/24 | 10.10.98.1/24 |
| 2 | DHCP 10 · gateway | 10.10.10.1 | 10.10.98.1 |
| 3 | DHCP 10 · rango | .50 – .230 | .50 – .230 |
| 4 | DHCP 10 · reserva 1 | 10.10.10.56 | 10.10.98.56 |
| 5 | DHCP 10 · reserva 2 | 10.10.10.65 | 10.10.98.65 |
| 6 | Objeto `NET-USERS` | 10.10.10.0/24 | 10.10.98.0/24 |
| 7 | Objeto `NET-VPN-LAN` | 10.10.10.0/24 | 10.10.98.0/24 |
| 8 | Objeto `HOST-ADMIN-10.10.10.56` | 10.10.10.56/32 | 10.10.98.56/32 + renombrar |
| 9 | `IPPOOL-VPN-SAP` | 10.10.10.240 | 10.10.98.240 |
| 10 | Fase 2 `LAN to 10.1.200` | src 10.10.10.0/24 | src 10.10.98.0/24 |
| 11 | Fase 2 `LAN to HUAWEI SAP ERP` | src 10.10.10.0/24 | src 10.10.98.0/24 |
| 12 | Fase 2 `EPC2DLA` | src 10.10.10.0/24 | src 10.10.98.0/24 |
| 13 | SSL-VPN `dns-server1` | 10.10.10.1 | 10.10.98.1 |

**No cambian:** el ID de VLAN (sigue 10), el switch Dell (su gestión está
en 10.10.60.2), las políticas (usan objetos, se actualizan solas), las
rutas estáticas (ninguna referencia 10.10.10.x), y `NET-VPN-TODAS`
(10.10.0.0/16 ya cubre 10.10.98.0/24, así que el acceso de los sysadmin
por VPN sigue funcionando sin tocar nada).

### Fuera del FortiGate

- **Equipos con IP fija** en 10.10.10.x: impresoras, servidores, el AP.
- **Colas de impresión** en las PC que apunten a IP y no a nombre.
- **Clientes SAP** con host hardcodeado.
- **Las 2 reservas DHCP** (MAC `50:9a:4c:49:3e:12` y `50:9a:4c:49:2a:45`).

---

## 2. Las tres contrapartes

Este es el punto crítico del proyecto. Tres túneles usan `10.10.10.0/24`
como selector local, y los tres se rompen en el mismo instante:

| Túnel | Contraparte | Estado hoy | Riesgo |
|---|---|---|---|
| `LAN to 10.1.200` | AGEA | roto | ninguno, ya no anda |
| `LAN to HUAWEI SAP ERP` | HUAWEI / SAP | **funcionando** | **alto** |
| `EPC2DLA` | DLA Av. San Martín | en armado | medio |

**No arrancar sin confirmación escrita de los tres.** Cada uno tiene que:

1. Cambiar la red remota de su fase 2 de `10.10.10.0/24` a `10.10.98.0/24`
2. Ajustar la ruta estática hacia esa red
3. Ajustar sus políticas de entrada
4. Revisar ACLs internas que referencien 10.10.10.0/24

El de SAP es el que más cuidado merece: hoy funciona y es el único
servicio productivo que depende de estos túneles.

---

## 3. Orden de ejecución

El orden importa. La interfaz va primero porque FortiOS rechaza un rango
DHCP fuera de la subred de su interfaz.

```
A. Respaldo
B. IP secundaria de transición (red de seguridad)
C. Interfaz
D. DHCP
E. Objetos de dirección
F. IP pool
G. Las tres fases 2   ← coordinado con las contrapartes
H. SSL-VPN
I. Renovación de leases en los puestos
J. Equipos con IP fija
K. Verificación
L. Quitar la IP secundaria
```

### Sobre la IP secundaria (paso B)

Dejar `10.10.10.1` como IP secundaria durante la transición hace que todo
lo que tenga el gateway hardcodeado siga llegando al Forti mientras
migrás. Es la diferencia entre una ventana de 20 minutos y una tarde
entera de sorpresas. Se quita al final.

---

## 4. Ventana sugerida

Fuera de horario. Contá:

- 15 min  — pasos A a H (el Forti)
- 30 min  — renovación de leases y equipos con IP fija
- 30 min  — verificación de los tres túneles
- buffer  — las contrapartes nunca aplican a horario

---

## 5. Pendientes que conviene arreglar en la misma ventana

- El scope DHCP entrega `dns-server1: 10.10.20.10`, **que no existe**.
  Debería ser `10.10.98.1` (el propio Forti) o un DNS real.
- El objeto `HOST-ADMIN-10.10.10.56` está marcado TEMPORAL. Si ya no hace
  falta, borrarlo junto con la política 50 en vez de renumerarlo.
