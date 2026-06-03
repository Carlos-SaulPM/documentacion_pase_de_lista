# SISTEMA DE PASE DE LISTA

El presente documento es una documentación sobre el sistema de pase de lista, un sistema desarrollado en tres plataformas tecnológicas diferentes que en conjunto conforman este sistema.

Las tres plataformas tecnológicas en el que se desarrollaron son las siguientes:

1. **BackEnd**

   Link: [GitHub Pase de lista API](https://github.com/Carlos-SaulPM/Pase_de_Lista_api.git)
   - Realizada en **_NodeJS_** con las siguientes librerias:

   ```js
      @prisma/adapter-mariadb: ^7.8.0
      bcryptjs: ^3.0.3
      cors: ^2.8.6
      dotenv: ^17.4.2
      express: ^5.2.1
      express-file-routing: ^3.1.0
      helmet: ^8.2.0
      jsonwebtoken: ^9.0.3
      mariadb: ^3.5.2
      morgan: ^1.10.1
      swagger-jsdoc: ^6.2.8
      swagger-ui-express: ^5.0.1
      zod: ^3.25.76
   ```

2. **FrontEnd Dashboard Web**

   Link: [GitHub Pase de lista Dashboard](https://github.com/Carlos-SaulPM/Pase_De_Lista_Dashboard.git)

- Realizado en **_React_** con **_NextJS_** y las siguientes librerias:

  ```js
  class-variance-authority: ^0.7.1
  clsx: ^2.1.1
  lucide-react: ^1.17.0
  next: 16.2.7
  radix-ui: ^1.4.3
  react: 19.2.4
  react-dom: 19.2.4
  recharts: ^3.8.0
  shadcn: ^4.10.0
  tailwind-merge: ^3.6.0
  tw-animate-css: ^1.4.0
  ```

3. **FrontEnd en Android Java**

- Realizado con las siguientes dependencias:

  Link: [GitHub Pase de lista AppMobile](https://github.com/Carlos-SaulPM/Pase_De_Lista_App_Mobile.git)

  ```java
  implementation(libs.appcompat)
    implementation(libs.material)
    implementation(libs.activity)
    implementation(libs.constraintlayout)
    implementation(libs.navigation.fragment)
    implementation(libs.navigation.ui)
    implementation(libs.lifecycle.viewmodel)
    implementation(libs.recyclerview)
    implementation(libs.cardview)
    implementation(libs.navigation.runtime)

    implementation(libs.retrofit)
    implementation(libs.retrofit.converter.gson)
    implementation(libs.okhttp)
    implementation(libs.okhttp.logging)
    implementation(libs.gson)

    implementation(platform(libs.firebase.bom))
    implementation(libs.firebase.messaging)
    implementation(libs.firebase.analytics)
    implementation(libs.zxing.core)
    implementation(libs.zxing.embedded)

    testImplementation(libs.junit)
    androidTestImplementation(libs.ext.junit)
    androidTestImplementation(libs.espresso.core)
  ```

## FLUJO DEL FUNCIONAMIENTO GENERAL

El sistema contiene tres tipos de usuarios para el funcionamiento integro del sistema, como lo son: el **alumno**, **profesor** y **administrador**.

1. El sistema comienza con el uso del **dashboard** y el usuario con rol de administrador.

   ![Inicio de sesion del pase de lista](./recursos/inicio_sesion_dashboard.png)

2. Una vez que el profesor existe en el sistema, el profesor puede agregar alumnos a su dashboard

   ![Profesor alta pase de lista](./recursos/alta_alumno_profesor_dashboard.png)
   ![Dashboard del profesor](image.png)

3. Una vez teniendo los tres roles comienza el funcionamiento general de la aplicación. Comenzando con el pase de asistencia, de tres formas diferentes, que funciona de la siguiente manera:
   - BLE
     - El **profesor** inicia sesión con sus credenciales en la aplicación mobile.
     - El **servidor** calcula automáticamente cuánto va a durar la clase y le regresa la hora exacta en formato Unix (Tiempo que ha transcurrido desde el 1 de enero de 1970)
     - El **celular del profesor** automáticamente va a detenerse cuando acabe el tiempo.
     - El **servidor** envía una notificación a los alumnos inscritos a través de un servicio de Firebase llamado Fire Cloud Messaging.
     - El **alumno** recibe la notificación del FCM, que contiene la llave secreta y el tiempo del servidor, todo esto para generar un Token seguro (TOTP) de 6 digitos.
     - El **celular del alumno** emite su matricula y el codigo de 6 digitos mediante el bluetooh.
     - El **celular del profesor** detecta esos datos, posteriormente cada 4 segundos envía los datos al **servidor** en un paquete (json).
     - El **servidor** valida, calculando el mismo token con los parametros y la **llave secreta**, el token recibido con el calculado y si son iguales manda una notificacion de su estado de asistencia al alumno (presente, retardo, falta, justificado).

- QR
  - La pantalla del profesor muestra un código QR en su celular.
  - El QR esta compuesto por el id de la clase, la ventana de segundos en la que esta (que configura el profesor) calculada con el tiempo Unix y usando la clave secreta crea un hash, que solo se toman sus ultimos 8 digitos.
  - El **alumno** abre la app y escanea el qr del celular del profesor.
  - Automáticamente el celular del alumno envía el token a un enpoint de la **API** del backend para validad los datos.
  - Si valida correctamente los datos el servidor, se manda un mensaje a través del FCM al alumno, notificandole su asistencia.

- Manual
  - La asistencia manual se aplica únicamente en la aplicación móvil del profesor.
  - Reliza una petición GET al endpoint de inscripciones, específicamente de los inscritos a su clase.
  - Se le muestra una lista con el nombre de todos los alumnos. En ella se muesrtran opciones para asignar su asistencia (PRESENTE, RETARDO, FALTA, JUSTIFICADO)
  - Una vez que el profesor ha seleccionado cada asistencia del alumno, se envía al **servidor** en un enpoint específico para la asistencia manual.
  - Del mismo modo, envía un mensaje a través del servicio FCM al celular del alumno para notificarle su asistencia.

### Notas:

En cualquier flujo del pase de asistencia, sea manual, qr o ble, al primer inicio de sesión del alumno o del profesor, se le obtendrá su **android_id**, un identificador único para el dispositivo android.

**Si intenta el alumno usar otro dispositivo que no sea el suyo**, entonces no podrá asignarse su pase de asistencia; ya que, el sistema solo envía la llave secreta a los dispositivos registrados en su primer inicio de sesión. Aunque todavía puede tener una manera de pasar asistencia para este caso, la manual.

## Diagramas generales del flujo de asistencia

### Flujo general

```mermaid
graph TB
    subgraph Android
        P[App Profesor]
        A[App Alumno]
    end
    subgraph Servidor
        API[API Express]
        DB[(MariaDB)]
    end
    FCM[Firebase]

    P <-->|HTTP| API
    A <-->|HTTP| API
    API <--> DB
    API --> FCM
    FCM -.->|notificaciones| A
    FCM -.->|notificaciones| P
    P -.->|escanea BLE| A
```

### Flujo de sesiones de asistencia

```mermaid
flowchart LR
    I[Iniciar sesion] --> Q{Método de Asistencia}
    Q -->|QR| QR[Genera QR con el token]
    Q -->|BLE| BLE[Obtiene llave secreta]
    Q -->|Manual| MAN[Carga lista alumnos]

    QR --> F[Notifica alumnos por FCM]
    BLE --> F
    MAN --> F
```

### Flujo con Bluetooh Beacon (BLE)

```mermaid
sequenceDiagram
    participant Prof as Profesor
    participant API as Servidor
    participant FCM as Firebase
    participant Alum as Alumno

    Note over Prof,Alum: Fase 1: Inicio de sesion
    Prof->>API: POST /asistencias/iniciar (metodo: BLE)
    API->>DB: Obtiene config (llaveSecreta, minutosDeTolerancia)
    API->>DB: Obtiene horario de hoy (horaInicio, horaFin)
    API-->>Prof: 200 (llaveSecreta, tiempoServidor, horaFinUnix)
    API->>FCM: Notifica a alumnos
    FCM-->>Alum: (llaveSecreta, tiempoServidor, claseId)

    Note over Alum: Fase 2: Calcular TOTP
    Alum->>Alum: offset = tiempoServidor - horaLocal
    Alum->>Alum: tiempoAjustado = horaLocal + offset
    Alum->>Alum: ventana = floor(tiempoAjustado / 15)
    Alum->>Alum: TOTP = HMAC-SHA1(alumnoId + "|" + ventana, llaveSecreta)
    Note over Alum: HMAC-SHA1 da 20 bytes.<br>Se toman los ultimos 4 bytes y se convierten<br>a entero de 6 digitos (mod 10^6).

    loop Mientras no reciba confirmacion
        Alum->>Alum: Emite beacon BLE: "alumnoId:TOTP_6"
    end

    Note over Prof: Fase 3: Escaneo y batch
    loop Cada 4 segundos
        Prof->>Prof: Escanea beacons BLE
        Note over Prof: Filtra por RSSI >= distanciaRssi<br>(valor configurable por clase)
        Prof->>API: POST /asistencias/ble-batch (alumnoId, estado, totp)
        API->>API: 1. Filtra duplicados intra-lote
        API->>API: 2. Revisa idempotencia en BD
        alt Ya registrado
            API-->>Prof: Omitido (ya existe)
        else No registrado
            API->>API: 3. Valida TOTP
            Note over API: Calcula ventana actual y anterior.<br>Compara HMAC-SHA1(alumnoId|ventana, llaveSecreta)[:6]
            alt TOTP invalido
                API->>API: estado = FALTA
            else TOTP valido
                API->>API: 4. Revisa tolerancia
                Note over API: minutosActual (CDMX) > horaInicio + tolerancia?<br>Si -> estado = RETARDO<br>No -> estado = PRESENTE
                API->>DB: Guarda asistencia
                API->>FCM: Notifica alumno
                FCM-->>Alum: Detener beacon
            end
            API-->>Prof: 200 (resultado del lote)
        end
    end
```

### Flujo con QR

```mermaid
sequenceDiagram
    participant Prof as Profesor
    participant API as Servidor
    participant FCM as Firebase
    participant Alum as Alumno

    Prof->>API: POST /asistencias/iniciar (metodo: QR)
    API-->>Prof: 200 (qrToken, tiempoServidor, horaFinUnix)

    loop Cada 15 segundos
        Prof->>Prof: Genera QR nuevo (claseId:ventana:HMAC-SHA256)
    end

    Alum->>Alum: Escanea QR con la camara
    Alum->>API: POST /asistencias (claseId, qrToken, metodo: QR)
    API->>API: 1. Valida que el QR no haya expirado
    API->>API: 2. Revisa si ya tiene asistencia registrada

    alt Ya registrado
        API-->>Alum: 200 (esDuplicado: true)
    else No registrado
        API->>API: 3. Compara hora actual vs horaInicio + minutosDeTolerancia
        Note over API: minutosActual (CDMX) > horaInicio (CDMX) + tolerancia?<br>Si -> estado = RETARDO<br>No -> estado = PRESENTE
        API->>DB: Guarda asistencia (estado: PRESENTE o RETARDO)
        API->>FCM: Notifica a alumno y profesor
        FCM-->>Alum: Asistencia confirmada
        FCM-->>Prof: Alumno registrado
        API-->>Alum: 201 (asistencia guardada)
        Prof->>API: Refresca lista
        API-->>Prof: Alumnos con asistencia
    end
```

### Flujo manual

```mermaid
sequenceDiagram
    participant Prof as Profesor
    participant API as Servidor
    participant FCM as Firebase
    participant Alum as Alumno

    Prof->>API: GET /inscripciones/{claseId}
    API-->>Prof: Lista de alumnos del grupo

    Prof->>Prof: Selecciona estado por alumno
    Note over Prof: Estados disponibles:<br>PRESENTE, FALTA, RETARDO, JUSTIFICADO

    Prof->>API: POST /asistencias/manual (claseId, registros[])
    API->>API: Filtra duplicados intra-lote
    API->>API: Revisa idempotencia en BD
    API->>DB: Guarda solo los nuevos
    API->>FCM: Notifica a cada alumno registrado
    FCM-->>Alum: Estado actualizado
    API->>FCM: Notifica al profesor
    FCM-->>Prof: Alumno registrado
    API-->>Prof: Asistencias guardadas
```
