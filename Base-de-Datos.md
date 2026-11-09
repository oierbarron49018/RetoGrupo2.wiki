# 2. Base de Datos (MER y Modelo Relacional)

Esta página documenta el diseño conceptual y relacional de la base de datos elaborado para el módulo de Bases de Datos (BBDD), basado en el esquema proporcionado.

## Modelo Entidad-Relación (MER)
El diseño se basa en las siguientes entidades y relaciones:

### Entidades Principales
- **EQUIPO:** Almacena la información de los equipos participantes. Sus atributos son `#ID_Equipo`, `Nombre`, y `Fecha_fundacion`.
- **JUGADOR:** Almacena los datos de los jugadores. Sus atributos son `#ID_Jugador`, `Nombre`, `Apellido`, `Nacionalidad`, `Fecha_nacimiento`, `Sueldo`, `Nickname`, `Rol`, y `Posicion`.
- **ENTRENADOR:** Almacena los datos de los entrenadores. Sus atributos son `#ID_Entrenador`, `Nombre`, `Apellido`, `Nacionalidad`, `Fecha_nacimiento`, y `Sueldo`.
- **COMPETICION:** Gestiona la información general del torneo. Atributos: `#ID_Competicion`, `Nombre`, `Fecha_incio`, `Fecha_fin`, y `Clasificacion`.
- **JORNADA:** Agrupa los enfrentamientos por fechas. Atributos: `#ID_Jornada`, `Hora_inicio`, `Hora_fin`, y `Fecha`.
- **ENFRENTAMIENTO:** Registra cada cruce del calendario. Atributos: `#ID_Enfrentamiento`, `Hora`, `Fecha`, y `Ganador`.
- **USUARIO:** Gestiona el acceso al sistema. Atributos: `#ID_User`, `Nombre`, `Contraseña`, `Correo_electronico`, `N_telefono`, y `Tipo`.

### Relaciones
- Un **EQUIPO** tiene **1** **ENTRENADOR**.
- Un **EQUIPO** tiene entre **2 y 6** **JUGADORES**.
- La relación **PARTIDOS** une **EQUIPO** (participan 2) y **ENFRENTAMIENTO** (N enfrentamientos), e incluye los atributos propios `Set` y `Puntos`.
- Una **COMPETICION** tiene **N** **JORNADAS** (1 a N).
- Una **JORNADA** engloba **N** **ENFRENTAMIENTOS** (1 a N).

*Nota: El diagrama visual completo se encuentra en el repositorio en `MER_G2_F1.png`.*

---

## 🔗 Modelo Relacional
El paso a tablas relacionales genera la siguiente estructura, incluyendo Claves Primarias (PK) implícitas, Claves Foráneas (FK) y restricciones de comprobación (CK):

- **Jugadores** (ID_Jugador, Nombre, Apellido, Nacionalidad, Fecha_nacimiento, Sueldo, Nickname, CK_Rol, CK_Posicion)
- **Entrenadores** (ID_Entrenador, Nombre, Apellido, Nacionalidad, Fecha_nacimiento, Sueldo)
- **Equipos** (ID_Equipo, Nombre, Fecha_fundacion, FK_ID_Jugador, FK_ID_Entrenador)
- **Competición** (ID_Competicion, Nombre, Fecha_incio, Fecha_fin, Clasificacion)
- **Jornadas** (ID_Jornada, Hora_inicio, Hora_fin, Fecha, FK_ID_Competicion)
- **Enfrentamientos** (ID_Enfrentamiento, Hora, Fecha, Ganador, FK_ID_Jornada)
- **Partidos** (ID_Partido, FK_ID_Equipo, FK_ID_Enfrentamiento, CK_Set, Puntos)
- **Usuario** (ID_User, Nombre, Contraseña, [Telefono], [Email], CK_Tipo)

---

## 🛡️ Reglas de Negocio y Restricciones (Check)
El esquema impone reglas estrictas para garantizar la consistencia de la competición, reflejadas en las restricciones `CK`:

- **Roles (CK_Rol):** Los roles permitidos son: `Cap`, `TItu`, `Sup`.
  * Solo puede haber **1 capitán (Cap)** por equipo.
  * Puede haber **1 o 2 titulares (Titu)** por equipo. Si el capitán es titular, se asigna 1 titular adicional; si no, se asignan 2.
  * El resto serán **suplentes (Sup)**: 4 o 3 dependiendo del rol del capitán.
- **Posiciones (CK_Posicion):** Las posiciones son: `der` (derecha) y `izq` (izquierda). Tiene que haber 1 y 1 en `der` y `izq` equitativamente.
- **Usuarios (CK_Tipo):** Los tipos de usuarios son: `admin` y `user`.
- **Salario Mínimo:** El sueldo mínimo de jugadores y entrenadores es de **1300**.
- **Inscripción de Equipos:** El total de equipos inscritos solo pueden ser **pares**.
- **Plantilla de Jugadores:** El número de jugadores por equipo debe estar **entre 2 y 6**.