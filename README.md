# Tienda Vinilos

## Desarrolladores
- Victor Baeza
- Vicente La Spina

## Descripcion del Proyecto
Aplicacion Android nativa para la gestion y venta de vinilos musicales. El sistema permite a los usuarios navegar por un catalogo de productos, realizar compras y gestionar su perfil. Los administradores tienen acceso a funcionalidades extendidas como la gestion de productos, usuarios y pedidos.

La aplicacion implementa una arquitectura MVP (Model-View-Presenter) y consume una API REST para todas las operaciones de backend.

## Como Descargar el Proyecto

### Clonar desde GitHub
```bash
git clone https://github.com/usuario/TiendaVinilos.git
cd TiendaVinilos
```

### Descarga directa
1. Acceder al repositorio en GitHub
2. Hacer clic en el boton "Code"
3. Seleccionar "Download ZIP"
4. Extraer el archivo descargado
5. Abrir el proyecto en Android Studio

## Funcionalidades del Proyecto

### Usuario Regular
- Autenticacion: login y registro de usuarios
- Navegacion del catalogo de vinilos con informacion detallada (artista, genero, precio, stock)
- Carrito de compras con gestion de cantidades
- Proceso de checkout y creacion de pedidos
- Visualizacion del historial de pedidos
- Gestion del perfil personal (actualizacion de datos)

### Administrador
- Todas las funcionalidades de usuario regular
- CRUD completo de productos (crear, editar, eliminar)
- Carga de multiples imagenes por producto
- Gestion de usuarios (crear, editar, eliminar, listar)
- Visualizacion y administracion de todos los pedidos
- Actualizacion del estado de pedidos

### Caracteristicas Tecnicas
- Splash screen inicial
- Sistema de sesiones persistente con tokens JWT
- Carga asincrona de imagenes con Glide
- Actualizacion de listas con SwipeRefreshLayout
- Validacion de formularios
- Manejo de errores y respuestas de la API
- Interfaz responsive con RecyclerView y ViewPager2

## Tecnologias y Versiones

### Framework y Lenguaje
- Android SDK: compileSdk 36, minSdk 24, targetSdk 36
- Kotlin: 2.0.21
- Android Gradle Plugin: 8.13.1
- Java Version: 11

### Bibliotecas Principales
- AndroidX Core KTX: 1.17.0
- Lifecycle Runtime KTX: 2.9.4
- Jetpack Compose: BOM 2024.09.00
- Material Design: 1.11.0
- AppCompat: 1.6.1
- ConstraintLayout: 2.1.4

### Networking
- Retrofit: 2.9.0
- Gson Converter: 2.9.0
- OkHttp Logging Interceptor: 4.9.3

### Asynchrony
- Kotlin Coroutines Android: 1.7.1

### UI Components
- RecyclerView: 1.3.2
- SwipeRefreshLayout: 1.1.0
- ViewPager2: 1.0.0
- CoordinatorLayout: 1.2.0

### Imagenes
- Glide: 4.15.1

### Testing
- JUnit: 4.13.2
- AndroidX JUnit: 1.3.0
- Espresso Core: 3.7.0

## Endpoints Usados

Base URL: `https://x8ki-letl-twmt.n7.xano.io/api:7VRX9MlE/`

### Autenticacion
- `POST /auth/login` - Iniciar sesion
- `POST /auth/signup` - Registrar nuevo usuario
- `GET /auth/me` - Obtener datos del usuario autenticado
- `PATCH /auth/me` - Actualizar datos del usuario autenticado

### Productos (Publicos)
- `GET /product` - Listar todos los productos
- `GET /product/{product_id}` - Obtener detalles de un producto

### Productos (Admin)
- `POST /product` - Crear producto (con o sin imagenes)
- `PUT /product/{product_id}` - Actualizar producto completo
- `PATCH /product/{product_id}` - Actualizar producto parcialmente (con o sin imagenes)
- `DELETE /product/{product_id}` - Eliminar producto

