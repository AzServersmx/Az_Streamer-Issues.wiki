# Solución de problemas

Aquí encontrarás algunas recomendaciones para resolver los problemas más comunes de Az_Streamer.

## El plugin no aparece en /plugins

Comprueba lo siguiente:

1. El archivo `.jar` está dentro de la carpeta `plugins`.
2. El servidor utiliza Paper 26.3.
3. Java 25 está instalado y configurado correctamente.
4. El servidor se ha reiniciado después de instalar el plugin.
5. No aparecen errores relacionados con Az_Streamer en la consola.

Si el problema continúa, revisa el registro de inicio del servidor.

## No tengo permiso para ejecutar un comando

Az_Streamer utiliza permisos individuales que están desactivados para los jugadores normales.

Comprueba que tu usuario tenga asignado el permiso correspondiente.

Si utilizas LuckPerms, puedes consultar nuestra [[guía de permisos](app://-/Permisos)](Permisos).

## Un comando no funciona correctamente

Primero comprueba que estás utilizando la sintaxis adecuada.

**Ejemplos:**

```text
/lluvia 5
/cuenta 30
/anuncio ¡Bienvenidos al servidor!
```

Si el comando muestra un error, revisa los mensajes de consola.

## El plugin no genera su configuración

Comprueba que el plugin se haya cargado correctamente y que el servidor tenga permisos para escribir archivos.

Revisa si existe una carpeta de datos de Az_Streamer dentro de `plugins`.

Si no aparece, consulta la consola para identificar posibles errores de inicialización.

## ¿Cómo reportar un error?

Si no logras resolver el problema, puedes abrir un reporte en nuestro repositorio oficial.

[[Crear un reporte en GitHub](https://github.com/AzServersmx/Az_Streamer-Issues/issues)](https://github.com/AzServersmx/Az_Streamer-Issues/issues)

Incluye la siguiente información:

- Versión de Az_Streamer.
- Versión de Minecraft y Paper.
- Versión de Java.
- Descripción del problema.
- Pasos para reproducirlo.
- Capturas o mensajes de consola relevantes.

**Por seguridad, nunca compartas contraseñas, tokens ni datos privados de tu servidor.**

## Contacto y comunidad

También puedes solicitar ayuda en nuestro [[Discord oficial](https://discord.gg/zKE9MQwK6)].

**AZ Servers — Gracias por ayudarnos a mejorar.**