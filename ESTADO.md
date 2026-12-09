# Agro Pulso — estado

App web (un solo `index.html`) para relevar sembradoras desde el celular, sin base en la nube (versión A, prueba de diciembre 2026). Publicada con GitHub Pages desde `main`.

## Versión 0.2.0 (09/12/2026), observaciones de Victor
- Ubicación de la máquina aparte del dueño (situación: campo, taller, en servicio, galpón, en venta; lugar, GPS y Ver en Maps).
- Cultivos que siembra (soja, maíz, poroto…) y hectáreas por campaña.
- Varias fotos en la máquina y en cada punto (también en Bien, opcional).
- Límites del manual: disco, discos dobles, cuchilla turbo, rueda limitadora, vacío, rpm, velocidad, presión; semáforo automático en los cuatro diámetros.
- Relevamiento más completo: 14 puntos generales y 15 por surco; lo que cuenta el dueño; pestaña Prueba (semillas, dobles, fallas y profundidad por surco, variación entre surcos con aviso de más de 18 %).

## Versión 0.1.0 (08/12/2026)
- Máquinas con dueño, foto de chapa, manual y límites del disco abresurco.
- Catálogo de 36 marcas y 165 modelos (guía Maquinac) con los manuales conseguidos; "+ Agregar otra marca/modelo" queda guardado en el teléfono y en la copia.
- Relevamiento: revisión general (10 puntos) y surco por surco (8 piezas) con Bien / Ojo / Cambiar; foto obligatoria si no está en Bien; disco con semáforo automático por medida.
- Cierre: recomendaciones con urgencia y costo, comentario, firma en pantalla.
- Informe imprimible (PDF) y resumen por WhatsApp.
- Desgaste del disco cada 100 ha y hectáreas que le quedan (con dos visitas).
- Copia de seguridad JSON (bajar y cargar). Anda sin señal (service worker).

## Probar
`python3 -m http.server` y abrir `index.html?demo=1` con un celular emulado (Playwright, prueba en la carpeta del hilo).

## Pendiente
- Versión B: base propia (Supabase) para compartir entre teléfonos, link del dueño, roles (socio, técnico, dueño, operario).
- PDF con fotos de todos los hallazgos; IA de fotos; audio a texto.
