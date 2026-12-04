# Novedades de EnlacesPanel (web y servidor)

<!-- La versión más nueva va arriba. El número está en app/VERSION y se ve en Cuenta → Acerca de.
     La app de Android tiene sus propias novedades en android/src/main/res/raw/novedades.md. -->

## 0.5.5
- Funciona igual en una **Raspberry Pi o en un mini PC** (o cualquier ordenador con Linux y Docker). Las guías de Pangolin y del proxy en Ajustes hablan ahora de «tu servidor» en vez de «la Raspberry».
- Arreglado un fallo que podía impedir que el servidor arrancara al instalarlo de cero.

## 0.5.4
- **Pie de página nuevo:** abajo del todo sale ahora «Proyecto sin ánimo de lucro, gratis y sin anuncios · App creada con ayuda de inteligencia artificial (IA) · © 2026 IA Online Apps · Uso personal no comercial».

## 0.5.3
- **¿Has olvidado tu usuario o tu contraseña?** Ahora cada cuenta tiene un **código de
  recuperación**. Te lo enseñamos una vez al crear la cuenta (si tu cuenta ya existía, la próxima
  vez que entres). Puedes copiarlo, mandártelo por WhatsApp, Telegram o correo, o bajarlo como archivo.
- Si olvidas el usuario o la contraseña, en la pantalla de entrada toca «¿Has olvidado tu usuario
  o contraseña?», pon el código y una contraseña nueva, y verás también tu usuario.
- Si lo pierdes, en la pestaña Cuenta → «Código de recuperación» puedes sacar uno nuevo.
- El administrador sigue pudiendo poner una contraseña nueva a cualquiera.

## 0.5.2
- **Cambio rápido de usuario:** toca tu nombre arriba a la derecha y verás las otras cuentas abiertas
  en este dispositivo; tocas una y pasas a ella sin escribir la contraseña. Con «Añadir otra cuenta»
  entras en otra (esa vez sí con su contraseña). Al salir, la pantalla de entrada te ofrece las
  cuentas recordadas, y la ✕ quita una del dispositivo.

## 0.5.1
- La guía de Pangolin de Ajustes pone de ejemplo `192.168.1.x` en vez de una IP concreta (si entras
  por la IP de casa, sigue saliendo la tuya).
- README con un apartado en inglés y capturas en inglés.

## 0.5.0
- **Español o inglés:** elige el idioma del panel en Cuenta → Idioma (o en la pantalla de
  entrada). La primera vez usa el del navegador. La app de Android sigue el mismo idioma.
- **Idioma de cada página** (Ajustes): los textos fijos de tu página pública (pie, privacidad,
  aviso legal) salen en español o en inglés.
- **Pie con las versiones** abajo del panel: web, app de Android y enlace a las novedades.

## 0.4.1
- **Guía de Pangolin** en Ajustes y en el README: cómo publicar EnlacesPanel con tu dominio
  desde el VPS (recurso HTTP, la IP de la Raspberry y el puerto 8092, sin la autenticación de
  Pangolin) y cómo añadir el dominio propio de una página.
- **Desinstalador** `uninstall.sh`: un comando, con copia de seguridad y preguntas antes de borrar.

## 0.4.0
- **Crear usuarios desde el panel** (Usuarios → Crear usuario): nombre, contraseña (o «Generar
  contraseña») y si es administrador. La cuenta queda activa al momento.
- **Cambiar la contraseña** de cualquier usuario desde la lista de usuarios.
- **Novedades a la vista:** después de actualizar, el panel te enseña una vez qué ha cambiado.
  En Cuenta → Acerca de ves la versión de la web y de la app, y puedes volver a leerlas.

## 0.3.0
- **Foto o logo en cada enlace** (o un emoji), a la izquierda del botón.
- **Programar fechas con interruptor:** apagado, el enlace se ve siempre y no caduca.
- **Redes con iconos** (WhatsApp, Telegram, correo, teléfono, Instagram…), arriba o abajo. Para
  WhatsApp escribes tu número, para Telegram tu @usuario y para Correo tu email.
- **Página animada:** los botones entran uno a uno, brillan al pasar el ratón y se hunden al
  pulsar. Animación Suave, Viva o ninguna. Temas nuevos: Aurora y Neón.
- **Móvil / Tablet / PC** cambia el tamaño de la vista previa del editor.

## 0.2.0
- Al entrar la primera vez, tu página se crea sola y vas directo al editor.
- **Ajustes:** dirección, publicada, portada, **dominio propio** por página, dirección pública
  del servidor y registro abierto o cerrado.
- Botón **Ver mi página** a pantalla completa en móvil, tablet o PC.

## 0.1.0
- Primera versión: página de enlaces en tu servidor, editor con vista previa, temas,
  estadísticas sin cookies, código QR, varias páginas y usuarios, y app de Android.
