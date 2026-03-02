# Casos de Uso e Historias de Usuario

### **UC-01:** Mostrar Recomendaciones Turísticas Contextuales
- Actor: Turista
- Descripción: El sistema detecta la ubicación del usuario y muestra automáticamente una lista de puntos de interés (POI) cercanos ordenados por relevancia y distancia.

Para esto:
- El usuario ha iniciado sesión.
- Tiene el GPS activado.
- Ha otorgado permisos de ubicación a la aplicación.

### **UC-02:** Explorar Punto de Interés
- Actor: Turista
- Descripción: El usuario accede a la información completa de un POI: nombre, descripción, galería de fotos, calificación promedio, reseñas, horarios y ubicación en mapa.
Para esto:
- El usuario ha iniciadio sesión.
- El POI existe en el sistema.

### **UC-03:** Capturar Imagen del Lugar
- Actor: Turista
- Descripción: El usuario utiliza la cámara del dispositivo para tomar una o más fotografías del sitio que está visitando. Las imágenes pueden adjuntarse a una reseña o a una nota anclada geográficamente.

Para esto:
- El usuario ha iniciado sesión.
- Ha otorgado permisos de cámara.

### **UC-04:** Dejar reseña lugar turístico
- Actor: Turista
- Descripción: El usuario puede escribir una reseña textual de un POI, adjuntar imágenes capturadas en el lugar y asignar una calificación de 1 a 5 estrellas. La reseña queda publicada y visible para otros usuarios..

Para esto:
- El usuario ha iniciado sesión.
- El POI existe en el sistema.

### **UC-05:** Ajustar Interfaz según Luz Ambiental
- Actor: Sistema
- Descripción: El sistema monitorea el nivel de iluminación ambiental y ajusta la interfaz según iluminación a modo claro u oscuro.

Para esto:
- Uso del sensor de luminosidad.

### **UC-06:** Chat con personas en la zona/con mismo destino
- Actor: Turista
- Descripción: El usuario accede a un chat grupal  del área geográfica donde se encuentra actualmente o del próximo destino de su itinerario. Esto permite interactuar con otros turistas para compartir consejos, coordinar visitas o resolver dudas en tiempo real.

Para esto:
- El usuario ha iniciado sesión.
- El usuario ha otorgado permisos de ubicación a la aplicación.
- El GPS está activado.

### **UC-07:** Dejar notas ancladas geográficamente
- Actor: Turista
- Descripción: El turista puede crear notas de texto (y opcionalmente imágenes) vinculadas a un punto geográfico específico. Las notas públicas son visibles para otros usuarios que se acerquen al lugar; las privadas funcionan como recordatorios personales.

Para esto:
- Usuario ha iniciado sesión.
- Ha otorgado permisos de ubicación.
- El GPS está activado.
- Usuario debe estar dentro del radio del lugar.

### **UC-08:** Añadir POI al itinerario
- Actor: Turista
- Descripción: El turista puede añadir a su itinerario los POIs sugeridos por el sistema mediante la pantalla de Plan, y ver su itinerario en la pantalla Itinerario.

Para esto:
- El usuario ha iniciado sesión.
- El POI seleccionado existe en el sistema.

### **UC-09:** Iniciar Sesión
- Actor: Turista
- Descripción: El usuario se autentica en la aplicación a través de su correo y contraseña.

Para esto:
- El usuario debe estar registrado en la aplicación

### **UC-10:** Registrarse
- Actor: Turista
- Descripción: El usuario crea una nueva cuenta en la aplicación proporcionando sus datos personales básicos (nombre, celular, correo, contraseña).

