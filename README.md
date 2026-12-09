# ACADEMIA DE FÚTBOL "Gol & Formación"

## Miembros del grupo L6-DF-8

1. Urbano Castro, Ignacio
2. Lorenzo Raposo, Daniel
3. Romero Gómez, Rafael
4. Camargo Moral, Julian

## 1. Introducción al problema

La Academia de Fútbol "Gol & Formación" empezó como una pequeña escuela de barrio y hoy es un club formativo con varios equipos por temporada. Su actividad es exclusivamente deportiva y formativa: no compite en categorías profesionales ni gestiona socios abonados.

**Clientes y usuarios.** El cliente es la dirección de la academia. Los usuarios del sistema son:

- **Gestores**: personal administrativo que organiza equipos, alquila los campos donde se entrena, programa las sesiones y controla las cuotas.
- **Jugadores**: alumnos de la academia, que pagan una cuota mensual, pertenecen a uno o varios equipos y asisten a las sesiones de entrenamiento.

**Situación actual.** La academia no tiene campos propios: alquila instalaciones municipales y privadas. Las plantillas, el calendario de entrenamientos y los pagos se llevan en hojas de cálculo separadas y en mensajes de grupo.

**Problemas detectados.**

- Jugadores que entrenan sin tener pagada la cuota del mes, porque nadie cruza la lista de asistencia con la de pagos.
- Jugadores apuntados a sesiones de un equipo que no es el suyo.
- Equipos con más jugadores de los que el cuerpo técnico puede atender.
- Sesiones programadas en campos que ya no están disponibles (alquiler finalizado o instalación cerrada).
- No hay un registro fiable del rendimiento de cada jugador a lo largo de la temporada.

**Expectativas.** La dirección quiere una base de datos única que:

- impida registrar asistencias de jugadores que no han pagado el mes, que no son del equipo o que superan el cupo;
- solo permita programar sesiones en campos activos;
- ofrezca listados de jugadores, calendario de sesiones, morosos del mes y rendimiento por sesión.

> Fuera del alcance de este proyecto quedan el cuerpo técnico (entrenadores) y la gestión de categorías por edad; la categoría de un equipo forma parte de su nombre de grupo (por ejemplo, "Alevín A").

## 2. Glosario de términos

* **Campo:** instalación deportiva que un Gestor alquila para los entrenamientos. Se registra su ubicación y su estado (activo o inactivo).
* **Cuota mensual:** pago que cada jugador debe realizar cada mes para poder entrenar. Se considera pagado un mes si existe al menos un Pago del jugador con fecha en ese mes.
* **Equipo:** grupo de jugadores de una temporada concreta. Se identifica por la pareja grupo y temporada, y tiene como máximo 25 jugadores.
* **Estado (de un campo):** indica si el campo se puede usar (activo) o no (inactivo). Solo se programan sesiones en campos activos.
* **Gestor:** usuario que administra la academia: alquila campos, organiza equipos y sesiones y registra pagos y asistencias.
* **Grupo:** nombre del equipo dentro de una temporada, que incluye su categoría y letra (por ejemplo, "Alevín A", "Cadete B").
* **Jugador:** usuario que es alumno de la academia. Además de los datos de usuario, se registra su fecha de nacimiento. Realiza pagos, juega en equipos y participa en sesiones.
* **Pago:** abono de un jugador, con importe y fecha.
* **Participación:** asistencia de un jugador a una sesión de entrenamiento, con la fecha en que acude y el rendimiento obtenido.
* **Rendimiento:** valoración entera de 0 a 10 de la actuación de un jugador en una sesión.
* **Sesión de entrenamiento:** entrenamiento de un equipo en un campo, con fecha y hora de inicio y de fin.
* **Temporada:** periodo deportivo anual, expresado como "2026/2027".
* **Usuario:** persona registrada en el sistema, con email, contraseña, nombre y teléfono. Todo usuario es Jugador o Gestor, y no puede ser ambas cosas.

## 3. Visión general del sistema

### 3.1. Requisitos generales

* **RG-01. Gestión de usuarios:** registrar a gestores y jugadores con sus credenciales de acceso.
* **RG-02. Gestión de equipos:** organizar a los jugadores en equipos por grupo y temporada, respetando el cupo máximo.
* **RG-03. Gestión de campos y sesiones:** registrar los campos alquilados y programar sesiones de entrenamiento en ellos.
* **RG-04. Control de cuotas:** registrar los pagos y detectar a los jugadores que no han pagado el mes.
* **RG-05. Seguimiento deportivo:** registrar la asistencia y el rendimiento de cada jugador en cada sesión y consultarlos.

### 3.2. Usuarios del sistema

| **Tipo de actor** | **Rol / perfil** | **Descripción** |
| :--- | :--- | :--- |
| **Gestor** | Personal administrativo | Alquila campos, organiza equipos, programa sesiones y registra pagos y asistencias. Consulta todos los listados. |
| **Jugador** | Alumno de la academia | Paga la cuota mensual, juega en equipos y asiste a las sesiones. |

