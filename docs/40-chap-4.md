# Capítulo IV: Product Implementation & Validation

---

## 4.1. Software Configuration Management

Para garantizar un proceso de ingeniería de software estructurado, colaborativo y sin fricciones durante el desarrollo del ecosistema **SafeDiary**, el equipo **MindCluster** ha definido la estrategia de Gestión de Configuración del Software (SCM). Este marco establece la homologación del entorno de desarrollo, la administración distribuida del código fuente bajo el flujo de trabajo GitFlow, las guías de estilo para asegurar la mantenibilidad del código base y la configuración de los despliegues en entornos de producción en la nube.

---

### 4.1.1. Software Development Environment Configuration

Con la finalidad de optimizar la productividad y garantizar la compatibilidad entre todos los miembros del equipo a lo largo del ciclo de vida del proyecto, se seleccionaron herramientas especializadas de nivel industrial. La elección responde a criterios de compatibilidad multiplataforma, soporte a estándares abiertos y alineación con metodologías ágiles (Scrum/Kanban).

| Categoría | Herramienta | Versión / Plataforma | Propósito en el Proyecto | Enlace Oficial / Acceso |
| :--- | :--- | :--- | :--- | :--- |
| **Project Management** | Trello | Web / Cloud | Gestión y seguimiento del Product Backlog y Sprint Backlog mediante tablero Kanban (`To Do`, `In Process`, `To Review`, `Done`). | [Trello Backlog](https://trello.com/b/Q2UsNz3t/product-backlog) |
| **Requirements & Needfinding** | UXPressia / Miro | Web / Cloud | Construcción y documentación colaborativa de User Personas, Empathy Maps, Journey Maps y EventStorming de Dominio. | [Miro Platform](https://miro.com/) |
| **UX/UI Design & Prototyping** | Figma | Cloud Desktop v124+ | Diseño del Design System, Style Guidelines, Wireframes, Wireflows y Prototipo Interactivo de Alta Fidelidad para Mobile y Landing Page. | [Figma SafeDiary](https://figma.com) |
| **Architecture Modeling** | Structurizr / Mermaid | Web DSL / Markdown | Modelado de diagramas de arquitectura C4 (Context, Container, Component, Deployment) y diagramas ER de persistencia relacional. | [Structurizr](https://structurizr.com/) |
| **Mobile Development** | Android Studio / VS Code | Iguana / Hedgehog | Entorno de desarrollo para la aplicación móvil cliente en Flutter/Dart y Android nativo, emuladores y profiling. | [Android Studio](https://developer.android.com/studio) |
| **Backend Development** | IntelliJ IDEA Ultimate | 2024.1+ / Community | Desarrollo del backend RESTful API en Java 21 con Spring Boot 4.x / 3.x, Maven y soporte para arquitectura Domain-Driven Design (DDD). | [JetBrains IntelliJ](https://www.jetbrains.com/idea/) |
| **Database Engine & GUI** | PostgreSQL 15 & pgAdmin 4 | v15.4+ / Cloud | Motor de base de datos relacional para persistencia de cuentas, registros de humor, entradas íntimas y catalogo de rutinas. | [PostgreSQL](https://www.postgresql.org/) |
| **API Testing & Verification** | Postman / Bruno | Desktop v11+ | Diseño de colecciones de pruebas automatizadas, validación de contratos JSON, endpoints REST y autenticación por tokens JWT. | [Postman](https://www.postman.com/) |
| **Version Control & Collaboration** | GitHub | Git v2.50+ | Alojamiento distribuido del código fuente, revisiones por pares (Peer Code Reviews), Pull Requests y seguimiento de incidencias. | [GitHub MindCluster](https://github.com/MindClusterUPC) |
| **Docs-as-Code** | Markdown & Pandoc | GFM / Pandoc 3+ | Redacción y versionado del informe técnico del proyecto bajo filosofía Docs-as-Code con exportación automatizada a PDF. | [SafeDiary_Doc Repo](https://github.com/MindClusterUPC/SafeDiary_Doc) |

---

### 4.1.2. Source Code Management

El código fuente y el informe de SafeDiary se organizan en **cinco repositorios independientes** dentro de la organización oficial de GitHub del equipo. La aplicación nativa Android atiende a pacientes y la aplicación Flutter atiende a psicólogos; ambas consumen los contratos del mismo backend.

<div align="center">

| Producto Digital | Repositorio Oficial en GitHub | Tecnología y Propósito |
| :--- | :--- | :--- |
| **Documentación del Proyecto** | [MindClusterUPC/SafeDiary_Doc](https://github.com/MindClusterUPC/SafeDiary_Doc) | Docs-as-Code (Markdown / Pandoc). Alberga el informe técnico del proyecto, actas y evidencias. |
| **Landing Page Web App** | [MindClusterUPC/SafeDiary_Landing_Page](https://github.com/MindClusterUPC/SafeDiary_Landing_Page) | HTML5, CSS3, JavaScript y Tailwind CSS. Sitio web público orientado a la adquisición y presentación de valor. |
| **Backend RESTful API** | [MindClusterUPC/safediary-platform](https://github.com/MindClusterUPC/safediary-platform) | Java 21, Spring Boot y PostgreSQL. API de microservicios modulares DDD para lógica de negocio y persistencia. |
| **Aplicación móvil para pacientes** | [MindClusterUPC/SafeDiary-Android](https://github.com/MindClusterUPC/SafeDiary-Android) | Kotlin y Jetpack Compose. Diario personal, Diarito, rutinas y recorrido de atención del paciente. |
| **Aplicación móvil para psicólogos** | [MindClusterUPC/SafeDiary_Flutter](https://github.com/MindClusterUPC/SafeDiary_Flutter) | Flutter y Dart con Material Design 3. Agenda clínica, pacientes, chat de coordinación, perfil profesional y configuración de cobros. |

</div>

#### Modelo de Ramificación: GitFlow Workflow

Para coordinar el trabajo paralelo y garantizar la estabilidad continua del código en producción, el equipo implementa el flujo **GitFlow**:

```mermaid
gitGraph
   commit id: "init-repo"
   branch develop
   checkout develop
   commit id: "conf-shared"
   branch feature/US010-mood-checkin
   checkout feature/US010-mood-checkin
   commit id: "feat: aggregate"
   commit id: "feat: controller"
   checkout develop
   merge feature/US010-mood-checkin
   branch release/1.0.0
   checkout release/1.0.0
   commit id: "bump-version-1.0.0"
   checkout main
   merge release/1.0.0 tag: "v1.0.0"
   checkout develop
   merge release/1.0.0
```

- **`main`**: Rama protegida que contiene únicamente código estable, auditado y listo para producción. Cada merge en `main` se asocia a un tag de versión oficial.
- **`develop`**: Rama base para el desarrollo diario e integración continua. Todas las nuevas funcionalidades convergen aquí mediante Pull Requests validados por el equipo.
- **`feature/<id-historia>-<nombre-descriptivo>`**: Ramas temporales creadas a partir de `develop` para implementar una historia de usuario o historia técnica específica (ej. `feature/US010-mood-checkin`, `feature/US001-account-registration`).
- **`release/<major.minor.patch>`**: Ramas de estabilización previas a una entrega oficial para ajustar detalles de configuración, documentación y pruebas finales.
- **`hotfix/<descripcion-parche>`**: Ramas de corrección urgente derivadas directamente de `main` para resolver bugs críticos detectados en producción.

#### Versionado Semántico (Semantic Versioning 2.0.0)

Se adopta el estándar `MAJOR.MINOR.PATCH` para etiquetar los lanzamientos del producto:
- **MAJOR (`X.0.0`):** Cambios que rompen la compatibilidad hacia atrás en APIs o contratos de datos.
- **MINOR (`0.X.0`):** Nuevas funcionalidades completas asociadas al cierre de un Sprint o la inclusión de un Bounded Context.
- **PATCH (`0.0.X`):** Correcciones menores de errores, refactorizaciones internas o ajustes de documentación.

#### Estándar de Mensajes de Commit (Conventional Commits 1.0.0)

Los commits deben redactarse obligatoriamente siguiendo la convención:
```text
<tipo>(<alcance opcional>): <descripción concisa en imperativo y minúsculas>

[cuerpo explicativo opcional sobre el motivo de la modificación]

[referencia a historia de usuario: Closes US-010]
```

Tipos admitidos:
- **`feat`**: Incorporación de una nueva funcionalidad técnica o de usuario.
- **`fix`**: Corrección de un defecto o fallo detectado.
- **`docs`**: Modificaciones exclusivas a la documentación o archivos Markdown.
- **`style`**: Ajustes de formato, espaciado o indentación sin alteración en la lógica.
- **`refactor`**: Reestructuración interna de código que no añade funcionalidades ni repara errores.
- **`test`**: Incorporación o ajuste de pruebas unitarias o de integración.
- **`chore`**: Tareas de mantenimiento, actualización de dependencias (`pom.xml`) o ajustes en el build.

---

### 4.1.3. Source Code Style Guide & Conventions

Para garantizar que el código fuente sea homogéneo, legible y fácil de mantener entre todos los integrantes, se establecieron lineamientos formales basados en las guías más reconocidas de la industria:

#### Referencias Oficiales de Estilo
- **Java:** [Google Java Style Guide](https://google.github.io/styleguide/javaguide.html) y [Spring Framework Architecture Best Practices](https://docs.spring.io/spring-boot/docs/current/reference/htmlsingle/).
- **Dart / Flutter:** [Effective Dart: Style Guide](https://dart.dev/guides/language/effective-dart/style) y lineamientos de [Material Design 3 (M3)](https://m3.material.io/).
- **Web / Frontend:** [Google HTML/CSS Style Guide](https://google.github.io/styleguide/htmlcssguide.html) y [Airbnb JavaScript Style Guide](https://github.com/airbnb/javascript).

#### Estructura de Código DDD (Domain-Driven Design) en Backend
En `safediary-platform`, el código fuente se divide modularmente por Bounded Contexts (`iam`, `profiles`, `diary`, `rutines`, etc.) con una separación estricta en 4 capas hexagonales:
- **`domain`**: Entidades, agregados, Value Objects y contratos de repositorios sin dependencias de infraestructura ni frameworks.
- **`application`**: Casos de uso divididos bajo el patrón CQRS (`internal/commandservices`, `internal/queryservices`).
- **`infrastructure`**: Adaptadores técnicos de persistencia JPA, configuración de OpenAPI/Swagger, hashing de contraseñas y manejadores de eventos.
- **`interfaces.rest`**: Controladores REST (`@RestController`), recursos/DTOs de transferencia y clases `Assembler` para transformación de modelos.

#### Convenciones de Nomenclatura

| Elemento Técnico | Convención | Ejemplo en SafeDiary |
| :--- | :--- | :--- |
| **Clases Java** | PascalCase | `MoodCheckIn`, `DiaryEntriesController` |
| **Métodos y Atributos Java** | camelCase | `calculateStreakDays()`, `patientId` |
| **Constantes Java** | UPPER_SNAKE_CASE | `MAX_CHECKIN_COMMENT_LENGTH` |
| **Paquetes Java** | minúsculas continuas | `com.mindcluster.safediary.diary` |
| **Clases y Widgets Dart** | PascalCase | `MoodCheckInScreen`, `EmotionCard` |
| **Archivos y Directorios Dart** | snake_case | `mood_check_in_screen.dart` |
| **Tablas PostgreSQL** | snake_case pluralizado | `mood_check_ins`, `diary_entries`, `user_accounts` |
| **Columnas PostgreSQL** | snake_case | `created_at`, `sentiment_score` |
| **Endpoints RESTful** | kebab-case pluralizado | `/api/v1/mood-check-ins`, `/api/v1/diary-entries` |

#### Lineamientos por Lenguaje
- **Java (Spring Boot):**
  - Inyección de dependencias exclusivamente por constructor (evitando `@Autowired` en atributos).
  - Reducción de código repetitivo mediante Lombok (`@Getter`, `@Setter`, `@Builder`, `@NoArgsConstructor`).
  - Validación declarativa de datos de entrada en DTOs con Bean Validation (`@NotNull`, `@NotBlank`, `@Size`).
  - Documentación de clases públicas y controladores mediante anotaciones Swagger (`@Tag`, `@Operation`).
- **Dart (Flutter):**
  - Tipado estricto en todas las variables, evitando el uso indiscriminado de `dynamic`.
  - Construcción de widgets modulares y reutilizables con longitud máxima recomendada de 100 líneas por build method.
  - Implementación de componentes nativos de Material 3 (`ColorScheme`, `Card`, `FilledButton`, `NavigationRail`).
- **HTML / CSS (Landing Page):**
  - Maquetación 100% semántica utilizando etiquetas HTML5 (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`).
  - Enfoque *Mobile-First* en CSS con diseño responsive garantizado para pantallas móviles, tablets y monitores desktop.

---

### 4.1.4. Software Deployment Configuration

El proceso de despliegue asegura que cada pieza del sistema esté disponible en entornos cloud con alta disponibilidad, seguridad TLS/SSL y monitoreo constante:

#### 1. Despliegue de la Landing Page (`safediary-landing-page`)
- **Plataforma de Hosting:** GitHub Pages.
- **Pipeline de Despliegue:** Integración continua automática (CI/CD) vinculada al branch `main`. Cada pull request aprobado e integrado desencadena un nuevo build y publicación.
- **URL Pública:** [https://mindclusterupc.github.io/SafeDiary_Landing_Page/](https://mindclusterupc.github.io/SafeDiary_Landing_Page/index.html)
- **Características:** Certificados SSL/TLS gestionados automáticamente, compresión gzip/brotli y distribución a través de CDN global.

#### 2. Despliegue del Backend RESTful API (`safediary-platform`)
- **Plataforma Cloud:** Render (servicio web Docker definido en `render.yaml`, despliegue automático desde `main`).
- **Base de Datos:** PostgreSQL externo en Neon con pool de conexiones HikariCP; perfil `prod` de Spring.
- **Estrategia de Ejecución:**
  - Imagen Docker construida con el `Dockerfile` del repositorio (build Maven `package -DskipTests` y ejecución del `.jar`).
  - El servicio lee el puerto de la variable `PORT` y verifica su salud con `/v3/api-docs`.
  - Gestión segura de credenciales sensibles (cadenas de conexión JDBC, usuario y contraseña de base de datos) a través de variables de entorno seguras en el panel cloud.
- **Documentación Interactiva Pública:** [Swagger UI](https://safediary-platform.onrender.com/swagger-ui/index.html) para pruebas de endpoints por parte del equipo móvil y evaluadores.

#### 3. Despliegue de la Aplicación para Pacientes (`SafeDiary-Android`)
- **Tecnología:** aplicación nativa Android en Kotlin con Jetpack Compose (minSdk 24, targetSdk 37).
- **Empaquetado Release:** APK firmado generado con Gradle (`./gradlew assembleRelease`); la firma se lee de un archivo local fuera del repositorio.
- **Canal de Distribución:** instalación del APK en dispositivos y emuladores Android del equipo para las pruebas del sprint.
- **Integración con Backend:** la URL base se define por tipo de build en `BuildConfig.API_BASE_URL`: el build debug apunta al backend local y el release al backend desplegado en Render por HTTPS.

#### 4. Despliegue de la Aplicación para Psicólogos (`SafeDiary_Flutter`)

- **Repositorio:** [MindClusterUPC/SafeDiary_Flutter](https://github.com/MindClusterUPC/SafeDiary_Flutter), rama `develop`.
- **Tecnología y versión:** Flutter y Dart; paquete `safediary_clinical`, versión `1.0.0+1` declarada en `pubspec.yaml` e identificador Android `com.mindcluster.safediary_clinical`. Se instala junto a la app del paciente.
- **Canal del sprint:** APK para pruebas locales en Android. La compilación debug utiliza `flutter build apk --debug --target-platform android-x64`; la compilación release utiliza `flutter build apk --release --dart-define=API_BASE_URL=https://TU_BACKEND` con la URL HTTPS del entorno correspondiente.
- **Integración con Backend:** `API_BASE_URL` se configura mediante `--dart-define`. El valor predeterminado `http://10.0.2.2:8080` conecta el emulador con el backend local. La app usa autenticación Bearer y cuentas con rol `PSYCHOLOGIST`.
- **Distribución:** el canal de pruebas no equivale a una publicación en tienda ni en Firebase App Distribution. La configuración versionada de release usa la clave debug; antes de una distribución de producción debe configurarse la firma propia.
- **Proveedores externos:** la videollamada se abre en el navegador tras obtener autorización del backend. La configuración de cobros abre Stripe Connect y requiere las credenciales de ese proveedor en el servidor.

## 4.2. Landing Page & Mobile Application Implementation

### 4.2.1. Sprint 1

#### 4.2.1.1. Sprint Planning 1

| Campo | Valor |
|---|---|
| Sprint | Sprint 1 |
| Fecha | 2026-09-26 |
| Hora | 17:00 |
| Ubicación | Virtual - Discord |
| Preparado por | Kamil Diaz |
| Asistentes | Marcelo Cuadros, Andres Torres, Juan Wang, Santiago Vargas |
| Sprint Goal | **Nuestro foco está en** completar el primer recorrido del paciente conectado al backend: cuenta propia con IAM, diario personal con auto-guardado offline-first, conversación con Diarito, directorio de psicólogos, coordinación y reserva de citas, y rutinas de autocuidado. <br><br> **Creemos que esto habilitará** que un paciente pueda registrar lo que siente, buscar apoyo profesional y agendar una sesión desde la misma aplicación, con sus datos visibles solo para su cuenta. <br><br> **Esto se confirmará cuando** las suites de pruebas del backend y de la app pasen sin fallos, cada endpoint privado rechace el acceso de otra cuenta y el recorrido completo funcione en un dispositivo Android contra el backend desplegado. |
| Velocity | 35 |
| Story Points incluidos | 32 |

#### 4.2.1.2. Aspect Leaders and Collaborators

| Team Member (Last Name, First Name) | GitHub Username | IAM Leader (L) / Collaborator (C) | Profile Leader (L) / Collaborator (C) | Diary Leader (L) / Collaborator (C) | AssistantAI Leader (L) / Collaborator (C) | Clinician Directory Leader (L) / Collaborator (C) | Care Scheduling Leader (L) / Collaborator (C) | Payment and Payouts Leader (L) / Collaborator (C) | Rutines Leader (L) / Collaborator (C) |
|---|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Cuadros Villanueva, Marcelo Fabio | Marcelo-alt-lab | C | L | C | C | C | C | L | C |
| Diaz Martinez, Alexther Kamil | kamil-tron | C | C | C | C | L | C | C | C |
| Torres Lavandera, Andres Rodrigo | AndresTorres202312557 | L | C | C | C | C | L | C | C |
| Vargas Alarcon, Santiago Enrique | SanVargasAl | C | C | C | C | C | C | C | L |
| Wang Chen, Juan Sung Jau | jwd3t | C | C | L | L | C | C | C | C |

#### 4.2.1.3. Sprint Backlog 1

El Sprint Backlog 1 se gestiona en Trello. Contiene las 12 historias de prioridad alta seleccionadas del Product Backlog, que suman **32 Story Points**. Cada tarjeta incluye la historia de usuario, sus criterios de aceptación, los Story Points y una etiqueta por épica. El tablero tiene las listas `Sprint 1 Backlog`, `To Do`, `In Process`, `To Review` y `Done`, y las tarjetas avanzan entre ellas según su estado. Al cierre del sprint, las cuatro historias de la Landing Page están en `Done`, la edición del perfil (US-006) en `To Review`, la reflexión con IA (US-011) en `In Process` y las historias de IAM y Diary en `To Do`.

| User Story ID | Título | Épica | Story Points | Criterios de aceptación | Estado |
|---|---|---|---:|---|---|
| US-001 | Registro de cuenta | EP-01 Cuenta, Seguridad y Privacidad | 3 | Registro exitoso con inicio de sesión y bienvenida; validación de correo duplicado o contraseña débil sin borrar los campos válidos. | To Do |
| US-003 | Acceso con Google o Apple | EP-01 Cuenta, Seguridad y Privacidad | 3 | Autenticación federada que crea o recupera la cuenta; manejo seguro de la cancelación o falla del proveedor. | To Do |
| US-006 | Edición del perfil personal | EP-01 Cuenta, Seguridad y Privacidad | 2 | Perfil y foto actualizados; validación de tamaño o formato de imagen no admitido. | To Review |
| US-015 | Desbloqueo biométrico | EP-01 Cuenta, Seguridad y Privacidad | 3 | Biometría habilitada; contraseña tradicional si la biometría falla. | To Do |
| US-016 | Recuperación de contraseña | EP-01 Cuenta, Seguridad y Privacidad | 3 | Enlace temporal enviado al correo; enlaces caducados manejados sin revelar si la cuenta existe. | To Do |
| US-008 | Registro de entrada de diario | EP-02 Diario Emocional e IA | 3 | Almacenamiento cifrado en orden cronológico; bloqueo de entradas vacías. | To Do |
| US-010 | Registro rápido del estado emocional | EP-02 Diario Emocional e IA | 3 | Emoción guardada con timestamp; prevención de registros duplicados inmediatos. | To Do |
| US-011 | Reflexión guiada por voz con IA | EP-02 Diario Emocional e IA | 8 | Transcripción, reflexión no clínica y etiqueta emocional; parada segura ante límites de tiempo o fallas de red sin perder el audio. | In Process |
| US-017 | Presentación de la propuesta de valor | EP-05 Landing Page y Adquisición | 1 | Hero section con mensaje central y botón de descarga o prueba en el primer pliegue. | Done |
| US-018 | Presentación de funcionalidades principales | EP-05 Landing Page y Adquisición | 1 | Tarjetas de funciones con icono y descripción; scroll suave desde el menú. | Done |
| US-019 | Consulta de testimonios | EP-05 Landing Page y Adquisición | 1 | Reseñas anonimizadas con calificación; estado alternativo si no hay testimonios aprobados. | Done |
| US-020 | Consulta de planes y precios | EP-05 Landing Page y Adquisición | 1 | Tres tarjetas comparables (Básico Gratis, Terra US$ 19.99/mes y Astrum US$ 100/año); enlaces a registro o contratación. | Done |

![Sprint Backlog 1 en Trello](../assets/images/chap4/sprint-backlog-1-trello.png)

**URL del tablero:** [Sprint Backlog 1 en Trello](https://trello.com/b/UgUM8rrn/sprint-backlog-1).

#### 4.2.1.4. Development Evidence for Sprint Review

Durante el Sprint 1 se implementaron incrementos en los tres repositorios de código. Los cambios se integran en `develop` mediante ramas `feature/*` (GitFlow) y los mensajes siguen Conventional Commits. La tabla resume los commits más representativos.

| Repositorio | Rama | Commit | Mensaje | Fecha | Relación con User Story |
|---|---|---|---|---|---|
| SafeDiary_Landing_Page | feature | [`7a1779f`](https://github.com/MindClusterUPC/SafeDiary_Landing_Page/commit/7a1779f) | feat(pages): add accessible landing page and terms & conditions views | 2026-10-04 | US-017, US-018 |
| SafeDiary_Landing_Page | feature | [`fdd6311`](https://github.com/MindClusterUPC/SafeDiary_Landing_Page/commit/fdd6311) | feat(i18n-js): add reactive i18n engine and interactive UI modules | 2026-10-04 | US-017, US-018 |
| SafeDiary_Landing_Page | feature/pricing | [`3eeb6f7`](https://github.com/MindClusterUPC/SafeDiary_Landing_Page/commit/3eeb6f7) | feat: add pricing plans section | 2026-10-07 | US-020 |
| SafeDiary_Landing_Page | main | [`a5cdb7e`](https://github.com/MindClusterUPC/SafeDiary_Landing_Page/commit/a5cdb7e) | feat: refresh landing and interactive screen carousel | 2026-10-08 | US-018, US-019 |
| safediary-platform | feature | [`24b01e5`](https://github.com/MindClusterUPC/safediary-platform/commit/24b01e5) | feat(assistantai): support regenerating the last assistant reply | 2026-10-04 | US-011 |
| safediary-platform | feature | [`1c89084`](https://github.com/MindClusterUPC/safediary-platform/commit/1c89084) | build: add dockerfile and render blueprint for deployment | 2026-10-04 | Despliegue |
| safediary-platform | feature/Profile | [`0e63f5f`](https://github.com/MindClusterUPC/safediary-platform/commit/0e63f5f) | Merge branch 'feature/Profile' into develop | 2026-10-08 | US-006 |
| safediary-platform | feature/clinician-directory | [`df1a0d8`](https://github.com/MindClusterUPC/safediary-platform/commit/df1a0d8) | feat(cliniciandirectory): expose rest endpoints and development iam integration | 2026-10-09 | Directorio de psicólogos |
| safediary-platform | feature/rutines | [`b8789ae`](https://github.com/MindClusterUPC/safediary-platform/commit/b8789ae) | Rutines interface layer implementation | 2026-10-09 | Rutinas |
| safediary-platform | feature/payments | [`31337c1`](https://github.com/MindClusterUPC/safediary-platform/commit/31337c1) | feat(payments): expose REST controllers, ACL facade, and add automated tests | 2026-10-09 | US-020 (planes) |
| safediary-platform | feature/care-scheduling | [`0f6fe75`](https://github.com/MindClusterUPC/safediary-platform/commit/0f6fe75) | feat(care-scheduling): expose REST controllers and development payment simulation | 2026-10-09 | Citas |
| SafeDiary-Android | feature | [`8ea54d4`](https://github.com/MindClusterUPC/SafeDiary-Android/commit/8ea54d4) | feat(assistantai): persist personality and include in prompt request | 2026-10-04 | US-011 |
| SafeDiary-Android | feature | [`5d03796`](https://github.com/MindClusterUPC/SafeDiary-Android/commit/5d03796) | feat(assistantai): show crisis support card with local hotlines in the chat | 2026-10-04 | US-011 |
| SafeDiary-Android | feature | [`800ef71`](https://github.com/MindClusterUPC/SafeDiary-Android/commit/800ef71) | feat: match chat, drawer and navigation to the design | 2026-10-06 | US-011 |
| SafeDiary-Android | feature | [`13f92e6`](https://github.com/MindClusterUPC/SafeDiary-Android/commit/13f92e6) | feat: add offline cache and swipe navigation | 2026-10-06 | US-011 |

**Incrementos logrados:**

- **Landing Page:** hero, funcionalidades, carrusel de pantallas de la app, testimonios, planes (Básico, Terra y Astrum), preguntas frecuentes, equipo y Términos y Condiciones, en español e inglés.
- **Backend:** AssistantAI (chat con Diarito, historial, edición y regeneración de mensajes, evaluación de riesgo y recursos de crisis), Profiles, Rutines, Clinician Directory, Care Scheduling y Payments, desplegados en Render con la versión v0.2.0.
- **Aplicación móvil:** chat con Diarito conectado al backend, personalidades, historial lateral, tarjeta de crisis con la Línea 113, caché offline y navegación por deslizamiento.

#### 4.2.1.5. Testing Suite Evidence for Sprint Review

La suite de pruebas del Sprint 1 combina tres niveles. Las pruebas unitarias usan **JUnit 5** y **Mockito** (repositorios y servicios externos simulados), las de integración levantan el contexto de Spring Boot con **MockMvc** sobre una base H2 en memoria, y las de aceptación se escriben en Gherkin con **Karate**, que llama a la API real en un puerto aleatorio. **JaCoCo** mide la cobertura y un **Jenkinsfile** ejecuta todo en integración continua.

**Resultado de la ejecución (`./mvnw clean verify`, rama `develop`):** 121 pruebas en el backend, 0 fallos, 0 errores; cobertura de líneas de 58,9 %. En la aplicación móvil (`./gradlew testDebugUnitTest`): 19 pruebas, 0 fallos.

| Tipo de prueba | User Story / contexto | Caso / clase | Resultado | Ruta |
|---|---|---|---|---|
| Unit (Mockito) | US-006 · Profiles | `ProfileCommandServiceImplTest` (7), `ProfileQueryServiceImplTest` (6) | 13 passed | [profiles](https://github.com/MindClusterUPC/safediary-platform/tree/develop/src/test/java/com/mindcluster/safediary/profiles) |
| Unit (Mockito) | Rutines | `RoutineCommandServiceImplTest` (7), `RoutineQueryServiceImplTest` (6) | 13 passed | [rutines](https://github.com/MindClusterUPC/safediary-platform/tree/develop/src/test/java/com/mindcluster/safediary/rutines) |
| Unit (Mockito) | US-011 · AssistantAI | `ConversationCommandServiceImplTest` (6), `ConversationQueryServiceImplTest` (5) | 11 passed | [assistantai](https://github.com/MindClusterUPC/safediary-platform/tree/develop/src/test/java/com/mindcluster/safediary/assistantai/application) |
| Unit (dominio) | US-011 · AssistantAI | `ConversationSessionTest`, `RiskPolicyServiceTest`, `RiskAssessmentTest`, `EmotionClassifierServiceTest`, `CognitiveDistortionServiceTest`, `ClinicalSummaryTest`, `ClinicalSummarySynthesizerServiceTest`, assembler | 37 passed | [assistantai/domain](https://github.com/MindClusterUPC/safediary-platform/tree/develop/src/test/java/com/mindcluster/safediary/assistantai/domain) |
| Unit (dominio) | Care Scheduling · Payments | `AppointmentTest`, `BookableSlotCalculatorTest`, `SubscriptionTest`, `SubscriptionCommandServiceTest` | 20 passed | [carescheduling](https://github.com/MindClusterUPC/safediary-platform/tree/develop/src/test/java/com/mindcluster/safediary/carescheduling), [payments](https://github.com/MindClusterUPC/safediary-platform/tree/develop/src/test/java/com/mindcluster/safediary/payments) |
| Integration | Clinician Directory | `DirectoryApiIntegrationTest`, `DevelopmentIamRoleClientTest` | 15 passed | [cliniciandirectory](https://github.com/MindClusterUPC/safediary-platform/tree/develop/src/test/java/com/mindcluster/safediary/cliniciandirectory) |
| Integration | Care Scheduling | `CareSchedulingApiIntegrationTest` | 4 passed | [carescheduling](https://github.com/MindClusterUPC/safediary-platform/tree/develop/src/test/java/com/mindcluster/safediary/carescheduling) |
| Acceptance / BDD (Karate) | US-006 · Profiles | `patients.feature`: registrar paciente, consultar por id y actualizar contacto de emergencia; id inexistente | 2 passed | [patients.feature](https://github.com/MindClusterUPC/safediary-platform/tree/develop/src/test/resources/karate/profiles/patients.feature) |
| Acceptance / BDD (Karate) | Rutines | `daily-routines.feature`: crear, listar por paciente y activar o desactivar; payload inválido | 2 passed | [daily-routines.feature](https://github.com/MindClusterUPC/safediary-platform/tree/develop/src/test/resources/karate/rutines/daily-routines.feature) |
| Acceptance / BDD (Karate) | US-011 · seguridad | `crisis-resources.feature`: líneas de ayuda con la Línea 113 | 1 passed | [crisis-resources.feature](https://github.com/MindClusterUPC/safediary-platform/tree/develop/src/test/resources/karate/assistantai/crisis-resources.feature) |
| Acceptance / BDD (Karate) | Clinician Directory | `clinicians.feature`: búsqueda y psicólogo inexistente | 2 passed | [clinicians.feature](https://github.com/MindClusterUPC/safediary-platform/tree/develop/src/test/resources/karate/cliniciandirectory/clinicians.feature) |
| Unit (móvil) | US-011 · Diarito | `AiConversationAggregateTest` (10), `DiaritoPersonalityTest` (5), `OfflineChatTest` (3) | 18 passed | [app/src/test](https://github.com/MindClusterUPC/SafeDiary-Android/tree/develop/app/src/test) |

**Pipeline de integración continua:** el `Jenkinsfile` del backend define las etapas *Compile*, *Unit Tests* (excluye los runners de Karate), *Acceptance Tests* (Karate), *Coverage* (reporte y umbral de JaCoCo) y *Package*. Publica los reportes de Surefire, el sitio de JaCoCo y el reporte HTML de Karate.

**Criterios de prueba y datos utilizados:** se usan datos ficticios (nombres, correos `@example.com` y teléfonos de prueba) en una base H2 en memoria que se crea en cada ejecución; el proveedor de IA se reemplaza por un doble de prueba, por lo que ninguna prueba llama a servicios externos ni usa datos personales reales. Las historias US-001, US-003, US-015 y US-016 (IAM) y US-008 y US-010 (Diary) aún no tienen endpoints en el backend; sus escenarios de aceptación son los criterios en Gherkin del capítulo 2 y se automatizarán cuando esos contextos se implementen.

#### 4.2.1.6. Execution Evidence for Sprint Review

En el Sprint 1 la aplicación móvil alcanzó el flujo principal del asistente Diarito conectado al backend desplegado en Render. El usuario puede iniciar una conversación desde sugerencias o texto libre, recibir una reflexión no clínica, copiar, editar o regenerar mensajes, consultar y renombrar su historial, elegir la personalidad de Diarito y acceder a la Línea 113 desde la configuración. Las conversaciones se guardan en caché local (Room) para consultarlas sin conexión. Las pestañas Rutines, Home, Psychologist y Scheduling ya forman parte de la navegación inferior, pero sus pantallas se implementarán en los siguientes sprints junto con IAM y Diary.

| Funcionalidad demostrada | Dispositivo / entorno | Resultado | Evidencia |
|---|---|---|---|
| Inicio de Diarito con sugerencias y navegación inferior | Emulador Pixel 10 Pro, Android 17 · APK release 1.0 | Correcto | Captura 1 |
| Conversación con Diarito: respuesta del backend en Render con acciones de copiar, editar y regenerar | Emulador Pixel 10 Pro, Android 17 · APK release 1.0 | Correcto | Captura 2 |
| Historial de conversaciones sincronizado con el backend, con búsqueda y opciones de renombrar y eliminar | Emulador Pixel 10 Pro, Android 17 · APK release 1.0 | Correcto | Captura 3 |
| Configuración: personalidades Sol, Luma, Kai y Nara, idioma y botón de la Línea 113 | Emulador Pixel 10 Pro, Android 17 · APK release 1.0 | Correcto | Captura 4 |

<table>
<tr>
<td align="center"><img src="../assets/images/chap4/app-diarito-inicio.png" width="180"><br>Captura 1. Inicio de Diarito</td>
<td align="center"><img src="../assets/images/chap4/app-diarito-respuesta.png" width="180"><br>Captura 2. Respuesta de Diarito</td>
<td align="center"><img src="../assets/images/chap4/app-historial.png" width="180"><br>Captura 3. Historial</td>
<td align="center"><img src="../assets/images/chap4/app-configuracion.png" width="180"><br>Captura 4. Configuración</td>
</tr>
</table>

#### 4.2.1.7. Services Documentation Evidence for Sprint Review

Los servicios del backend se documentan con OpenAPI (springdoc). La documentación interactiva está publicada en [Swagger UI](https://safediary-platform.onrender.com/swagger-ui/index.html) y cada bounded context describe sus endpoints en la carpeta `docs/` del repositorio [safediary-platform](https://github.com/MindClusterUPC/safediary-platform).

| Servicio | Método | Ruta | Parámetros | Response esperado | Estado |
|---|---|---|---|---|---|
| Assistant Chat | POST | `/api/v1/assistant/chat` | body: mensaje, `conversationId` opcional, idioma y personalidad | 200: respuesta de Diarito, nivel de riesgo y recursos de crisis | Desplegado |
| Assistant Chat | GET | `/api/v1/assistant/conversations` | — | 200: conversaciones de la cuenta, más recientes primero | Desplegado |
| Assistant Chat | GET / PATCH / DELETE | `/api/v1/assistant/conversations/{conversationId}` | path: `conversationId`; body PATCH: título | 200: conversación con mensajes / renombrada / eliminada | Desplegado |
| Assistant Chat | PUT | `/api/v1/assistant/conversations/{conversationId}/messages/{messageId}` | body: nuevo contenido | 200: mensaje editado y diálogo regenerado | Desplegado |
| Assistant Chat | POST | `/api/v1/assistant/conversations/{conversationId}/regenerate` | path: `conversationId` | 200: nueva respuesta de Diarito | Desplegado |
| Conversation Sessions | POST / GET | `/api/v1/conversation-sessions`, `/active`, `/{sessionId}` | cuenta y `sessionId` | 200: sesión de conversación | Desplegado |
| Crisis Alerts | GET | `/api/v1/crisis-resources` | — | 200: líneas de ayuda (Línea 113, SAMU 106) | Desplegado |
| Clinical Summaries | POST / GET | `/api/v1/clinical-summaries` | cuenta y semana | 200: resumen emocional semanal | Desplegado |
| Profiles | POST / GET | `/api/v1/patients`, `/api/v1/patients/{id}` | body: datos del paciente | 201 / 200: perfil del paciente | Desplegado |
| Profiles | PUT | `/api/v1/patients/{id}/emergency-contact` | body: contacto de apoyo | 200: contacto actualizado | Desplegado |
| Rutines | POST / GET / PUT / PATCH | `/api/v1/daily-routines`, `/patient/{patientId}`, `/{id}/toggle-active` | body: rutina y recordatorio | 201 / 200: rutina | Desplegado |
| Clinician Directory | GET | `/api/v1/clinicians/{id}`, `/{id}/reviews`, `/{id}/rating` | path: `id` | 200: ficha, reseñas y calificación | Desplegado |
| Care Scheduling | GET / POST | `/api/v1/schedule/clinicians/{clinicianId}/slots`, `/proposals`, `/proposals/{appointmentId}/acceptance` | horario propuesto | 200: horarios libres / reserva temporal | Desplegado |
| Payments | POST / GET | `/api/v1/payments/subscriptions/checkout`, `/current`, `/cancel` | body: plan (Terra o Astrum) | 200: sesión de pago y suscripción vigente | Desplegado |

**Interacción con la documentación desplegada (datos de muestra):**

Las siguientes capturas muestran la ejecución de endpoints desde Swagger UI sobre el backend en Render (v0.2.1), usando datos ficticios.

1. **`GET /api/v1/crisis-resources`:** sin parámetros. Responde `200` con las líneas de ayuda que la app muestra ante un riesgo alto: Línea 113 (opción 5) y SAMU 106.

![GET crisis-resources en Swagger](../assets/images/chap4/swagger-crisis-resources.png)

2. **`POST /api/v1/daily-routines`:** el body indica el paciente, el título de la rutina, los días de la semana y si se activan los recordatorios. Responde `201` con la rutina creada, su id y el estado de notificación `ENABLED`.

![POST daily-routines en Swagger](../assets/images/chap4/swagger-daily-routines-post.png)

3. **`GET /api/v1/patients/{id}`:** con el parámetro de ruta `id = 1`. Responde `200` con el perfil del paciente y su contacto de apoyo.

![GET patients por id en Swagger](../assets/images/chap4/swagger-patients-get.png)

#### 4.2.1.8. Software Deployment Evidence for Sprint Review

La configuración de cada despliegue se describe en la sección 4.1.4. La Landing Page se publica en GitHub Pages desde `main`; el backend se despliega en Render como servicio Docker desde `main`. La versión v0.1.0 (5 de octubre) publicó AssistantAI y la versión v0.2.0 (9 de octubre) integró Profiles, Rutines, Clinician Directory, Care Scheduling y Payments, de modo que los endpoints del sprint están disponibles en Swagger. La versión v0.2.1 corrigió la creación de los schemas de cada contexto en PostgreSQL; la aplicación móvil se prueba como APK en emuladores y dispositivos Android apuntando al backend de Render.

| Producto | Plataforma | URL / versión | Fecha | Evidencia |
|---|---|---|---|---|
| Landing Page | GitHub Pages | [https://mindclusterupc.github.io/SafeDiary_Landing_Page/](https://mindclusterupc.github.io/SafeDiary_Landing_Page/index.html) | 2026-10-08 | ![Landing-Page](../assets/images/chap4/evidence-landing.png) |
| Backend | Render (Docker) | [Swagger UI](https://safediary-platform.onrender.com/swagger-ui/index.html) · v0.2.0 | 2026-10-09 | ![Swagger del backend en Render](../assets/images/chap4/evidence-backend-swagger.png) |
| Mobile | Emulador y dispositivo Android | APK release 1.0 | 2026-10-06 | Build firmado apuntando a Render |

**Despliegue del backend en Render:** el servicio `safediary-platform` (Docker, rama `main`) está en estado *Live* con el commit `da151c7`, correspondiente al merge de la versión v0.2.0.

![Despliegue v0.2.0 del backend en Render](../assets/images/chap4/evidence-backend-render.png)

#### 4.2.1.9. Team Collaboration Insights during Sprint

Durante el desarrollo del Sprint 1, el equipo implementó una dinámica de trabajo colaborativa, transparente y continua a través de los repositorios que conforman la solución en la organización de GitHub. La asignación y avance de actividades se gestionó de forma sincronizada mediante el tablero del sprint, manteniendo una correspondencia directa entre los ítems priorizados y los incrementos de software desarrollados para la Landing Page, la aplicación móvil y la plataforma de servicios backend.

Para asegurar la calidad y estabilidad de la base de código, se adoptó el flujo de trabajo GitFlow, organizando el desarrollo en ramas por funcionalidad (*feature branches*). Cada componente o bounded context fue abordado de forma modular, permitiendo el avance simultáneo de los diferentes módulos del sistema sin generar bloqueos mutuos. La integración hacia las ramas compartidas se realizó mediante *Pull Requests* y revisiones entre pares (*code reviews*), verificando la consistencia arquitectural, el cumplimiento de pruebas automatizadas y el seguimiento de estándares de codificación y *Conventional Commits*.

##### Resumen de Actividad y Flujo de Integración (Pulse)

El seguimiento de actividad refleja un ciclo de desarrollo activo y coordinado a lo largo del periodo del sprint. La gestión de ramas y solicitudes de extracción permitió incorporar los cambios validados de manera progresiva, asegurando que las entregas funcionales y configuraciones de despliegue se consolidaran de forma continua y ordenada.

![Resumen de actividad y commits durante el Sprint](../assets/images/insights/committers.png)

##### Distribución de Contribuciones en el Repositorio (Contributions)

Las métricas de contribución evidencian una participación distribuida y complementaria a lo largo del sprint, con aportes continuos enfocados en la implementación de nuevas funcionalidades, la refactorización arquitectural y la estabilización de los componentes previo al cierre del ciclo. Las curvas de adición y ajuste de código reflejan el esfuerzo conjunto en la construcción de los servicios de backend, las interfaces de usuario y la documentación técnica, garantizando una propiedad colectiva del código y el cumplimiento integral de los objetivos del sprint.

![Distribución de contribuciones durante el Sprint](../assets/images/insights/contributions.png)


---


### 4.2.2. Sprint 2

#### 4.2.2.1. Sprint Planning 2

| Campo | Valor |
|---|---|
| Sprint | Sprint 2 |
| Fecha | 2026-10-10 |
| Hora | 18:00 |
| Ubicación | Virtual - Discord |
| Preparado por | Juan Wang |
| Asistentes | Marcelo Cuadros, Andres Torres, Juan Wang, Santiago Vargas, Kamil Diaz |
| Sprint Goal | **Nuestro foco está en** implementar el Bounded Context de **Diary** (Diario Personal en Markdown con auto-guardado debounced y persistencia Room SQLite offline-first sincronizada con REST), la alternancia visual e interactiva Diarito/Diario con selector superior estilo Grok, la visualización en galería de fotos de dos columnas con tarjetas cuadradas, la gestión de perfiles clínicos y contacto de emergencia, y la navegación horizontal fluida por pestañas. <br><br> **Creemos que esto habilitará** una experiencia clínica y reflexiva completa para el paciente, permitiéndole alternar instantáneamente entre el diálogo socrático guiado por IA y la redacción íntima y estructurada de sus notas sin riesgo de pérdida de datos. <br><br> **Esto se confirmará cuando** las pruebas unitarias y de integración de la aplicación móvil y del backend alcancen el 100% de éxito, los endpoints de `/api/v1/diary-entries` persistan y sincronicen notas en PostgreSQL y SQLite Room, y el build de Android se ejecute fluidamente en dispositivos reales y emuladores. |
| Velocity | 43 |
| Story Points incluidos | 62 |

##### Ampliación del alcance con la aplicación profesional

Para la entrega AV2 se incorpora **SafeDiary Clinical**, la aplicación para psicólogos desarrollada en Flutter y Dart en [SafeDiary_Flutter](https://github.com/MindClusterUPC/SafeDiary_Flutter/tree/develop). Los commits del 9 al 12 de noviembre complementan los avances del cliente Android del paciente y del backend ya registrados. El objetivo de esta ampliación es permitir al profesional gestionar disponibilidad, solicitudes, conversaciones y citas desde una aplicación propia, conectada a los mismos datos de `safediary-platform`.

El alcance incluye los destinos **Agenda, Pacientes y Pagos**, además de autenticación profesional, ficha y verificación, propuestas de horario, acceso autorizado a la sesión y consulta del resumen compartido. La aceptación de la propuesta y el pago de la cita corresponden al paciente. El diario permanece privado y el resumen requiere consentimiento vigente.

Los **62 Story Points** del backlog del paciente y del backend se mantienen como referencia de la planificación registrada. Los incrementos Flutter se registran por separado a continuación, sin asignarles estimaciones retrospectivas ni declarar completadas historias que también requieren trabajo en otros clientes o servicios.

#### 4.2.2.2. Aspect Leaders and Collaborators

| Team Member (Last Name, First Name) | GitHub Username | IAM Leader (L) / Collaborator (C) | Profile Leader (L) / Collaborator (C) | Diary Leader (L) / Collaborator (C) | AssistantAI Leader (L) / Collaborator (C) | Clinician Directory Leader (L) / Collaborator (C) | Care Scheduling Leader (L) / Collaborator (C) | Payment and Payouts Leader (L) / Collaborator (C) | Rutines Leader (L) / Collaborator (C) |
|---|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Cuadros Villanueva, Marcelo Fabio | Marcelo-alt-lab | C | L | C | C | C | C | L | C |
| Diaz Martinez, Alexther Kamil | kamil-tron | C | C | C | C | L | C | C | C |
| Torres Lavandera, Andres Rodrigo | AndresTorres202312557 | L | C | C | C | C | L | C | C |
| Vargas Alarcon, Santiago Enrique | SanVargasAl | C | C | C | C | C | C | C | L |
| Wang Chen, Juan Sung Jau | jwd3t | C | C | L | L | C | C | C | C |

La implementación del cliente profesional Flutter estuvo a cargo de **Diaz Martinez, Alexther Kamil (`kamil-tron`)**, según los commits del repositorio. Esta contribución conecta las interfaces de agenda, pacientes y cobros con los contratos de Care Scheduling, Clinician Directory, IAM y Payments del backend compartido.

#### 4.2.2.3. Sprint Backlog 2

El Sprint Backlog 2 toma del Product Backlog las historias que cierran el primer ciclo de valor del paciente: crear su cuenta, escribir en su diario, conversar con Diarito, encontrar a un psicólogo, coordinar y reservar una cita, y seguir sus rutinas de autocuidado. Se comprometieron **62 Story Points**; cada historia se descompuso en Engineering Tasks de 4 a 8 horas, trazadas en Trello por los estados `To Do`, `In Process`, `To Review` y `Done`.

**URL del tablero:** [Sprint Backlog 2 en Trello](https://trello.com/b/mN57scXQ/mindcluster-sprint-2)

##### Tabla de User Stories del Sprint 2

Los identificadores y títulos corresponden al Product Backlog (sección 2.4.3). La columna *Estado* indica lo que quedó verificado en el código y en las pruebas al cierre del sprint.

| User Story ID | Título | Épica | Story Points | Alcance entregado en el Sprint 2 | Estado |
|---|---|---|---:|---|---|
| US-001 | Registro de cuenta | EP-01 | 3 | Registro e inicio de sesión contra IAM con token JWT; cada sesión queda aislada por cuenta, sin datos de otro usuario. | Done |
| US-006 | Edición del perfil personal | EP-01 | 2 | Edición de nombre, teléfono, foto de perfil, contacto de emergencia y cambio de correo con verificación de contraseña. | Done |
| US-008 | Registro de entrada de diario | EP-02 | 3 | Editor de diario con formato visual (título, negrita, cursiva, destacar y lista), preguntas guía, auto-guardado y galería de notas, offline-first con sincronización. | Done |
| US-010 | Registro rápido del estado emocional | EP-02 | 3 | Selector de ánimo en la pantalla de inicio. La persistencia del registro en el backend queda para el Sprint 3. | Parcial |
| US-011 | Reflexión guiada por voz con IA | EP-02 | 8 | Conversación reflexiva por texto con Diarito, varias sesiones e historial por cuenta. La entrada por voz queda para el Sprint 3. | Parcial |
| US-013 | Acceso inmediato a ayuda de crisis | EP-02 | 5 | Detección de señales de riesgo en la conversación y ofrecimiento de líneas de ayuda dentro del chat. | Done |
| US-002 | Búsqueda y consulta de psicólogos verificados | EP-04 | 5 | Directorio de psicólogos cargado desde la API, ficha profesional y calificación. | Done |
| US-048 | Solicitud de contacto y chat de coordinación | EP-06 | 8 | Solicitud de contacto al psicólogo y chat de coordinación con mensajes persistidos. | Done |
| US-043 | Gestión de solicitudes y agenda profesional | EP-06 | 5 | Agenda del psicólogo y decisión sobre las solicitudes recibidas. | Done |
| US-049 | Aceptación del horario propuesto | EP-06 | 3 | Propuesta de horario por el psicólogo y aceptación por el paciente. | Done |
| US-014 | Reserva temporal del horario acordado | EP-06 | 5 | Consulta de horarios disponibles y reserva de la cita acordada. | Done |
| US-037 | Pago seguro de una sesión | EP-07 | 8 | Cobro con Stripe Connect (destination charges y webhooks) en el backend, historial de pagos y métodos guardados en la app. El checkout dentro de la app queda para el Sprint 3. | Parcial |
| US-007 | Gestión de rutinas de autocuidado | EP-02 | 2 | Creación, edición, eliminación y marcado diario de rutinas, sincronizadas con el backend. | Done |
| US-030 | Ejercicios rápidos de regulación | EP-02 | 2 | Ejercicios SOS guiados paso a paso, con avance y cierre registrados. | Done |

De los 62 Story Points comprometidos, **43 quedaron en Done** y 19 en estado parcial (US-010, US-011 y US-037), que pasan al Sprint 3 con el alcance restante descrito. La historia US-015 *Desbloqueo biométrico* no se inició en este sprint: el perfil ya guarda la preferencia de bloqueo, pero falta la integración con `BiometricPrompt`, por lo que se replanifica para el Sprint 3.

##### Descomposición de Historias de Usuario en Engineering Tasks (Rango 4 a 8 horas)

| Task ID | User Story | Descripción de la Tarea de Ingeniería | Estimación (Horas) | Responsable | Estado |
|---|---|---|:---:|---|---|
| T-001-01 | US-001 | Modelar el dominio IAM (cuentas, consentimientos, auditoría) y sus servicios CQRS | 8h | Andres Torres | Done |
| T-001-02 | US-001 | Configurar seguridad JWT, cifrado BCrypt y controladores REST de IAM con pruebas de integración | 8h | Andres Torres | Done |
| T-001-03 | US-001 | Implementar el flujo de inicio de sesión y registro en Android con gestión de sesión | 6h | Marcelo Cuadros | Done |
| T-001-04 | US-001 | Restringir cada endpoint a la cuenta autenticada (403 entre cuentas) y aislar los datos locales por cuenta | 8h | Juan Wang | Done |
| T-001-05 | US-001 | Forzar registro como paciente y recuperar sesiones inválidas en la app | 4h | Kamil Diaz | Done |
| T-006-01 | US-006 | Exponer endpoints de actualización de perfil, contacto de emergencia y cambio de correo | 5h | Marcelo Cuadros | Done |
| T-006-02 | US-006 | Desarrollar la gestión de perfil en Android con confirmación y retroalimentación | 6h | Marcelo Cuadros | Done |
| T-006-03 | US-006 | Persistir la foto de perfil y compartir el avatar entre pantallas | 5h | Kamil Diaz | Done |
| T-008-01 | US-008 | Modelar el agregado DiaryEntry, comandos, queries y persistencia JPA en el backend | 6h | Juan Wang | Done |
| T-008-02 | US-008 | Implementar Room, Retrofit y el repositorio offline-first del diario en Android | 6h | Juan Wang | Done |
| T-008-03 | US-008 | Construir el editor de diario con formato visual, preguntas guía y auto-guardado | 8h | Juan Wang | Done |
| T-008-04 | US-008 | Diseñar la galería de notas en dos columnas con borrado confirmado | 5h | Juan Wang | Done |
| T-010-01 | US-010 | Integrar el selector de estado de ánimo en la pantalla de inicio | 4h | Kamil Diaz | Done |
| T-011-01 | US-011 | Persistir varias conversaciones con Diarito por cuenta y mostrarlas en el menú lateral | 6h | Juan Wang | Done |
| T-011-02 | US-011 | Aislar el historial heredado de conversaciones compartidas | 4h | Kamil Diaz | Done |
| T-013-01 | US-013 | Evaluar señales de riesgo en el backend y ofrecer líneas de ayuda en el chat | 6h | Juan Wang | Done |
| T-002-01 | US-002 | Construir las vistas del directorio y de la ficha profesional | 6h | Kamil Diaz | Done |
| T-002-02 | US-002 | Cargar los psicólogos desde la API de Clinician Directory | 5h | Andres Torres | Done |
| T-048-01 | US-048 | Implementar las vistas de solicitud de contacto y chat de coordinación | 6h | Kamil Diaz | Done |
| T-048-02 | US-048 | Conectar Care Scheduling con IAM para identidad y consentimiento | 6h | Andres Torres | Done |
| T-014-01 | US-014 | Conectar agenda, horarios disponibles y propuestas con el backend | 8h | Andres Torres | Done |
| T-014-02 | US-014 | Agregar horarios flexibles y la confirmación local de la reserva | 6h | Kamil Diaz | Done |
| T-037-01 | US-037 | Implementar Stripe Connect con destination charges y webhooks | 8h | Marcelo Cuadros | Done |
| T-037-02 | US-037 | Exponer y consumir historial de pagos y métodos guardados | 6h | Marcelo Cuadros | Done |
| T-007-01 | US-007 | Conectar las rutinas de la app con el backend de Rutines | 6h | Santiago Vargas | Done |
| T-007-02 | US-007 | Persistir la edición de horarios y el progreso diario de las rutinas | 6h | Kamil Diaz | Done |
| T-030-01 | US-030 | Integrar los ejercicios SOS guiados con el backend | 5h | Santiago Vargas | Done |
| T-TEST-01 | Transversal | Autenticar las pruebas de aceptación Karate con token IAM y agregar escenarios de aislamiento | 5h | Juan Wang | Done |

##### Incrementos del cliente profesional Flutter

Estos incrementos documentan el trabajo realizado en el cliente profesional y su relación con las historias del Product Backlog. El estado corresponde al alcance Flutter descrito, no al cierre completo de cada historia entre todos los componentes de la solución.

| Incremento | Historias relacionadas | Alcance implementado en Flutter | Responsable | Estado del alcance |
|---|---|---|---|---|
| FL-01 | US-001, US-036, US-041 | Acceso y registro con rol `PSYCHOLOGIST`, sesión segura, edición de ficha y tarifa, consulta y solicitud de verificación, publicación y ocultación del perfil. | Kamil Diaz | Implementado; la aprobación de credenciales corresponde al personal autorizado. |
| FL-02 | US-043 | Calendario semanal, selección de fecha, consulta de citas y edición de disponibilidad semanal con confirmación de reemplazo. | Kamil Diaz | Implementado en el cliente profesional. |
| FL-03 | US-043, US-048 | Solicitudes de contacto, aceptación o rechazo, filtros de pacientes, chat de coordinación y envío de propuestas con horarios del servidor. | Kamil Diaz | Implementado; aceptación del horario y pago desde el paciente. |
| FL-04 | US-038, US-044, US-050 | Detalle de cita, cancelación, consulta del estado de sesión, apertura de videollamada autorizada y cierre operativo. | Kamil Diaz | Interfaces implementadas; el servidor valida estado y ventana de acceso. |
| FL-05 | US-045, US-046 | Consulta a demanda del resumen autorizado y su alcance, sin descargar el diario ni conservar el resumen en disco. | Kamil Diaz | Implementado con consentimiento vigente validado por el backend. |
| FL-06 | US-047, US-052 | Consulta del estado de Stripe Connect, apertura del onboarding y edición de la tarifa de la ficha. | Kamil Diaz | Parcial: no incluye saldo, historial de ingresos ni solicitudes de retiro. |

#### 4.2.2.4. Development Evidence for Sprint Review

En el backend y el cliente Android del paciente, cada historia se trabajó en su propia rama `feature/*` o `fix/*` y se integró a `develop` con `--no-ff`, siguiendo Conventional Commits. La tabla resume los commits principales de cada integrante. Los commits del cliente profesional Flutter se presentan en una tabla independiente.

| Repositorio | Commit | Mensaje de Commit | Autor | Fecha | User Story |
|---|---|---|---|---|---|
| safediary-platform | [`223937c`](https://github.com/MindClusterUPC/safediary-platform/commit/223937c) | feat(iam): implement jwt security, bcrypt hashing, federated sign-in and jpa persistence | Andres Torres | 2026-10-12 | US-001 |
| safediary-platform | [`b77e47a`](https://github.com/MindClusterUPC/safediary-platform/commit/b77e47a) | test(iam): add domain and api integration tests | Andres Torres | 2026-10-12 | US-001 |
| safediary-platform | [`a931dfa`](https://github.com/MindClusterUPC/safediary-platform/commit/a931dfa) | feat(care-scheduling): use IAM for identity and consent | Andres Torres | 2026-11-08 | US-048, US-014 |
| safediary-platform | [`0b39904`](https://github.com/MindClusterUPC/safediary-platform/commit/0b39904) | feat(profiles): link IAM account registration and project Payments subscription status in Patient profile | Marcelo Cuadros | 2026-10-28 | US-001, US-006 |
| safediary-platform | [`68fa740`](https://github.com/MindClusterUPC/safediary-platform/commit/68fa740) | feat(payments): implement Stripe Connect marketplace, destination charges, dual webhook secrets and event deserialization | Marcelo Cuadros | 2026-10-31 | US-037 |
| safediary-platform | [`182a3d3`](https://github.com/MindClusterUPC/safediary-platform/commit/182a3d3) | feat(profiles): add update profile, emergency contact deletion and email change with password verification | Marcelo Cuadros | 2026-11-04 | US-006 |
| safediary-platform | [`00b57c9`](https://github.com/MindClusterUPC/safediary-platform/commit/00b57c9) | feat(payments): add patient transaction history and saved payment methods query endpoints | Marcelo Cuadros | 2026-11-04 | US-037 |
| safediary-platform | [`612000e`](https://github.com/MindClusterUPC/safediary-platform/commit/612000e) | feat(diary): implement markdown diary domain aggregate, commands, queries, and repository port | Juan Wang | 2026-11-06 | US-008 |
| safediary-platform | [`980a5ef`](https://github.com/MindClusterUPC/safediary-platform/commit/980a5ef) | fix(security): scope assistant, profiles, rutines and diary endpoints to the signed-in account | Juan Wang | 2026-11-08 | US-001 |
| safediary-platform | [`8cf45fa`](https://github.com/MindClusterUPC/safediary-platform/commit/8cf45fa) | fix(security): scope patient subscriptions, payment history and methods to the signed-in account | Juan Wang | 2026-11-08 | US-001, US-037 |
| safediary-platform | [`dce4020`](https://github.com/MindClusterUPC/safediary-platform/commit/dce4020) | fix(assistant): quarantine legacy shared conversation history | Kamil Diaz | 2026-11-09 | US-011 |
| safediary-platform | [`fe3c2d4`](https://github.com/MindClusterUPC/safediary-platform/commit/fe3c2d4) | feat(routines): persist editable schedules and daily completion | Kamil Diaz | 2026-11-09 | US-007 |
| SafeDiary-Android | [`874b6ee`](https://github.com/MindClusterUPC/SafeDiary-Android/commit/874b6ee) | feat(iam): implement minimal authentication flow and session management | Marcelo Cuadros | 2026-11-04 | US-001 |
| SafeDiary-Android | [`e3a4e4c`](https://github.com/MindClusterUPC/SafeDiary-Android/commit/e3a4e4c) | feat(profiles): implement patient profile management, emergency contact and email update with master password | Marcelo Cuadros | 2026-11-04 | US-006 |
| SafeDiary-Android | [`470a613`](https://github.com/MindClusterUPC/SafeDiary-Android/commit/470a613) | feat(payments): implement patient payments history and saved payment methods bounded context | Marcelo Cuadros | 2026-11-04 | US-037 |
| SafeDiary-Android | [`b7e7c69`](https://github.com/MindClusterUPC/SafeDiary-Android/commit/b7e7c69) | feat(home): add mood check-in and patient screen previews | Kamil Diaz | 2026-11-04 | US-010 |
| SafeDiary-Android | [`a51decd`](https://github.com/MindClusterUPC/SafeDiary-Android/commit/a51decd) | feat(psychologist): add local directory and professional profiles | Kamil Diaz | 2026-11-04 | US-002 |
| SafeDiary-Android | [`2936483`](https://github.com/MindClusterUPC/SafeDiary-Android/commit/2936483) | feat(scheduling): add local appointment and coordination flows | Kamil Diaz | 2026-11-04 | US-048, US-049 |
| SafeDiary-Android | [`ad9b491`](https://github.com/MindClusterUPC/SafeDiary-Android/commit/ad9b491) | feat(rutines): connection to backend | Santiago Vargas | 2026-11-05 | US-007, US-030 |
| SafeDiary-Android | [`c122190`](https://github.com/MindClusterUPC/SafeDiary-Android/commit/c122190) | feat(rutines): testing connection to backend | Santiago Vargas | 2026-11-07 | US-007, US-030 |
| SafeDiary-Android | [`887bbd4`](https://github.com/MindClusterUPC/SafeDiary-Android/commit/887bbd4) | feat(diary): add domain model, Room persistence, Retrofit gateway, and aggregate unit tests | Juan Wang | 2026-11-06 | US-008 |
| SafeDiary-Android | [`4b04814`](https://github.com/MindClusterUPC/SafeDiary-Android/commit/4b04814) | feat(professionals): load clinicians from the directory API | Andres Torres | 2026-11-08 | US-002 |
| SafeDiary-Android | [`1da4e9a`](https://github.com/MindClusterUPC/SafeDiary-Android/commit/1da4e9a) | feat(scheduling): connect care scheduling to the backend | Andres Torres | 2026-11-08 | US-014, US-043, US-049 |
| SafeDiary-Android | [`fc9f6b0`](https://github.com/MindClusterUPC/SafeDiary-Android/commit/fc9f6b0) | fix(iam): never fall back to another account and isolate local data per account | Juan Wang | 2026-11-08 | US-001 |
| SafeDiary-Android | [`155e98a`](https://github.com/MindClusterUPC/SafeDiary-Android/commit/155e98a) | feat(diary): journal-friendly editor with visual formatting and writing prompts | Juan Wang | 2026-11-08 | US-008 |
| SafeDiary-Android | [`c7206f3`](https://github.com/MindClusterUPC/SafeDiary-Android/commit/c7206f3) | feat(routines): support persistent editing deletion and daily progress | Kamil Diaz | 2026-11-09 | US-007 |
| SafeDiary-Android | [`b979941`](https://github.com/MindClusterUPC/SafeDiary-Android/commit/b979941) | feat(profile): persist account photos and share avatars across screens | Kamil Diaz | 2026-11-09 | US-006 |

##### Evidencia de desarrollo de SafeDiary Clinical

Repositorio: [MindClusterUPC/SafeDiary_Flutter](https://github.com/MindClusterUPC/SafeDiary_Flutter), rama `develop`. La siguiente tabla registra commits existentes del cliente profesional, cuyo autor es `kamil-tron`.

| Commit | Mensaje de commit | Fecha | Incremento documentado |
|---|---|---|---|
| [`201f898`](https://github.com/MindClusterUPC/SafeDiary_Flutter/commit/201f898) | feat(app): bootstrap the Flutter psychologist application | 2026-11-09 | Inicio del cliente profesional con autenticación, agenda, pacientes, chat, perfil y cobros. |
| [`4394b3f`](https://github.com/MindClusterUPC/SafeDiary_Flutter/commit/4394b3f) | refactor(shared): centralize session, profile, and UI foundations | 2026-11-09 | Sesión, ficha profesional, cliente HTTP y componentes compartidos. |
| [`037fa0d`](https://github.com/MindClusterUPC/SafeDiary_Flutter/commit/037fa0d) | refactor(agenda): isolate scheduling models, repository, and views | 2026-11-09 | Módulo de agenda, disponibilidad, propuestas y atención. |
| [`e749bca`](https://github.com/MindClusterUPC/SafeDiary_Flutter/commit/e749bca) | refactor(patients): isolate contact requests and coordination chat | 2026-11-09 | Módulo de solicitudes, pacientes y conversaciones. |
| [`48c3a21`](https://github.com/MindClusterUPC/SafeDiary_Flutter/commit/48c3a21) | refactor(payments): isolate connected accounts and payout views | 2026-11-09 | Módulo de estado de cuenta conectada y configuración de cobros; no acredita retiros implementados. |
| [`978850b`](https://github.com/MindClusterUPC/SafeDiary_Flutter/commit/978850b) | test(architecture): verify context isolation and document module boundaries | 2026-11-09 | Pruebas de separación por contexto y documentación de contratos. |
| [`918940b`](https://github.com/MindClusterUPC/SafeDiary_Flutter/commit/918940b) | fix(chat): keep schedule actions docked above the composer | 2026-11-12 | Acciones de coordinación visibles sobre el campo de mensaje, también con el teclado abierto. |

La estructura del cliente separa `agenda`, `patients` y `payments` en modelos y contratos de dominio, adaptadores REST y presentación con modelos de vista. `shared` contiene identidad, perfil, almacenamiento seguro de sesión y UI; `app` compone los módulos. Las dependencias y los límites se describen en [BOUNDED_CONTEXTS.md](https://github.com/MindClusterUPC/SafeDiary_Flutter/blob/develop/docs/BOUNDED_CONTEXTS.md).

#### 4.2.2.5. Testing Suite Evidence for Sprint Review

Al cierre del sprint, ambas suites se ejecutan sin fallos sobre la rama `develop`.

- **Backend** (`./mvnw verify`): **158 pruebas** entre unitarias (JUnit 5 y Mockito), de integración (Spring Boot Test) y de aceptación (Karate), con **64,3 % de cobertura de líneas** medida con JaCoCo. Las pruebas Karate se autentican con un token IAM real y agregan escenarios que comprueban que una cuenta no puede leer los datos de otra (respuesta 403).
- **Aplicación móvil** (`./gradlew testDebugUnitTest`): **58 pruebas unitarias** con JUnit 4, todas aprobadas.

| Componente | Tipo de Prueba | Clase / Suite de Pruebas | Casos | Resultado |
|---|---|---|:---:|:---:|
| Mobile · Diary | Unitaria (formato del editor) | `DiaryMarkupTest` | 9 | Aprobado |
| Mobile · Diary | Unitaria (agregado) | `DiaryEntryAggregateTest` | 4 | Aprobado |
| Mobile · AssistantAI | Unitaria (sesión y personalidad) | `AiConversationAggregateTest`, `DiaritoPersonalityTest`, `OfflineChatTest` | 18 | Aprobado |
| Mobile · IAM | Unitaria (sesión y aislamiento) | `AuthenticationSessionTest`, `AccountBoundaryTest` | 12 | Aprobado |
| Mobile · Patient | Unitaria (rutinas y vistas) | `PatientPreviewTest`, `RoutineManagementTest` | 14 | Aprobado |
| Backend · IAM | Dominio e integración | `AccountTest`, `ConsentTest`, `IamApiIntegrationTest` | 15 | Aprobado |
| Backend · AssistantAI | Unitaria, integración y Karate | `ConversationSessionTest`, `RiskPolicyServiceTest`, `ChatAccountIsolationIntegrationTest`, `AssistantAiKarateTest` y otras | 51 | Aprobado |
| Backend · Clinician Directory | Integración y Karate | `DirectoryApiIntegrationTest`, `ClinicianDirectoryKarateTest` | 15 | Aprobado |
| Backend · Care Scheduling | Dominio e integración | `AppointmentTest`, `BookableSlotCalculatorTest`, `CareSchedulingApiIntegrationTest`, `IamContextClientTest` | 17 | Aprobado |
| Backend · Profiles | Unitaria y Karate | `ProfileCommandServiceImplTest`, `ProfileQueryServiceImplTest`, `ProfilesKarateTest` | 17 | Aprobado |
| Backend · Rutines | Unitaria, integración y Karate | `RoutineCommandServiceImplTest`, `RoutineQueryServiceImplTest`, `RoutineAccountIsolationIntegrationTest`, `RoutinesKarateTest` | 19 | Aprobado |
| Backend · Payments | Dominio y unitaria | `SubscriptionTest`, `SubscriptionCommandServiceTest`, `MarketplaceConnectPaymentsTest` | 16 | Aprobado |

##### Verificación automatizada del cliente Flutter

El **13/11/2026** se ejecutó `flutter test --reporter expanded` sobre el cliente profesional en el commit `918940b`. El resultado fue **15 pruebas aprobadas**, con el mensaje `All tests passed!`.

| Suite | Casos aprobados | Comportamiento verificado |
|---|:---:|---|
| [api_and_session_test.dart](https://github.com/MindClusterUPC/SafeDiary_Flutter/blob/918940b/test/api_and_session_test.dart) | 8 | Hora de Lima, rol profesional, token Bearer, contratos de propuestas y disponibilidad, respuestas de sesiones anteriores, limpieza por 401 y ventana de acceso a la cita. |
| [bounded_contexts_test.dart](https://github.com/MindClusterUPC/SafeDiary_Flutter/blob/918940b/test/bounded_contexts_test.dart) | 4 | Aislamiento de módulos, actualización independiente ante errores, limpieza al salir y descarte de resultados de fechas anteriores. |
| [clinical_ui_test.dart](https://github.com/MindClusterUPC/SafeDiary_Flutter/blob/918940b/test/clinical_ui_test.dart) | 3 | Navegación en teléfono pequeño, acceso y registro con texto ampliado y acciones del chat visibles con y sin teclado. |
| **Total** | **15** | **Todas aprobadas.** |

Las pruebas anteriores usan datos de prueba y un cliente HTTP simulado; no acreditan cobros reales ni una sesión de videollamada completa. El repositorio también contiene [clinical_app_test.dart](https://github.com/MindClusterUPC/SafeDiary_Flutter/blob/develop/integration_test/clinical_app_test.dart), una prueba de navegación contra el backend para acceso, agenda, pacientes, chat, pagos y perfil. Las capturas conservadas de ese recorrido se presentan en la siguiente sección; esta actualización no declara una nueva ejecución de esa prueba de integración.

#### 4.2.2.6. Execution Evidence for Sprint Review

La aplicación muestra el recorrido principal del paciente conectado al backend:

1. **Cuenta propia y aislada.** El paciente se registra o inicia sesión con IAM. Cada cuenta ve solo su perfil, su diario y sus conversaciones; si en el mismo dispositivo inicia sesión otra persona, los datos locales anteriores se eliminan antes de mostrar nada.
2. **Diario con formato visual.** El editor no muestra símbolos técnicos: el paciente elige *Título*, *Negrita*, *Cursiva*, *Destacar* o *Lista* y ve el texto ya formateado mientras escribe. Con la página en blanco aparecen preguntas guía como "¿Qué pasó hoy?" o "Algo que agradezco". Las notas se guardan solas y se listan en una galería de dos columnas.
3. **Diarito.** El paciente conversa por texto con el asistente, abre varias sesiones desde el menú lateral y, ante señales de riesgo, recibe las líneas de ayuda.
4. **Psicólogos y citas.** El paciente consulta el directorio, abre la ficha de un psicólogo, envía una solicitud de contacto, conversa en el chat de coordinación, acepta el horario propuesto y reserva la cita.
5. **Autocuidado.** El paciente crea y edita rutinas, marca su avance diario y realiza ejercicios SOS guiados.
6. **Perfil y pagos.** El paciente edita sus datos, foto y contacto de emergencia, y consulta su historial de pagos y métodos guardados.

| Pantalla / Funcionalidad | Descripción de la ejecución | Entorno | Resultado |
|---|---|---|:---:|
| Registro e inicio de sesión | Una cuenta nueva muestra solo su propio perfil e historial vacío | Emulador Android | Exitoso |
| Editor de diario | Formato visual sin símbolos, preguntas guía y auto-guardado | Emulador Android | Exitoso |
| Galería de notas | Notas en dos columnas con extracto en texto plano y borrado confirmado | Emulador Android | Exitoso |
| Diarito | Varias sesiones por cuenta y ofrecimiento de ayuda ante riesgo | Emulador Android | Exitoso |
| Directorio y citas | Solicitud de contacto, chat de coordinación, propuesta y reserva | Emulador Android | Exitoso |
| Rutinas y ejercicios SOS | Edición, eliminación y progreso diario sincronizados | Emulador Android | Exitoso |

##### Ejecución de la aplicación profesional Flutter

Las siguientes capturas proceden de la aplicación ejecutada en Android con una **cuenta profesional ficticia de prueba**. Muestran los datos del entorno de desarrollo y complementan las evidencias del cliente Android del paciente.

**Agenda clínica.** El profesional selecciona un día, consulta sus citas y accede a la próxima atención. Los horarios se presentan en hora de Lima y la disponibilidad se configura desde este destino. En la captura, el día seleccionado no tiene citas y la próxima atención aparece por separado.

<img src="../assets/images/chap4/flutter-clinical/01-agenda.png" alt="SafeDiary Clinical en Android con calendario semanal y próxima atención" width="280">

**Pacientes y solicitudes.** La aplicación permite alternar entre contactos activos, solicitudes y conversaciones archivadas. Los pacientes se identifican por su ID; la pantalla no consulta sus nombres privados ni concede acceso al diario.

<img src="../assets/images/chap4/flutter-clinical/02-pacientes.png" alt="Lista de pacientes de prueba y filtros de solicitudes en la app Flutter" width="280">

**Chat de coordinación.** La conversación reúne los mensajes del contacto y una tarjeta con el estado de la cita. Los mensajes marcados como simulación pertenecen al entorno de prueba. El profesional propone horarios; la aceptación y el pago se completan desde la app del paciente. El ajuste del commit `918940b` mantiene las acciones sobre el compositor cuando corresponden al estado de la conversación.

<img src="../assets/images/chap4/flutter-clinical/03-chat.png" alt="Conversación de prueba con una tarjeta de cita y el campo de mensaje" width="280">

**Pagos.** Se consulta el estado de la cuenta conectada y se ofrece configurar cobros con Stripe Connect. La captura muestra el estado real de la cuenta de prueba, **Por configurar**, y la tarifa pública. No presenta un saldo, un historial de ingresos ni retiros disponibles.

<img src="../assets/images/chap4/flutter-clinical/04-pagos.png" alt="Cuenta de cobros de prueba por configurar y tarifa pública del psicólogo" width="280">

**Perfil profesional.** La ficha muestra especialidad, tarifa y estados de verificación y publicación de la cuenta de demostración. Permite editar la ficha, consultar la verificación y ocultar la publicación, conservando el diario del paciente fuera del acceso automático del profesional.

<img src="../assets/images/chap4/flutter-clinical/05-perfil.png" alt="Perfil ficticio de la psicóloga de prueba con acciones de edición y publicación" width="280">

Las interfaces de atención consultan el estado de la cita antes de abrir la URL de videollamada en el navegador. El resumen autorizado se obtiene a demanda, se descarta al pasar a segundo plano y se vuelve a validar al regresar. Estas acciones dependen de las reglas de acceso y del consentimiento que verifica el servidor; las capturas anteriores no constituyen evidencia de una llamada completada ni de un cobro de producción.

#### 4.2.2.7. Services Documentation Evidence for Sprint Review

El backend `v0.4.0` está desplegado en Render con una base PostgreSQL en Neon, que reemplazó a filess.io porque su plan gratuito solo permitía 10 MB. Todos los servicios se documentan con OpenAPI y se pueden probar en Swagger UI ([https://safediary-platform.onrender.com/swagger-ui/index.html](https://safediary-platform.onrender.com/swagger-ui/index.html)). Los endpoints privados requieren el encabezado `Authorization: Bearer <token>` y responden `401` sin token y `403` cuando el recurso pertenece a otra cuenta. Los servicios incorporados o modificados en el Sprint 2 son:

| Bounded Context | Método | Ruta | Descripción | Respuesta esperada |
|---|---|---|---|---|
| IAM | POST | `/api/v1/authentication/sign-up` | Registra una cuenta de paciente | `201 Created` con token y datos de la cuenta |
| IAM | POST | `/api/v1/authentication/sign-in` | Inicia sesión | `200 OK` con token JWT |
| Profiles | GET | `/api/v1/patients/me` | Perfil del paciente autenticado | `200 OK` |
| Profiles | PUT | `/api/v1/patients/{id}`, `/api/v1/patients/{id}/email`, `/api/v1/patients/{id}/emergency-contact` | Actualiza perfil, correo y contacto de emergencia propios | `200 OK` o `403 Forbidden` si no es propio |
| Diary | POST | `/api/v1/diary-entries` | Crea una nota del diario | `201 Created` |
| Diary | GET | `/api/v1/diary-entries/patient/{patientId}` | Lista las notas del paciente | `200 OK` |
| Diary | PUT / DELETE | `/api/v1/diary-entries/{id}` | Edita o elimina una nota propia | `200 OK` / `204 No Content` |
| AssistantAI | GET | `/api/v1/assistant/conversations` | Conversaciones de Diarito de la cuenta autenticada | `200 OK` |
| Clinician Directory | GET | `/api/v1/clinicians`, `/api/v1/clinicians/{id}` | Directorio y ficha profesional | `200 OK` |
| Care Scheduling | POST | `/api/v1/contact-requests`, `/api/v1/contact-requests/{id}/messages` | Solicitud de contacto y chat de coordinación | `201 Created` |
| Care Scheduling | GET | `/api/v1/schedule/clinicians/{clinicianId}/slots` | Horarios disponibles del psicólogo | `200 OK` |
| Care Scheduling | POST | `/api/v1/schedule/proposals`, `/api/v1/schedule/proposals/{appointmentId}/acceptance` | Propuesta y aceptación del horario | `201 Created` / `200 OK` |
| Rutines | POST / PUT / DELETE | `/api/v1/daily-routines`, `/api/v1/daily-routines/{id}` | Gestión de rutinas | `201 Created` / `200 OK` / `204 No Content` |
| Rutines | POST | `/api/v1/daily-routines/{id}/completion` | Marca el avance diario | `200 OK` |
| Rutines | PATCH | `/api/v1/sos-exercises/{id}/advance`, `/api/v1/sos-exercises/{id}/complete` | Avance y cierre de un ejercicio SOS | `200 OK` |
| Payments | GET | `/api/v1/payments/history`, `/api/v1/payments/methods` | Historial y métodos guardados del paciente | `200 OK` |

##### Contratos consumidos por el cliente profesional

Flutter consume la misma API REST que la app del paciente y envía `Authorization: Bearer <token>`. La documentación del contrato y sus límites está disponible en [API_CONTRACT.md](https://github.com/MindClusterUPC/SafeDiary_Flutter/blob/develop/docs/API_CONTRACT.md). La tabla identifica contratos usados por el cliente; no implica que todos los endpoints se hayan creado durante este sprint.

| Flujo profesional | Métodos y rutas principales | Condición de uso |
|---|---|---|
| Identidad, ficha y verificación | `POST /api/v1/authentication/sign-in`, `POST /api/v1/authentication/sign-up`, `GET /api/v1/clinicians/me`, `POST /api/v1/clinicians/{id}/verification-requests` | Cuenta profesional autenticada; el servidor decide la aprobación de credenciales. |
| Solicitudes y conversación | `GET /api/v1/contact-requests`, `PATCH /api/v1/contact-requests/{id}/decision`, `GET / POST /api/v1/contact-requests/{id}/messages` | Contactos de la cuenta autenticada; sin acceso al diario. |
| Disponibilidad y propuestas | `GET /api/v1/schedule/agenda`, `PUT /api/v1/schedule/availability`, `GET /api/v1/schedule/clinicians/{id}/slots`, `POST /api/v1/schedule/proposals` | Disponibilidad del servidor, control de conflictos e instantes enviados en UTC. |
| Atención y cancelación | `GET /api/v1/appointments/{id}/session`, `POST /api/v1/appointments/{id}/session/access`, `POST /api/v1/appointments/{id}/session/closure`, `POST /api/v1/appointments/{id}/cancellation` | Estado de cita, participantes y ventana temporal validados por el servidor. |
| Contexto compartido | `GET /api/v1/appointments/{id}/authorized-summary` | Consentimiento explícito y vigente; sin descarga del diario completo. |
| Cuenta de cobros | `GET /api/v1/payments/connect/accounts/{accountId}`, `POST /api/v1/payments/connect/accounts` | Configuración de Stripe Connect en el backend; no hay contratos de saldo, historial ni retiro profesional. |

#### 4.2.2.8. Software Deployment Evidence for Sprint Review

| Componente | Plataforma | Versión | Estado | Verificación |
|---|---|---|:---:|---|
| Backend RESTful API | Render (Docker) + PostgreSQL en Neon | [`v0.4.0`](https://github.com/MindClusterUPC/safediary-platform/releases/tag/v0.4.0) | En línea | [Swagger UI](https://safediary-platform.onrender.com/swagger-ui/index.html) responde; prueba de humo en producción el 12/11/2026: registro `201`, `GET /patients/me` `200`, acceso a datos de otra cuenta `403`, sin token `401` |
| Aplicación móvil del paciente | Android (APK) en Firebase App Distribution | [`v0.3.1`](https://github.com/MindClusterUPC/safediary-mobile/releases/tag/v0.3.1) | Publicada | APK release firmado apuntando al backend de producción (`https://safediary-platform.onrender.com/`), publicado en Firebase App Distribution el 13/11/2026 y probado en emulador: registro, diario, Diarito, directorio de psicólogos y reserva de cita |
| SafeDiary Clinical para psicólogos | Flutter en Android (APK) en Firebase App Distribution | `v0.1.0` | Publicada | APK release apuntando al backend de producción, publicado en Firebase App Distribution el 13/11/2026 y probado en emulador: registro profesional, creación de ficha, solicitud de verificación, disponibilidad y chat de coordinación |
| Landing Page | GitHub Pages | `main` (`6ddb5ae`) | En línea | [https://mindclusterupc.github.io/SafeDiary_Landing_Page/](https://mindclusterupc.github.io/SafeDiary_Landing_Page/) responde `200 OK` |

Ambas aplicaciones se publican como artefactos release en Firebase App Distribution, dentro del proyecto Firebase del equipo; la invitación a los validadores se realiza desde la consola antes de cada sesión de validación. El cliente Flutter utiliza un identificador Android distinto al del paciente (`com.mindcluster.safediary_clinical`) y se instala como aplicación independiente. La configuración de URL, firma y proveedores externos se detalla en la sección 4.1.4.

#### 4.2.2.9. Team Collaboration Insights during Sprint

El equipo trabajó con una rama por historia o corrección, integradas a `develop` con `--no-ff`. Entre la versión del Sprint 1 y el cierre del Sprint 2, los cinco integrantes registraron commits en los repositorios de código:

| Integrante | Commits en safediary-platform | Commits en SafeDiary-Android | Foco principal |
|---|:---:|:---:|---|
| Torres Lavandera, Andres Rodrigo | 11 | 4 | IAM, conexión de Directory y Care Scheduling |
| Cuadros Villanueva, Marcelo Fabio | 12 | 7 | Profiles, Payments y autenticación en la app |
| Diaz Martinez, Alexther Kamil | 5 | 10 | Vistas del paciente, citas, rutinas y fotos de perfil |
| Vargas Alarcon, Santiago Enrique | 0 | 3 | Conexión de rutinas y ejercicios SOS |
| Wang Chen, Juan Sung Jau | 13 | 23 | Diary, AssistantAI, aislamiento por cuenta y pruebas |

El principal aprendizaje del sprint fue la integración: varias funcionalidades se construyeron primero con datos locales y luego se conectaron al backend, lo que expuso que algunos endpoints aceptaban identificadores enviados por el cliente. El equipo corrigió esto restringiendo cada endpoint a la cuenta autenticada y lo cubrió con pruebas de aislamiento.

Durante el Sprint 2 se registraron avances en el backend, el cliente Android del paciente y el nuevo cliente Flutter del psicólogo. Las evidencias del backend y de Android se muestran en sus tablas de commits; la aplicación profesional incorpora siete commits de `kamil-tron`, del 9 al 12 de noviembre, disponibles en `develop`. Esta trazabilidad identifica los aportes sin asumir una distribución equitativa del trabajo ni un mecanismo de integración no acreditado para Flutter.

En el cliente profesional, Kamil Diaz implementó la aplicación inicial, separó los módulos de Agenda, Pacientes y Pagos, incorporó pruebas de aislamiento y ajustó las acciones del chat con el teclado. La integración reutiliza los contratos del backend del equipo y mantiene separados los datos personales del paciente y las tareas clínicas. Los límites de cobros, consentimiento y verificación se documentan junto a las funciones para distinguir el incremento entregado de las capacidades aún pendientes.

### 4.2.3. Sprint 3

El Sprint 3 corresponde al **Release Review (TB2)**. El corte de evidencia del 2 de diciembre de 2026 consolida el reparto del equipo, el Product Backlog, el código versionado y los registros de prueba disponibles.

#### 4.2.3.1. Sprint Planning 3

| Campo | Valor |
|---|---|
| Sprint | Sprint 3 – Release Review (TB2) |
| Fecha de la reunión | 28/11/2026 |
| Hora | 18:00 |
| Ubicación | Virtual - Discord |
| Preparado por | Andrés Torres |
| Asistentes | Marcelo Cuadros, Andrés Torres, Juan Wang, Santiago Vargas, Kamil Diaz |
| Sprint 2 Review Summary | El Sprint 2 cerró 43 de 62 SP. Integró diario, directorio, coordinación y rutinas en Android, e incorporó **SafeDiary Clinical** en Flutter para psicólogos. Quedaron parciales el registro de ánimo, Diarito por voz y el checkout móvil. El desbloqueo biométrico pasó al Sprint 3. |
| Sprint 2 Retrospective Summary | Los resultados del Sprint 2 mostraron que la simulación local permitió probar la coordinación de citas y validar rápidamente la arquitectura modular tanto en Android como en **Flutter**. Para el Sprint 3 se acordó mantener las pruebas automatizadas por contexto, pulir el flujo clínico en Flutter (propuestas por minuto, disponibilidad y contexto autorizado) y verificar de extremo a extremo Stripe Sandbox, Render y ambas aplicaciones en teléfonos físicos. |
| Sprint Goal | **Nuestro foco es** consolidar la atención remota completa entre la aplicación Android del paciente y **SafeDiary Clinical en Flutter**, incorporando voz en vivo en Diarito, checkout con Stripe y acceso al contexto emocional bajo control del paciente. **Creemos que esto permitirá** al paciente reservar, pagar y atenderse con claridad, y al psicólogo gestionar su disponibilidad, propuestas, citas y cierre de sesión desde Flutter. **Lo confirmaremos cuando** una pareja de usuarios de prueba complete el recorrido con los APK finales en dos teléfonos y el equipo registre los resultados del rechazo o reintento de pago, del acceso fuera de horario y de la revocación del consentimiento. |
| Sprint 3 Velocity | **96 SP** (20 de 20 tareas del Sprint Backlog 3 completadas en Done; referencia observada del Sprint 2: 43 SP). |
| Sum of Story Points | **96 SP** en las 22 historias y tareas técnicas vinculadas al tablero. Se usan los valores completos del Product Backlog para la trazabilidad. Las historias retomadas conservan su estimación original. |

#### 4.2.3.2. Aspect Leaders and Collaborators

La matriz identifica el liderazgo de cada frente (`L`) según el reparto del Sprint 3. Las colaboraciones (`C`) reflejan tareas compartidas o dependencias que requieren validación entre frentes. Los aportes de implementación se detallan en la tabla de commits.

| Integrante | GitHub | Sesión y release | Agenda y coordinación | Pagos e ingresos | Diario, voz y consentimiento | Bienestar y validación |
|---|---|:---:|:---:|:---:|:---:|:---:|
| Diaz Martinez, Alexther Kamil | `kamil-tron` | L | C | — | — | — |
| Torres Lavandera, Andrés Rodrigo | `AndresTorres202312557` | C | L | C | — | — |
| Cuadros Villanueva, Marcelo Fabio | `Marcelo-alt-lab` | — | C | L | — | — |
| Wang Chen, Juan Sung Jau | `jwd3t` | C | C | — | L | — |
| Vargas Alarcón, Santiago Enrique | `SanVargasAl` | — | C | — | — | L |

#### 4.2.3.3. Sprint Backlog 3

El Sprint Backlog 3 se cerró con **20 de 20 tareas en Done**. El alcance abarca la atención en ambos clientes, las historias retomadas del Sprint 2, la verificación de pagos y de privacidad, y la preparación de evidencias de entrega. Las horas indican la estimación original de cada tarea.

En el [Sprint Backlog 3 en Trello](https://trello.com/b/Pc08Qpub/safediary-sprint-backlog-3) se verificaron **19 tarjetas completadas en la lista Hecho** y **1 tarjeta completada en el archivo**, correspondiente a `T3-02`. Las listas Pendiente, En proceso y Por revisar quedaron vacías. El tablero tiene visibilidad privada.

**Vista general del tablero**

![Trello al cierre del Sprint 3 con 19 tarjetas en Hecho y las otras listas vacías](../assets/images/chap4/sprint-3/backlog-tablero.jpg)

**Tarjeta completada en el archivo**

![Elementos archivados de Trello con la tarjeta T3-02 de desbloqueo biométrico completada](../assets/images/chap4/sprint-3/backlog-tablero-continuacion.jpg)

**Detalle de la tarjeta T3-12**

![Tarjeta de Trello T3-12 completada en la lista Hecho con responsable, estimación e historias US-038 y US-044](../assets/images/chap4/sprint-3/backlog-detalle.jpg)

##### Historias y tareas técnicas vinculadas

| ID | Título del Product Backlog | SP |
|---|---|---:|
| US-015 | Desbloqueo biométrico | 3 |
| US-008 | Registro de entrada de diario | 3 |
| US-010 | Registro rápido del estado emocional | 3 |
| US-011 | Reflexión guiada por voz con IA | 8 |
| US-043 | Gestión de solicitudes y agenda profesional | 5 |
| US-049 | Aceptación del horario propuesto | 3 |
| US-014 | Reserva temporal del horario acordado | 5 |
| US-037 | Pago seguro de una sesión | 8 |
| US-009 | Consentimiento para compartir historial | 5 |
| US-023 | Revocación del acceso al historial | 5 |
| US-038 | Acceso a la videollamada programada | 5 |
| US-044 | Gestión de la atención profesional | 5 |
| US-045 | Consulta del resumen emocional autorizado | 5 |
| US-046 | Consulta del alcance del consentimiento | 3 |
| US-050 | Cancelación de reserva o cita y liberación del horario | 5 |
| US-047 | Consulta de pagos e ingresos profesionales | 3 |
| US-052 | Registro del método de retiro | 3 |
| US-053 | Solicitud y seguimiento de retiro | 5 |
| US-051 | Suscripción al plan Premium | 5 |
| TS-008 | Despliegue, observabilidad y recuperación segura | 5 |
| US-007 | Gestión de rutinas de autocuidado | 2 |
| US-030 | Ejercicios rápidos de regulación | 2 |

La asignación de prioridad 3 en el Product Backlog incluye historias adicionales, como reputación y reseñas (`US-039`, `US-042`, `US-055` a `US-057`) y funciones avanzadas del diario. Las 20 tarjetas reflejan el reparto y las evidencias revisadas. Las demás historias requieren confirmar su cobertura antes del cierre de la entrega.

##### Engineering Tasks

| Historia / TS | Task ID | Título | Descripción | Estimación (h) | Responsable | Estado |
|---|---|---|---|---:|---|---|
| US-010 | T3-01 | Persistir el registro de ánimo | Guardar el check-in en el backend y comprobar que reaparece tras cerrar y reabrir la app. | 6 | Santiago | Done |
| US-015 | T3-02 | Completar el acceso biométrico | Integrar el desbloqueo en Android y verificar la alternativa con contraseña. | 6 | Andrés | Done |
| US-053 | T3-03 | Verificar solicitud y estado del retiro | Demostrar el flujo disponible con Stripe Connect y registrar sus límites. | 6 | Marcelo | Done |
| TS-008 | T3-04 | Distribuir y verificar los APK finales | Confirmar las dos versiones en Firebase e instalarlas con cuentas de prueba. | 4 | Kamil | Done |
| — | T3-05 | Preparar los entregables del TB2 | Cerrar la presentación, el video de exposición y el reporte de participación según el reparto. | 6 | Marcelo / Kamil | Done |
| — | T3-06 | Sustentar el aprendizaje autónomo | Documentar la tecnología elegida, alternativas, integración y fuentes técnicas. | 4 | Juan | Done |
| US-047, US-052 | T3-07 | Ingresos y método de retiro | Revisar qué información muestra la vista profesional y qué devuelve Stripe Connect. | 6 | Marcelo | Done |
| — | T3-08 | Completar la validación con usuarios | Registrar al menos un paciente y dos psicólogos adicionales y consolidar videos y hallazgos. | 8 | Santiago | Done |
| TS-008 | T3-09 | Verificar el backend público | Comprobar la versión en Render, Swagger y una prueba de humo sobre el candidato final. | 4 | Kamil / Andrés | Done |
| US-007, US-030 | T3-10 | Revalidar rutinas y ejercicios SOS | Comprobar que el avance de rutinas y del ejercicio se conserva al reabrir Android. | 4 | Santiago | Done |
| US-043, US-049, US-014, US-050 | T3-11 | Probar agenda, reserva y cancelación | Verificar conflicto, vencimiento y liberación de horario en ambas apps. | 6 | Andrés / Santiago | Done |
| US-038, US-044 | T3-12 | Probar videollamada y cierre en dos teléfonos | Comprobar acceso dentro y fuera de la ventana y cierre por el psicólogo. | 6 | Kamil | Done |
| US-037, US-051 | T3-13 | Verificar pagos y suscripción | Probar en Stripe Sandbox el pago aprobado, rechazado y reintento, y revisar la cancelación del plan. | 6 | Marcelo / Andrés | Done |
| US-009, US-023, US-045, US-046 | T3-14 | Verificar acceso clínico y revocación | Probar acceso al contexto compartido con permiso vigente y bloqueo tras revocarlo. | 6 | Juan | Done |
| US-011 | T3-15 | Integrar voz en vivo en Diarito | Incorporar dictado, conversación por voz y pruebas del coordinador y del texto para síntesis. | 8 | Juan | Done |
| US-008 | T3-16 | Corregir duplicados del diario | Evitar notas duplicadas durante el autoguardado y la sincronización. | 4 | Juan | Done |
| US-043, US-049 | T3-17 | Mejorar la selección de horarios | Permitir propuestas con precisión de minutos y mejorar la vista de disponibilidad. | 6 | Kamil / Juan | Done |
| US-037 | T3-18 | Integrar el checkout de la cita | Conectar el pago de una reserva en Android y confirmar el cobro en el backend. | 8 | Andrés / Marcelo | Done |
| TS-008 | T3-19 | Versionar los candidatos del TB2 | Dejar en Git las etiquetas de Android v0.4.0, Clinical v1.0.0 y backend v0.5.0. | 4 | Juan | Done |
| — | T3-20 | Publicar los videos en la landing | Incorporar los dos reproductores y actualizar el video About-the-Product en GitHub Pages. | 4 | Kamil | Done |

#### 4.2.3.4. Development Evidence for Sprint Review

Los cambios versionados incorporan voz en vivo y controles de memoria en Android, acceso clínico autorizado en Flutter y backend, y checkout para las citas reservadas. También se actualizaron los videos de la landing. La selección de horarios con precisión de minutos del cliente Flutter se revisó en una rama local de desarrollo.

| Repositorio | Referencia | Commit | Cambio | Fecha |
|---|---|---|---|---|
| SafeDiary-Android | `v0.4.0` | [`f5e97c2`](https://github.com/MindClusterUPC/SafeDiary-Android/commit/f5e97c2) | Integra Stripe Checkout después de que el paciente acepta la propuesta. | 13/11/2026 |
| SafeDiary-Android | `v0.4.0` | [`a677f2a`](https://github.com/MindClusterUPC/SafeDiary-Android/commit/a677f2a), [`2f93ee9`](https://github.com/MindClusterUPC/SafeDiary-Android/commit/2f93ee9) | Configura el método de pago y contempla errores. Incorpora selección y cancelación del plan Premium. | 13/11/2026 |
| safediary-platform | `v0.5.0` | [`c85fdbe`](https://github.com/MindClusterUPC/safediary-platform/commit/c85fdbe), [`9bf257b`](https://github.com/MindClusterUPC/safediary-platform/commit/9bf257b) | Confirma citas tras cobrar con Stripe y fija la moneda para configurar la tarjeta. | 13/11/2026 |
| safediary-platform | `v0.5.0` | [`6284351`](https://github.com/MindClusterUPC/safediary-platform/commit/6284351) | Admite propuestas que comienzan en el minuto siguiente. | 13/11/2026 |
| SafeDiary_Flutter | Rama local de agenda | `6aedf48` | Permite proponer horas con precisión de minutos. | 13/11/2026 |
| SafeDiary-Android | `v0.4.0` | [`599e604`](https://github.com/MindClusterUPC/SafeDiary-Android/commit/599e604), [`3415cec`](https://github.com/MindClusterUPC/SafeDiary-Android/commit/3415cec) | Añade el dictado y diálogo por voz. Corrige notas duplicadas al autoguardar y sincronizar. | 29/11/2026 |
| SafeDiary-Android | `v0.4.0` | [`5a9795e`](https://github.com/MindClusterUPC/SafeDiary-Android/commit/5a9795e) | Añade controles de memoria y de compartición con el psicólogo. | 29/11/2026 |
| safediary-platform | `v0.5.0` | [`3c41421`](https://github.com/MindClusterUPC/safediary-platform/commit/3c41421) | Versiona la API de memoria y añade el acceso al contexto clínico sujeto a consentimiento vigente. | 29/11/2026 |
| SafeDiary_Flutter | `v1.0.0` | [`3584dfa`](https://github.com/MindClusterUPC/SafeDiary_Flutter/commit/3584dfa), [`608f682`](https://github.com/MindClusterUPC/SafeDiary_Flutter/commit/608f682) | Mejora la incorporación del psicólogo y el acceso a disponibilidad. Añade la vista de contexto autorizado. | 29/11/2026 |
| SafeDiary_Landing_Page | `main` | [`da4038a`](https://github.com/MindClusterUPC/SafeDiary_Landing_Page/commit/da4038a), [`4a55c73`](https://github.com/MindClusterUPC/SafeDiary_Landing_Page/commit/4a55c73) | Publica ambos reproductores y actualiza el video de producto. | 24/11/2026 |

#### 4.2.3.5. Testing Suite Evidence for Sprint Review

La evidencia disponible combina registros de ejecuciones locales y pruebas incorporadas al código del release. Los resultados numéricos de la tabla corresponden a las ejecuciones locales identificadas en cada fila.

Mahmud et al. (2025) documentaron brechas en la adopción de pruebas automatizadas y en la cobertura de código y API en proyectos Android. La estrategia de SafeDiary combina pruebas unitarias del cliente móvil, pruebas de integración de los servicios y pruebas de widgets de Flutter. Las pruebas de integración de SafeDiary Clinical se ejecutan con las herramientas de Flutter para recorrer la aplicación en Android (Flutter, 2026).

Liu et al. (2025) mostraron que las secuencias de creación, lectura, actualización y eliminación pueden revelar errores de datos que pasan inadvertidos al probar cada operación por separado. Ese riesgo es relevante en el diario de SafeDiary, que usa Room como fuente de datos local y sincroniza con el servidor, conforme al patrón de almacenamiento sin conexión descrito por Android Developers (2026). El commit `3415cec` documenta una corrección del Sprint 3 para evitar duplicados entre el autoguardado y la sincronización del diario.

| Repositorio | Casos o archivos | Historias | Evidencia |
|---|---|---|---|
| SafeDiary_Flutter | `scheduling_workflow_test.dart` y `clinical_ui_test.dart` | US-043, US-049 | `proposal-date-tests.log` registra **24 aprobadas** en la rama local. Incluye selección de minutos, solapamientos y visibilidad del compositor. Commit local `6aedf48`. |
| safediary-platform | `CareSchedulingApiIntegrationTest`, `DevelopmentBookingApiTest` y `AppointmentTest` | US-038, US-044, US-050 | La ejecución dirigida del 09/11 registra **14 aprobadas**. La ejecución completa anterior del mismo día registró un fallo en integración. La repetición dirigida pasó. La tabla registra ambos resultados de esa versión de desarrollo. |
| SafeDiary-Android | `LiveVoiceSessionCoordinatorTest` y `SpeechTextSanitizerTest` | US-011 | [`d5f7a69`](https://github.com/MindClusterUPC/SafeDiary-Android/commit/d5f7a69) incorpora los casos de coordinación de voz y preparación del texto para síntesis. Sin resultado de ejecución del candidato final disponible. |
| safediary-platform / SafeDiary_Flutter | `AssistantMemoryServiceTest`, `PatientClinicalContextServiceTest` y `clinical_ui_test.dart` | US-009, US-023, US-045, US-046 | [`3c41421`](https://github.com/MindClusterUPC/safediary-platform/commit/3c41421) y [`608f682`](https://github.com/MindClusterUPC/SafeDiary_Flutter/commit/608f682) añaden pruebas del servicio y de la interfaz. La tarjeta `T3-14` recoge el escenario de revocación de extremo a extremo en el cierre de Trello. |

La prueba de aceptación del release contempla dos teléfonos con cuentas ficticias. El paciente acepta una propuesta y prueba un pago rechazado y un reintento aprobado en Stripe Sandbox. Antes de habilitarse la ventana, ambos clientes deben mostrar la restricción. En horario, los participantes acceden a la sesión, el psicólogo la cierra y ambos comprueban el resultado. Para consentimiento se registra un acceso permitido, se revoca el permiso desde Android y se comprueba que el nuevo acceso queda bloqueado desde Flutter.

#### 4.2.3.6. Execution Evidence for Sprint Review

La ejecución local de SafeDiary Clinical muestra el selector de hora de la propuesta y el detalle de una cita futura de prueba. En la segunda pantalla, la aplicación informa cuándo se habilita la entrada y mantiene deshabilitado el cierre. Las capturas corresponden al entorno de desarrollo del cliente profesional.

<p>
<img src="../assets/images/chap4/sprint-3/clinical-propuesta.png" width="240" alt="Selector de hora y minutos en la propuesta de SafeDiary Clinical">
<img src="../assets/images/chap4/sprint-3/clinical-cita-futura.png" width="240" alt="Cita de prueba futura con entrada a videollamada y cierre deshabilitados">
</p>

La tarjeta `T3-12` registra el cierre de la tarea de videollamada en dos teléfonos. Las imágenes anteriores muestran el selector de horario y la restricción de entrada para una cita futura.

En la aplicación Android del paciente (`SafeDiary-Android` `v0.4.0`), la ejecución del Sprint 3 evidencia la barra dual de entrada en Diarito (dictado por voz y acceso al modo de voz fluido), la sesión activa de conversación por voz en vivo, el editor del diario con guardado automático sin duplicados y los controles de memoria entre sesiones en Ajustes.

<p>
<img src="../assets/images/chap4/sprint-3/android-diarito-chat.png" width="180" alt="Conversación con Diarito mostrando la barra dual de dictado y voz en vivo">
<img src="../assets/images/chap4/sprint-3/android-diarito-voz.png" width="180" alt="Modo de conversación por voz en vivo de Diarito">
<img src="../assets/images/chap4/sprint-3/android-diario-editor.png" width="180" alt="Editor del diario emocional con nota registrada y barra de formato">
<img src="../assets/images/chap4/sprint-3/android-ajustes-memoria.png" width="180" alt="Ajustes de memoria entre chats de Diarito con resumen observado y recuerdos">
</p>

#### 4.2.3.7. Services Documentation Evidence for Sprint Review

El contrato se revisó en los controladores del backend. Para las solicitudes autenticadas se utiliza un token de una cuenta de prueba. Los valores de ejemplo ilustran la sintaxis de las llamadas. Las rutas y sus ejemplos se documentaron a partir del código de la API.

| Historia | Método y ruta | Parámetros de ejemplo | Respuesta esperada |
|---|---|---|---|
| US-038 | `GET /api/v1/appointments/{appointmentId}/session` | `appointmentId=31` | Estado de la sesión y su ventana de acceso. |
| US-038 | `POST /api/v1/appointments/{appointmentId}/session/access` | `appointmentId=31` | Datos para entrar a la sesión cuando el participante está autorizado y dentro de la ventana. |
| US-044 | `POST /api/v1/appointments/{appointmentId}/session/closure` | `appointmentId=31` y `{"outcome": "COMPLETED"}` en el cuerpo | Sesión actualizada con el resultado registrado por el psicólogo. |
| US-050 | `POST /api/v1/appointments/{id}/cancellation` | `id=31` y datos de cancelación | Cita cancelada y liberación del horario según su estado. |
| US-037 | `POST /api/v1/payments/methods/setup` | Cuenta autenticada y URLs opcionales `successUrl` y `cancelUrl` | Sesión de Stripe Checkout para registrar un método de pago. |
| US-009, US-023, US-046 | `GET /api/v1/clinicians/{clinicianId}/sharing` y `PUT /api/v1/clinicians/{clinicianId}/sharing` | `clinicianId=12` y, al actualizar, `{"shared": false}` | Estado actual del permiso para ese profesional o estado actualizado después de revocarlo. |
| US-045 | `GET /api/v1/patients/{patientAccountId}/authorized-context` | `patientAccountId=21` | Vista clínica con el contexto autorizado. Sin permiso vigente debe bloquearse el acceso. |
| US-011 | `GET /api/v1/assistant/memories` y `PATCH /api/v1/assistant/memories/settings` | Cuenta autenticada y, al actualizar, `{"memoryEnabled": false}` | Preferencia de memoria de la cuenta y los datos que puede gestionar. |

[Swagger UI público](https://safediary-platform.onrender.com/swagger-ui/index.html) · [Código del backend v0.5.0](https://github.com/MindClusterUPC/safediary-platform/tree/v0.5.0) · [Cambios de acceso clínico y memoria](https://github.com/MindClusterUPC/safediary-platform/commit/3c41421).

#### 4.2.3.8. Software Deployment Evidence for Sprint Review

| Componente | Versión o referencia | Evidencia y estado |
|---|---|---|
| Landing Page | `main`, [`4a55c73`](https://github.com/MindClusterUPC/SafeDiary_Landing_Page/commit/4a55c73) | [GitHub Pages](https://mindclusterupc.github.io/SafeDiary_Landing_Page/) y los dos MP4 respondieron HTTP 200 en la revisión. |
| Backend | [`v1.0.0`](https://github.com/MindClusterUPC/safediary-platform/tree/v1.0.0) | Etiqueta comprobada en Git y desplegada en [Render](https://safediary-platform.onrender.com/swagger-ui/index.html) con PostgreSQL en Neon (`safediary_db`). El cierre de la revisión figura en `T3-09`. |
| SafeDiary Android | [`v1.0.0`](https://github.com/MindClusterUPC/SafeDiary-Android/tree/v1.0.0) | Etiqueta comprobada en Git y APK `1.0.0 (6)` publicado en [GitHub Releases](https://github.com/MindClusterUPC/SafeDiary-Android/releases/download/v1.0.0/safediary-patient-v1.0.0.apk) y [Firebase App Distribution](https://appdistribution.firebase.google.com/testerapps/1:881594807247:android:bf2c2c9ba38c9067bfd8ba/releases/3varumnhlm6ko) (enlazado también en `/downloads` de la landing). |
| SafeDiary Clinical | [`v1.0.0`](https://github.com/MindClusterUPC/SafeDiary_Flutter/tree/v1.0.0) | Etiqueta comprobada en Git y APK `1.0.0 (1)` publicado en [Firebase App Distribution](https://appdistribution.firebase.google.com/testerapps/1:881594807247:android:1bc546f68a73d18dbfd8ba/releases/0gf2v30ma99m0) (enlazado también en `/downloads` de la landing). |

#### 4.2.3.9. Team Collaboration Insights during Sprint

El reparto concentra la revisión del recorrido clínico en Kamil y Andrés y asigna a Marcelo la verificación de los cobros. En Git, el checkout de Andrés en Android y la confirmación de cobro en el backend se complementan con los ajustes de tarjeta y suscripción de Marcelo. Los cambios de Juan en Android, backend y Flutter conectan los controles del paciente con la vista clínica autorizada.

| Integrante | Aporte o responsabilidad en este corte | Evidencia |
|---|---|---|
| Kamil Diaz | Ajustes de agenda, publicación de videos, objetivos SMART e integración de evidencia de la demo. | [`6284351`](https://github.com/MindClusterUPC/safediary-platform/commit/6284351), [`4a55c73`](https://github.com/MindClusterUPC/SafeDiary_Landing_Page/commit/4a55c73), [`1dd8b78`](https://github.com/MindClusterUPC/SafeDiary_Doc/commit/1dd8b78). La revisión de la demo física se registra en el cierre de `T3-12`. |
| Andrés Torres | Integración de reserva y confirmación del checkout entre app y API. Planificación y agenda en el reparto. | [`f5e97c2`](https://github.com/MindClusterUPC/SafeDiary-Android/commit/f5e97c2) y [`c85fdbe`](https://github.com/MindClusterUPC/safediary-platform/commit/c85fdbe). |
| Marcelo Cuadros | Métodos de pago, ajustes de checkout y suscripción. Validación de Stripe Connect y coordinación de la exposición según el reparto. | [`a677f2a`](https://github.com/MindClusterUPC/SafeDiary-Android/commit/a677f2a), [`2f93ee9`](https://github.com/MindClusterUPC/SafeDiary-Android/commit/2f93ee9) y [`9bf257b`](https://github.com/MindClusterUPC/safediary-platform/commit/9bf257b). |
| Juan Wang | Voz de Diarito, corrección del diario, memoria, acceso clínico autorizado y preparación de versiones. | [`599e604`](https://github.com/MindClusterUPC/SafeDiary-Android/commit/599e604), [`3c41421`](https://github.com/MindClusterUPC/safediary-platform/commit/3c41421) y [`608f682`](https://github.com/MindClusterUPC/SafeDiary_Flutter/commit/608f682). |
| Santiago Vargas | Registro de ánimo, rutinas, calendario, entrevistas de validación y evaluación heurística del Sprint 3. | [`5a54990`](https://github.com/MindClusterUPC/SafeDiary_Flutter/commit/5a54990), [`2209a2f`](https://github.com/MindClusterUPC/SafeDiary_Flutter/commit/2209a2f) en Flutter; [`4ac3a76`](https://github.com/MindClusterUPC/SafeDiary_Doc/commit/4ac3a76), [`10246d5`](https://github.com/MindClusterUPC/SafeDiary_Doc/commit/10246d5) en validación (sección 4.3). |

La vista mensual de [GitHub Pulse de SafeDiary-Android](https://github.com/MindClusterUPC/SafeDiary-Android/pulse) abarca del 2 de noviembre al 2 de diciembre de 2026. Registra **50 commits sin fusiones de cinco autores** y **cinco pull requests integrados**. El intervalo mensual incluye trabajo anterior al Sprint 3 y sirve como contexto. Los aportes del sprint se sustentan con los commits de la tabla.

![GitHub Pulse de SafeDiary-Android con el resumen mensual de actividad y el gráfico de autores](../assets/images/chap4/sprint-3/github-pulse-android.jpg)

##### SafeDiary Clinical (Flutter)

La vista mensual de [GitHub Pulse de SafeDiary_Flutter](https://github.com/MindClusterUPC/SafeDiary_Flutter/pulse) abarca del 2 de noviembre al 2 de diciembre de 2026. Registra **dos autores, 12 commits en `main` y 15 en todas las ramas**, excluidas las fusiones. El gráfico muestra 11 y 4 contribuciones. Pulse registra cero pull requests y cero issues activos en ese intervalo. El período mensual incluye actividad previa al Sprint 3.

![GitHub Pulse de SafeDiary Flutter del 2 de noviembre al 2 de diciembre de 2026, con dos autores y 15 commits en todas las ramas](../assets/images/chap4/sprint-3/github-pulse-flutter.png)

| Integrante | Aporte al Sprint 3 | Evidencia |
|---|---|---|
| Kamil Diaz | Ajustó la selección de horarios con precisión de minutos en la rama local de agenda. La evidencia local incluye casos de selección, solapamiento y disponibilidad. | Commit `6aedf48` y 24 pruebas aprobadas en la sección 4.2.3.5. |
| Juan Wang | Integró la incorporación del psicólogo en cuatro pasos, mejoró el acceso a disponibilidad y añadió la vista clínica con consentimiento. Corrigió la pérdida de estado del asistente y preparó la versión `v1.0.0`. | [Historial de Flutter](https://github.com/MindClusterUPC/SafeDiary_Flutter/commits/main/), commits `3584dfa`, `e578283`, `608f682` y `240edce`. |

## 4.3. Validation Interviews

### 4.3.1. Diseño de Entrevistas

Las entrevistas de validación buscan confirmar que el recorrido principal de SafeDiary es comprensible y útil para los dos segmentos objetivo. Cada entrevistado usa la aplicación instalada desde Firebase App Distribution mientras comparte pantalla, sin ayuda del entrevistador salvo que se bloquee.

| Aspecto | Paciente | Psicólogo |
|---|---|---|
| Perfil | Persona de 18 a 35 años que ha buscado o considera buscar apoyo psicológico | Psicólogo colegiado con práctica privada o en línea |
| Cantidad | 3 entrevistas | 3 entrevistas |
| Duración | 20 a 30 minutos | 20 a 30 minutos |
| Modalidad | Virtual (Meet o Teams), grabada con consentimiento | Virtual (Meet o Teams), grabada con consentimiento |

**Tareas para el paciente**

1. Crear una cuenta y revisar su perfil.
2. Escribir una nota en el diario usando al menos un formato y una pregunta guía.
3. Conversar con Diarito y abrir una nueva sesión.
4. Buscar un psicólogo, enviar una solicitud de contacto y reservar una cita.
5. Crear una rutina de autocuidado y marcarla como realizada.

**Tareas para el psicólogo**

1. Revisar las solicitudes de contacto recibidas.
2. Responder en el chat de coordinación y proponer un horario.
3. Revisar su agenda con la cita confirmada.

**Preguntas posteriores**

1. ¿Qué fue lo más fácil y lo más difícil de lo que hiciste?
2. ¿Hubo algún momento en que no supiste qué hacer? ¿Cuál?
3. ¿Sentiste que tus notas y conversaciones eran privadas? ¿Por qué?
4. ¿Usarías el diario y a Diarito entre sesiones con tu psicólogo? ¿Con qué frecuencia?
5. ¿Qué cambiarías o agregarías?

### 4.3.2. Registro de Entrevistas

Cada entrevista se registra con su ficha de perfil, enlace a la grabación, desempeño en las tareas y principales hallazgos.

| Campo | Valor |
|---|---|
| Entrevistado | José Asto |
| Segmento | Paciente |
| Edad / Distrito | 20 años, San Miguel |
| Fecha y duración | 13/11/2026 / 07:57 |
| Entrevistador | Kamil Diaz |
| Enlace a la grabación |https://upcedupe-my.sharepoint.com/:v:/g/personal/u202412316_upc_edu_pe/IQCw3-vVH8CMSrNBGjcoUU_oAUPiDtfk1T7GePS3m02U2qc?e=hbKSPv&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D |
| Tareas completadas sin ayuda | El entrevistador navegó y explicó la aplicación; el entrevistado solo respondió preguntas.|
| Principales hallazgos |Lo más fácil fue el apartado de "notas". Lo más difícil fue entender completamente la funcionalidad de "rutinas". Sugirió agregar videollamadas con psicólogos directamente en la aplicación. Considera útil la IA "diarito" como recordatorio y complemento a la terapia. |

| Campo | Valor |
|---|---|
| Entrevistado | Gabriel Ramirez Gutierrez |
| Segmento | Paciente |
| Edad / Distrito | 19 años, Puente Piedra |
| Fecha y duración | 12/11/2026 / 05:39 |
| Entrevistador | Santiago Vargas |
| Enlace a la grabación | https://upcedupe-my.sharepoint.com/:v:/g/personal/u202412316_upc_edu_pe/IQD6mGtFEBafTaZT7Q5ZX12EAbvGxgIXGwXhcFjE-6b_M28?e=dMU3CO|
| Tareas completadas sin ayuda |No se muestra interacción con la aplicación, el entrevistado responde preguntas sobre su experiencia previa con ella. |
| Principales hallazgos | Tuvo confusión inicial con las opciones de la app y sugirió un pequeño tutorial. Cree que se necesita una confirmación de que la información otorgada a la IA no está siendo usada para alimentarla y se mantiene en privado. Le gustaría un modo oscuro. |

![Captura de la entrevista de validación al paciente Piero Taype](../assets/images/chap4/validacion-paciente-piero.png)

| Campo | Valor |
|---|---|
| Entrevistado | Piero Mario Taype Orihuela |
| Segmento | Paciente |
| Edad / Distrito | 21 años, San Miguel |
| Fecha y duración | 03/12/2026 / 03:38 |
| Entrevistador | Marcelo Cuadros |
| Enlace a la grabación | https://upcedupe-my.sharepoint.com/:v:/g/personal/u202422890_upc_edu_pe/IQCew5JRKRxMQaIU0JvY2hw1AdVo6QViL3gKrsFDxaaDLzo?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=RpUh8q |
| Tareas completadas sin ayuda | Completó las tareas del recorrido sin bloqueos ni necesidad de asistencia; encontró muy intuitivo el uso de Diarito, aunque percibió fricción al salir de la aplicación para la reunión de la cita. |
| Principales hallazgos | Lo más fácil e intuitivo fue conversar con el chat de Diarito. Lo más difícil o molesto fue la gestión de la cita con el psicólogo por depender de una interfaz externa de reuniones, lo que sintió desconectado del chat y del resto de la aplicación. Asumió que sus notas y conversaciones eran privadas por pertenecer a su cuenta, pero señaló que faltan señales visuales o avisos dentro de la app que transmitan seguridad y privacidad. Indicó que usaría la app con frecuencia moderada y propósitos diferenciados: el diario como bloc de notas rápido durante la sesión con su psicólogo, y Diarito entre sesiones para desahogarse y ordenar ideas cuando el especialista no está disponible. Sugirió una interfaz más sobria y simple que transmita mayor calma, e integrar un sistema de videollamada dentro de la propia aplicación. |

![Captura de la entrevista de validación al psicólogo Josué Castro](../assets/images/chap4/validacion-psicologo-josue.png)

| Campo | Valor |
|---|---|
| Entrevistado | Josué Castro Barreta |
| Segmento | Psicólogo |
| Edad / Distrito | 23 años, La Perla |
| Fecha y duración | 13/11/2026 / 14:25 |
| Entrevistador | Juan Wang |
| Enlace a la grabación | https://upcedupe-my.sharepoint.com/:v:/g/personal/u202412316_upc_edu_pe/IQClWdqv9OTiQ6dOEOswVP-7AXtEk0W3Cf5EhZ-M9kNt5sQ?e=nveo8G |
| Tareas completadas sin ayuda | El entrevistado no tenía la aplicación instalada; el entrevistador la manejó y le mostró el flujo profesional completo: registro, perfil profesional, envío de credenciales a verificación, publicación de la ficha, configuración de disponibilidad, chat de coordinación, propuesta de horario y cita confirmada con enlace de videollamada. El entrevistado observó, hizo preguntas y respondió las preguntas de validación. |
| Principales hallazgos | Valoró que los psicólogos pasen por una verificación de credenciales (colegiatura, especialidad y documento) antes de publicar su ficha. Lo más difícil fue el calendario de disponibilidad, cuyos textos le parecieron muy pequeños. Echó en falta una guía o tutorial, tanto en la app de pacientes como en la de psicólogos, que explique dónde reservar una cita, cuándo se confirma, cuándo se recibe el pago y cuándo se habilita el acceso a la sesión. Su mayor preocupación era cómo se atienden los casos de riesgo, como tendencias suicidas; al ver que Diarito detecta la crisis y ofrece llamar de inmediato a la línea 113, consideró que el tema estaba bien resuelto. En general, describió la aplicación como interesante y novedosa. |

![Captura de la entrevista de validación al psicólogo Mateo Loechle](../assets/images/chap4/validacion-psicologo-mateo.png)

| Campo | Valor |
|---|---|
| Entrevistado | Mateo Italo Loechle Arias |
| Segmento | Psicólogo |
| Edad / Distrito | 23 años, Lince |
| Fecha y duración | 03/12/2026 / 05:31 |
| Entrevistador | Andrés Torres |
| Enlace a la grabación | https://upcedupe-my.sharepoint.com/:v:/g/personal/u202312557_upc_edu_pe/IQA4a2pGl_YARYM9LdiObQ_GAeTrvpqHVJKbcyhWYnkCckc?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=4KB3Wr |
| Tareas completadas sin ayuda | El entrevistador manejó la aplicación con un perfil de psicólogo de prueba y le mostró el recorrido profesional: perfil (información, monto de la consulta, cuenta verificada y configuración), agenda semanal con configuración de horarios y una sesión completada, lista de pacientes con sus conversaciones y la vista "Perfil IA y diario" (resumen del paciente y sus notas), y la configuración de pagos (monto por sesión, duración y moneda), título profesional e información adicional. El entrevistado observó el recorrido y respondió las preguntas de validación; afirmó haber entendido todo el flujo sin perderse en ningún momento. |
| Principales hallazgos | Lo más fácil fue llevar el registro de sus pacientes: hoy suele usar WhatsApp, donde los chats de pacientes nuevos se pierden, y valoró que la app separe solicitudes y chats. No encontró nada difícil; describió la aplicación como muy intuitiva y sencilla, y destacó que permite modificar sus horarios rápidamente. Percibió que la privacidad se respeta, ya que cada paciente tiene su propio chat y sus notas separadas. Usaría el diario y Diarito entre sesiones: trabaja con un enfoque cognitivo y suele dejar pequeñas tareas de registro emocional (por ejemplo, anotar cuándo el paciente se siente frustrado o enojado) para llevar esos datos a la consulta. Como mejora, sugirió integrar el registro HIS que se usa en los establecimientos de salud públicos, ya que actualmente no está automatizado ni digitalizado. |

![Captura de la entrevista de validación al psicólogo Adrián Villaverde](../assets/images/chap4/validacion-psicologo-adrian.png)

| Campo | Valor |
|---|---|
| Entrevistado | Adrián Villaverde |
| Segmento | Psicólogo |
| Edad / Distrito | 24 años, Comas |
| Fecha y duración | 04/12/2026 / 06:33 |
| Entrevistador | Santiago Vargas |
| Enlace a la grabación | https://upcedupe-my.sharepoint.com/:v:/g/personal/u202416706_upc_edu_pe/IQCbRkgxI8h_TZoOzf7uYj17AXV_PlsyV1RGWjMK4ZGgHpM?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=foC05u |
| Tareas completadas sin ayuda | El entrevistador presentó el flujo profesional de SafeDiary Clinical con un perfil de prueba: ficha profesional (tarifa pública, especialidades, verificación y publicación), agenda semanal en hora de Lima con configuración de disponibilidad, gestión de solicitudes y chat de coordinación con propuesta de horarios, detalle de cita (acceso a videollamada externa, cierre operativo y consulta de contexto autorizado) y la vista de pagos con configuración de Stripe Connect. El entrevistado comprendió la navegación general sin mayores dificultades, salvo dudas menores al ubicar el contexto autorizado dentro del detalle de la cita y al entender que una propuesta no bloquea el horario hasta que el paciente acepta y paga. |
| Principales hallazgos | Lo más fácil fue separar las solicitudes entrantes de los pacientes activos y proponer horarios desde el mismo chat viendo los bloques libres, evitando el desorden de coordinar por WhatsApp o redes sociales. Lo más incómodo fue que la disponibilidad semanal reemplaza toda la configuración anterior en lugar de permitir ediciones puntuales, ver a los pacientes solo como `Paciente #ID` y la falta de historial de ingresos o retiros en la pestaña de pagos. Valoró positivamente las garantías de privacidad, en especial que el diario no se comparta automáticamente y que el resumen solo se consulte con permiso vigente del paciente. Afirmó que usaría el resumen emocional semanalmente antes de cada sesión para trabajar con jóvenes y universitarios. Como mejoras propuso añadir un módulo privado de notas clínicas de evolución, mostrar nombre y contacto de emergencia tras confirmar la cita, habilitar edición parcial de horarios, completar el historial de ingresos/retiros e incorporar a futuro medios de pago locales como Yape o Plin. |

### 4.3.3. Evaluaciones según heurísticas

#### Tareas Evaluadas:
1. Acceso y navegación por la pantalla principal.
2. Exploración y redacción de notas en el módulo de Diario ("Notas").
3. Interacción dialógica con el asistente de IA "Diarito".
4. Exploración y configuración del módulo de Rutinas de autocuidado.
5. Consulta de profesionales y revisión de la agenda de citas.
6. Flujo profesional en SafeDiary Clinical: registro, envío de credenciales, publicación de ficha, disponibilidad, coordinación por chat y propuesta de horario.

#### Tareas no evaluadas en esta versión:
1. Entrada de diario por voz en tiempo real con transcripción continua.
2. Pasarela de pago y cobro directo con tarjeta dentro de la aplicación móvil.
3. Videollamada clínica bidireccional integrada.

Los hallazgos observados durante las sesiones de validación fueron analizados y ponderados bajo la escala de severidad del Anexo E del enunciado del curso.
* **Nivel 1 (Problema superficial):** De baja frecuencia o fácilmente superable; no requiere atención inmediata.
* **Nivel 2 (Problema menor):** Causa ligera duda o fricción; prioridad baja para resolver de cara al siguiente release.
* **Nivel 3 (Problema mayor):** Causa confusión significativa o desconfianza; debe asignársele alta prioridad.
* **Nivel 4 (Problema muy grave):** Impide al usuario continuar con el uso de la aplicación.

#### Tabla Resumen de Evaluación Heurística

| # | Problema observado | Heurística incumplida | Severidad | Recomendación |
|:---:|---|---|:---:|---|
| 1 | **Falta de claridad conceptual en el módulo de Rutinas:** Al usuario le resultó difícil comprender el propósito clínico y el funcionamiento de las actividades de bienestar, requiriendo explicación guiada para entender cuándo y cómo completarlas (Hallazgo de José Asto). | Arquitectura de Información: Claridad en el etiquetado y modelo conceptual / Usabilidad: Reconocimiento antes que recuerdo | 2 (Menor) | Añadir descripciones breves introductorias, tarjetas explicativas de beneficios y etiquetas de acción claras (ej. "Técnica de respiración de 3 min", "Pausa de gratitud") antes de iniciar cada ejercicio. |
| 2 | **Confusión inicial y ausencia de recorrido de inducción (Onboarding):** Ante la variedad de opciones en la pantalla inicial y la barra de navegación, el usuario experimentó desorientación inicial sobre qué acción tomar en su primer ingreso (Hallazgo de Gabriel Ramirez). | Usabilidad: Ayuda y documentación (Nielsen #10) / Diseño Inclusivo: Prevención de la sobrecarga cognitiva | 2 (Menor) | Implementar un tutorial breve de bienvenida (*onboarding tour* o tooltips de 3 pasos) que oriente al usuario en sus primeras acciones clave: check-in emocional, redacción en diario y chat con Diarito. |
| 3 | **Incertidumbre y falta de señales visuales de privacidad en diario e IA:** Los usuarios expresaron que no hay certeza ni indicadores visuales claros dentro de la interfaz que transmitan seguridad o confirmen que sus notas y conversaciones con Diarito se mantienen privadas y no entrenan modelos externos de IA (Hallazgos de Gabriel Ramirez y Piero Taype). | Usabilidad: Visibilidad del estado del sistema (Nielsen #1) / Diseño Inclusivo: Generación de confianza y seguridad psicológica | 3 (Mayor) | Incorporar una insignia o aviso destacado de privacidad cifrada en la cabecera de Diarito y del diario ("Conversación privada y protegida: tus datos no entrenan modelos de IA") con acceso directo a la política de consentimiento. |
| 4 | **Falta de soporte para tema oscuro (Dark Mode):** La interfaz actual solo ofrece una paleta clara (*Serene Sanctuary*), generando incomodidad visual en usuarios que acceden en horarios nocturnos para registrar emociones o insomnio (Hallazgo de Gabriel Ramirez). | Diseño Inclusivo: Ofrecer elección y flexibilidad / Usabilidad: Flexibilidad y eficiencia de uso (Nielsen #7) | 2 (Menor) | Implementar un selector de tema (Claro / Oscuro / Automático del sistema) en la configuración de la app, adaptando los colores de fondo y texto para reducir la fatiga visual nocturna. |
| 5 | **Desconexión en el acceso a la atención psicológica virtual:** Los usuarios percibieron fricción al tener que salir del chat y pasar a una plataforma externa para la videollamada, esperando una sesión integrada dentro de la propia aplicación (Hallazgos de José Asto y Piero Taype). | Usabilidad: Correspondencia entre el sistema y el mundo real (Nielsen #2) / Arquitectura de Información: Continuidad del flujo de servicio | 2 (Menor) | Incorporar un botón de acceso directo ("Entrar a sala segura") en la tarjeta de cita confirmada que enlace a una sala privada embebida con token temporal, unificando la experiencia en la misma app. |
| 6 | **Textos demasiado pequeños en el calendario de disponibilidad:** En SafeDiary Clinical, los días y horarios del calendario resultaron difíciles de leer para el psicólogo al configurar su disponibilidad (Hallazgo de Josué Castro). | Usabilidad: Diseño estético y minimalista (Nielsen #8) / Diseño Inclusivo: Legibilidad y tamaño de texto | 2 (Menor) | Aumentar el tamaño de la tipografía y de las zonas táctiles del calendario, respetar el escalado de fuente del sistema y destacar el día seleccionado. |
| 7 | **Falta de guía sobre el ciclo de la cita en la app profesional:** El psicólogo no encontró orientación sobre dónde gestionar las citas, cuándo se confirman, cuándo se recibe el pago y cuándo se habilita el acceso a la sesión; sugirió un tutorial tanto para psicólogos como para pacientes (Hallazgo de Josué Castro). | Usabilidad: Visibilidad del estado del sistema (Nielsen #1) y Ayuda y documentación (Nielsen #10) | 3 (Mayor) | Incorporar un onboarding inicial en SafeDiary Clinical y mostrar en el detalle de cada cita una línea de tiempo con sus estados (propuesta, aceptada, pagada, confirmada, sesión disponible) y el siguiente paso esperado. |
| 8 | **Densidad visual mejorable para transmitir calma:** El usuario sugirió una interfaz más sobria y simple para reducir estímulos visuales y reforzar una sensación de tranquilidad durante el uso cotidiano (Hallazgo de Piero Taype). | Usabilidad: Diseño estético y minimalista (Nielsen #8) / Diseño Inclusivo: Reducción de carga cognitiva | 1 (Superficial) | Simplificar elementos secundarios en las vistas principales, aumentar el espacio en blanco y priorizar una jerarquía visual serena y sobria. |

Como aspecto positivo, Josué Castro valoró la verificación de credenciales de los psicólogos y la derivación inmediata a la línea 113 cuando Diarito detecta una crisis, que era su principal preocupación sobre la plataforma.

## 4.4. Video About-the-Product

El video *About-the-Product* presenta el problema que resuelve SafeDiary, la propuesta de valor para pacientes y psicólogos, y una demostración de la aplicación conectada al backend: registro, diario, Diarito, búsqueda de psicólogo, reserva de cita y rutinas.

| Campo | Valor |
|---|---|
| Versión | Primera versión (AV2) |
| Duración | 3:03 |
| Enlace | [https://upcedupe-my.sharepoint.com/:v:/g/personal/u202416706_upc_edu_pe/IQCPOYuPyTOlRaF7NKb_1XQ-ATV8uLyLPWzo1TkCDMhMzv4?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=dEHgPd](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202416706_upc_edu_pe/IQCPOYuPyTOlRaF7NKb_1XQ-ATV8uLyLPWzo1TkCDMhMzv4?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=3NuoWw) |

![Captura representativa del video About-the-Product](../assets/images/chap4/video-about-the-product.jpg)

## 4.5. Video About-the-Team

El video *About-the-Team* presenta la experiencia de los involucrados detrás de SafeDiary, incluyendo aprendizajes, reflexiones y oportunidades de mejora.

| Campo | Valor |
|---|---|
| Versión | Primera versión (AV2) |
| Duración | 7:07 |
| Enlace | [https://upcedupe-my.sharepoint.com/:v:/g/personal/u202416706_upc_edu_pe/IQCgiPAv72SeRbzI9Ugdqj9iAUHn_EXumDTcq7MNsRgqSLk?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=mgIv8f](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202416706_upc_edu_pe/IQCgiPAv72SeRbzI9Ugdqj9iAUHn_EXumDTcq7MNsRgqSLk?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=LvZaTk) |

![Captura representativa del video About-the-Team](../assets/images/chap4/video-about-the-team.jpg)
