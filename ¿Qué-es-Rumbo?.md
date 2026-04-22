# Historias de Usuario

***
## Historias de Usuario

- Como turista, quiero recibir recomendaciones personalizadas de lugares turísticos cercanos a mi ubicación actual, ordenados por cercanía, para descubrir sitios nuevos de forma rápida y relevante sin necesidad de buscarlos manualmente.
- Como turista, quiero acceder a la información completa de un punto de interés (descripción, fotos, horarios, calificación y reseñas), para decidir si el lugar se ajusta a mis intereses antes de visitarlo o agregarlo a mi itinerario.
- Como turista, quiero iniciar una navegación paso a paso desde mi ubicación actual hasta el lugar turístico que deseo visitar, para llegar al destino sin confusiones, ahorrando tiempo y evitando perderme en un entorno desconocido.
- Como turista, quiero agregar POIs a un itinerario diario, y visualizarlos en orden en la pantalla de Itinerario, para organizar mis visitas con anticipación y tener un mejor control del tiempo durante el recorrido.
- Como turista, quiero escribir una reseña con texto, calificación de 1 a 5 estrellas e imágenes del lugar que visité, para que mi experiencia sirva de referencia útil para otros turistas que planeen visitar ese lugar.
- Como turista, quiero usar la cámara del dispositivo desde la aplicación para capturar fotos del lugar que estoy visitando y adjuntarlas a reseñas o notas, para compartir recomendaciones fotográficas visuales con otros turistas de la plataforma directamente desde la app.
- Como turista, quiero que la aplicación cambie automáticamente entre tema claro y oscuro a partir del lugar en el que me encuentre, para leer la pantalla con comodidad en cualquier condición de iluminación sin tener que ajustar la configuración manualmente.
- Como turista, quiero acceder a un chat grupal con turistas que se encuentran en mi misma zona o que se dirigen al mismo destino de mi itinerario, para hacer preguntas, compartir consejos y coordinar visitas con otras personas.
- Como turista, quiero crear notas de texto (con la posibilidad de tener imágenes vinculadas) a un punto geográfico específico, que sean visibles por 12 horas para todos y luego como recuerdos privados, para compartir información útil sobre el lugar con futuros visitantes o guardar recordatorios personales para cuando regrese.
- Como turista, quiero crear una cuenta proporcionando mi nombre completo, celular, correo electrónico y contraseña, para tener un perfil propio donde se guarden mis datos, itinerarios, reseñas y notas turísticas de forma persistente.
- Como turista, quiero autenticarme con mi correo y contraseña para acceder a mi cuenta personal, para acceder a mi itinerario, reseñas y notas ancladas.

***
# Modelo de Dominio

```mermaid
---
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
  -id
  -nombre
  -email
  -phone
  -profilePictureUrl
  -longitud
  -latitud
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
  -autorId
  -autorNombre
  -autorAvatarUrl
  -publica
  -contenido
  -imagenUrl
  -timestamp
  -latitud
  -longitud
  +editarContenido(nuevoContenido)
  +NotaAnclada(autorId, autorNombre, autorAvatarUrl, publica, contenido, imagenUrl, timestamp, latitud, longitud)
}
class Place {
  <<dataclass>>
  +id
  +name
  +description
  +openHours
  +price
  +latitude
  +longitude
  +rating
  +reviews
  +imageUrl
}
class Review {
  <<dataclass>>
  +id
  +authorName
  +authorProfilePhotoUrl
  +rating
  +text
  +time
}
class Ruta {
  -distanciaTotal
  -tiempoEstimado
  -puntos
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
class ParadaItinerario {
  -id
  -orden
  +actualizarOrden(orden)
}
class AuthResult {
  <<sealed>>
  Idle
  Loading
  Success
  Error(message)
}
class LoginState {
  <<dataclass>>
  +email
  +password
  +authResult
  +hasBiometricCredentials
}
class LoginViewModel {
  <<ViewModel>>
  -auth
  -loginState
  -encryptedPrefs
  +initPrefs(context)
  +updateEmail(newValue)
  +updatePassword(newValue)
  +loginWithEmailPassword()
  +loginWithBiometric(activity)
  -firebaseSignIn(email, password)
  -saveCredentials(email, password)
  -getCredentials()
  -hasCredentials()
  -clearCredentials()
}
class RegisterState {
  <<dataclass>>
  +name
  +phone
  +email
  +password
  +country
}
class RegisterViewModel {
  <<ViewModel>>
  -registerState
  +registerState
  +updateName(newValue)
  +updatePhone(newValue)
  +updateEmail(newValue)
  +updatePassword(newValue)
  +updateCountry(newValue)
}

Chat "1" *-- "0..*" Mensaje
Usuario "1" -- "0..*" Mensaje : envia
Usuario "1" -- "0..*" NotaAnclada : escribe
Usuario "1" -- "0..*" Review : escribe
Place "1" *-- "0..*" Review : tiene
Usuario "1" --> "*" Itinerario : crea
Ruta "1" -- "1" Itinerario : genera
Chat "*" -- "*" Usuario : participantes
Itinerario "1" *-- "*" ParadaItinerario : contiene
ParadaItinerario "*" --> "1" Place : referencia
LoginViewModel "1" *-- "1" LoginState : estado
LoginState "1" --> "1" AuthResult : contiene
LoginViewModel ..> Usuario : autentica
RegisterViewModel "1" *-- "1" RegisterState : estado
RegisterViewModel ..> Usuario : crea
```