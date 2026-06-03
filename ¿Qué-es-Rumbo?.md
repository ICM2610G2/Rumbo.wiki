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
- Como turista registrado, quiero iniciar sesión utilizando la biometría de mi dispositivo (huella dactilar o reconocimiento facial), para acceder de manera rápida y segura a mi cuenta sin tener que escribir mi contraseña manualmente cada vez.
- Como turista, quiero buscar a otros usuarios por su nombre o sincronizar los contactos de mi celular (correos y teléfonos), para encontrar y conectar fácilmente con amigos míos que ya estén registrados en la aplicación.
- Como turista, quiero enviar, aceptar o rechazar solicitudes de amistad, para gestionar mi lista de amigos y controlar quiénes pueden interactuar conmigo y ver mi ubicación.
- Como turista, quiero iniciar un chat privado directo con cualquiera de mis amigos agregados, para conversar de manera privada, compartir planes y coordinar encuentros cara a cara.
- Como turista, quiero enviar mi ubicación en tiempo real, fotos o notas de voz en los chats (grupales o individuales), para dar indicaciones precisas de dónde estoy o compartir multimedia con mis amigos de viaje.
- Como turista, quiero tener la opción de activar o desactivar en cualquier momento el compartir mi ubicación geográfica en tiempo real, para mantener mi privacidad cuando lo desee o permitir que mis amigos me localicen durante las rutas turísticas.
- Como turista, quiero visualizar un mapa de calor con la concentración de otros turistas en tiempo real, para evitar aglomeraciones o, por el contrario, encontrar las zonas más populares y activas del momento.
- Como turista, quiero que la aplicación detecte de manera automática y en segundo plano cuando visito un lugar de mi itinerario, para llevar un registro organizado (historial de visitas) de las ciudades y lugares que he conocido sin tener que marcarlo manualmente.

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

