# Túnel IPsec con Espacio Costanera — pedido de verificación y cambios

**Contraparte:** FT-60F-DDC · Espacio Costanera
**Peer de ustedes:** 181.10.232.226  ·  **Nuestro peer:** 209.13.181.178
**Redes en juego:** ustedes 10.1.200.0/23 · nosotros 10.10.10.0/24 y 10.10.50.0/24

---

## Contexto

El túnel está establecido y negocia sin errores. Desde nuestro lado
enviamos tráfico cifrado y **no recibimos ningún paquete de vuelta**:

```
LAN to 10.1.200    src: 10.10.10.0/24    dst: 10.1.200.0-10.1.201.255
                   enc: 21/2016          dec: 0/0
```

Probamos además con una red de tránsito `10.210.20.0/24`, para descartar
un solapamiento de direccionamiento, y el resultado fue idéntico
(`enc 51/5484`, `dec 0/0`). Por eso necesitamos verificar el camino de
retorno de su lado.

Por separado detectamos que **nuestras impresoras están en
`10.10.50.0/24`**, no en `10.10.10.0/24`. Esa red nunca estuvo en el
túnel, y es la razón por la que SAP no puede imprimir.

---

# PARTE 1 — Diagnóstico (solo lectura, no cambia nada)

Todos estos comandos son de consulta. Ninguno modifica configuración.

### 1.1 Identificar el túnel

```
get vpn ipsec tunnel summary
```

Anotar el nombre de la interfaz del túnel hacia Espacio Costanera.
En los comandos siguientes se usa `<TUNEL>`.

### 1.2 ¿Tienen 10.10.10.0/24 en su tabla de ruteo?

**Este es el comando más importante.** Responde de una vez si el
solapamiento existe:

```
get router info routing-table all | grep 10.10.10
```

- Si aparece una ruta hacia una interfaz **interna de ustedes**, el
  solapamiento es real: las respuestas hacia nuestra red se van por su
  LAN en vez del túnel. La solución es un NAT de su lado.
- Si solo aparece por el túnel, o no aparece nada, el solapamiento queda
  descartado.

### 1.3 ¿Les llegan nuestros paquetes?

```
diagnose sniffer packet <TUNEL> 'host 10.10.10.1' 4 0 a
```

Dejarlo corriendo. Nosotros generamos tráfico y les avisamos. Cortar con
`Ctrl+C`.

### 1.4 Ruta de retorno hacia nosotros

```
get router info routing-table details 10.10.10.1
```

Debería resolver por la interfaz del túnel.

### 1.5 Traza completa (lo más informativo)

Muestra exactamente dónde se descarta el paquete o hacia dónde se va:

```
diagnose debug flow filter clear
diagnose debug flow filter addr 10.10.10.1
diagnose debug flow show function-name enable
diagnose debug flow trace start 50
diagnose debug enable
```

Avisarnos para que generemos tráfico. Después:

```
diagnose debug flow trace stop
diagnose debug disable
diagnose debug reset
```

### 1.6 Una IP que responda ICMP

Probamos con `10.1.200.1` y `10.1.200.10` sin respuesta. Necesitamos una
IP de su red que conteste ping, para tener un testigo confiable.

Para probar el retorno de inmediato: **`10.10.10.1` responde ping desde
nuestro lado.** Si pueden hacer `ping 10.10.10.1` desde un equipo de
`10.1.200.0/23` y avisarnos, lo verificamos al instante.

---

# PARTE 2 — Habilitar la impresión desde SAP

Esto es **aditivo**: agrega una fase 2 nueva al túnel existente sin
tocar la actual. No interrumpe nada de lo que hoy funciona.

> Ajustar los nombres entre `<>` a los de su equipo. Los IDs de política
> en `0` hacen que FortiOS asigne el siguiente disponible.

### 2.1 Objeto de la red de impresoras

```
config firewall address
    edit "NET-IMPRESORAS-EPC"
        set subnet 10.10.50.0 255.255.255.0
        set comment "Impresoras Espacio Costanera - VLAN 50"
    next
end
```

### 2.2 Servicio de impresión

```
config firewall service custom
    edit "PRINT-RAW-EPC"
        set tcp-portrange 9100-9102 515 631
        set comment "Impresion RAW / LPD / IPP"
    next
end
```

### 2.3 Fase 2 nueva

**No reemplazar la existente.** Esta se suma.

```
config vpn ipsec phase2-interface
    edit "IOT-EspacioCostanera"
        set phase1name "<NOMBRE-DE-SU-FASE1>"
        set proposal aes256-sha256
        set dhgrp 19
        set auto-negotiate enable
        set keylifeseconds 3600
        set src-subnet 10.1.200.0 255.255.254.0
        set dst-subnet 10.10.50.0 255.255.255.0
    next
end
```

Los parámetros tienen que coincidir con los nuestros: `aes256-sha256`,
DH group 19 en fase 2 (PFS), keylife 3600.

### 2.4 Ruta estática

```
config router static
    edit 0
        set dst 10.10.50.0 255.255.255.0
        set device "<TUNEL>"
        set comment "Impresoras Espacio Costanera"
    next
end
```

### 2.5 Política de salida

```
config firewall policy
    edit 0
        set name "SAP->IMPRESORAS-EPC"
        set srcintf "<INTERFAZ-INTERNA-DE-SAP>"
        set dstintf "<TUNEL>"
        set action accept
        set srcaddr "<OBJETO-RED-SAP>"
        set dstaddr "NET-IMPRESORAS-EPC"
        set schedule "always"
        set service "PRINT-RAW-EPC"
        set logtraffic all
    next
end
```

Verificar que quede **antes** de cualquier regla de denegación general.

### 2.6 Renegociar

```
diagnose vpn ike gateway flush name "<NOMBRE-DE-SU-FASE1>"
diagnose vpn tunnel list name "<NOMBRE-DE-SU-FASE1>"
```

Debe aparecer un bloque nuevo:

```
proxyid=IOT-EspacioCostanera
  src: 0:10.1.200.0-10.1.201.255:0
  dst: 0:10.10.50.0-10.10.50.255:0
```

### 2.7 En SAP

Configurar las impresoras con sus IPs reales de `10.10.50.x`. Se las
pasamos cuando confirmen que la fase 2 levantó.

---

## Nuestro lado

Ya tenemos preparada la mitad correspondiente: la fase 2
`IOT to 10.1.200` (`10.10.50.0/24 ↔ 10.1.200.0/23`) y la política de
entrada acotada a los puertos de impresión. La aplicamos en cuanto
confirmen disponibilidad.

La fase 2 no levanta hasta que ambos lados la tengan configurada, así
que podemos cargarla de antemano sin riesgo.
