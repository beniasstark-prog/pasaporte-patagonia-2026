# Pasaporte de Expedición · Patagonia 2026

Libreta web para el viaje del 1 al 8 de diciembre de 2026, basada en el HTML original entregado por el usuario.

Web: [Abrir el pasaporte](https://beniasstark-prog.github.io/pasaporte-patagonia-2026/).

Repositorio: [beniasstark-prog/pasaporte-patagonia-2026](https://github.com/beniasstark-prog/pasaporte-patagonia-2026).

## Abrir y timbrar

1. Abre el mismo enlace de GitHub Pages en los dos teléfonos.
2. Comprueba que ambos muestran **En vivo · patagonia-dic-2026**.
3. Abre un día y toca una patita. El timbre aparece en el otro teléfono.
4. Toca la misma patita para quitar el timbre de ambos teléfonos.

Puedes agregar el enlace a la pantalla de inicio desde el menú del navegador. Los cambios pendientes se guardan en ese navegador y se envían al recuperar la conexión. Es necesario abrir inicialmente la web con internet; no se incluye una instalación para abrirla sin conexión desde cero.

**Limpiar timbres** pide confirmación y quita todos los timbres de la sala compartida. No uses ese botón para borrar solamente un teléfono.

## Archivos

- `index.html`: aplicación completa, sin compilación ni instalación de paquetes.
- `.nojekyll`: publicación directa en GitHub Pages.
- `database.rules.json`: copia de las reglas publicadas en Firebase.

El reloj y el marcador de actividades usan `America/Santiago`, independientemente de la zona horaria del teléfono. La simulación solo cambia la hora de referencia del itinerario; los timbres guardan la hora real.

## Firebase configurado

- Proyecto: `pasaporte-patagonia-2026`.
- Plan: Spark (gratuito).
- Realtime Database: `https://pasaporte-patagonia-2026-default-rtdb.firebaseio.com`.
- Sala: `patagonia-dic-2026`.
- Ruta: `/passports/patagonia-dic-2026/stamps`.

Las reglas permiten leer y escribir sin iniciar sesión únicamente los timbres de esta sala; otras rutas permanecen cerradas. Validan los identificadores de las 24 actividades y los campos `stamped`, `at` y `updatedAt`. No tienen el vencimiento de 30 días del modo prueba. Quien conozca la base y la sala puede modificar los timbres.

La base recibe únicamente el estado y la hora de los timbres. Los nombres, itinerario y códigos de reserva del HTML son parte de la web pública. `noindex` solicita a los buscadores no indexarla; no es un control de acceso.

## Publicación en GitHub Pages

Subir los archivos del proyecto a la raíz del repositorio. En **Settings → Pages**, elegir **Deploy from a branch**, rama **main**, carpeta **/(root)** y guardar. El enlace definitivo aparece en esa sección cuando termina la publicación.

## Verificación realizada

- Sintaxis JavaScript y conservación de las nueve páginas, 24 actividades y enlaces a Maps.
- Pruebas de dos clientes: alta y eliminación del último timbre, cambios simultáneos, cola sin conexión, pulsaciones rápidas, reinicio compartido y recuperación tras errores.
- Prueba con dos sesiones de navegador independientes contra Firebase real: estampar y quitar desde la otra sesión.
- Reglas reales: sala accesible; raíz, otras salas e identificadores inválidos bloqueados.
- Revisión visual en pantalla de 390 × 844.

Documentación: [Firebase REST en tiempo real](https://firebase.google.com/docs/database/rest/retrieve-data#streaming_from_the_rest_api), [publicación de GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).
