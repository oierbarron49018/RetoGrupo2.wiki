# 🎮 Reto 1: Consultoría E-Sport — Grupo 2
`FASE 1` `CFGS DAW` `Egibide 2026/2027`

Bienvenido a la Wiki del **Grupo 2** para el desarrollo de la plataforma de gestión de competiciones de **E-Sports**. Este proyecto corresponde al primer reto del curso y abarca los módulos de Bases de Datos, Programación, Entornos de Desarrollo y Digitalización.

---

## 👥 Integrantes del Equipo

* **Alejandro**
* **Jon Flores**
* **Oier Barrón**
* **Arkaitz**
* **Unai**

---

## 📋 Estado de Entregables — Fase 1

- [x] **Repositorio GitHub organizado** (Estructura de carpetas por módulos `BBDD`, `ED`, `PROG`, `DIGI` y ramas por integrante).
- [x] **Documento de Especificación de Requisitos de Software (ERS)** (Ubicado en `ED/Fase1/`).
- [x] **Diagrama de Casos de Uso** (Ubicado en `ED/Fase1/casosDeUsoG2.png`).
- [x] **Diagrama Entidad-Relación (MER)** (Ubicado en `BBDD/Fase1/MER_G2_F1.png`).
- [x] **Modelo Relacional** (Modelado conceptual y restricciones anotadas).
- [x] **Programa de Consola Java (PingPong)** (Ubicado en `PROG/fase1/PingPong/` para validación y gestión en memoria).

---

## 📌 Reglas de Negocio del Sistema

1. **Gestión de Equipos:**
   * El número total de equipos participantes en la competición debe ser **par**.
   * Cada equipo debe estar formado por un **máximo de 6 jugadores**.
   * Cada equipo necesita un **mínimo de 2 jugadores** para poder generar el calendario.

2. **Gestión de Jugadores:**
   * El salario de cada jugador debe ser estrictamente **superior al Salario Mínimo Interprofesional (SMI)**.
   * Se almacena: *nombre, primer apellido, nacionalidad, fecha de nacimiento, nickname, rol y sueldo*.

3. **Competición y Calendario:**
   * Formato de liguilla: **todos contra todos**.
   * Frecuencia: **1 jornada por semana**.
   * Todos los enfrentamientos de una misma jornada se disputan en un **único día**.

4. **Etapas de la Aplicación:**
   * **Inscripción:** Registro de equipos y jugadores.
   * **Cierre de Inscripción:** Al generar el calendario se bloquea la modificación de plantillas y equipos.
   * **Campeonato:** Registro de resultados y seguimiento de la competición.

---

## 📂 Estructura del Repositorio

```text
RetoGrupo2/
├── BBDD/                    # Bases de Datos
│   └── Fase1/              # Diagrama MER y Modelo Relacional
├── ED/                      # Entornos de Desarrollo
│   └── Fase1/              # Documento ERS y Casos de Uso
├── PROG/                    # Programación
│   └── fase1/
│       └── PingPong/       # Proyecto Java (Entrada/Salida por consola y validaciones)
├── DIGI/                    # Digitalización
└── README.md