Ambos tienen las credenciales y datos de contacto de Usuario (`email`, `contraseña`, `nombre`, `telefono`). Todo usuario es exactamente de uno de los dos tipos.

## 4. Catálogo de requisitos

### 4.1. Requisitos funcionales

#### RF-01. Listado de jugadores con equipo, pagos y rendimiento

**Como** Gestor
**quiero** obtener un listado de todos los jugadores con su equipo y temporada, el total que han pagado y su rendimiento medio
**para** tener una visión global de la plantilla de la academia.

**Pruebas de aceptación**

* Se registra un jugador nuevo, se pide el listado y aparece con total pagado 0 y rendimiento medio 0.
* Se registra un pago de 45 € a un jugador y su total pagado aumenta en 45 €.
* Un jugador con participaciones de rendimiento 6 y 8 aparece con rendimiento medio 7.
* Un jugador que no pertenece a ningún equipo aparece igualmente en el listado, sin grupo ni temporada.

---

#### RF-02. Calendario de sesiones por campo

**Como** Gestor
**quiero** consultar las sesiones programadas, ordenadas por fecha, con el campo, su estado, el gestor que lo alquila y el equipo
**para** organizar el uso de los campos.

**Pruebas de aceptación**

* Se programa una sesión y aparece en el calendario con su campo, gestor y equipo.
* Las sesiones aparecen ordenadas por fecha y hora de inicio.

---

#### RF-03. Informe de morosos del mes

**Como** Gestor
**quiero** obtener la lista de jugadores con equipo que no tienen ningún pago en el mes actual, con su teléfono
**para** reclamarles la cuota.

**Pruebas de aceptación**

* Un jugador sin pagos en el mes actual aparece en el informe con su nombre, equipo y teléfono.
* Se registra un pago del jugador con fecha del mes actual y deja de aparecer en el informe.

---

#### RF-04. Asistencia y rendimiento por sesión

**Como** Gestor
**quiero** consultar, para cada sesión, qué jugadores asistieron y con qué rendimiento
**para** hacer el seguimiento deportivo de los equipos.

**Pruebas de aceptación**

* Se registra la participación de un jugador en una sesión y aparece en el listado con la fecha y el rendimiento.
* Una sesión sin participaciones no aparece en el listado.

---

### 4.1.1. Requisitos de información

#### RI-01. Usuarios

**Como** Gestor
**quiero** disponer de la siguiente información sobre los usuarios: email, contraseña, nombre y teléfono, y si son jugadores o gestores
**para** que puedan identificarse en el sistema y contactar con ellos.

**Pruebas de aceptación**

* Se registra un usuario con todos sus datos y aparece en los listados.
* Se intenta registrar un usuario con un email ya registrado y se recibe un error.
* No se permiten usuarios sin alguno de sus datos.
* Todo usuario registrado es jugador o gestor, nunca los dos.

---

#### RI-02. Jugadores

**Como** Gestor
**quiero** disponer de la fecha de nacimiento de cada jugador y de los equipos en los que juega
**para** organizar las plantillas.

**Pruebas de aceptación**

* Se registra un jugador con su fecha de nacimiento y se le asigna un equipo; aparece en el listado de RF-01 con ese equipo.
* No se permite registrar un jugador sin fecha de nacimiento.

---

#### RI-03. Gestores

**Como** Gestor
**quiero** saber qué campos alquila cada gestor
**para** saber a quién dirigirse por cada instalación.

**Pruebas de aceptación**

* Se registra un campo alquilado por un gestor y aparece ese gestor como responsable en el calendario (RF-02).

---

#### RI-04. Equipos

**Como** Gestor
**quiero** disponer del grupo y la temporada de cada equipo y de sus jugadores
**para** organizar la academia por temporadas.

**Pruebas de aceptación**

* Se registra un equipo con grupo y temporada y aparece en los listados.
* Se intenta registrar un segundo equipo con el mismo grupo y la misma temporada y se recibe un error.

---

#### RI-05. Sesiones de entrenamiento

**Como** Gestor
**quiero** disponer de la fecha y hora de inicio y de fin de cada sesión, del equipo que entrena y del campo donde se realiza
**para** planificar los entrenamientos.

**Pruebas de aceptación**

* Se registra una sesión con su equipo y su campo, y aparece en el calendario (RF-02).
* Se intenta registrar una sesión cuya hora de fin es anterior a la de inicio y se recibe un error.
* Al eliminar un equipo se eliminan también sus sesiones.

---

#### RI-06. Participaciones

**Como** Gestor
**quiero** disponer, para cada jugador y sesión, de la fecha en que acudió y del rendimiento obtenido
**para** hacer el seguimiento de la asistencia y del rendimiento.

