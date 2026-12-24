# Novedades

Para actualizar escribe `menu` y elige la opción 101. Dudas y avisos en el [grupo de Telegram](https://t.me/SN_PLUS).

---

## Diciembre 2026 · VLESS + REALITY

### Agregado
- **VLESS + REALITY** en 11 · Xray MOD, opción 13. No necesita dominio ni certificado: tu VPS se ve como un sitio real.
- Usa tus mismos usuarios de Xray (mismo UUID). Altas, bajas, bloqueos, renovaciones y consumo aplican igual.
- En el mismo puerto acepta TCP con Vision y XHTTP. El puerto, el sitio destino y las llaves se cambian desde el menú, y el destino se prueba antes de guardarlo.
- Los links salen en el menú de usuarios y en el panel web.

### Arreglado
- Los links de Hysteria v2 ahora llevan la huella del certificado, para que SN VPN pueda conectar.

---

## Diciembre 2026 · SN FLUX

### Agregado
- Protocolo nuevo: **23 · SN FLUX**, el túnel propio de SN PLUS. Se conecta desde la app SN VPN.
- Tres modos: **FLUX-T** (TCP y SSL), **FLUX-U** (UDP para juegos) y **FLUX-H** (HTTP).
- Puertos por defecto: 7500 TCP/UDP para FLUX-T y FLUX-U, y 7081 para FLUX-H (acepta varios puertos). Se cambian desde el menú.
- El mismo puerto acepta conexión directa, payload (también detrás de SOCKS Python o WebSocket) y SSL con Stunnel (443 → 7500).
- Usa los mismos usuarios SSH. Respeta clave, vencimiento, bloqueo y límite de conexiones.

---

## Diciembre 2026 · BTUN Tunnel

### Agregado
- Protocolo nuevo: **22 · BTUN Tunnel**, el modo BTUN de DTunnel 5. La app recibe su propia IP y todo el trafico sale por la VPS, sin pasar por SSH.
- Funciona por TCP, UDP, BHTTP y XHTTP (TLS). Puertos por defecto: 7400 TCP/UDP, 7080 BHTTP y 7443 XHTTP; se cambian desde el menú.
- Usa los mismos usuarios SSH. Respeta vencimiento, bloqueo, cambio de clave y límite de conexiones (cuenta SSH y BTUN juntos).
- Si la app se reconecta se cierra la conexión vieja, ya no se queda el usuario afuera por su propia sesión.
- XHTTP usa el certificado de tu dominio si ya lo sacaste en la opción 20. Si no, crea uno propio.
- La opción 6 del menú de BTUN te da los datos para cada perfil de DTunnel.

- BTUN ahora manda el mismo banner que ves en SSH (fijo o dinámico con los datos del usuario). Si cambias el banner aplica en la siguiente conexión, no hay que reiniciar nada.

### Cambiado
- El Check User, el limitador, Conectados ahora y el panel web ya cuentan las conexiones BTUN.
- Al actualizar, si cambió el núcleo de BTUN se reinicia solo para tomar la versión nueva.
- El reparto de UDP respeta el puerto de BTUN, no lo manda a ZivVPN ni a UDP-Custom.

Datos para DTunnel 5:

| Modo | Servidor | Puerto |
|:--|:--|:--|
| TCP | IP de la VPS | 7400 |
| UDP | IP de la VPS | 7400 |
| BHTTP | IP o dominio | 7080 |
| XHTTP | Proxy: tu dominio o el de la CDN | 7443 (con CDN, 443) |

La VPS necesita TUN activado, si no lo tiene el menú te avisa.

---

## Noviembre 2026 · Conectados con IP y estadisticas

### Agregado
- Usuarios SSH → Conectados ahora: cada conexión con la IP real del cliente, por donde entró (SSH, Dropbear, Stunnel, WebSocket…) y cuanto lleva. Se puede cortar una sola sin tirar las demás del usuario.
- Si entró por Stunnel o WebSocket se ve la IP de su celular, no la 127.0.0.1 del proxy.
- Estadisticas por usuario (botón de gráfica o clic en el nombre): consumo de hoy, 7 días, 30 días y del mes, gráfica por día y por hora, última conexión y máximo de conexiones del día.
- Todos los usuarios llevan contador de consumo aunque no tengan límite.

### Arreglado
- El consumo se contaba de más (2 o 3 veces lo real). Ahora es el trafico real de la cuenta, subida + bajada. Al actualizar vas a ver números más bajos, esos son los correctos.
- Al eliminar un usuario ya se borran sus reglas de velocidad y consumo, antes se quedaban en la VPS.
- Editar un usuario bloqueado (clave, días, etc.) lo desbloqueaba sin querer. Ya no.

### Cambiado
- Con el limitador activo, quien pasa su límite de consumo se bloquea y sale como «Consumo agotado». Ya no se desbloquea solo, se desbloquea cuando le subes o quitas el límite al editarlo.

---

## Noviembre 2026 · Panel web

Administra tu VPS desde el navegador en `https://IP-DE-TU-VPS:4747`.

### Agregado
- Se activa en `menu` → Herramientas → 17 · Panel web, con tu propio puerto, usuario y contraseña. HTTPS con certificado propio.
- Dashboard con CPU, RAM, disco, trafico de red, servicios activos y resumen de usuarios.
- Usuarios SSH: crear, editar, renovar, bloquear, desconectar y eliminar, con buscador y filtros (en línea, por vencer, vencidos, bloqueados).
- V2Ray / Xray MOD: crear (con UUID propio si quieres), renovar, bloquear y eliminar, con link y código QR. Consumo por usuario en Xray si tiene las estadisticas activas.
- Protocolos: estado, puertos, iniciar, detener y reiniciar. «Administrar» abre el menú de ese protocolo en una consola en vivo.
- Terminal con el menú completo y bash de root desde el navegador.
- Respaldos: crear, restaurar, descargar, subir uno de otra VPS y eliminar. Son los mismos archivos de `/root` que usa el menú.
- Entrar por dominio (Panel web → 4): con Cloudflare nube naranja sin aviso de "no seguro", o dominio directo con Let's Encrypt que se renueva solo.
- Si estas conectado por SSH/SSL a la misma VPS, el panel te da también la dirección interna para entrar.
- Solo entra el dueño. 5 intentos fallidos bloquean la IP 15 minutos.

### Arreglado
- V2Ray: bloquear ahora si corta al usuario, antes solo lo marcaba. Los que ya estaban bloqueados se corrigen solos al abrir el menú o el panel.

### Cambiado
- Herramientas quedó en dos columnas y se quitó CloudFront.
- Se quitaron NGINX WS Pro, HAProxy MUX y Multiplexor (ya no se usaban). Protocolos quedó en 21, V2Ray es la 10 y Xray MOD la 11.

---

## Noviembre 2026 · Respaldo de usuarios

### Agregado
- Pasa tus usuarios a otra VPS sin volver a crearlos: Usuarios SSH → 13, V2Ray → 6, Xray MOD → 6 (Respaldar / Restaurar), o Herramientas → 16 para los tres juntos.
- Se guardan en `/root` (`backup_ssh_v1.0.tar.gz`, `backup_v2ray_…`, `backup_xray_…`). Al restaurar se usa siempre la versión más alta.
- SSH conserva clave, fecha, límite, velocidad, consumo, horarios y bloqueos. V2Ray y Xray conservan el mismo UUID.
- Los usuarios que ya existen no se duplican.
- En una VPS nueva sin usuarios el panel te avisa si encuentra un respaldo en `/root`.

---

## Noviembre 2026 · v6.0.0

### Agregado
- Reparto de UDP para que Hysteria, ZivVPN y UDP-Custom funcionen juntos. Antes el que se instalaba primero se quedaba con los puertos de los demás y las reglas se perdían al reiniciar.

  | Orden | Trafico UDP | Va a |
  |:--:|:--|:--|
  | 1 | puerto 53 | SlowDNS / DNS |
  | 2 | puertos propios de cada servicio | directo |
  | 3 | 20000-39999 | Hysteria |
  | 4 | 6000-19999 | ZivVPN |
  | 5 | todo lo demás | UDP-Custom (si esta instalado) |

  Se aplica al arrancar la VPS y se revisa cada 10 segundos. Probado con los 5 protocolos activos a la vez.
- El banner de inicio y el menú muestran tu revendedor y el estado de la licencia.
- Opción 98 · Reseller / Licencia para verla y revalidarla.

### Arreglado
- Las tarjetas de usuario (SSH, bot de Telegram y de WhatsApp) muestran el rango real de Hysteria.
- Hysteria v2 ya no choca con el 443 de Xray.
- Desinstalar Hysteria v1 ya no detiene Hysteria v2.
- ZivVPN no acepta rangos que pisen los de Hysteria, las configuraciones viejas se corrigen solas a 6000-19999.

### Cambiado
- Limpia las reglas viejas que dejaban versiones anteriores. En VPS que ya tenían SN PLUS se configura solo al abrir `menu`.
- El actualizador también actualiza el validador de licencia.
- Contacto actualizado a @SinNombreNET.
