# Casos de Uso e Historias de Usuario

## Casos de Uso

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
## Historias de Usuario

- Como turista, quiero recibir recomendaciones personalizadas de lugares turísticos cercanos a mi ubicación actual, para descubrir sitios nuevos de forma rápida y relevante sin necesidad de buscarlos manualmente.
- Como turista, quiero acceder a la información completa de un punto de interés (descripción, fotos, horarios, calificación y reseñas), para decidir si el lugar se ajusta a mis intereses antes de visitarlo o agregarlo a mi itinerario.
- Como turista, quiero iniciar una navegación paso a paso desde mi ubicación actual hasta el lugar turístico que deseo visitar, para llegar al destino sin confusiones, ahorrando tiempo y evitando perderme en un entorno desconocido.
- Como turista, quiero agregar POIs a un itinerario diario, y visualizarlos en orden en la pantalla de Itinerario, para organizar mis visitas con anticipación y tener un mejor control del tiempo durante el recorrido.
- Como turista, quiero escribir una reseña con texto, calificación de 1 a 5 estrellas e imágenes del lugar que visité, para que mi experiencia sirva de referencia útil para otros turistas que planeen visitar ese lugar.
- Como turista, quiero usar la cámara del dispositivo desde la aplicación para capturar fotos del lugar que estoy visitando y adjuntarlas a reseñas o notas, para compartir recomendaciones fotográficas visuales con otros turistas de la plataforma directamente desde la app.
- Como turista, quiero que la aplicación cambie automáticamente entre tema claro y oscuro a partir del lugar en el que me encuentre, para leer la pantalla con comodidad en cualquier condición de iluminación sin tener que ajustar la configuración manualmente.
- Como turista, quiero acceder a un chat grupal con turistas que se encuentran en mi misma zona o que se dirigen al mismo destino de mi itinerario, para hacer preguntas, compartir consejos y coordinar visitas con otras personas.
- Como turista, quiero crear notas de texto o con imágenes vinculadas a un punto geográfico específico, eligiendo si son públicas (visibles para otros turistas cercanos) o privadas (solo para mí), para compartir información útil sobre el lugar con futuros visitantes o guardar recordatorios personales para cuando regrese.
- Como turista, quiero crear una cuenta proporcionando mi nombre completo, celular, correo electrónico y contraseña, para tener un perfil propio donde se guarden mis datos, itinerarios, reseñas y notas turísticas de forma persistente.
- Como turista, quiero autenticarme con mi correo y contraseña para acceder a mi cuenta personal, para acceder a mi itinerario, reseñas y notas ancladas.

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

```mermaid
---
config:
  config:
  layout: elk
  elk:
    nodePlacementStrategy: LINEAR_SEGMENTS
---
classDiagram

class Mensaje {
  -id
  -contenido
  -fechaHora
  -tipoMensaje
  +Mensaje(emisor, chat, contenido, tipo)
  +editarContenido(nuevoContenido)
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
  -latitud
  -longitud
  -privacidad
  +NotaAnclada(autor, lugar, contenido, radioVisibilidad)
  +editarContenido(nuevoContenido)
}

class Multimedia {
  -id
  -url
  -fechaCaptura
  -descripcion
  +Multimedia(autor, tipo, url, fechaCaptura, descripcion)
  +actualizarDescripcion(nuevaDescripcion)
}

class Ruta {
  -distanciaTotal
  -tiempoEstimado
  -puntos: List~Ubicacion~
  +calcularDistanciaTotal()
  +recalcular(posActual)
  +obtenerSiguienteIndicacion()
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
  -longitud
  -latitud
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
class ParadaItinerario {
  -id
  -orden
  +actualizarOrden(orden)
}

class ChatMismoDestino{
 
}

Chat "1" *-- "0..*" Mensaje
Usuario "1" -- "0..*" Mensaje : envia
Usuario "1" -- "*" NotaAnclada : escribe
NotaAnclada "1" *-- "0..1" Multimedia : tiene
Resena "1" *-- "0..1" Multimedia : tiene
Usuario "1" -- "0..*" Resena : escribe
LugarTuristico "1" -- "0..*" Resena : tiene
Usuario "1" --> "*" Itinerario : crea
Ruta "1" -- "1" Itinerario : genera
 Chat "*" -- "*" Usuario : participantes
Itinerario "1" *-- "*" ParadaItinerario : contiene
ParadaItinerario "*" --> "1" LugarTuristico : referencia
ChatMismoDestino --|> Chat
ChatMismoDestino --> LugarTuristico
```