**Pruebas de aceptación**

* Se registra la participación de un jugador en una sesión y aparece en el listado de RF-04.
* Se intenta registrar una participación con fecha de asistencia distinta del día de la sesión y se recibe un error.

---

#### RI-07. Pagos

**Como** Gestor
**quiero** disponer del importe y la fecha de cada pago y del jugador que lo realiza
**para** controlar las cuotas.

**Pruebas de aceptación**

* Se registra un pago y aumenta el total pagado del jugador en RF-01.
* Se intenta registrar un pago con importe 0 o negativo y se recibe un error.

---

#### RI-08. Campos

**Como** Gestor
**quiero** disponer de la ubicación y el estado (activo o inactivo) de cada campo y del gestor que lo alquila
**para** gestionar las instalaciones.

**Pruebas de aceptación**

* Se registra un campo con ubicación, estado y gestor y aparece en el calendario cuando tiene sesiones.
* Se intenta registrar un campo con un estado distinto de activo o inactivo y se recibe un error.

---

### 4.1.2. Reglas de negocio

#### RN-01. Cuota pagada para entrenar

**Como** Gestor
**quiero** que un jugador no pueda participar en una sesión si no tiene ningún pago en el mes de esa sesión
**para** asegurar el cobro de las cuotas.

**Pruebas de aceptación**

* Se registra la participación de un jugador con un pago de noviembre en una sesión de noviembre y no se recibe ningún error.
* Se intenta registrar la participación de un jugador cuyo último pago es de octubre en una sesión de noviembre y se recibe un error de cuota no pagada.

---

#### RN-02. Rendimiento entre 0 y 10

**Como** Gestor
**quiero** que el rendimiento de una participación sea un valor entre 0 y 10
**para** que las valoraciones sean comparables.

**Pruebas de aceptación**

* Se registran participaciones con rendimiento 0, 5 y 10 y no se recibe ningún error.
* Se intenta registrar una participación con rendimiento 11 o -1 y se recibe un error.

---

#### RN-03. Solo se entrena con el propio equipo

**Como** Gestor
**quiero** que un jugador solo pueda participar en sesiones de equipos a los que pertenece
**para** que cada sesión tenga solo a jugadores de su plantilla.

**Pruebas de aceptación**

* Se registra la participación de un jugador de Alevín A en una sesión de Alevín A y no se recibe ningún error.
* Se intenta registrar la participación de un jugador de Cadete B en una sesión de Alevín A y se recibe un error.
* Se intenta cambiar el equipo de una sesión que ya tiene participaciones y se recibe un error.

---

#### RN-04. Máximo 25 jugadores por equipo

**Como** Gestor
**quiero** que un equipo no tenga más de 25 jugadores
**para** que el entrenamiento sea atendible.

**Pruebas de aceptación**

* Se asignan 25 jugadores a un equipo y no se recibe ningún error.
* Se intenta asignar un jugador número 26 y se recibe un error.
* Se intenta mover a un jugador de otro equipo a uno que ya tiene 25 y se recibe un error.

---

#### RN-05. Solo se entrena en campos activos

**Como** Gestor
**quiero** que solo se puedan programar sesiones en campos con estado activo
**para** no programar entrenamientos en instalaciones no disponibles.

**Pruebas de aceptación**

* Se programa una sesión en un campo activo y no se recibe ningún error.
* Se intenta programar una sesión en un campo inactivo y se recibe un error.

---

## 4.2. Mapa de historias de usuario

| Requisito general | Historias de usuario |
| :--- | :--- |
| **RG-01. Gestión de usuarios** | RI-01, RI-02, RI-03, RNF-01 |
| **RG-02. Gestión de equipos** | RI-04, RN-04, RF-01 |
| **RG-03. Gestión de campos y sesiones** | RI-05, RI-08, RN-05, RF-02 |
| **RG-04. Control de cuotas** | RI-07, RN-01, RF-03 |
| **RG-05. Seguimiento deportivo** | RI-06, RN-02, RN-03, RF-04 |

## 4.3. Requisitos no funcionales

#### RNF-01. Contraseñas cifradas

**Como** Jugador o Gestor
**quiero** que mi contraseña se guarde cifrada en la base de datos
**para** que nadie pueda leerla aunque acceda a los datos.

**Prueba de aceptación:** se registra un usuario y en la tabla de usuarios solo aparece el hash SHA-256 de su contraseña, nunca la contraseña en claro.

#### RNF-02. Validación automática de los datos

**Como** Gestor
**quiero** que la base de datos rechace automáticamente los datos que incumplen las reglas de negocio
**para** no guardar datos incorrectos por descuido, aunque se introduzcan desde distintas aplicaciones.

**Prueba de aceptación:** cada una de las pruebas de aceptación de RN-01 a RN-05 que espera un error lo recibe al ejecutarla directamente contra la base de datos, sin pasar por ninguna aplicación.

