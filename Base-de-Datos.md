# 2. Base de Datos (MER y Modelo Relacional)

Esta página documenta el diseño conceptual y relacional de la base de datos elaborado para el módulo de Bases de Datos (BBDD).

## 📊 Modelo Entidad-Relación (MER)
El diseño central se basa en tres entidades principales:
1. **EQUIPO:** Entidad fuerte que almacena `id_equipo`, `nombre` y `fecha_fundacion`.
2. **JUGADOR:** Entidad débil dependiente del equipo. Almacena `id_jugador`, `nombre`, `apellido`, `nickname`, `salario`, `fecha_nacimiento`, `nacionalidad` y `rol`.
3. **PARTIDO / JORNADA:** Entidades para registrar los enfrentamientos del calendario.

*Nota: El diagrama visual se encuentra en el repositorio en `BBDD/Fase1/MER_G2_F1.png`.*

## 🔗 Modelo Relacional y Restricciones
* **JUGADOR (id_jugador, nombre, apellido, nickname, salario, fecha_nacimiento, nacionalidad, rol, id_equipo)**
  * `PK`: id_jugador
  * `FK`: id_equipo -> EQUIPO(id_equipo)
  * `CK` (Check): salario > 1300.0 (SMI)
* **EQUIPO (id_equipo, nombre, fecha_fundacion)**
  * `PK`: id_equipo
  * `UK` (Unique): nombre

---