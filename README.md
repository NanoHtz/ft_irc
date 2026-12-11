<!-- ===================== BANNER ===================== -->
<p align="center">
  <img src="https://raw.githubusercontent.com/NanoHtz/Assets/main/ft_irc/banner.svg" alt="ft_irc banner">
</p>

<p align="center"><i>💬 ft_irc (42 Cursus) — Servidor IRC en C++98 con sockets no bloqueantes y un único bucle <code>poll()</code>: autenticación, canales, operadores, modos y un bot con mucha personalidad.</i></p>

<p align="center">
  <img src="https://raw.githubusercontent.com/NanoHtz/Assets/main/125.png" alt="ft_irc nota" height="120">
</p>

<br>
<p align="center">
Gracias a mis compañeros de ft_irc, Juan Sagaro (<a href="https://github.com/sagaroo13">@sagaroo13</a>) y ravazque.
</p>
<br>

## Índice
- [Resumen](#resumen)
- [¿Para qué?](#para-que)
- [Explicación](#explicacion)
- [Compilación](#compilacion)
- [Uso y pruebas](#uso)
- [Documentación](#docs)

---

<a id="resumen"></a>
## ✅ Resumen del proyecto

**ft_irc** es un servidor **IRC (Internet Relay Chat)** escrito desde cero en **C++98**. Atiende a muchos clientes a la vez en un **solo hilo**, con sockets **no bloqueantes** y un único bucle `poll()`, sin `fork`. Funciona con cualquier cliente IRC real, como irssi, WeeChat o HexChat.

Implementa el registro de usuarios con contraseña, canales con **operadores**, mensajes privados y de canal, los **cinco modos de canal** (`i`, `t`, `k`, `o`, `l`) y reconstruye correctamente los comandos que llegan partidos en varios paquetes TCP.

La parte **bonus** (nota 125) añade:
- 🤖 **Marvin**, un bot inspirado en el androide paranoico de *Guía del autoestopista galáctico*, que está en todos los canales y responde a 9 comandos.
- 📁 **Transferencia de ficheros (DCC)** entre clientes, que el servidor retransmite de forma transparente.

> Normas del proyecto:
> - Compilación con `c++ -Wall -Wextra -Werror -std=c++98`.
> - Prohibido usar `fork`: todo pasa por **un único** `poll()` (o equivalente).
> - Todas las operaciones de E/S tienen que ser **no bloqueantes**.
> - El servidor nunca puede caerse, ni siquiera ante datos parciales o clientes que se desconectan de golpe.

---

<a id="para-que"></a>
## 🧩 ¿Para qué?

**¿Qué se aprende?**
- **Programación de sockets TCP**: `socket`, `bind`, `listen`, `accept`, `recv`, `send`.
- **Multiplexación de E/S** con `poll()`: atender muchos descriptores en un solo hilo.
- **E/S no bloqueante** con `fcntl(O_NONBLOCK)`.
- **Implementar un protocolo real**: leer las RFC 1459 y 2812 y respetar los códigos numéricos de respuesta.
- **Gestión de buffers**: juntar datos parciales y separar comandos por `\r\n`.
- **Gestión de estado**: registro de clientes, miembros de canal y permisos de operador.
- **Señales**: cierre limpio con `SIGINT` e ignorar `SIGPIPE` cuando un cliente corta la conexión.
- **Diseño orientado a objetos** en C++98 y **trabajo en equipo**.

---

<a id="explicacion"></a>
<details>
  <summary><h3>📝 Explicación</h3></summary>

<b>🧭 Flujo general</b><br>
1) Crear el socket de escucha → 2) <code>poll()</code> sobre el servidor y todos los clientes → 3) Aceptar conexiones nuevas → 4) Leer datos y acumularlos en el buffer de cada cliente → 5) Separar comandos completos por <code>\r\n</code> → 6) Parsear y ejecutar → 7) Responder con los códigos numéricos de IRC.
<br><br>

<b>🔌 Red y poll()</b><br>
• Un solo hilo y un solo <code>poll()</code> vigilan el socket del servidor y los de todos los clientes, hasta 128 conexiones.<br>
• Todos los sockets son <b>no bloqueantes</b>: el servidor nunca se queda esperando a un cliente lento.<br>
• Se leen bloques de 512 bytes y cada cliente puede acumular como mucho 4096 bytes sin un comando completo, para evitar abusos.
<br><br>

<b>🧩 Datos parciales</b><br>
TCP es un flujo, no un sistema de mensajes: un comando puede llegar en varios trozos o varios comandos en un solo paquete. Cada cliente tiene su propio buffer, y solo se procesa lo que termina en <code>\r\n</code>. Se puede probar con <code>nc</code> enviando un comando a trozos con <code>Ctrl+D</code>.
<br><br>