#### RNF-03. Compatibilidad con MariaDB

**Como** dirección de la academia
**quiero** que la base de datos funcione en un servidor MariaDB
**para** usar software libre sin costes de licencia.

**Prueba de aceptación:** los scripts 1 a 5 se ejecutan en orden sobre una base de datos vacía de MariaDB sin errores, y se pueden volver a ejecutar.

-- fin entregable 1 --

## 5. Modelo conceptual

### 5.1. Diagrama de clases UML

```mermaid
classDiagram
direction TB

class Usuario {
  email
  contraseña
  nombre
  telefono
}
class Jugador {
  fechaNacimiento
}
class Gestor
class Equipo {
  grupo
  temporada
}
class Pago {
  importe
  fecha
}
class SesionEntrenamiento {
  fechaHoraInicio
  fechaHoraFin
}
class Participacion {
  fechaAcude
  Integer rendimiento
}
class Campo {
  ubicacion
  Estado estado
}
class Estado {
  <<enumeration>>
  activo
  inactivo
}

Usuario <|-- Jugador
Usuario <|-- Gestor
Jugador "0..25" -- "*" Equipo : juegaEn
Jugador "1" -- "*" Pago : realiza
Equipo "1" *-- "*" SesionEntrenamiento : tiene
Jugador "*" -- "*" SesionEntrenamiento : entrena
Participacion .. Jugador : clase de asociación
Participacion .. SesionEntrenamiento : clase de asociación
Gestor "1" -- "*" Campo : alquila
SesionEntrenamiento "*" -- "1" Campo : seUbicaEn
Campo ..> Estado

note for Usuario "{R07 completa, disjunta}"
note for Equipo "{R04 máx. 25 jugadores} {R06 grupo y temporada únicos}"
note for Participacion "{R01 pago del mes} {R02 rendimiento 0..10} {R03 jugador del equipo} {R09 fechaAcude = día de la sesión}"
note for SesionEntrenamiento "{R05 campo activo} {R08 fin posterior al inicio}"
```

> `Participacion` es la clase de asociación de `entrena` (Jugador–SesionEntrenamiento). Mermaid no tiene notación nativa para clases de asociación, por eso se dibuja con dos líneas discontinuas.
>
> `Equipo *-- SesionEntrenamiento` es una composición: una sesión pertenece a un único equipo y desaparece si se elimina el equipo.

#### Restricciones del modelo

| ID | Contexto | Restricción (lenguaje natural) | Restricción (OCL) | Requisito |
|----|----------|--------------------------------|-------------------|-----------|
| R01 | `Participacion` | El jugador tiene algún pago en el mes de la sesión. | `context Participacion inv R01: self.jugador.pago->exists(p \| p.fecha.month() = self.sesionEntrenamiento.fechaHoraInicio.month() and p.fecha.year() = self.sesionEntrenamiento.fechaHoraInicio.year())` | RN-01 |
| R02 | `Participacion` | El rendimiento está entre 0 y 10. | `context Participacion inv R02: self.rendimiento >= 0 and self.rendimiento <= 10` | RN-02 |
| R03 | `Participacion` | El jugador pertenece al equipo de la sesión. | `context Participacion inv R03: self.sesionEntrenamiento.equipo.jugador->includes(self.jugador)` | RN-03 |
| R04 | `Equipo` | Un equipo no tiene más de 25 jugadores (también expresado en la multiplicidad `0..25`). | `context Equipo inv R04: self.jugador->size() <= 25` | RN-04 |
| R05 | `SesionEntrenamiento` | La sesión se realiza en un campo activo. | `context SesionEntrenamiento inv R05: self.campo.estado = Estado::activo` | RN-05 |
| R06 | `Equipo` | No hay dos equipos con el mismo grupo y temporada. | `context Equipo inv R06: Equipo.allInstances()->isUnique(e \| Tuple{g = e.grupo, t = e.temporada})` | RI-04 |
| R07 | `Usuario` | Todo usuario es Jugador o Gestor, y solo uno de los dos. | `{completa, disjunta}` | RI-01 |
| R08 | `SesionEntrenamiento` | La sesión termina después de empezar. | `context SesionEntrenamiento inv R08: self.fechaHoraFin > self.fechaHoraInicio` | RI-05 |
| R09 | `Participacion` | La fecha de asistencia es el día de la sesión. | `context Participacion inv R09: self.fechaAcude = self.sesionEntrenamiento.fechaHoraInicio.date()` | RI-06 |

---

### 5.2. Escenarios de prueba

Los datos de estos escenarios son los mismos que carga el script `5.script_poblado_tablas.sql`, que además ejecuta cada escenario (procedimiento `PR_EJECUTAR_ESCENARIOS`).

