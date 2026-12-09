# Santa Secreto

Aplicación web progresiva (PWA) para un intercambio presencial de amigo secreto, usando un solo dispositivo. Interfaz en español (Colombia). HTML, CSS y JavaScript nativos; no hay dependencias, backend, cuentas ni instalación de paquetes.

## Abrir y publicar

1. Descomprime el ZIP.
2. Para una prueba rápida en un computador, abre una terminal en esta carpeta y ejecuta `python -m http.server 8000` (Python 3). Abre `http://localhost:8000` en Chrome o Edge. También puedes abrir index.html directamente para una prueba básica, pero sin las funciones de PWA y con almacenamiento no garantizado.
3. Para usarla desde teléfonos e instalarla, publica el contenido de la carpeta en un hosting estático con HTTPS (Firebase Hosting, GitHub Pages, Netlify, etc.). El archivo index.html debe quedar en la raíz del sitio o subdirectorio publicado.
4. Abre la URL en el teléfono. Espera la primera carga con conexión. Desde Chrome, usa Instalar o el menú del navegador; en Safari de iOS, usa Compartir → Añadir a pantalla de inicio. La disponibilidad del botón depende del navegador.
5. Después de cargar los archivos en caché, la aplicación funciona sin conexión. Comprueba esto antes del intercambio.

## Cómo jugar

- Agrega de 2 a 100 nombres distintos, individualmente o en bloque (uno por línea).
- Opcionalmente añade el nombre del evento, el presupuesto en pesos colombianos y la fecha de entrega.
- Añade exclusiones bidireccionales si dos personas no se pueden sacar entre sí.
- Pulsa Hacer el sorteo y confirma. El algoritmo asigna un destinatario único a cada participante, sin autoasignaciones ni exclusiones infringidas. Si no hay una combinación posible, no inicia el sorteo.
- Pasa el teléfono a la persona que indique la pantalla. Esa persona abre el regalo, memoriza su destinatario y pulsa Ocultar y pasar el celular.
- Si se cambia de aplicación antes de ocultar, el regalo vuelve a cerrarse sin marcar el turno como completo.
- Al terminar, se muestra únicamente el estado de participación. Puedes preparar otro sorteo conservando la lista o eliminar todos los datos.

## Privacidad y límites

Diseñada para jugar en persona en un único navegador/dispositivo. Guarda la lista, asignaciones y progreso en localStorage. No transmite los datos ni incluye servicios externos. No permite sincronizar dispositivos ni enviar asignaciones por enlaces individuales. La privacidad es visual, no criptográfica: alguien con acceso al almacenamiento del navegador puede inspeccionar los datos. No hay recuperación individual después de confirmar un turno. Borrar datos del navegador o usar modo privado puede eliminar el sorteo. Si cambias de navegador, origen web o dispositivo, no se conserva automáticamente la información.

El sorteo utiliza números aleatorios de Web Crypto y muestreo por rechazo; si las restricciones hacen difícil hallar una solución, utiliza emparejamiento bipartito aleatorizado, que garantiza encontrar una asignación válida si existe, pero no garantiza distribución uniforme entre todas las soluciones.

## Publicar una actualización

Si modificas archivos estáticos, cambia el sufijo de CACHE en sw.js para renovar la caché. Todas las rutas son relativas para soportar alojamiento en subdirectorios.
