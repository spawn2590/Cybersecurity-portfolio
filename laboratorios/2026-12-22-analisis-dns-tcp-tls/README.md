# Análisis básico de tráfico DNS, TCP y TLS
# Basic DNS, TCP and TLS Traffic Analysis

**Fecha / Date:** 22 December 2026  
**Tipo de práctica / Lab type:** Laboratorio personal autorizado / Authorized personal lab  
**Entorno / Environment:** Kali Linux, Wireshark, tcpdump, tshark  
**Objetivo / Objective:** Observar la resolución DNS y el establecimiento de conexiones hacia `example.com`, e identificar tráfico TCP y TLS.

## Español

### 1. Objetivo

Realizar consultas DNS y una solicitud HTTPS desde Kali Linux, y observar el tráfico generado mediante Wireshark.

### 2. Procedimiento realizado

Se inició una captura en la interfaz `eth0` con el siguiente comando:

```bash
sudo tcpdump -i eth0 -nn -s0 -w practica-ip-wireshark.pcap 'port 53 or tcp port 443'
```

Mientras la captura estaba activa, se ejecutaron:

```bash
getent ahostsv4 example.com
curl -I --max-time 10 https://example.com
```

Después se revisó el tráfico en Wireshark. Los resultados de consola compartidos fueron:

- `getent` resolvió `example.com` a `104.20.23.154` y `172.66.147.243`.
- `curl` recibió `HTTP/2 200`.
- La respuesta incluyó `content-type: text/html` y `server: cloudflare`.

### 3. Observaciones en Wireshark

En los 22 registros de paquetes compartidos se identificaron:

- Consultas DNS de tipo A y AAAA para `example.com`, y respuestas con direcciones IPv4 e IPv6.
- Un establecimiento TCP sobre IPv4 hacia el puerto 443: SYN, SYN-ACK y ACK.
- Un paquete TCP SYN hacia una dirección IPv6 y el puerto 443. En los registros compartidos no aparece la finalización de ese handshake IPv6.
- Un mensaje TLS Client Hello con SNI `example.com` y una respuesta Server Hello en la conexión IPv4.
- Otros registros TLSv1.2 al inicio de la lista, hacia otra dirección IP. No se asumen como parte de la misma conexión de `example.com`.

### 4. Qué se comprobó

1. El sistema pudo resolver el nombre `example.com` mediante DNS.
2. La solicitud HEAD realizada con curl recibió una respuesta HTTP/2 200.
3. Wireshark mostró el handshake TCP IPv4 y mensajes de negociación TLS.
4. En la lista también se observó un intento de conexión TCP sobre IPv6.

### 5. Límites de la evidencia

- La respuesta HTTP 200 demuestra que el servidor respondió satisfactoriamente a la solicitud HEAD; no demuestra por sí sola que se haya descargado el cuerpo completo de la página.
- La lista de paquetes permite observar metadatos y mensajes de negociación, pero no leer el contenido de aplicación cifrado de TLS.
- El paquete SYN IPv6 compartido no basta para afirmar que la conexión IPv6 se completó.
- No se adjunta el PCAP original. El resumen de captura de tcpdump, el número total de paquetes del archivo y el análisis de protocolos con capinfos/tshark todavía no fueron verificados en esta documentación.
- Las direcciones IP de un servicio web pueden cambiar y no deben tratarse como direcciones permanentes.

### 6. Herramientas

- `tcpdump`: captura de paquetes.
- `Wireshark`: inspección visual de paquetes.
- `getent`: consulta de resolución de nombres del sistema.
- `curl`: solicitud HTTP HEAD a través de HTTPS.
- `tshark` y `capinfos`: herramientas disponibles para una validación posterior del archivo PCAP; sus resultados no se incluyen todavía.

### 7. Aprendizaje

Aprendí a distinguir una consulta DNS de una conexión TCP y de la negociación TLS. También observé que una respuesta HTTP 200 es una evidencia distinta de los paquetes que muestran el establecimiento de la conexión. Es importante no afirmar más de lo que los datos permiten comprobar.

---

## English

### 1. Objective

Generate DNS queries and an HTTPS request from Kali Linux, then inspect the traffic with Wireshark.

### 2. Procedure

A capture was started on interface `eth0`:

```bash
sudo tcpdump -i eth0 -nn -s0 -w practica-ip-wireshark.pcap 'port 53 or tcp port 443'
```

While the capture was running, these commands were executed:

```bash
getent ahostsv4 example.com
curl -I --max-time 10 https://example.com
```

The console results showed:

- `example.com` resolved to `104.20.23.154` and `172.66.147.243`.
- `curl` received `HTTP/2 200`.
- The response included `content-type: text/html` and `server: cloudflare`.

### 3. Wireshark observations

The 22 packet records shared for review showed:

- DNS A and AAAA queries and responses for `example.com`.
- An IPv4 TCP three-way handshake to port 443: SYN, SYN-ACK, and ACK.
- A TCP SYN toward an IPv6 address on port 443. The supplied records do not show the complete IPv6 handshake.
- A TLS Client Hello with SNI `example.com`, followed by a Server Hello in the IPv4 connection.
- Earlier TLSv1.2 records involving a different IP address. They are not assumed to belong to the same `example.com` connection.

### 4. Findings

1. The system successfully resolved `example.com` through DNS.
2. The HEAD request made with curl received HTTP/2 200.
3. Wireshark showed the IPv4 TCP handshake and TLS negotiation messages.
4. A TCP connection attempt over IPv6 was also visible.

### 5. Evidence limitations

- HTTP 200 confirms a successful response to the HEAD request; it does not prove that the full page body was downloaded.
- The packet list shows metadata and handshake messages, not the encrypted application content.
- The supplied IPv6 SYN packet alone does not prove that the IPv6 connection was established.
- The original PCAP is not attached. The tcpdump capture summary, total file packet count, and capinfos/tshark protocol summary have not yet been verified for this report.
- Web service IP addresses can change and should not be treated as permanent.

### 6. Tools

- `tcpdump`: packet capture.
- `Wireshark`: packet inspection.
- `getent`: system name resolution lookup.
- `curl`: HTTPS HEAD request.
- `tshark` and `capinfos`: available for later PCAP validation; their results are not included yet.

### 7. What I learned

I learned to distinguish a DNS query from a TCP connection and a TLS negotiation. I also learned that an HTTP 200 response is different evidence from packets showing how a connection is established. The report should only claim what the available evidence supports.

---

**Status / Estado:** Initial analysis documented / Análisis inicial documentado. PCAP validation is pending / Validación del PCAP pendiente.