***
- Como turista, quiero recibir recomendaciones de lugares turísticos, para poder descubrir sitios nuevos rápidamente
- Como turista, quiero poder ver información detallada de un lugar, para poder decidir si está dentro de mis intereses turísticos
- Como turista, quiero poder añadir puntos turísticos a mi itinerario, para tener un mejor control del tiempo a la hora de visitar lugares
- Como turista, quiero poder llegar de forma guiada a un lugar turístico, para evitar confusiones y pérdida de tiempo para llegar al lugar
- Como turista, quiero poder dejar reseñas de los lugares visitados, para que estas sirvan de referencia para futuros turistas
- Como turista, quiero poder tomar fotos del lugar visitado, para poder compartir recomendaciones fotográficas con otros turistas de la plataforma
- Como turista, quiero que la interfaz de la aplicación de ajuste automáticamente según la luz del sol, para poder leer la pantalla correctamente sin sobrecargar la vista
- Como turista, quiero poder chatear con otros turistas, para poder hacer preguntas respecto a los lugares turísticos 
- Como turista, quiero poder dejar notas ancladas a un lugar, para que otros turistas las vean o verlas yo mismo si vuelvo a visitar el lugar
- Como turista, quiero poder registrarme, para poder tener guardado mis datos y ubicaciones turísticas

***
# Modelo de Dominio
```mermaid
classDiagram

class Mensaje {
  -id
  -contenido
  -fechaHora
  -tipoMensaje
  +Mensaje(emisor, chat, contenido, tipo)
  +editarContenido(nuevoContenido)
  +eliminarMensaje(id)
}

class Chat {
  -id
  -tipoChat
  +Chat(nombre, tipo)
  +agregarParticipante(usuario)
  +removerParticipante(usuario)
  +enviarMensaje(emisor, contenido, tipo)
  +obtenerMensajes()
}

class Usuario {
  -longitud
  -latitud
  -nombre
  -email
  -numeroTelefonico
  +explorarRecomendaciones()
  +consultarPuntoDeInteres()
  +iniciarNavegacion(ruta)
  +escribirResena(poi)
  +capturarMultimedia(poi)
  +dejarNotaAnclada(poi)
  +unirseAChat(chat)
  +agregarPOIAItinerario(poi)
  +actualizarUbicacion()
}

class NotaAnclada {
  -id
  -contenido
  -fechaCreacion
  -radioVisibilidad
  +NotaAnclada(autor, lugar, contenido, radioVisibilidad)
  +editarContenido(nuevoContenido)
}

class Multimedia {
  -id
  -tipo
  -url
  -fechaCaptura
  -descripcion
  +Multimedia(autor, tipo, url, fechaCaptura, descripcion)
  +actualizarDescripcion(nuevaDescripcion)
}

class Ruta {
  -nombre
  -descripcion
  -distanciaTotal
  -tipoRuta
  +Ruta(nombre, descripcion, distanciaTotal, tipo)
  +calcularDistanciaTotal()
  +actualizarDescripcion(nuevaDescripcion)
}

class Itinerario {
  -id
  -fechaCreacion
  -fechaViaje
  -estado
  +Itinerario(propietario, fechaViaje)
  +agregarLugar(lugar)
  +removerLugar(lugar)
  +obtenerLugares()
  +cambiarEstado(nuevoEstado)
  +calcularCostoTotal()
}

class LugarTuristico {
  -nombre
  -descripcion
  -categoria
  -ubicacion
  -horarioApertura
  -horarioCierre
  -costoEntrada
  +LugarTuristico(nombre, descripcion, categoria, ubicacion, apertura, cierre, costo)
  +obtenerResenas()
  +calcularCalificacionPromedio()
  +obtenerNotasAncladas()
}

class Resena {
  -calificacion
  -comentario
  -fecha
  +Resena(autor, lugar, calificacion, comentario, fecha)
  +editarComentario(nuevoComentario)
  +actualizarCalificacion(nuevaCalificacion)
}

Chat "1" *-- "*" Mensaje
Usuario "1" -- "*" Mensaje : envia
Usuario "1" -- "*" NotaAnclada : escribe
NotaAnclada "1" -- "*" Multimedia : tiene
Usuario "1" -- "*" Multimedia : captura
Usuario "1" -- "*" Resena : escribe
LugarTuristico "1" -- "*" Resena : tiene
Itinerario "1" <|-- "*" LugarTuristico : incluye
Usuario "1" --> "*" Itinerario : crea
Ruta "1" -- "1" Itinerario : genera
Chat "*" -- "*" Usuario : participantes
```