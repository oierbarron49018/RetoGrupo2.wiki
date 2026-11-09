# 1. Especificación de Requisitos de Software (ERS)

Esta página detalla los requisitos funcionales, actores y casos de uso definidos en la Fase 1 para el módulo de Entornos de Desarrollo (ED).

## 👤 Actores del Sistema
* **Administrador:** Encargado de la inscripción de equipos, jugadores y generación del calendario de la competición.
* **Usuario/Espectador:** Solo puede consultar el estado de la competición, los equipos y la clasificación.

## ⚙️ Requisitos Funcionales (Fase 1)
* **RF-01 Gestión de Equipos:** El sistema permitirá registrar equipos con un nombre único y su fecha de fundación.
* **RF-02 Gestión de Jugadores:** El sistema permitirá registrar jugadores asociándolos a un equipo.
* **RF-03 Control de Plantillas:** Un equipo debe tener un mínimo de 2 y un máximo de 6 jugadores.
* **RF-04 Validaciones de Jugador:** Obligatorio registrar nombre, apellido, nacionalidad, fecha de nacimiento, nickname, rol y sueldo (mayor al SMI).
* **RF-05 Generación de Calendario:** El sistema cruzará los equipos inscritos (que deben ser un número par) mediante el formato de todos contra todos.

---