```mermaid
classDiagram
    %% Herencias externas
    class ViewModel {
        <<Android Jetpack>>
    }
    class AndroidViewModel {
        <<Android Jetpack>>
    }
    class FragmentActivity {
        <<Android AppCompat>>
    }
    class SensorEventListener {
        <<interface>>
        +onSensorChanged(SensorEvent event)
        +onAccuracyChanged(Sensor sensor, int accuracy)
    }

    %% Main Activity y Navegación
    class MainActivity {
        +requestPermission: ActivityResultLauncher
        +onCreate(savedInstanceState: Bundle?)
        +onResume()
        +onPause()
        +onNewIntent(intent: Intent)
    }
    FragmentActivity <|-- MainActivity
    SensorEventListener <|.. MainActivity

    %% Modelos de datos
    class User {
        +id: String
        +name: String
        +lastname: String
        +email: String
        +phone: String
        +latitude: Double
        +longitude: Double
        +altitude: Double
        +profilePictureUrl: String?
        +sharingLocation: Boolean
        +activity: String?
        +isOnline: Boolean
        +lastSeenAt: Long
    }

    class ChatConversation {
        +chatId: String
        +otherUserId: String
        +otherUserName: String
        +otherUserPhotoUrl: String?
        +otherUserActivity: String?
        +isOtherUserOnline: Boolean
        +lastMessage: String
        +lastMessageTimestamp: Long
        +unreadCount: Int
    }

    class GroupChat {
        +placeId: String
        +placeName: String
        +placePhotoUrl: String?
        +lastMessage: String
        +lastMessageTimestamp: Long
        +unreadCount: Int
        +mutedBy: Map~String, Boolean~
    }

    class ChatMessage {
        +id: String
        +senderId: String
        +senderName: String
        +text: String
        +timestamp: Long
        +type: String
        +placeId: String?
        +mediaUrl: String?
        +seenBy: Map~String, Boolean~
    }

    class DropNote {
        +id: String
        +creatorId: String
        +content: String
        +imageUrl: String?
        +timestamp: Long
        +latitude: Double
        +longitude: Double
        +public: Boolean
    }

    class Place {
        +id: String
        +name: String
        +address: String
        +description: String?
        +openHours: List~String~?
        +price: String?
        +latitude: Double
        +longitude: Double
        +rating: Double?
        +reviews: List~Review~
        +imageUrl: String?
    }

    class Review {
        +id: String
        +user: User
        +authorName: String
        +authorProfilePhotoUrl: String?
        +rating: Float
        +text: String
        +photoUrl: String?
        +time: Long
    }
    Review --> User : reviews written by

    class VisitedPlace {
        +placeId: String
        +placeName: String
        +address: String
        +latitude: Double
        +longitude: Double
        +imageUrl: String?
        +city: String
        +visitedAt: Long
    }

    Place "1" *-- "0..*" Review : contains

    %% Estados de UI
    class AuthResult {
        <<sealed>>
    }
    class Idle
    class Loading
    class Success
    class Error {
        +message: String
    }
    AuthResult <|-- Idle
    AuthResult <|-- Loading
    AuthResult <|-- Success
    AuthResult <|-- Error

    class LoginState {
        +email: String
        +password: String
        +authResult: AuthResult
        +hasBiometricCredentials: Boolean
    }
    LoginState --> AuthResult

    class RegisterState {
        +name: String
        +lastname: String
        +phone: String
        +email: String
        +password: String
        +photoUri: Uri?
        +isLoading: Boolean
        +firebaseError: String
    }

    class ProfileState {
        +isSavingProfile: Boolean
        +profileError: String
        +profileSuccess: String
        +itineraryHistory: Map~String, List~VisitedPlace~~
        +userDropNotes: List~DropNote~
    }
    ProfileState --> VisitedPlace
    ProfileState --> DropNote

    class ChatListState {
        +directChats: List~ChatConversation~
        +groupChats: List~GroupChat~
        +selectedChatId: String
        +selectedChatTitle: String
        +selectedChatPhoto: String?
        +selectedChatIsOnline: Boolean
        +isGroupChat: Boolean
    }
    ChatListState --> ChatConversation
    ChatListState --> GroupChat

    class ChatThreadState {
        +messages: List~ChatMessage~
        +isSending: Boolean
        +messageAuthors: Map~String, User~
        +lastReadTimestamp: Long
        +otherUserIsOnline: Boolean
    }
    ChatThreadState --> ChatMessage
    ChatThreadState --> User

    class DropNoteState {
        +dropNotes: List~DropNote~
        +dropNoteAuthors: Map~String, User~
        +isUploadingNote: Boolean
        +noteUploadError: String
    }
    DropNoteState --> DropNote
    DropNoteState --> User

    class FriendsState {
        +friends: List~User~
        +searchResults: List~User~
        +isSearching: Boolean
        +searchError: String?
        +friendIds: Set~String~
        +pendingRequests: List~User~
        +sentRequestIds: Set~String~
    }
    FriendsState --> User

    class MyMarker {
        +position: LatLng
        +title: String
        +snippet: String
    }

    class HeatmapCluster {
        +position: LatLng
        +count: Int
    }

    class MapState {
        +userMarker: MyMarker
        +additionalMarker: MyMarker
        +additionalMarkerVisible: Boolean
        +routePoints: List~LatLng~
        +userRoutePoints: List~LatLng~
        +userRouteVisible: Boolean
        +place: String
        +centerInUserFirstTime: Boolean
        +lastSafeLatLng: LatLng
        +isHeatmapVisible: Boolean
        +heatmapClusters: List~HeatmapCluster~
        +heatmapPoints: List~LatLng~
    }
    MapState --> MyMarker
    MapState --> HeatmapCluster

    class PlaceState {
        +availablePlaces: List~Place~
        +itinerary: List~Place~
        +selectedPlace: Place?
        +previewedPlace: Place?
        +searchQuery: String
        +focusLocation: LatLng?
    }
    PlaceState --> Place

    class UserLocationState {
        +latitude: Double
        +longitude: Double
        +altitude: Double
    }


    %% ViewModels
    class LoginViewModel {
        -auth: FirebaseAuth
        -_loginState: MutableStateFlow~LoginState~
        +loginState: StateFlow~LoginState~
        -encryptedPrefs: SharedPreferences?
        +initPrefs(context: Context)
        +updateEmail(newValue: String)
        +updatePassword(newValue: String)
        +loginWithEmailPassword()
        +loginWithBiometric(activity: FragmentActivity)
        -firebaseSignIn(email: String, password: String)
        -saveCredentials(email: String, password: String)
        -getCredentials() Pair~String, String~?
        -hasCredentials() Boolean
        -clearCredentials()
    }
    ViewModel <|-- LoginViewModel
    LoginViewModel --> LoginState : manages

    class RegisterViewModel {
        -auth: FirebaseAuth
        -dbRef: DatabaseReference
        -_registerState: MutableStateFlow~RegisterState~
        +registerState: StateFlow~RegisterState~
        -encryptedPrefs: SharedPreferences?
        -initPrefs(context: Context)
        -saveCredentials(email: String, password: String)
        +updateName(name: String)
        +updateLastname(lastname: String)
        +updatePhone(phone: String)
        +updateEmail(email: String)
        +updatePassword(password: String)
        +updatePhoto(uri: Uri?)
        +isFormValid() Boolean
        +register(context: Context, onSuccess: () -> Unit)
        -saveUserToDatabase(...)
    }
    ViewModel <|-- RegisterViewModel
    RegisterViewModel --> RegisterState : manages

    class ItineraryHistoryViewModel {
        -dbHistory: DatabaseReference
        -dayFormatter: DateTimeFormatter
        +markPlaceVisitedIfNeeded(userId: String, place: Place?, userLat: Double, userLng: Double, context: Context)
        -resolveCity(context: Context, place: Place) String
        -toFirebaseKey(raw: String) String
    }
    ViewModel <|-- ItineraryHistoryViewModel

    class ProfileViewModel {
        -auth: FirebaseAuth
        -dbUsers: DatabaseReference
        -dbDropNotes: DatabaseReference
        -dbItineraryHistory: DatabaseReference
        -_uiState: MutableStateFlow~ProfileState~
        +uiState: StateFlow~ProfileState~
        +updateProfile(user: User, name: String, lastname: String, phone: String, photoUri: Uri?, onSuccess: () -> Unit)
        +loadItineraryHistory(uid: String)
        +loadUserDropNotes(uid: String)
    }
    ViewModel <|-- ProfileViewModel
    ProfileViewModel --> ProfileState : manages

    class ChatViewModel {
        -auth: FirebaseAuth
        -db: FirebaseDatabase
        -dbChats: DatabaseReference
        -dbUsers: DatabaseReference
        -dbGroupChats: DatabaseReference
        -_uiState: MutableStateFlow~ChatListState~
        +uiState: StateFlow~ChatListState~
        +listenToDirectChats(myUid: String)
        +listenToGroupChats(itinerary: List~Place~)
        +selectDirectChat(chatId: String, chatTitle: String, photoUrl: String?, isOnline: Boolean)
        +selectGroupChat(placeId: String, placeName: String, photoUrl: String?)
        +getOrCreateDirectChatId(myUid: String, friendUid: String) String
        +leaveGroup(placeId: String)
        +muteGroup(placeId: String)
        +unmuteGroup(placeId: String)
    }
    ViewModel <|-- ChatViewModel
    ChatViewModel --> ChatListState : manages

    class ChatThreadViewModel {
        -auth: FirebaseAuth
        -db: FirebaseDatabase
        -storage: FirebaseStorage
        -_uiState: MutableStateFlow~ChatThreadState~
        +uiState: StateFlow~ChatThreadState~
        +listenToMessages(chatId: String)
        +listenToGroupMessages(placeId: String)
        +sendMessage(chatId: String, text: String)
        +sendGroupMessage(placeId: String, senderName: String, text: String)
        +sendLocationMessage(...)
        +sendMediaMessage(...)
        +markChatAsRead(chatId: String, isGroup: Boolean)
    }
    ViewModel <|-- ChatThreadViewModel
    ChatThreadViewModel --> ChatThreadState : manages

    class DropNoteViewModel {
        -dbDropNotes: DatabaseReference
        -dbUsers: DatabaseReference
        -userCache: MutableMap~String, User~
        -_uiState: MutableStateFlow~DropNoteState~
        +uiState: StateFlow~DropNoteState~
        -fetchDropNotes()
        -resolveUsersAndEmit(rawNotes: List~DropNote~)
        +uploadAndSaveDropNote(...)
        +deleteDropNote(...)
    }
    ViewModel <|-- DropNoteViewModel
    DropNoteViewModel --> DropNoteState : manages

    class FriendsViewModel {
        -auth: FirebaseAuth
        -dbUsers: DatabaseReference
        -dbFriendships: DatabaseReference
        -dbRequests: DatabaseReference
        -dbSentRequests: DatabaseReference
        -_uiState: MutableStateFlow~FriendsState~
        +uiState: StateFlow~FriendsState~
        +searchUserByName(query: String)
        +searchUsersByContacts(emails: Set~String~, phones: Set~String~)
        +addFriend(targetUid: String)
        +acceptFriendRequest(senderUid: String)
        +declineFriendRequest(senderUid: String)
        +clearSearch()
    }
    ViewModel <|-- FriendsViewModel
    FriendsViewModel --> FriendsState : manages

    class MapViewModel {
        -_uiState: MutableStateFlow~MapState~
        +uiState: StateFlow~MapState~
        -fetchHeatmapPoints()
        +toggleHeatmap()
        +updatePlace(place: String)
        +updateCenterInUserFirstTime()
        +updateUserMarker(lat: Double, lng: Double)
        +updateAdditionalMarker(position: LatLng, title: String)
        +cancelAdditionalMarkerVisibility()
        +updateRoutePoints(points: List~LatLng~)
        +updateUserRouteVisible()
        +updateLastSafeLatLng(lat: Double, lng: Double)
        +updateUserRoutePoints(points: List~LatLng~)
    }
    ViewModel <|-- MapViewModel
    MapViewModel --> MapState : manages

    class PlacesViewModel {
        -_uiState: MutableStateFlow~PlaceState~
        +uiState: StateFlow~PlaceState~
        -rawNearbyPlaces: List~Place~
        -rawSearchPlaces: List~Place~
        -firebaseReviews: Map~String, List~Review~~
        -observeReviews()
        +updatePlaces(list: List~Place~)
        +onSearchQueryChanged(query: String, context: Context)
        +addToItinerary(place: Place)
        +removeFromItinerary(place: Place)
        +selectForNavigation(place: Place?)
        +showPreview(place: Place?)
        +searchAndShowNearestPlace(...)
        +clearForNavigation()
        +focusOnLocation(latLng: LatLng)
        +clearFocusLocation()
        +uploadAndSaveReview(...)
    }
    ViewModel <|-- PlacesViewModel
    PlacesViewModel --> PlaceState : manages

    class UserLocationViewModel {
        +context: Application
        +locationClient: FusedLocationProviderClient
        +locationCallback: LocationCallback
        -_uiState: MutableStateFlow~UserLocationState~
        +uiState: StateFlow~UserLocationState~
        +updateVel()
    }
    AndroidViewModel <|-- UserLocationViewModel
    UserLocationViewModel --> UserLocationState : manages

    class UserViewModel {
        -auth: FirebaseAuth
        -database: FirebaseDatabase
        -dbRef: DatabaseReference
        -connectedRef: DatabaseReference
        -_currentUserState: MutableStateFlow~User?~
        +currentUserState: StateFlow~User?~
        -setupPresence(uid: String)
        -fetchUserData(uid: String)
        +toggleLocationSharing(isSharing: Boolean)
        +updateActivity(activity: String?)
    }
    ViewModel <|-- UserViewModel
    UserViewModel --> User : holds current user state
```

