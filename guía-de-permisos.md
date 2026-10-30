<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>Permisos de Az_Streamer</span></h1><p><span>Az_Streamer permite controlar individualmente el acceso a sus comandos.</span></p><p><span>Esto facilita que los administradores puedan asignar herramientas específicas a streamers, moderadores y otros miembros del equipo.</span></p><h2><span>Permisos de clima</span></h2>
Permiso | Comando
-- | --
azstreamer.clima.lluvia | /lluvia
azstreamer.clima.tormenta | /tormenta
azstreamer.clima.despejado | /despejado

<h2><span>Configuración con LuckPerms</span></h2><p><span>Recomendamos utilizar un administrador de permisos como LuckPerms.</span></p><p><span>Por ejemplo, si tienes un grupo llamado </span><code><span>streamer</span></code><span>, puedes permitirle utilizar los comandos del clima:</span></p><pre><code><span>/lp group streamer permission set azstreamer.clima.lluvia true
/lp group streamer permission set azstreamer.clima.tormenta true
/lp group streamer permission set azstreamer.clima.despejado true</span></code></pre><p><span>Para permitir que un jugador específico utilice </span><code><span>/sorteo</span></code><span>:</span></p><pre><code><span>/lp user NombreJugador permission set azstreamer.eventos.sorteo true</span></code></pre><p><span>Sustituye </span><code><span>NombreJugador</span></code><span> por el nombre del jugador.</span></p><p><span>El grupo </span><code><span>streamer</span></code><span> debe existir previamente en LuckPerms.</span></p><h2><span>Seguridad y permisos predeterminados</span></h2><p><span>Todos los permisos están definidos con:</span></p><pre><code><span>default: false</span></code></pre><p><span>Esto significa que los jugadores normales no reciben estos permisos automáticamente.</span></p><p><span>Los operadores del servidor pueden disponer de ellos debido a sus privilegios administrativos.</span></p><p><span>Recomendamos otorgar únicamente los permisos necesarios a cada grupo o jugador.</span></p><h2><span>Soporte</span></h2><p><span>Si tienes problemas con los permisos, puedes </span><a href="https://github.com/AzServersmx/Az_Streamer-Issues/issues"><span>reportarlo en GitHub</span></a><span>.</span></p><p><strong><span>AZ Servers — Documentación oficial.</span></strong></p></body></html><!--EndFragment-->
</body>
</html># Permisos de Az_Streamer

Az_Streamer permite controlar individualmente el acceso a sus comandos.

Esto facilita que los administradores puedan asignar herramientas específicas a streamers, moderadores y otros miembros del equipo.

## Permisos de clima

| Permiso | Comando |
|---|---|
| `azstreamer.clima.lluvia` | `/lluvia` |
| `azstreamer.clima.tormenta` | `/tormenta` |
| `azstreamer.clima.despejado` | `/despejado` |

## Permisos de tiempo

| Permiso | Comando |
|---|---|
| `azstreamer.tiempo.dia` | `/dia` |
| `azstreamer.tiempo.noche` | `/noche` |
| `azstreamer.tiempo.amanecer` | `/amanecer` |
| `azstreamer.tiempo.atardecer` | `/atardecer` |

## Permisos de eventos

| Permiso | Comando |
|---|---|
| `azstreamer.eventos.sorteo` | `/sorteo` |
| `azstreamer.eventos.cuenta` | `/cuenta` |

## Permisos de comunicación

| Permiso | Comando |
|---|---|
| `azstreamer.comunicacion.coords` | `/coords` |
| `azstreamer.comunicacion.anuncio` | `/anuncio` |

## Configuración con LuckPerms

Recomendamos utilizar un administrador de permisos como LuckPerms.

Por ejemplo, si tienes un grupo llamado `streamer`, puedes permitirle utilizar los comandos del clima:

```text
/lp group streamer permission set azstreamer.clima.lluvia true
/lp group streamer permission set azstreamer.clima.tormenta true
/lp group streamer permission set azstreamer.clima.despejado true
```

Para permitir que un jugador específico utilice `/sorteo`:

```text
/lp user NombreJugador permission set azstreamer.eventos.sorteo true
```

Sustituye `NombreJugador` por el nombre del jugador.

El grupo `streamer` debe existir previamente en LuckPerms.

## Seguridad y permisos predeterminados

Todos los permisos están definidos con:

```yaml
default: false
```

Esto significa que los jugadores normales no reciben estos permisos automáticamente.

Los operadores del servidor pueden disponer de ellos debido a sus privilegios administrativos.

Recomendamos otorgar únicamente los permisos necesarios a cada grupo o jugador.

## Soporte

Si tienes problemas con los permisos, puedes [[reportarlo en GitHub](https://github.com/AzServersmx/Az_Streamer-Issues/issues)](https://github.com/AzServersmx/Az_Streamer-Issues/issues).

**AZ Servers — Documentación oficial.**