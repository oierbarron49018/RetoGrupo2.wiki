# 2. Base de Datos (MER y Modelo Relacional)

Esta página documenta el diseño conceptual y relacional de la base de datos elaborado para el módulo de Bases de Datos (BBDD), basado en el esquema proporcionado.

## 📊 Modelo Entidad-Relación (MER)
El diseño se basa en las siguientes entidades y relaciones[cite: 26, 27]:

### Entidades Principales
* **EQUIPO:** Almacena la información de los equipos participantes. Sus atributos son `#ID_Equipo`, `Nombre`, y `Fecha_fundacion`[cite: 26].
* **JUGADOR:** Almacena los datos de los jugadores. Sus atributos son `#ID_Jugador`, `Nombre`, `Apellido`, `Nacionalidad`, `Fecha_nacimiento`, `Sueldo`, `Nickname`, `Rol`, y `Posicion`[cite: 26].
* **ENTRENADOR:** Almacena los datos de los entrenadores. Sus atributos son `#ID_Entrenador`, `Nombre`, `Apellido`, `Nacionalidad`, `Fecha_nacimiento`, y `Sueldo`[cite: 26].
* **COMPETICION:** Gestiona la información general del torneo. Atributos: `#ID_Competicion`, `Nombre`, `Fecha_incio`, `Fecha_fin`, y `Clasificacion`[cite: 26].
* **JORNADA:** Agrupa los enfrentamientos por fechas. Atributos: `#ID_Jornada`, `Hora_inicio`, `Hora_fin`, y `Fecha`[cite: 26].
* **ENFRENTAMIENTO:** Registra cada cruce del calendario. Atributos: `#ID_Enfrentamiento`, `Hora`, `Fecha`, y `Ganador`[cite: 26].
* **USUARIO:** Gestiona el acceso al sistema. Atributos: `#ID_User`, `Nombre`, `Contraseña`, `Correo_electronico`, `N_telefono`, y `Tipo`[cite: 26].

### Relaciones
* Un **EQUIPO** tiene **1** **ENTRENADOR**[cite: 26].
* Un **EQUIPO** tiene entre **2 y 6** **JUGADORES**[cite: 26].
* La relación **PARTIDOS** une **EQUIPO** (participan 2) y **ENFRENTAMIENTO** (N enfrentamientos), e incluye los atributos propios `Set` y `Puntos`[cite: 26].
* Una **COMPETICION** tiene **N** **JORNADAS** (1 a N)[cite: 26].
* Una **JORNADA** engloba **N** **ENFRENTAMIENTOS** (1 a N)[cite: 26].

*Nota: El diagrama visual completo se encuentra en el repositorio en `MER_G2_F1.png`.*[cite: 27]

---

## 🔗 Modelo Relacional
El paso a tablas relacionales genera la siguiente estructura, incluyendo Claves Primarias (PK) implícitas, Claves Foráneas (FK) y restricciones de comprobación (CK)[cite: 26]:

* **Jugadores** (ID_Jugador, Nombre, Apellido, Nacionalidad, Fecha_nacimiento, Sueldo, Nickname, CK_Rol, CK_Posicion)[cite: 26]
* **Entrenadores** (ID_Entrenador, Nombre, Apellido, Nacionalidad, Fecha_nacimiento, Sueldo)[cite: 26]
* **Equipos** (ID_Equipo, Nombre, Fecha_fundacion, FK_ID_Jugador, FK_ID_Entrenador)[cite: 26]
* **Competición** (ID_Competicion, Nombre, Fecha_incio, Fecha_fin, Clasificacion)[cite: 26]
* **Jornadas** (ID_Jornada, Hora_inicio, Hora_fin, Fecha, FK_ID_Competicion)[cite: 26]
* **Enfrentamientos** (ID_Enfrentamiento, Hora, Fecha, Ganador, FK_ID_Jornada)[cite: 26]
* **Partidos** (ID_Partido, FK_ID_Equipo, FK_ID_Enfrentamiento, CK_Set, Puntos)[cite: 26]
* **Usuario** (ID_User, Nombre, Contraseña, [Telefono], [Email], CK_Tipo)[cite: 26]

---

## 🛡️ Reglas de Negocio y Restricciones (Check)
El esquema impone reglas estrictas para garantizar la consistencia de la competición, reflejadas en las restricciones `CK`[cite: 26]:

* **Roles (CK_Rol):** Los roles permitidos son: `Cap`, `TItu`, `Sup`[cite: 26].
  * Solo puede haber **1 capitán (Cap)** por equipo[cite: 26].
  * Puede haber **1 o 2 titulares (Titu)** por equipo. Si el capitán es titular, se asigna 1 titular adicional; si no, se asignan 2[cite: 26].
  * El resto serán **suplentes (Sup)**: 4 o 3 dependiendo del rol del capitán[cite: 26].
* **Posiciones (CK_Posicion):** Las posiciones son: `der` (derecha) y `izq` (izquierda)[cite: 26]. Tiene que haber 1 y 1 en `der` y `izq` equitativamente[cite: 26].
* **Usuarios (CK_Tipo):** Los tipos de usuarios son: `admin` y `user`[cite: 26].
* **Salario Mínimo:** El sueldo mínimo de jugadores y entrenadores es de **1300**[cite: 26].
* **Inscripción de Equipos:** El total de equipos inscritos solo pueden ser **pares**[cite: 26].
* **Plantilla de Jugadores:** El número de jugadores por equipo debe estar **entre 2 y 6**[cite: 26].