**Datos comunes:** la gestora Marta Gómez alquila el Polideportivo Norte (activo) y el Campo Municipal Sur (inactivo). Lucas Martín y Ana Ruiz juegan en Alevín A (2026/2027); Pablo Díaz juega en Cadete B (2026/2027). Lucas pagó 45 € el 02/11/2026, Ana pagó 45 € el 03/10/2026 y Pablo pagó 50 € el 05/11/2026. Alevín A entrena en el Polideportivo Norte el 10/11/2026 y el 17/11/2026, de 17:00 a 18:30.

#### Escenario 1: participación válida

- **Acción:** registrar que Lucas acude a la sesión del 10/11/2026 con rendimiento 8.
- **Resultado esperado:** se acepta; se cumplen R01, R02, R03 y R09.

```mermaid
classDiagram
direction LR
class g1["g1 : Gestor"] {
  nombre = Marta Gómez
  telefono = 600111222
}
class c1["c1 : Campo"] {
  ubicacion = Polideportivo Norte
  estado = activo
}
class eq1["eq1 : Equipo"] {
  grupo = Alevín A
  temporada = 2026/2027
}
class j1["j1 : Jugador"] {
  nombre = Lucas Martín
  fechaNacimiento = 2015-05-12
}
class pg1["pg1 : Pago"] {
  importe = 45.00
  fecha = 2026-11-02
}
class s1["s1 : SesionEntrenamiento"] {
  fechaHoraInicio = 2026-11-10 17:00
  fechaHoraFin = 2026-11-10 18:30
}
class p1["p1 : Participacion"] {
  fechaAcude = 2026-11-10
  rendimiento = 8
}
g1 -- c1 : alquila
j1 -- eq1 : juegaEn
j1 -- pg1 : realiza
eq1 *-- s1 : tiene
s1 -- c1 : seUbicaEn
j1 -- s1 : entrena
p1 .. j1
p1 .. s1
```

#### Escenario 2: jugadora sin pago del mes (incumple R01)

- **Acción:** registrar que Ana acude a la sesión del 10/11/2026 con rendimiento 7.
- **Resultado esperado:** se rechaza, porque Ana no tiene ningún pago de noviembre.

```mermaid
classDiagram
direction LR
class eq1["eq1 : Equipo"] {
  grupo = Alevín A
  temporada = 2026/2027
}
class j2["j2 : Jugador"] {
  nombre = Ana Ruiz
}
class pg2["pg2 : Pago"] {
  importe = 45.00
  fecha = 2026-10-03
}
class s1["s1 : SesionEntrenamiento"] {
  fechaHoraInicio = 2026-11-10 17:00
  fechaHoraFin = 2026-11-10 18:30
}
class p2["p2 : Participacion"] {
  fechaAcude = 2026-11-10
  rendimiento = 7
}
j2 -- eq1 : juegaEn
j2 -- pg2 : realiza
eq1 *-- s1 : tiene
p2 .. j2
p2 .. s1
note for p2 "INVÁLIDA: no hay pago de noviembre (R01)"
```

#### Escenario 3: rendimiento fuera de rango (incumple R02)

- **Acción:** registrar que Lucas acude a la sesión del 17/11/2026 con rendimiento 11.
- **Resultado esperado:** se rechaza. Con 0, 5 o 10 se aceptaría.

```mermaid
classDiagram
direction LR
class j1["j1 : Jugador"] {
  nombre = Lucas Martín
}
class s2["s2 : SesionEntrenamiento"] {
  fechaHoraInicio = 2026-11-17 17:00
  fechaHoraFin = 2026-11-17 18:30
}
class p3["p3 : Participacion"] {
  fechaAcude = 2026-11-17
  rendimiento = 11
}
p3 .. j1
p3 .. s2
note for p3 "INVÁLIDA: rendimiento fuera de 0..10 (R02)"
```

#### Escenario 4: jugador de otro equipo (incumple R03)

- **Acción:** registrar que Pablo (Cadete B) acude a la sesión de Alevín A del 10/11/2026.
- **Resultado esperado:** se rechaza, aunque Pablo tiene pagado noviembre.

```mermaid
classDiagram
direction LR
class eq1["eq1 : Equipo"] {
  grupo = Alevín A
  temporada = 2026/2027
}
class eq2["eq2 : Equipo"] {
  grupo = Cadete B
  temporada = 2026/2027
}
class j3["j3 : Jugador"] {
  nombre = Pablo Díaz
}
class s1["s1 : SesionEntrenamiento"] {
  fechaHoraInicio = 2026-11-10 17:00
}
class p4["p4 : Participacion"] {
  fechaAcude = 2026-11-10
  rendimiento = 9
}
j3 -- eq2 : juegaEn
eq1 *-- s1 : tiene
p4 .. j3
p4 .. s1
note for p4 "INVÁLIDA: j3 no juega en eq1 (R03)"
```

#### Escenario 5: equipo completo (incumple R04)

