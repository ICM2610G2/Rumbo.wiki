# Casos de Uso e Historias de Usuario

UC-01: Mostrar Recomendaciones Turísticas
- Actor: Turista
- Descripción: El sistema muestra lugares según el contexto detectado.

UC-02: Explorar Punto de Interés
- Actor: Turista
- Descripción: El usuario obtiene información detallada de un sitio turístico.

UC-03: Capturar Imagen del Lugar
- Actor: Turista
- Descripción: El usuario toma fotos del sitio.

UC-04: Dejar reseña
- Actor: Turista
- Descripción: El usuario puede escribir una reseña e incluir imágenes, asignando una calificación, del lugar que visitó.

UC-05: Cambiar Interfaz según Luz Ambiental
- Actor: Turista
- Descripción: Ajusta la interfaz según iluminación.

UC-06: Chat con personas en la zona/con mismo destino
- Actor: Turista
- Descripción: La persona accede a un chat con personas que se encuentran en la zona o que se dirigen hacia el mismo destino

UC-07: Dejar notas ancladas al lugar
- Actor: Turista
- Descripción: El turista puede dejar notas ancladas al lugar que está visitando, que pueden ser vistas por personas que se encuentran cerca

UC-08: Añadir POI al itinerario
- Actor: Turista
- Descripción: El turista puede añadir a su itinerario los POIs sugeridos por el sistema mediante la pantalla de Plan

UC-09: Registrarse / Iniciar Sesión
- Actor: Turista
- Descripción: El usuario se autentica en la aplicación.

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