### Usuarios (Admin)
- `GET /users` - Listar todos los usuarios
- `POST /admin/users` - Crear usuario
- `GET /admin/users/{user_id}` - Obtener usuario por ID
- `PATCH /admin/users/{user_id}` - Actualizar usuario
- `DELETE /admin/users/{user_id}` - Eliminar usuario

### Pedidos (Usuario)
- `GET /orders` - Obtener pedidos del usuario autenticado
- `POST /orders` - Crear nuevo pedido
- `GET /orders/{order_id}` - Obtener detalle de un pedido
- `PATCH /orders/{order_id}` - Actualizar estado del pedido

### Pedidos (Admin)
- `GET /admin/orders` - Listar todos los pedidos del sistema
- `PATCH /admin/orders/{order_id}` - Actualizar estado de cualquier pedido
- `DELETE /admin/orders/{order_id}` - Eliminar pedido

## Estructura del Proyecto

```
TiendaVinilos/
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/example/tiendavinilos/
│   │   │   │   ├── data/
│   │   │   │   │   ├── model/           # Modelos de datos (Product, User, Order, etc.)
│   │   │   │   │   ├── network/         # Configuracion de Retrofit y API Service
│   │   │   │   │   ├── prefs/           # Manejo de sesiones y SharedPreferences
│   │   │   │   │   └── repository/      # Repositorios para acceso a datos
│   │   │   │   ├── presenter/           # Presenters del patron MVP
│   │   │   │   │   ├── admin/           # Presenters para funcionalidad admin
│   │   │   │   │   ├── auth/            # Presenters de autenticacion
│   │   │   │   │   ├── cart/            # Presenter del carrito
│   │   │   │   │   ├── checkout/        # Presenter del proceso de compra
│   │   │   │   │   ├── menu/            # Presenter del menu principal
│   │   │   │   │   └── product/         # Presenters de productos
│   │   │   │   ├── ui/
│   │   │   │   │   ├── adapters/        # Adapters para RecyclerView y ViewPager
│   │   │   │   │   ├── admin/           # Activities y Fragments de administracion
│   │   │   │   │   ├── auth/            # Activities de login y registro
│   │   │   │   │   ├── cart/            # Activity del carrito
│   │   │   │   │   ├── checkout/        # Activity de checkout
│   │   │   │   │   ├── menu/            # Activity del menu principal
│   │   │   │   │   ├── product/         # Activities de productos (detalle, crear, editar)
│   │   │   │   │   ├── profile/         # Activity de perfil
│   │   │   │   │   └── splash/          # Splash screen
│   │   │   │   └── utils/               # Utilidades (formateo, helpers, resolvers)
│   │   │   ├── res/                     # Recursos (layouts, drawables, values)
│   │   │   └── AndroidManifest.xml
│   │   ├── androidTest/                 # Tests instrumentados
│   │   └── test/                        # Tests unitarios
│   ├── build.gradle.kts                 # Configuracion del modulo app
│   └── proguard-rules.pro
├── gradle/
│   ├── libs.versions.toml               # Catalogo de versiones centralizado
│   └── wrapper/
├── build.gradle.kts                     # Configuracion del proyecto root
├── settings.gradle.kts
├── gradlew
├── gradlew.bat
└── README.md
```

### Capas de la Arquitectura

#### Data Layer
- **Models**: Clases de datos que representan entidades del dominio
- **Network**: Configuracion de Retrofit, interceptores y definicion de endpoints
- **Repository**: Abstraccion de las fuentes de datos
- **Prefs**: Manejo de sesiones y almacenamiento local

#### Presentation Layer (MVP)
- **View**: Activities y Fragments que implementan interfaces View
- **Presenter**: Logica de presentacion y coordinacion entre Model y View
- **Adapters**: Adaptadores para mostrar listas y galerías de imagenes

#### UI Layer
- **Activities**: Pantallas de la aplicacion
- **Fragments**: Componentes reutilizables de UI
- **Adapters**: Conectores entre datos y vistas de listas

#### Utils
- Clases de utilidad para formateo, validacion y helpers generales