- **Precondición:** el equipo Infantil A (2026/2027) tiene 25 jugadores.
- **Acción:** asignar a Infantil A un jugador número 26.
- **Resultado esperado:** se rechaza.

```mermaid
classDiagram
direction LR
class eq3["eq3 : Equipo"] {
  grupo = Infantil A
  temporada = 2026/2027
}
class j1_25["j1..j25 : Jugador"]
class j26["j26 : Jugador"] {
  nombre = Jugador Infantil 26
}
j1_25 -- eq3 : juegaEn
j26 -- eq3 : juegaEn
note for j26 "INVÁLIDO: sería el jugador 26 (R04)"
```

#### Escenario 6: sesión en un campo inactivo (incumple R05)

- **Acción:** programar una sesión de Alevín A el 24/11/2026 en el Campo Municipal Sur.
- **Resultado esperado:** se rechaza, porque el campo está inactivo.

```mermaid
classDiagram
direction LR
class eq1["eq1 : Equipo"] {
  grupo = Alevín A
  temporada = 2026/2027
}
class c2["c2 : Campo"] {
  ubicacion = Campo Municipal Sur
  estado = inactivo
}
class s3["s3 : SesionEntrenamiento"] {
  fechaHoraInicio = 2026-11-24 17:00
  fechaHoraFin = 2026-11-24 18:30
}
eq1 *-- s3 : tiene
s3 -- c2 : seUbicaEn
note for s3 "INVÁLIDA: el campo está inactivo (R05)"
```

#### Escenarios adicionales (solo en el script SQL)

| Escenario | Acción | Resultado esperado |
| :--- | :--- | :--- |
| 7 (R06) | Crear otro equipo "Alevín A" en 2026/2027 | Rechazado |
| 8 (R07) | Cambiar a Lucas de tipo JUGADOR a GESTOR | Rechazado |
| 9 (R08) | Sesión de 19:00 a 18:00 | Rechazado |
| 10 (R09) | Lucas en la sesión del 17/11 con fecha de asistencia 18/11 | Rechazado |
| 11 (R04) | Mover a Pablo a Infantil A, que ya tiene 25 | Rechazado |
| 12 (R01, R03) | Cambiar de equipo la sesión del 10/11, que ya tiene participaciones | Rechazado |

---

## 6. Matrices de trazabilidad

Matriz entre los elementos del modelo conceptual (columnas) y los requisitos de información y reglas de negocio (filas). Por legibilidad se divide en tres tablas con las mismas filas.

### 6.1. Requisitos vs. clases

| | Usuario | Jugador | Gestor | Equipo | Pago | SesionEntrenamiento | Participacion | Campo | Estado |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| **RI-01** | X | X | X | | | | | | |
| **RI-02** | | X | | X | | | | | |
| **RI-03** | | | X | | | | | X | |
| **RI-04** | | X | | X | | | | | |
| **RI-05** | | | | X | | X | | X | |
| **RI-06** | | X | | | | X | X | | |
| **RI-07** | | X | | | X | | | | |
| **RI-08** | | | X | | | | | X | X |
| **RN-01** | | X | | | X | X | X | | |
| **RN-02** | | | | | | | X | | |
| **RN-03** | | X | | X | | X | X | | |
| **RN-04** | | X | | X | | | | | |
| **RN-05** | | | | | | X | | X | X |

### 6.2. Requisitos vs. asociaciones

| | Generalización Usuario | juegaEn (Jugador–Equipo) | realiza (Jugador–Pago) | tiene (Equipo–Sesión) | entrena (Jugador–Sesión) | alquila (Gestor–Campo) | seUbicaEn (Sesión–Campo) |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| **RI-01** | X | | | | | | |
| **RI-02** | X | X | | | | | |
| **RI-03** | X | | | | | X | |
| **RI-04** | | X | | | | | |
| **RI-05** | | | | X | | | X |
| **RI-06** | | | | | X | | |
| **RI-07** | | | X | | | | |
| **RI-08** | | | | | | X | |
| **RN-01** | | | X | | X | | |
| **RN-02** | | | | | X | | |
| **RN-03** | | X | | X | X | | |
| **RN-04** | | X | | | | | |
| **RN-05** | | | | | | | X |

### 6.3. Requisitos vs. restricciones

| | R01 | R02 | R03 | R04 | R05 | R06 | R07 | R08 | R09 |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| **RI-01** | | | | | | | X | | |
| **RI-02** | | | | | | | | | |
| **RI-03** | | | | | | | | | |
| **RI-04** | | | | | | X | | | |
| **RI-05** | | | | | | | | X | |
| **RI-06** | | | | | | | | | X |
| **RI-07** | | | | | | | | | |
| **RI-08** | | | | | | | | | |
| **RN-01** | X | | | | | | | | |
| **RN-02** | | X | | | | | | | |
| **RN-03** | | | X | | | | | | |
| **RN-04** | | | | X | | | | | |
| **RN-05** | | | | | X | | | | |