<b>🔐 Registro</b><br>
• Un cliente tiene que enviar <code>PASS</code>, <code>NICK</code> y <code>USER</code> antes de poder hacer nada más.<br>
• Se comprueban la contraseña del servidor, los nicks repetidos y los nicks no válidos (máximo 9 caracteres).<br>
• Al completar el registro, el servidor envía el mensaje de bienvenida (<code>001</code>).
<br><br>

<b>📢 Canales y operadores</b><br>
• Quien crea un canal se convierte en su <b>operador</b>.<br>
• Los operadores pueden expulsar (<code>KICK</code>), invitar (<code>INVITE</code>), cambiar el tema (<code>TOPIC</code>) y los modos (<code>MODE</code>).<br>
• Los mensajes de canal se reenvían a todos los miembros menos al emisor.
<br><br>

<b>⚙️ Modos de canal</b><br>
• <code>i</code>: solo se entra con invitación.<br>
• <code>t</code>: solo los operadores pueden cambiar el tema.<br>
• <code>k</code>: el canal tiene contraseña.<br>
• <code>o</code>: dar o quitar el rango de operador.<br>
• <code>l</code>: limitar el número de usuarios.<br>
Se pueden combinar en un solo comando: <code>MODE #canal +ikl clave 10</code>.
<br><br>

<b>⭐ Bonus</b><br>
• <b>Marvin</b> es un pseudo-cliente que vive dentro del servidor. Responde por canal o por privado a <code>!help</code>, <code>!ask</code>, <code>!quote</code>, <code>!cheer</code>, <code>!rps</code>, <code>!roll</code>, <code>!coin</code>, <code>!time</code> y <code>!rules</code>, siempre con su pesimismo característico.<br>
• <b>DCC</b>: las peticiones <code>DCC SEND</code> viajan dentro de <code>PRIVMSG</code>, así que el servidor las retransmite y los clientes se conectan entre sí para enviarse el fichero.
<br><br>

</details>

---

<a id="compilacion"></a>
## 🛠️ Descarga y Compilación

⬇️ Descarga
```bash
git clone git@github.com:NanoHtz/ft_irc.git
cd ft_irc
```
```bash
make            # compila el ejecutable ircserv
make re         # limpia y recompila desde cero
make clean      # borra objetos
make fclean     # borra objetos y el binario
```

<a id="uso"></a>
## ▶️ Uso y pruebas

```bash
./ircserv <puerto> <contraseña>
./ircserv 6667 secreto
```

**Con un cliente real (irssi):**
```bash
irssi -c 127.0.0.1 -p 6667 -w secreto -n alice
```
```
/join #general
/msg #general Hola!
/mode #general +it
/invite bob #general
/topic #general Bienvenidos
/kick #general bob adiós
```

**A mano, con nc o socat**, para ver el protocolo en crudo:
```bash
nc -C 127.0.0.1 6667
PASS secreto
NICK bob
USER bob 0 * :Bob
JOIN #general
PRIVMSG #general :hola a todos!
PRIVMSG #general :!quote
```

<details>
  <summary><b>📋 Comandos soportados</b></summary>

| Comando | Parámetros | Descripción |
|---------|-----------|-------------|
| `PASS` | `<contraseña>` | Autenticarse en el servidor |
| `NICK` | `<nick>` | Elegir o cambiar de nick (máx. 9 caracteres) |
| `USER` | `<user> <modo> <sin uso> :<nombre real>` | Indicar usuario y nombre real |
| `JOIN` | `<canal>[,<canal>] [<clave>[,<clave>]]` | Entrar en uno o varios canales |
| `PART` | `<canal>[,<canal>] [:<motivo>]` | Salir de uno o varios canales |
| `PRIVMSG` | `<destino> :<mensaje>` | Mensaje a un usuario o a un canal |
| `NOTICE` | `<destino> :<mensaje>` | Aviso sin respuesta automática |
| `KICK` | `<canal> <usuario> [:<motivo>]` | Expulsar a un usuario |
| `INVITE` | `<nick> <canal>` | Invitar a un usuario |
| `TOPIC` | `<canal> [:<tema>]` | Ver o cambiar el tema |
| `MODE` | `<canal> [<flags> [<parámetros>]]` | Ver o cambiar los modos |
| `PING` | `<token>` | Mantener viva la conexión |
| `QUIT` | `[:<mensaje>]` | Desconectarse |

</details>

🧪 Algunas pruebas que conviene hacer:
- Conectar varios clientes a la vez y desconectar uno de golpe (cerrando la terminal) mientras los demás siguen hablando.
- Enviar un comando a trozos con `nc` y `Ctrl+D` para comprobar que el servidor espera al `\r\n`.
- Probar cada modo de canal con un usuario operador y otro que no lo es.
- Parar el servidor con `Ctrl+C` y comprobar con `valgrind` que no quedan fugas.

<a id="docs"></a>
## 📚 Documentación

- [Guía de estudio](STUDY_GUIDE.md): recorrido por todo el código, pensado para preparar la defensa.
- [Documentación del proyecto (inglés)](docs/README.md): la versión en el formato que pide 42.