```mermaid
erDiagram

    users {
        string id PK
        string name
        string lastname
        string email
        string phone
        string profilePictureUrl
        float latitude
        float longitude
        float altitude
        boolean sharingLocation
    }

    tokens {
        string userId PK "FK -> users.id"
        string fcmToken
    }

    friendships {
        string userId PK "FK -> users.id"
        string friendId PK "FK -> users.id"
        boolean status
    }

    chats {
        string chatId PK
        string lastMessage
        int lastMessageTimestamp
        string lastSenderId FK
        array participants "userId[]"
        map lastReadBy "userId -> timestamp"
        map unreadCounts "userId -> count"
    }

    messages {
        string chatId PK "FK -> chats.chatId"
        string messageId PK
        string id
        string senderId FK
        string senderName
        string text
        string type "text | image"
        string mediaUrl
        int timestamp
        map seenBy "userId -> boolean"
    }

    groupChats {
        string groupChatId PK
        string placeId
        string placeName
        map participants "userId -> boolean"
        map lastReadBy "userId -> timestamp"
        map unreadCounts "userId -> count"
    }

    groupMessages {
        string groupChatId PK "FK -> groupChats.groupChatId"
        string messageId PK
        string id
        string senderId FK
        string senderName
        string text
        string type "text | image"
        string mediaUrl
        int timestamp
        map seenBy "userId -> boolean"
    }

    dropNotes {
        string id PK
        string creatorId FK
        string content
        float latitude
        float longitude
        boolean public
        int timestamp
    }

    places_reviews {
        string placeId PK
        string reviewId PK
        string id
        string authorName
        int rating
        string text
        int time
        string user FK
    }

    itineraries {
        string userId PK "FK -> users.id"
        string placeId PK
        string name
        string address
        string description
        string imageUrl
        float latitude
        float longitude
        string openHours
        float rating
    }

    itineraryHistory {
        string userId PK "FK -> users.id"
        string city PK
        string date PK
        string placeId PK
        string placeName
        string address
        string imageUrl
        float latitude
        float longitude
        int visitedAt
    }

    users ||--o{ tokens : "tiene"
    users ||--o{ friendships : "es amigo de"
    users ||--o{ chats : "participa en"
    users ||--o{ messages : "envía"
    users ||--o{ groupChats : "participa en"
    users ||--o{ groupMessages : "envía"
    users ||--o{ dropNotes : "crea"
    users ||--o{ places_reviews : "escribe"
    users ||--o{ itineraries : "tiene itinerario"
    users ||--o{ itineraryHistory : "historial de visitas"

```