-- fin entregable 2 --

## 7. Modelo relacional en 3FN

### 7.1. Relaciones obtenidas al aplicar la transformación del modelo conceptual

Notación: `PK` clave primaria, `AK` clave alternativa, `FK(atributo)/Relación` clave ajena.

**Usuarios**(id_usuario, email, password, nombre, telefono, tipo_usuario)
* PK(id_usuario)
* AK(email)
* tipo_usuario ∈ {JUGADOR, GESTOR}

**Jugadores**(id_usuario, fecha_nacimiento)
* PK(id_usuario)
* FK(id_usuario)/Usuarios

**Gestores**(id_usuario)
* PK(id_usuario)
* FK(id_usuario)/Usuarios

**Campos**(id_campo, ubicacion, estado, id_gestor)
* PK(id_campo)
* FK(id_gestor)/Gestores — asociación *alquila* (1:N)
* estado ∈ {ACTIVO, INACTIVO}

**Equipos**(id_equipo, grupo, temporada)
* PK(id_equipo)
* AK(grupo, temporada) — R06

**Pertenece_Equipo**(id_jugador, id_equipo)
* PK(id_jugador, id_equipo)
* FK(id_jugador)/Jugadores
* FK(id_equipo)/Equipos
* Asociación *juegaEn* (N:M)

**Pagos**(id_pago, importe, fecha, id_jugador)
* PK(id_pago)
* FK(id_jugador)/Jugadores — asociación *realiza* (1:N)
* importe > 0

**Sesiones_Entrenamiento**(id_sesion, fecha_hora_inicio, fecha_hora_fin, id_equipo, id_campo)
* PK(id_sesion)
* FK(id_equipo)/Equipos — composición *tiene* (1:N, borrado en cascada)
* FK(id_campo)/Campos — asociación *seUbicaEn* (1:N)
* fecha_hora_fin > fecha_hora_inicio — R08

**Participaciones**(id_jugador, id_sesion, fecha_acude, rendimiento)
* PK(id_jugador, id_sesion)
* FK(id_jugador)/Jugadores
* FK(id_sesion)/Sesiones_Entrenamiento
* Clase de asociación *entrena* (N:M)
* 0 ≤ rendimiento ≤ 10 — R02

**Decisiones de diseño:**

* **Claves de las relaciones N:M.** En `Pertenece_Equipo` y `Participaciones` la pareja de claves ajenas es la clave primaria, en lugar de añadir un identificador artificial con la pareja como AK. Ambas opciones son equivalentes; elegimos la compuesta porque ninguna otra tabla referencia a estas dos.
* **Borrado en cascada.** Al borrar un usuario se borran sus datos de jugador o gestor, sus pagos, sus pertenencias a equipos y sus participaciones. Al borrar un equipo se borran sus sesiones (composición) y, con ellas, sus participaciones. Un gestor con campos o un campo con sesiones no se puede borrar.
* **3FN.** Todas las relaciones tienen claves atómicas y ningún atributo no clave depende de otro atributo no clave.

### 7.2. Justificación de la estrategia de transformación de jerarquías

La jerarquía `Usuario` → {`Jugador`, `Gestor`} es **completa y disjunta** (R07). Hemos elegido la estrategia de **una relación para cada clase de la jerarquía** (`Usuarios`, `Jugadores`, `Gestores`), por estos motivos:

1. **Claves ajenas por rol.** Cada subclase tiene asociaciones propias (`Jugador` con pagos, equipos y participaciones; `Gestor` con campos). Al tener tablas separadas, las claves ajenas apuntan a `Jugadores` o a `Gestores`, y la propia estructura impide, por ejemplo, que un gestor se apunte a un equipo o que un jugador alquile un campo.
2. **Sin valores nulos.** `fecha_nacimiento` solo existe en `Jugadores`; con una única tabla para toda la jerarquía quedaría a `NULL` en todos los gestores.
3. **Atributos comunes en un solo sitio.** `email` es único para todos los usuarios con una sola restricción `UNIQUE`, cosa que con una tabla por subclase concreta habría que comprobar entre dos tablas.

**Cómo se garantiza R07 en SQL:**

* **Disjunta:** el atributo discriminante `tipo_usuario` en `Usuarios` y los triggers `TRG_DISJUNCION_JUGADOR_INS/_UPD` y `TRG_DISJUNCION_GESTOR_INS/_UPD` impiden que un usuario esté en la subclase que no le corresponde. `TRG_TIPO_USUARIO_UPD` impide cambiar el tipo de un usuario ya registrado.
* **Completa:** los procedimientos `PR_REGISTRAR_JUGADOR` y `PR_REGISTRAR_GESTOR` dan de alta la fila de `Usuarios` y la de su subclase en una misma transacción. MariaDB no admite restricciones diferidas, así que un `INSERT` directo en `Usuarios` sin pasar por estos procedimientos dejaría un usuario sin subclase; por eso las altas de usuarios se hacen siempre mediante los procedimientos.
* **Coste de la decisión:** `tipo_usuario` repite la información de estar en `Jugadores` o en `Gestores`, y los triggers anteriores son los que mantienen ambas cosas sincronizadas.

