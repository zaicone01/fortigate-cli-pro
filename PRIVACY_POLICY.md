# Política de privacidad — FortiGate CLI Pro

**Última actualización:** 22 de junio de 2026

## Resumen

FortiGate CLI Pro es una extensión de referencia de comandos CLI para
FortiOS/FortiGate. La extensión **no recolecta, transmite ni comparte
ningún dato del usuario con terceros ni con servidores propios**. Todo lo
que la extensión guarda permanece exclusivamente en el navegador del
usuario.

## Qué datos se guardan y dónde

FortiGate CLI Pro utiliza la API `chrome.storage` del navegador (almacenamiento
local y de sincronización de Chrome) para guardar, únicamente en el
dispositivo del usuario:

- Comandos marcados como favoritos.
- Notas de texto personales asociadas a comandos específicos.
- Historial de términos de búsqueda recientes (texto que el propio usuario
  escribió en el buscador de la extensión).
- Contador de uso por comando (cuántas veces se copió cada comando), para
  alimentar la sección "Más usados".
- Preferencias de tema (oscuro/claro/automático) y densidad visual de la lista.

Ninguno de estos datos sale del dispositivo del usuario. La extensión no
incluye llamadas de red, no usa analytics, no usa píxeles de rastreo y no se
comunica con ningún servidor externo.

## Sincronización entre dispositivos

Las preferencias de tema y densidad usan `chrome.storage.sync`, lo que
significa que, si el usuario tiene la sincronización de Chrome activada con
su cuenta de Google, esas dos preferencias puntuales pueden sincronizarse
entre sus propios dispositivos a través de la infraestructura de Google
Chrome Sync — de la misma manera en que se sincronizan los marcadores o el
historial del navegador. Este mecanismo es provisto por Google, no por el
desarrollador de esta extensión, y está sujeto a la política de privacidad de
Google Chrome Sync. Favoritos, notas e historial de búsqueda se guardan en
`chrome.storage.local` y **no** se sincronizan entre dispositivos.

## Exportación e importación de datos

La extensión ofrece una función opcional de "Exportar configuración" e
"Importar configuración", que genera/lee un archivo `.json` local en el
dispositivo del usuario, bajo su control exclusivo. Este archivo no se envía
a ningún servidor; es responsabilidad del usuario dónde lo guarda o comparte.

## Permisos solicitados

La extensión solicita un único permiso de Chrome: `storage`, usado
exclusivamente para los fines descritos arriba. No solicita acceso a
pestañas, historial de navegación, datos de sitios web, ubicación, cámara,
micrófono ni ningún otro permiso.

## Menores de edad

La extensión no está dirigida a menores de edad y no recolecta
intencionalmente información de menores.

## Cambios a esta política

Si en el futuro se modifica el funcionamiento de la extensión de forma que
afecte el tratamiento de datos descrito aquí, esta política se actualizará y
la fecha de "Última actualización" reflejará el cambio.

## Contacto

Para preguntas sobre esta política de privacidad, contactar a través de la
página de soporte/desarrollador indicada en la ficha de la extensión en
Chrome Web Store.
