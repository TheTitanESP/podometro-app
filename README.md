# Podómetro

Podómetro para Android, sencillo y sin anuncios. Enseña los pasos del día y su equivalencia en km, en la app y en un widget, en unos **75 KB**.

**[Descargar la última versión](../../releases/latest)** · Android 14 o superior

## Qué ofrece

- **Pasos de hoy** con tu objetivo diario, los km y las calorías aproximadas.
- **Anillo cometa**: la cola crece con tus pasos y, al cumplir el objetivo, el anillo se enciende entero.
- **Racha**: los días seguidos que llevas cumpliendo el objetivo.
- **Últimos 7 días** en barras, con una marca en los días cumplidos.
- **Mes actual** en un calendario, con la media diaria y tu mejor día. Toca un día para ver sus pasos y sus km.
- **Widget** de varios tamaños, con un botón para actualizarlo al momento. Desde su engranaje se cambia la opacidad del fondo y se ocultan la hora, el botón o el propio engranaje.
- **Con H2O**: puede dar los pasos de cada día a [H2O](https://github.com/TheTitanESP/h2o-app), la app de avisos para beber agua, si lo eliges allí. El peso y la altura son los mismos en las dos: los cambias en una y, al abrir la otra, coge lo más reciente.
- A las 00:00 los pasos vuelven a 0.

## Batería y privacidad

- Los pasos los cuenta Android con el sensor del móvil. La app solo los lee: no usa GPS ni un servicio permanente.
- El widget se actualiza cada 15 minutos, más o menos, y nunca despierta el móvil para hacerlo.
- Solo se conecta a internet cuando pulsas «Buscar actualización», para mirar si hay una versión nueva en GitHub y descargarla. No envía tus pasos ni tus ajustes. Sin anuncios, sin cuenta y sin rastreo.
- Ninguna otra app puede leer los pasos, el peso ni la altura desde Podómetro, salvo H2O.
- Los ajustes y los pasos de cada día se guardan en el móvil. Pueden ir en la copia de seguridad de Android, si la tienes activada.

## Instalar y actualizar

1. Descarga el APK de la [última versión](../../releases/latest) desde el móvil.
2. Ábrelo y, si Android lo pide, permite instalar apps de esa fuente. Si Play Protect pregunta, puedes dejar que analice la app.
3. Abre la app, pulsa **Empezar** y acepta los dos permisos: leer los pasos y leerlos en segundo plano, que es para el widget.
4. Pon tu altura y tu peso en **Ajustes** para afinar los km y las calorías.

Android empieza a contar cuando das el permiso, así que el primer día sale incompleto. Si la app te pide actualizar Android, instala las actualizaciones pendientes del sistema y de Google Play.

Para actualizarla, pulsa **Ajustes > Buscar actualización**. Si tienes la 1.0, que no lleva ese botón, descarga el APK nuevo y ábrelo. En los dos casos se instala encima y no se pierde nada.

## Permisos

- **Leer los pasos**: para enseñarlos en la app.
- **Leerlos en segundo plano**: para que el widget se actualice con la app cerrada.
- **Leer el peso y la altura de H2O**: para tener los mismos en las dos apps. Android lo concede solo.
- **Alarma exacta**: para poner el widget a 0 a las 00:00. Android la concede solo y no da acceso a ningún dato.
- **Internet e instalar apps**: solo para «Buscar actualización». La primera vez, Android te pide permitir que instale apps.

Los km y las calorías son estimaciones: salen de los pasos, tu zancada y tu peso.

Este repositorio solo guarda las versiones publicadas (APK).
