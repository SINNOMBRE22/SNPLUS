<div align="center">

<img src="assets/banner.svg" alt="SN PLUS - script para VPS" width="100%">

[![Grupo de Telegram](https://img.shields.io/badge/Grupo-t.me/SN__PLUS-229ED9?style=flat-square&logo=telegram&logoColor=white)](https://t.me/SN_PLUS)
[![Página](https://img.shields.io/badge/Web-wiki.snplus.sinnombre.xyz-0B1120?style=flat-square)](https://wiki.snplus.sinnombre.xyz)
![Versión](https://img.shields.io/badge/dynamic/regex?url=https%3A%2F%2Fraw.githubusercontent.com%2FSINNOMBRE22%2FSNPLUS%2Fmain%2Fversion&search=%5B0-9.%5D%2B&label=versión&style=flat-square&color=2BD4E8)
![Último cambio](https://img.shields.io/github/last-commit/SINNOMBRE22/SNPLUS?style=flat-square&label=actualizado)

</div>

# SN PLUS

Script para VPS en español. Instalas los protocolos con un número, creas usuarios y ves quién esta conectado y cuánto gasta, sin pelearte con comandos de Linux.

Esta hecho en C++, no en Bash, por eso el menú abre al instante y casi no consume. Lo uso en mis propios servidores y lo voy actualizando seguido.

<div align="center">
<img src="assets/menu.png" alt="Menú de protocolos de SN PLUS" width="620">
</div>

## Instalación

Entra a tu VPS como root y pega esto:

```bash
rm -rf /root/install.sh && wget --no-cache -O /root/install.sh https://raw.githubusercontent.com/SINNOMBRE22/SNPLUS/main/install.sh && chmod +x /root/install.sh && /root/install.sh
```

Te va a pedir tu key y cuando termine escribes `menu`.

De preferencia usa una VPS recien formateada, sin otros scripts. Si algo falla el registro queda en `/var/log/snplus_install.log`, mándalo al grupo y lo revisamos.

| Sistema | Versiones |
|:--|:--|
| Ubuntu | 22.04 · 24.04 · 26.04 |
| Debian | 11 · 12 · 13 |

Solo x86_64.

## Protocolos

| # | Protocolo | | # | Protocolo | |
|:--:|:--|:--|:--:|:--|:--|
| 01 | SSH | ajustes y puertos | 12 | Hysteria | v1 y v2 |
| 02 | Dropbear | SSH en puertos extra | 13 | ZivVPN | ZIP-UDP |
| 03 | Stunnel | SSH por SSL/TLS | 14 | SlowDNS | DNSTT |
| 04 | SOCKS Python | proxy directo | 15 | Shadowsocks | |
| 05 | WebSocket | SSH por WS | 16 | Slipstream | app SlipNet |
| 06 | HCR Tunnel | | 17 | Squid | proxy HTTP |
| 07 | BHTTP-SN | | 18 | Psiphon | |
| 08 | BadVPN-UDPGW | juegos y llamadas | 19 | AdBlock | sin anuncios |
| 09 | UDP-Custom | | 20 | Certificado SSL | |
| 10 | V2Ray | VMess | 21 | Subdominio | |
| 11 | Xray MOD | VLESS, VMess y REALITY | 22 | BTUN Tunnel | DTunnel 5 · **nuevo** |
| | | | 23 | SN FLUX | túnel propio · **nuevo** |

**SN FLUX** es el protocolo propio de SN PLUS. Tiene tres modos: FLUX-T (TCP y SSL), FLUX-U (UDP para juegos) y FLUX-H (HTTP). Usa los mismos usuarios SSH y se conecta desde la app SN VPN. Puerto por defecto 7500 (FLUX-H en 7081).

Hysteria, ZivVPN y UDP-Custom pueden estar activos al mismo tiempo. Cada uno tiene su rango de puertos UDP y no se pisan, aunque reinicies la VPS.

## Usuarios

**SSH:** crear, renovar y eliminar, límite de conexiones, limitador, horarios, límite de consumo, conectados en vivo con su IP y estadisticas por usuario.

**V2Ray y Xray:** crear, renovar, bloquear y eliminar, con link y QR.

Cada usuario tiene su tarjeta con los puertos de todo lo que tengas activo, lista para mandarla a tu cliente. Y si cambias de VPS, respaldas tus usuarios y los pasas con las mismas claves, fechas y UUID, tus clientes no tienen que cambiar nada.

## Panel web

Si no quieres usar la terminal puedes manejar todo desde el navegador: usuarios, protocolos, respaldos y una consola con el menú. Se activa en `menu` → Herramientas → Panel web. Solo entra el dueño de la VPS.

## Bots

**Telegram:** crear y eliminar usuarios, cuentas de prueba por horas, ver conectados, editar clave, límite y fecha, y revendedores con o sin límite.

**WhatsApp:** se vincula con QR o con código y le pones tus números de admin.

## Herramientas

Optimizador, speedtest, SWAP, DNS, Subscan para buscar dominios y SNI, bloqueo de torrent, zona horaria, idioma, administrador de puertos, banner SSH y más. Todo esta en el menú.

Para actualizar: `menu` → opción 101.

## Key

SN PLUS se activa con una key que queda ligada a la IP de tu VPS. Pídela por Telegram a [@SinNombreNET](https://t.me/SinNombreNET) o por [WhatsApp](https://wa.me/5215629885039).

## Grupo

En [t.me/SN_PLUS](https://t.me/SN_PLUS) aviso de cada actualización y te ayudamos si algo no te jala. Lo que cambia en cada versión esta en [Novedades](CHANGELOG.md).

---

<sub>© 2026 SinNombre · [SINNOMBRE22](https://github.com/SINNOMBRE22)</sub>
