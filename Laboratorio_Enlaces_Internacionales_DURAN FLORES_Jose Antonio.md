# Laboratorio práctico — Enlaces Internacionales de Internet en Bolivia

**Estudiante:** Antonio *(renombrar archivo con Apellido_Nombre antes de entregar)*  
**Materia:** ETN-1011 — Laboratorio 03  
**Fechas de consulta y captura:** `13/11/2026` (mapas UIT/TeleGeography, BGP.Tools y LACNIC RDAP), `04/12/2026` (conectividad BGP y prefijos de ENTEL, AXS y COMTECO) y `11/12/2026` (consultas DNS, `ping`, RIPEstat, PeeringDB y ATT).

---

## 1. Identificar infraestructura de fibra

**Procedimiento y contraste realizado:**
- En **UIT Broadband Maps** (`13/11/2026`, capturas locales `image1.png` e `image2.png`) se identificaron dos enlaces terrestres fronterizos operativos en Bolivia: el corredor oriental **El Carmen – Puerto Suárez** (`86.62 km`, operado por ENTEL, hacia la frontera con Brasil) y el corredor occidental **La Paz – Desaguadero** (`103.59 km`, operado por Millicom/Tigo, hacia la frontera con Perú).
- **Contraste con ATT (SMI / portales cartográficos de infraestructura):** al contrastar el corredor hacia **Desaguadero** con la información cartográfica pública de la **ATT** ([https://smi.att.gob.bo/](https://smi.att.gob.bo/) y portales vinculados del Sistema de Información Sectorial [https://sis.att.gob.bo/](https://sis.att.gob.bo/) / [https://www.att.gob.bo/](https://www.att.gob.bo/), consulta: `11/12/2026`; visor web interactivo actualizado con reportes periódicos de operadores, sin fecha única de documento estático publicada en portada), se confirma la presencia de la red troncal nacional hacia el paso fronterizo de Desaguadero (Perú). A diferencia de la ficha de la UIT —que explicita distancia del segmento (`103.59 km`), operador y estado `Operational`—, los mapas de la ATT tienen carácter referencial sobre presencia troncal y cobertura nacional reportada.
- En **TeleGeography Submarine Cable Map** (`13/11/2026`, datos actualizados al `11/11/2026`, capturas `image4.png` e `image5.png`) se seleccionaron los sistemas **South America-1 (SAm-1)** y **South Pacific Cable System (SPCS) / Mistral**, ambos vinculados a **Telxius**, proveedor recurrente en las salidas internacionales de los ISP bolivianos.

| Infraestructura identificada | Ubicación / extremos publicados | Fuente (URL) |
|---|---|---|
| **Fibra terrestre 1** (`ENTEL S.A.`) | **El Carmen – Puerto Suárez** (Santa Cruz, Bolivia; corredor fronterizo con Brasil). Longitud: `86.62 km`. Estado reportado: `Operational`. | [UIT Broadband Maps](https://bbmaps.itu.int/bbmaps/) (`image1.png`, consulta: `13/11/2026`) |
| **Fibra terrestre 2** (`Millicom Bolivia / Tigo`) | **La Paz – Desaguadero** (La Paz, Bolivia; frontera con Perú). Longitud: `103.59 km`. Estado reportado: `Operational`. Contrastado con red troncal referencial ATT. | [UIT Broadband Maps](https://bbmaps.itu.int/bbmaps/) (`image2.png`, `13/11/2026`) y [ATT SMI](https://smi.att.gob.bo/) (`11/12/2026`) |
| **Cable submarino 1:** `South America-1 (SAm-1)` | **Costas Pacífico y Atlántico** (anillo sudamericano, `25,000 km`, RFS: marzo 2001, prop.: Telxius). Estaciones de amarre publicadas: **Arica, Chile** (Pacífico) y **Santos / Fortaleza, Brasil** (Atlántico; también Lurín, Perú). | [Submarine Cable Map — SAm-1](https://www.submarinecablemap.com/submarine-cable/south-america-1-sam-1) (`image4.png`, consulta: `13/11/2026`) |
| **Cable submarino 2:** `South Pacific Cable System (SPCS) / Mistral` | **Costa Pacífico** (`7,300 km`, RFS: agosto 2021, prop.: América Móvil / Claro y Telxius). Estación de amarre publicada: **Arica, Chile** (también **Lurín, Perú**; Valparaíso, Chile; Salinas, Ecuador). | [Submarine Cable Map — SPCS/Mistral](https://www.submarinecablemap.com/submarine-cable/south-pacific-cable-system-spcsmistral) (`image5.png`, consulta: `13/11/2026`) |

**Diferencia entre lo que ofrece el mapa y lo que no permite demostrar sobre un ISP boliviano:**  
Los mapas muestran trazados físicos referenciales, localidades extremo, propietarios de la infraestructura y estaciones de amarre publicadas, pero **no permiten demostrar** qué capacidad contratada (IRU o arrendamiento mayorista) posee un ISP boliviano, cuáles son sus contratos comerciales vigentes ni si su tráfico IP real se enruta activamente por un cable submarino o paso fronterizo específico en un instante dado.

---

## 2. Identificar ASN y proveedores

**Verificación cruzada BGP.Tools vs. LACNIC RDAP (`13/11/2026` y `04/12/2026`):**
- Se consultaron los cinco ISP bolivianos en [BGP.Tools](https://bgp.tools/) (`image6.png`–`image10.png` y `prefixes *.txt`) y se contrastaron sus registros oficiales en [LACNIC RDAP](https://rdap-web.lacnic.net/) (`image11.png`–`image15.png`).
- **Contraste destacado en LACNIC RDAP (mínimo 2 requeridos, 5 verificados):**
  1. **`AS6568` (ENTEL):** en BGP.Tools figura con el nombre comercial `Entel Bolivia`, mientras que en LACNIC RDAP (`Handle: BO-ESEN-LACNIC`, `image11.png`) el titular legal registrado es `EMPRESA NACIONAL DE TELECOMUNICACIONES SOCIEDAD ANONIMA` (representante: `Entel S.A. - Entelnet`, La Paz, `BO`).
  2. **`AS26210` (AXS) y `AS27882` (TIGO):** en LACNIC RDAP `AS26210` (`BO-ACBS1-LACNIC`, `image12.png`) coincide exactamente con `AXS Bolivia S. A.` (La Paz, `BO`), mientras que la marca comercial **TIGO Bolivia** (`AS27882`, `BO-TCBS1-LACNIC`, `image15.png`) está registrada bajo la razón social `Telefónica Celular de Bolivia S.A.` (Santa Cruz, `BO`).
- **Distinción en TikTok / ByteDance:** ByteDance opera su propia red de contenido (`AS396986` en ARIN, `image19.png`, además de otros ASN regionales como `AS138699`), pero **no entrega todo el servicio desde un único ASN**: las consultas DNS desde Bolivia (`11/12/2026`) muestran que `www.tiktok.com` resuelve por cadena `CNAME` (`www.tiktok.com.edgesuite.net` → `a2047.api9.akamai.net`) hacia servidores de **Akamai** alojados en prefijos de **Telxius (`AS12956`)**.

| Red / servicio | ASN encontrado | Titular o nombre visible (BGP.Tools / LACNIC RDAP) | Upstream probable (solo ISP, según BGP.Tools) |
|---|---|---|---|
| **ENTEL** | `AS6568` | `Entel Bolivia` / RDAP: `EMPRESA NACIONAL DE TELECOMUNICACIONES SOCIEDAD ANONIMA` (`158` prefijos IPv4, `96` IPv6) | `AS6762` (Telecom Italia Sparkle), `AS3356` (Lumen), `AS12956` (Telxius), `AS266757` (Satelital Telecomunicaciones) |
| **AXS** | `AS26210` | `AXS Bolivia S. A.` / RDAP: `AXS Bolivia S. A.` (`197` prefijos IPv4, `15` IPv6) | `AS12956` (Telxius / Telefonica Global), `AS174` (Cogent Communications) |
| **COMTECO** | `AS27839` | `Comteco Ltda` / RDAP: `Comteco Ltda` (`34` prefijos IPv4, `10` IPv6) | `AS6568` (Entel Bolivia), `AS12956` (Telxius / Telefonica Global) |
| **COTAS** | `AS25620` | `COTAS LTDA.` / RDAP: `COTAS LTDA.` (`78` prefijos IPv4, `1` IPv6) | `AS12956` (Telxius), `AS271253` (Link Brasil Telecomunicações), `AS1031` (Peer 1031 LLC) |
| **TIGO** | `AS27882` | `Telefónica Celular de Bolivia S.A.` / RDAP: `Telefónica Celular de Bolivia S.A.` (`354` prefijos IPv4, `160` IPv6) | `AS23201` (TIGO Paraguay), `AS12956` (Telxius), `AS18678` (Internexa), `AS262589` (SAMM / Internexa) |
| **Google / YouTube** | `AS15169` | `Google LLC` (`ARIN-GOGL`, `1245` prefijos IPv4, `174` IPv6) | — |
| **Netflix** | `AS2906` *(y `AS40027`)* | `Netflix Streaming Services Inc.` (`ARIN-SS-144`, `211` IPv4, `224` IPv6; `AS40027` usado en Open Connect) | — |
| **Meta / Facebook** | `AS32934` | `Facebook, Inc.` (`ARIN-THEFA-3`, `189` prefijos IPv4, `248` IPv6) | — |
| **TikTok / ByteDance** | `AS396986` *(red propia) + CDN externas* | `Bytedance, Inc. (TikTok)` (`ARIN-BYTED`, `231` IPv4, `110` IPv6); combina red propia con CDN de terceros (p. ej. Akamai `AS20940` sobre Telxius `AS12956`) | — |

**Fuentes consultadas:**
- BGP.Tools (`13/11/2026` y `04/12/2026`): [AS6568](https://bgp.tools/as/6568), [AS26210](https://bgp.tools/as/26210), [AS27839](https://bgp.tools/as/27839), [AS25620](https://bgp.tools/as/25620), [AS27882](https://bgp.tools/as/27882), [AS15169](https://bgp.tools/as/15169), [AS2906](https://bgp.tools/as/2906), [AS32934](https://bgp.tools/as/32934), [AS396986](https://bgp.tools/as/396986).
- LACNIC RDAP (`13/11/2026`): `https://rdap-web.lacnic.net/` (consultas `autnum` `6568`, `26210`, `27839`, `25620` y `27882`).

---

## 3. Peering, tránsito y BGP

**ISP analizado:** **ENTEL Bolivia (`AS6568`)** *(con referencia complementaria a AXS `AS26210` y COMTECO `AS27839`, capturas `connect *.png` del `04/12/2026`)*.

1. **Vecinos en BGP.Tools (`connect entel1.png`–`connect entel4.png`):** `AS6568` registra `4 Upstreams`, `54 Peers` y `20 Downstreams` (`Cone: 31`). Al cruzar las tablas de *Upstreams*, *Peers* y *Downstreams* de BGP.Tools, se distingue a `AS6762 (Telecom Italia Sparkle)` y `AS3356 (Lumen)` como **tránsito probable**, y a redes como `AS15169 (Google LLC)` o `AS13335 (Cloudflare, Inc.)` —que aparecen únicamente en *Peers* IPv4/IPv6 y no en *Upstreams* ni *Downstreams*— como **peering probable** (aunque sin acceso al acuerdo privado el término comercial exacto siempre mantiene margen de inferencia). Asimismo, `AS27839 (Comteco Ltda)` aparece como cliente (*downstream* nacional) de `AS6568` (`connect comteco2.png` y `connect comteco3.png`).
2. **Consulta en PeeringDB (`11/12/2026`):**
   - **ENTEL (`AS6568`):** en [PeeringDB AS6568](https://www.peeringdb.com/asn/6568) declara política de peering **Selective** (requiere acuerdo privado y cumplimiento de ratio, sin uso de *route servers*) y presencia declarada en IXP como **PIT Bolivia** (La Paz), **PIT Perú (Lima)** y **Equinix São Paulo**, además de instalaciones internacionales en **Equinix SP4 (São Paulo)** y **Equinix MI1 (Miami)**. *(Nota: AXS `AS26210` y COMTECO `AS27839` declaran política **Open** y presencia en **PIT Bolivia**).*
   - **Google (`AS15169`):** en [PeeringDB AS15169](https://www.peeringdb.com/asn/15169) declara política **Selective** (sesiones bilaterales, nunca vía *route servers*) y presencia en múltiples IXP e instalaciones globales (incluidos Equinix São Paulo y Miami), pero **no declara participación directa en PIT Bolivia**. Coincidir en un IXP o centro de datos internacional facilita la interconexión observada, pero **no prueba por sí mismo una sesión BGP activa**.
3. **Observación de prefijo y `AS_PATH` en RIPEstat (`11/12/2026`):**
   - Prefijo consultado de ENTEL (`AS6568`): **`190.129.0.0/16`** en [RIPEstat BGP State](https://stat.ripe.net/app/launchpad/190.129.0.0%2F16) ([JSON API](https://stat.ripe.net/data/bgp-state/data.json?resource=190.129.0.0/16)).
   - `AS_PATH` lógicos observados desde colectores RIS:
     - `7018 3356 6568` *(AT&T → Lumen → ENTEL Bolivia)*
     - `55720 6939 6568` *(Gigabit → Hurricane Electric → ENTEL Bolivia)*
     - `328840 327727 174 3356 6568` *(... → Cogent → Lumen → ENTEL Bolivia)*
   - *(Complemento: para `2800:cd0:8d00::/44` en `connect entel2.png` se observa salida por `AS6762 Sparkle`; y para el prefijo `200.105.128.0/24` de AXS `AS26210` en RIPEstat se observan `7018 174 26210` y `55720 6939 12956 26210`).*

| Relación entre ASN | Tipo: tránsito / peering / incierto | Evidencia (herramienta/URL) |
|---|---|---|
| `AS6568` (ENTEL Bolivia) → `AS3356` (Lumen) / `AS6762` (Sparkle) | **Tránsito probable** *(clasificados como Upstreams IPv4/IPv6 y visibles como salto de tránsito hacia Tier-1 en `AS_PATH`)* | [BGP.Tools AS6568](https://bgp.tools/as/6568#connectivity) (`connect entel2–3.png`, `04/12/2026`) y [RIPEstat `190.129.0.0/16`](https://stat.ripe.net/app/launchpad/190.129.0.0%2F16) (`11/12/2026`) |
| `AS6568` (ENTEL Bolivia) ↔ `AS15169` (Google LLC) | **Peering probable** *(listado en Peers IPv4/IPv6 sin figurar como Upstream ni Downstream; coincidencia en instalaciones internacionales en PeeringDB, condición comercial privada incierto/no pública)* | [BGP.Tools AS6568](https://bgp.tools/as/6568#connectivity) (`connect entel4.png`, `04/12/2026`) y [PeeringDB AS6568](https://www.peeringdb.com/asn/6568) / [AS15169](https://www.peeringdb.com/asn/15169) (`11/12/2026`) |

**¿Por qué aparecer como vecino BGP no prueba un contrato comercial ni una ruta física?**  
Porque BGP solo refleja adyacencias lógicas de intercambio de prefijos en capa de red —que pueden operar sobre circuitos virtuales, túneles, IXP remotos o acuerdos gratuitos/de pago confidenciales— sin revelar las cláusulas financieras entre las partes ni los tramos geográficos de fibra por donde viajan los paquetes.

---

## 4. Identificar dominios y parámetros DNS

**Consultas realizadas (`11/12/2026`):** se consultaron obligatoriamente `impuestos.bo`, `umsa.bo`, el dominio oficial del ISP boliviano **COMTECO (`comteco.com.bo`)** y el dominio verificado de la empresa privada boliviana **Banco de Crédito de Bolivia (`bcp.com.bo`)**, comparando el resolutor local con Cloudflare (`1.1.1.1`) y Google Public DNS (`8.8.8.8`) ([https://dns.google/](https://dns.google/)).

| Dominio | A (IP o sin respuesta) | NS (uno) | MX (uno o ausente) | TTL (s) |
|---|---|---|---|---:|
| **`impuestos.bo`** | **Sin respuesta (`NXDOMAIN`: el nombre DNS no existe)** *(ver nota sobre `impuestos.gob.bo`)* | Ausente (`NXDOMAIN`) | Ausente (`NXDOMAIN`) | — |
| **`umsa.bo`** | `200.7.161.56` | `marte.umsa.bo` *(también `jupiter.umsa.bo`)* | `1 aspmx.l.google.com` *(Google Workspace)* | `3027` (`A` local) / `3576` (`@1.1.1.1`) / `466` (`@8.8.8.8`) |
| **ISP elegido:** `comteco.com.bo` | `200.58.72.105` | `ns.supernet.com.bo` *(también `ns1.supernet.com.bo`)* | `20 comtecoRL.mail.protection.outlook.com` | `10800` (`A`, `NS`, `MX`, `SOA`, `TXT`) |
| **Empresa privada:** `bcp.com.bo` | `170.245.35.119`, `45.232.46.119`, `45.232.46.204` | `server29.bcp.com.bo` | `10 mxa-004a9b01.gslb.pphosted.com` *(Proofpoint)* | `2` (`A` local) / `53` (`@1.1.1.1`) / `6` (`@8.8.8.8`); `60` (`NS`/`MX`) |

**Registros adicionales (`AAAA`, `SOA` y `TXT`) consultados para tres dominios (`11/12/2026`):**
- **`umsa.bo`:**
  - `AAAA`: `2801:104:dc:a161::a56` (`TTL: 60 s`).
  - `SOA`: `marte.umsa.bo. admdns.umsa.bo.` (`Serial: 2022032376`, `TTL: 3600 s`).
  - `TXT`: `"v=spf1 a mx ip4:200.7.160.201 include:spf.mandrillapp.com include:_spf.google.com -all"` y tokens de verificación de Google/GlobalSign (`TTL: 60 s`).
- **`comteco.com.bo`:**
  - `AAAA`: Ausente (`NOERROR` sin respuesta `AAAA`).
  - `SOA`: `ns.comteco.com.bo. root.comteco.com.bo.` (`Serial: 2026101200`, `TTL: 10800 s`).
  - `TXT`: `"v=spf1 ip4:200.58.64.120 ip4:200.58.64.234 include:spf.protection.outlook.com -all"` y verificaciones Microsoft/Google (`TTL: 10800 s`).
- **`bcp.com.bo`:**
  - `AAAA`: Ausente (`NOERROR` sin respuesta `AAAA`).
  - `SOA`: `server29.bcp.com.bo. hostmaster.bcp.com.bo.` (`Serial: 2019023705`, `TTL: 60 s`).
  - `TXT`: `"v=spf1 mx:bcp.com.bo include:spf.protection.outlook.com include:spf-004a9b01.pphosted.com -all"` (`TTL: 60 s`).
- **Nota de contraste sobre `impuestos.bo` vs. `impuestos.gob.bo` y otros ISP:** `impuestos.bo` no está registrado en DNS (`NXDOMAIN`), pues el dominio oficial del Servicio de Impuestos Nacionales (`AS264858`) es **`impuestos.gob.bo`** (`A`: `170.82.244.41`, `NS`: `kami.ns.cloudflare.com`, `MX`: `10 antispam22.weblinksrl.com`, `TTL: 300 s`). Asimismo, se verificó que `entel.bo` no publica registro `A` en el ápice de zona (`NOERROR` con `NS` `ns.entelnet.bo` y `MX` `0 entel-bo.mail.protection.outlook.com`, `TTL: 60 s`), alojando su web en `www.entel.bo` (`190.129.60.166`), mientras que `tigo.com.bo` resuelve `A` hacia `52.0.229.131` (infraestructura AWS en EE. UU.).

**¿DNS permite saber por sí solo en qué país está alojado físicamente el servicio?**  
**No.** El sufijo territorial (`.bo`) solo indica la jurisdicción administrativa del registro del nombre en NIC Bolivia, pero los registros DNS pueden apuntar a servidores alojados en cualquier país o a direcciones *anycast* distribuidas globalmente; por ejemplo, en nuestras consultas `tigo.com.bo` resuelve a una IP de Amazon Web Services en EE. UU. (`52.0.229.131`), y tanto `umsa.bo` como `comteco.com.bo` y `bcp.com.bo` delegan su correo (`MX`) a plataformas externas en la nube (Google Workspace, Microsoft 365 y Proofpoint).

### Medición de latencia con `ping`

Resultados de **5 solicitudes ICMP** ejecutadas desde Bolivia el `11/12/2026`:

| Dominio | IP resuelta | RTT promedio (ms) | Pérdida (%) | Observación |
|---|---|---:|---:|---|
| **`impuestos.bo`** | No resuelve (`NXDOMAIN`) | — | — | Nombre inexistente en DNS. *(Al probar el dominio oficial `impuestos.gob.bo` [`170.82.244.41`]: **ICMP sin respuesta**, 100% pérdida; el host filtra ICMP aunque el servicio web está activo).* |
| **`umsa.bo`** | `200.7.161.56` | `2.0` | `0` | Respuesta local directa en La Paz (`AS27828`, mín `2 ms` / máx `2 ms`, `TTL=61`). |
| **ISP elegido:** `comteco.com.bo` | `200.58.72.105` | `6.6` *(media `6 ms`)* | `0` | Respuesta nacional de baja latencia hacia red de COMTECO (`AS27839`, mín `6 ms` / máx `7 ms`, `TTL=57`). *(Comparación: `www.entel.bo` [`190.129.60.166`] midió `43.8 ms`, `cotas.com` [`200.58.160.142`] `114.6 ms` y `bcp.com.bo` [`45.232.46.204`] dio **ICMP sin respuesta**).* |

---

## 5. CDN usadas por servicios populares en Bolivia

**ISP bolivianos evaluados:** **ISP 1 = ENTEL Bolivia (`AS6568`)** e **ISP 2 = AXS Bolivia (`AS26210`)**, contrastando [BGP.Tools](https://bgp.tools/) (`connect entel1–4.png` y `connect axs1–4.png`, `04/12/2026`), [PeeringDB](https://www.peeringdb.com/) (`11/12/2026`), resolución DNS/CNAME en vivo y [RIPEstat Network Info](https://stat.ripe.net/) (`11/12/2026`).

- **Evidencia técnica adicional observada desde Bolivia (`11/12/2026`):**
  - `www.netflix.com` → `CNAME ftl-www.netflix.com` → `207.45.73.1` (`AS40027`, Netflix Open Connect).
  - `www.youtube.com` → `A 142.251.154.4` (`AS15169`, Google LLC).
  - `www.tiktok.com` → `CNAME www.tiktok.com.edgesuite.net` → `shared-global-api-spread.bytewlb.akadns.net` → `a2047.api9.akamai.net` → `190.98.161.99` (prefijo `190.98.160.0/19` anunciado por **`AS12956` Telxius**, operando nodos de borde de **Akamai**).
  - `www.facebook.com` → `CNAME star-mini.c10r.facebook.com` → `57.144.102.1` (`AS32934`, Facebook, Inc. / Meta).
  - En **PIT Bolivia** ([PeeringDB IX 3333](https://www.peeringdb.com/ix/3333)) participan ENTEL (`AS6568`), AXS (`AS26210`), COMTECO (`AS27839`), COTAS (`AS25620`), TIGO (`AS27882`) y EdgeUno (`AS64124`), pero **no figuran como miembros directos** Netflix, Google, Meta ni ByteDance.

| Servicio | ISP boliviano 1 (`ENTEL AS6568`): evidencia | ISP boliviano 2 (`AXS AS26210`): evidencia | ¿Caché dentro del ISP demostrada? |
|---|---|---|---|
| **Netflix** (`AS2906` / `AS40027`) | **No verificable** en BGP directo (`AS2906` no aparece en la lista visible de peers de `AS6568` en BGP.Tools; coinciden en IXP/instalaciones internacionales declaradas en PeeringDB, sin probar sesión activa, y comparten tránsitos `AS12956`/`AS3356`). | **No verificable** (`AS2906`/`AS40027` no figura entre los 16 vecinos BGP totales de `AS26210` en `connect axs3–4.png` ni en PIT Bolivia; tráfico alcanzable vía tránsito `AS12956` Telxius). | **No verificable** *(Netflix Open Connect no publica qué ISP bolivianos alojan OCA internos).* |
| **Google / YouTube** (`AS15169`) | **Relación BGP observada** (`AS15169 Google LLC` figura como *Peer* activo en IPv4 e IPv6 de `AS6568` en BGP.Tools `connect entel4.png`; ambos declaran presencia en instalaciones Equinix São Paulo/Miami en PeeringDB). | **No verificable** (`AS15169` no aparece entre los 16 vecinos BGP de `AS26210` en `connect axs3–4.png` ni participa directamente en PIT Bolivia). | **No verificable** *(la adyacencia BGP prueba interconexión directa, pero no demuestra por sí sola servidores GGC físicos dentro de `AS6568` o `AS26210`).* |
| **TikTok** (`AS396986` + CDN Akamai) | **No verificable** con `AS396986` directo; **relación BGP observada con el carrier de su CDN externa** (`www.tiktok.com` resuelve vía CNAME Akamai a `190.98.161.99` en `AS12956` Telxius, upstream/peer directo de ENTEL en `connect entel3.png`). | **No verificable** con `AS396986` directo; **relación BGP observada con el carrier de su CDN externa** (distribución Akamai alojada sobre `AS12956` Telxius, upstream directo IPv4/IPv6 de AXS en `connect axs3.png`). | **No verificable** dentro del ISP boliviano *(el nodo Akamai observado `190.98.161.99` opera en espacio IP del proveedor mayorista `AS12956` Telxius).* |
| **Facebook / Meta** (`AS32934`) | **No verificable** en las capturas BGP visibles (`AS32934` no figura en los peers mostrados de `connect entel3–4.png`, aunque ambos coinciden en instalaciones internacionales declaradas en PeeringDB y comparten tránsitos `AS6762`/`AS12956`/`AS3356`). | **No verificable** (`AS32934` no figura entre los 16 vecinos BGP totales de `AS26210` en `connect axs3–4.png` ni en PIT Bolivia; alcanzable por upstreams comunes `AS12956` Telxius y `AS174` Cogent). | **No verificable** *(el despliegue de Meta Network Appliances [MNA] dentro de ISP locales no es público).* |

*(Nota complementaria: en `connect entel4.png` sí se verifica **relación BGP observada** directa IPv4/IPv6 de ENTEL `AS6568` con las CDN comerciales **Cloudflare `AS13335`**, **Amazon/CloudFront `AS16509`** y **EdgeUno `AS7195`**).*

| CDN comercial | ASN o red encontrada | Servicio / característica identificada (BGP.Tools / PeeringDB) |
|---|---|---|
| **Cloudflare** | `AS13335` (`Cloudflare, Inc.`) | Red global *anycast* (todos los PoP anuncian los mismos prefijos IPv4/IPv6) con política de peering **Open** en PeeringDB, mitigación DDoS/WAF integrada, DNS (`1.1.1.1`) y cómputo en el borde (*Workers*); presenta relación BGP directa observada con `AS6568` (ENTEL). |
| **Fastly** | `AS54113` (`Fastly, Inc.`) | CDN de alto rendimiento con perfil *Heavy Outbound* y política de peering **Selective** en PeeringDB, destacada por purgado global instantáneo de caché (*Instant Purge*), control programable VCL y ejecución *serverless* en el borde (*Compute*). |
| **Akamai** | `AS20940` *(y `AS16625`)* (`Akamai International B.V.`) | Arquitectura de borde altamente distribuida con política **Open** en PeeringDB que despliega clústeres tanto en IXP como dentro de redes de tránsito (verificado empíricamente con `a2047.api9.akamai.net` sobre `AS12956` Telxius para TikTok), orientada a video masivo y seguridad (*Prolexic*). |
| **Amazon CloudFront** *(opcional)* | `AS16509` *(y `AS14618`)* (`Amazon.com, Inc.`) | CDN global integrada al ecosistema AWS (`*.cloudfront.net`) para entrega de contenido estático/streaming y protección DDoS (*AWS Shield*); `AS16509` registra sesión BGP directa IPv4/IPv6 observada con `AS6568` (ENTEL). |

**Pregunta final (2 frases):**  
Para afirmar con certeza que un ISP boliviano aloja cachés de Netflix (OCA) o Google (GGC) dentro de su propia red harían falta pruebas directas de plano de datos desde un cliente de ese ISP —como capturas de tráfico que muestren nodos de video resolviendo a direcciones IP dentro de los prefijos propios del ASN local junto con un `traceroute` de pocos milisegundos sin abandonar su red— o una confirmación documental oficial del operador. Una dirección IP de CDN no demuestra por sí sola su ubicación física porque las CDN emplean direccionamiento *anycast* anunciado simultáneamente desde múltiples países, registros WHOIS asociados a la sede corporativa extranjera (como Estados Unidos o España) o servidores alojados en redes de tránsito mayorista fuera de Bolivia.

---

## 6. Observaciones finales

1. **Diferencias entre fuentes públicas de infraestructura y registro:** los mapas internacionales ([UIT Broadband Maps](https://bbmaps.itu.int/bbmaps/), `image1–2.png`) y regulatorios ([ATT SMI/SIS](https://smi.att.gob.bo/)) coinciden en los corredores físicos fronterizos (como La Paz–Desaguadero y El Carmen–Puerto Suárez), pero difieren en granularidad y propósito referencial; análogamente, [BGP.Tools](https://bgp.tools/) muestra denominaciones operativas o comerciales (`Entel Bolivia`), mientras que [LACNIC RDAP](https://rdap-web.lacnic.net/) (`image11–15.png`) expone la titularidad jurídica oficial (`EMPRESA NACIONAL DE TELECOMUNICACIONES SOCIEDAD ANONIMA` para `AS6568` y `Telefónica Celular de Bolivia S.A.` para TIGO `AS27882`).
2. **Alta concentración del tránsito internacional hacia Telxius (`AS12956`) y jerarquía nacional:** según los datos observados en [BGP.Tools](https://bgp.tools/) (`image6–10.png` y `connect *.png`), los cinco ISP bolivianos analizados (ENTEL, AXS, COMTECO, COTAS y TIGO) coinciden en utilizar a **Telxius (`AS12956`)** como *upstream* probable, lo cual guarda coherencia *(inferencia técnica)* con la propiedad de Telxius sobre los cables submarinos del Pacífico/Atlántico identificados (**SAm-1** y **SPCS/Mistral**, `image4–5.png`); además, a nivel interno, ENTEL (`AS6568`) actúa simultáneamente como proveedor de tránsito nacional para operadores como COMTECO (`AS27839`).
3. **Distinción entre peering BGP, presencia en IXP y casos «no verificables» de caché local:** mientras que en ENTEL (`AS6568`) existe evidencia pública de relación BGP directa con `AS15169` (Google), `AS13335` (Cloudflare) y `AS16509` (Amazon) (`connect entel4.png`), en AXS (`AS26210`) no se observan sesiones BGP directas con las cuatro grandes plataformas de contenido (`connect axs3–4.png`), y ninguna de ellas figura como participante directo en **PIT Bolivia** según [PeeringDB](https://www.peeringdb.com/ix/3333); por ello, la existencia de cachés internas GGC/OCA/MNA dentro de los ISP bolivianos debe clasificarse rigurosamente como **no verificable** con fuentes abiertas, observándose en cambio estrategias multi-CDN como la de TikTok servida por Akamai desde el tránsito de Telxius (`190.98.161.99`, `AS12956`).
4. **Desacoplamiento entre dominio DNS (`.bo`), caché de resolutores y ubicación física:** las consultas DNS (`11/12/2026`) demostraron que un dominio esperado puede no existir (`impuestos.bo` devuelve `NXDOMAIN`, frente al dominio gubernamental real `impuestos.gob.bo`), que un ápice de zona puede carecer de registro `A` (`entel.bo` frente a `www.entel.bo`), que los `TTL` observados varían según el estado de caché de cada resolutor (`umsa.bo` mostró `3027 s` en local, `3576 s` en `1.1.1.1` y `466 s` en `8.8.8.8`) y que un dominio `.bo` puede alojar su web o su correo fuera de Bolivia (`tigo.com.bo` en AWS `52.0.229.131`; `MX` de `umsa.bo`, `comteco.com.bo` y `bcp.com.bo` en Google, Microsoft y Proofpoint).
5. **Latencia ICMP determinada por enrutamiento lógico y políticas de firewall, no solo por geografía:** las mediciones con `ping` (`11/12/2026`) arrojaron `2.0 ms` hacia `umsa.bo` (La Paz) y `6.6 ms` hacia `comteco.com.bo` (Cochabamba), frente a `43.8 ms` hacia `www.entel.bo` y `114.6 ms` hacia `cotas.com` (Santa Cruz), lo que permite inferir que ciertas rutas entre redes bolivianas atraviesan saltos más largos o enlaces externos antes de entregarse; asimismo, la pérdida del `100%` en `bcp.com.bo` e `impuestos.gob.bo` confirma el filtrado perimetral de paquetes ICMP en servicios que se encuentran plenamente operativos.

---

## Anexo de referencias y evidencias

- **Mapas de fibra y cables submarinos:**
  - UIT Broadband Maps: [https://bbmaps.itu.int/bbmaps/](https://bbmaps.itu.int/bbmaps/) (`image1.png`, `image2.png`, `image3.png` — `13/11/2026`).
  - ATT — Sistema de Monitoreo / Información Sectorial: [https://smi.att.gob.bo/](https://smi.att.gob.bo/) y [https://sis.att.gob.bo/](https://sis.att.gob.bo/) (`11/12/2026`).
  - TeleGeography Submarine Cable Map: [SAm-1](https://www.submarinecablemap.com/submarine-cable/south-america-1-sam-1) (`image4.png`) y [SPCS/Mistral](https://www.submarinecablemap.com/submarine-cable/south-pacific-cable-system-spcsmistral) (`image5.png` — `13/11/2026`).
- **ASN, BGP, prefijos y registro regional:**
  - BGP.Tools: [https://bgp.tools/](https://bgp.tools/) (`image6.png`–`image10.png`, `image16.png`–`image19.png`, `connect entel1–4.png`, `connect axs1–4.png`, `connect comteco1–4.png`, `prefixes entel.txt`, `prefixes axs.txt`, `prefixes comteco.txt` — `13/11/2026` y `04/12/2026`).
  - LACNIC RDAP: [https://rdap-web.lacnic.net/](https://rdap-web.lacnic.net/) (`image11.png`–`image15.png` — `13/11/2026`).
  - PeeringDB: [AS6568](https://www.peeringdb.com/asn/6568), [AS26210](https://www.peeringdb.com/asn/26210), [AS27839](https://www.peeringdb.com/asn/27839), [PIT Bolivia (IX 3333)](https://www.peeringdb.com/ix/3333), [AS15169](https://www.peeringdb.com/asn/15169), [AS2906](https://www.peeringdb.com/asn/2906), [AS32934](https://www.peeringdb.com/asn/32934), [AS396986](https://www.peeringdb.com/asn/396986), [AS13335](https://www.peeringdb.com/asn/13335), [AS54113](https://www.peeringdb.com/asn/54113), [AS20940](https://www.peeringdb.com/asn/20940) (`11/12/2026`).
  - RIPEstat: [BGP State `190.129.0.0/16`](https://stat.ripe.net/app/launchpad/190.129.0.0%2F16) y [BGP State `200.105.128.0/24`](https://stat.ripe.net/app/launchpad/200.105.128.0%2F24) (`11/12/2026`).
- **DNS y latencia:**
  - Consultas DNS (`Resolve-DnsName` / equivalente `dig +noall +answer` contra resolutor local, `1.1.1.1` y [Google Public DNS `8.8.8.8`](https://dns.google/)) y pruebas ICMP (`ping`, 5 paquetes) ejecutadas el `11/12/2026`.