---

## 8. Matriz de trazabilidad MC / SQL

| Restricción MC | Descripción | Elemento SQL | Mecanismo |
| :--- | :--- | :--- | :--- |
| **R01** | Pago en el mes de la sesión | `TRG_VALIDAR_PARTICIPACION_INS`, `TRG_VALIDAR_PARTICIPACION_UPD`, `FN_TIENE_PAGO_CORRIENTE`, `TRG_SESION_UPD` | Triggers `BEFORE INSERT` / `BEFORE UPDATE` y función |
| **R02** | Rendimiento entre 0 y 10 | `CHK_RENDIMIENTO` | `CHECK` en `Participaciones` |
| **R03** | Jugador del equipo de la sesión | `TRG_VALIDAR_PARTICIPACION_INS`, `TRG_VALIDAR_PARTICIPACION_UPD`, `TRG_SESION_UPD` | Triggers `BEFORE INSERT` / `BEFORE UPDATE` |
| **R04** | Máximo 25 jugadores por equipo | `TRG_MAX_JUGADORES_EQUIPO_INS`, `TRG_MAX_JUGADORES_EQUIPO_UPD` | Triggers en `Pertenece_Equipo` |
| **R05** | Sesión en campo activo | `TRG_SESION_INS`, `TRG_SESION_UPD` | Triggers en `Sesiones_Entrenamiento` |
| **R06** | Grupo y temporada únicos | `UQ_EQUIPO_GRUPO_TEMP` | `UNIQUE` en `Equipos` |
| **R07** | Jerarquía completa y disjunta | `CHK_TIPO_USUARIO`, `TRG_TIPO_USUARIO_UPD`, `TRG_DISJUNCION_JUGADOR_INS/_UPD`, `TRG_DISJUNCION_GESTOR_INS/_UPD`, `PR_REGISTRAR_JUGADOR`, `PR_REGISTRAR_GESTOR` | `CHECK`, triggers y procedimientos transaccionales |
| **R08** | Fin posterior al inicio | `CHK_FECHAS_SESION` | `CHECK` en `Sesiones_Entrenamiento` |
| **R09** | Fecha de asistencia = día de la sesión | `TRG_VALIDAR_PARTICIPACION_INS`, `TRG_VALIDAR_PARTICIPACION_UPD`, `TRG_SESION_UPD` | Triggers |
| Composición Equipo–Sesión | Borrar el equipo borra sus sesiones | `FK_SESION_EQUIPO ... ON DELETE CASCADE` | Clave ajena |
| RI-01 (email único) | Dos usuarios no comparten email | `UQ_USUARIO_EMAIL` | `UNIQUE` en `Usuarios` |
| RI-07 (importe positivo) | El importe de un pago es mayor que 0 | `CHK_IMPORTE_PAGO` | `CHECK` en `Pagos` |
| RI-08 (estado del campo) | Solo ACTIVO o INACTIVO | `CHK_ESTADO_CAMPO` | `CHECK` en `Campos` |
| RNF-01 | Contraseñas cifradas | `SHA2(p_password, 256)` en `PR_REGISTRAR_JUGADOR` y `PR_REGISTRAR_GESTOR` | Procedimientos |

**Requisitos funcionales en SQL:**

| Requisito | Elemento SQL |
| :--- | :--- |
| RF-01 | Consulta RF-01 del script 3 + `FN_RENDIMIENTO_MEDIO` |
| RF-02 | Consulta RF-02 del script 3 |
| RF-03 | `PR_INFORME_MOROSIDAD` (cursor explícito) + `FN_TIENE_PAGO_CORRIENTE` |
| RF-04 | Consulta RF-04 del script 3 |

-- fin entregable 3 --

## Referencias

* Departamento de Lenguajes y Sistemas Informáticos, Universidad de Sevilla. *Introducción a la Ingeniería del Software y los Sistemas de Información I*, temas 2 a 13 (apuntes de la asignatura, curso 2026/2027).
* MariaDB Foundation. *MariaDB Knowledge Base*: CREATE TABLE, CREATE PROCEDURE, CREATE FUNCTION, CREATE TRIGGER, SIGNAL, cursores. https://mariadb.com/kb/
* Object Management Group. *Unified Modeling Language (UML), versión 2.5.1*. https://www.omg.org/spec/UML/
* Object Management Group. *Object Constraint Language (OCL), versión 2.4*. https://www.omg.org/spec/OCL/
* Mermaid. *Class diagrams*. https://mermaid.js.org/syntax/classDiagram.html
