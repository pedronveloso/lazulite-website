---
title: "Novedades"
seoTitle: "Novedades de Lazulite"
description: "Descubre las novedades de Lazulite para Android, incluida una pantalla de inicio renovada, una ruta de audio más clara y una mejor compatibilidad con dispositivos."
draft: false
showMetadata: false
motion: changelog
---

<h2 id="2026-12" class="changelog-version"><a href="#2026-12" aria-label="Enlace a la versión 2026.12">2026.12</a></h2>

### Novedades

- Lazulite ahora muestra el formato de audio Bluetooth de 24 bits y 96 kHz cuando Samsung SSC UHQ está activo.

### Mejoras

- Si Shizuku se desconecta o no puede acceder a los datos de diagnóstico, Lazulite puede volver a intentarlo con el permiso ADB o con acceso root, si están disponibles. El permiso ADB se aplica en cuanto lo concedes, sin reiniciar la app.
- Las exportaciones de diagnóstico incluyen los registros que Lazulite ha podido recopilar e indican cómo se obtuvo cada uno, aunque falten algunos.

### Correcciones

- Si falta la profundidad de bits de Bluetooth o su valor no se reconoce, ahora se muestra como desconocida. Los demás detalles del códec siguen visibles.

<h2 id="2026-11" class="changelog-version"><a href="#2026-11" aria-label="Enlace a la versión 2026.11">2026.11</a></h2>

### Novedades

- Añadimos compatibilidad con la reproducción de audio a través de Android Auto.
- Ahora también puedes consultar los detalles de reproducción al escuchar por los altavoces del dispositivo, sin Bluetooth.
- Añadimos información experimental sobre audio espacial y seguimiento de la cabeza para dispositivos Bluetooth compatibles. Puedes activarla en Ajustes.

### Mejoras

- Simplificamos los Ajustes para que sea más fácil encontrar las opciones de reproducción, los controles de privacidad y la ayuda.
- Los formatos de audio ahora se muestran con nombres conocidos, como AAC y FLAC.
- Las secciones desplegables tienen animaciones más fluidas y son más fáciles de pulsar.
- Explicaciones más claras sobre cómo afecta la aceleración por hardware de Bluetooth al consumo de batería y a la calidad del sonido.

### Correcciones

- Las actualizaciones automáticas de reproducción ahora funcionan con más apps de música y contenido multimedia.
- Detección más precisa del dispositivo Bluetooth en uso y del formato del audio que se está reproduciendo.
- Al actualizar, las tarjetas ya no se mueven innecesariamente ni se altera la vista de los detalles desplegados.
- Las listas de códecs compatibles ya no muestran entradas desconocidas que puedan resultar confusas.

<h2 id="2026-10" class="changelog-version"><a href="#2026-10" aria-label="Enlace a la versión 2026.10">2026.10</a></h2>

### Novedades

- ¡Compatibilidad con tablets! Lazulite ahora aprovecha mejor las pantallas grandes.
- La nueva tarjeta Estado de reproducción en la pantalla de inicio muestra los nuevos casos de falta de datos en el búfer de audio, los descartes de búferes de audio de salida y los problemas de conexión de audio que Android comunica y que se observan al actualizar durante la reproducción.
- Japonés ya disponible 🇯🇵.

### Mejoras

- La sección de descarga de hardware A2DP ahora distingue entre "Disponible" y "Activado". "Activado" solo aparece cuando la opción de descarga del sistema está activada, se está reproduciendo audio y el códec activo figura en la lista de códecs compatibles con la descarga.
- La dirección Bluetooth del dispositivo conectado se resuelve de forma más fiable, lo que mejora la consulta del fabricante y los detalles del dispositivo.
- Los iconos ahora reflejan mejor el tipo de dispositivo que usas para escuchar, con iconos distintos para altavoces, auriculares, relojes, sistemas de audio para coche y receptores de audio.
- Ahora se puede consultar el nivel de batería de más dispositivos de audio conectados.

### Correcciones

- Varias correcciones de errores menores.

<h2 id="2026-09" class="changelog-version"><a href="#2026-09" aria-label="Enlace a la versión 2026.09">2026.09</a></h2>

- Una pantalla de inicio renovada facilita seguir la ruta del audio.
- Consulta qué app está reproduciendo audio, con iconos en más dispositivos Android.
- Decodificación de LDAC más precisa en dispositivos OnePlus.
- Comparte tus preferencias y comentarios mediante un cuestionario opcional en la app.

<h2 id="2026-08" class="changelog-version"><a href="#2026-08" aria-label="Enlace a la versión 2026.08">2026.08</a></h2>

- Consulta la ruta de audio completa desde la app de reproducción hasta tu dispositivo Bluetooth.
- Ve el formato de salida de la app de reproducción, la frecuencia de muestreo, la profundidad de bits, los canales y el enrutamiento.
- Detecta posibles conversiones de frecuencia de muestreo.
- Mejoramos la detección de Bluetooth y de la reproducción.
- Mejor compatibilidad con Android 10, Android 12 y versiones posteriores de Android.
- Corregimos problemas de compatibilidad en API 29 y en algunos dispositivos Lenovo con API 33.
- Consulta el estado de A2DP Hardware Offload y los códecs compatibles.
- Mejoramos la decodificación de la tasa de bits de LHDC V5 y AAC.
- Una experiencia de bienvenida más clara y rediseñada.
- Indicaciones más claras para dar acceso a Bluetooth, las notificaciones y los registros del sistema.
- Las actualizaciones automáticas de la reproducción siguen siendo opcionales.
- Elige entre los temas del sistema, claro y oscuro.
- Italiano ya está disponible.
- Añadimos una opción de actualización automática cada 5 segundos.
- Puedes consultar opcionalmente el fabricante del dispositivo de audio conectado.
- Comparte registros de diagnóstico comprimidos con mayor facilidad.

<h2 id="2026-05" class="changelog-version"><a href="#2026-05" aria-label="Enlace a la versión 2026.05">2026.05</a></h2>

- Mejoramos la visualización de detalles de la pantalla de inicio.
- Añadimos una opción de actualización automática.
- Varias correcciones en los decodificadores, mejoras de rendimiento y optimizaciones del tamaño de la app.

<h2 id="2026-02" class="changelog-version"><a href="#2026-02" aria-label="Enlace a la versión 2026.02">2026.02</a></h2>

- Mejoramos la estabilidad de la app cuando se producen errores.
- Mejoramos la gestión multimedia.
- Varias correcciones y otras mejoras.
