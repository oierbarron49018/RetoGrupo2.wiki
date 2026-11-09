# 1. Especificación de Requisitos de Software (ERS) y Casos de Uso

Esta sección documenta los requisitos del sistema, las restricciones del negocio y los casos de uso para la plataforma de gestión del Torneo de Ping-Pong, definidos para el módulo de Entornos de Desarrollo (ED)[cite: 22].

## 👥 Actores del Sistema
El sistema diferencia claramente las acciones disponibles mediante dos perfiles[cite: 22, 24]:
* **Administrador (ADMIN):** Tiene control total para gestionar equipos, jugadores, grupos, generar el calendario, establecer enfrentamientos e introducir los resultados de los partidos[cite: 22, 24].
* **Usuario (USER):** Perfil de solo lectura que puede consultar la información pública del torneo: equipos participantes, calendario, resultados y la clasificación actualizada[cite: 22, 24].

## 🎯 Casos de Uso (UML)
El diagrama de Casos de Uso (`casosDeUsoG2.png`) define las interacciones principales de los actores con el sistema[cite: 21]:

### Casos de Uso del Usuario (USER)
* **Iniciar sesión usuario:** Incluye la verificación del usuario (`<<Include>> Verificar user`).
* **Visualizar informe resultados ultima jornada:** Puede extenderse para visualizar el informe de la última jornada.
* **Consultar IA:** Un punto de extensión (`extension points`) al visualizar los informes.

### Casos de Uso del Administrador (ADMIN)
* **Iniciar sesion administrador:** Incluye la verificación del administrador (`<<Include>> Verificar admin`).
* **CRUD de las tablas:** Permite gestionar la base de datos subyacente.
* **Cerrar la etapa de inscripción:** Bloquea los cambios en los equipos una vez listos.
* **Generar el calendario:** Crea los enfrentamientos de la competición.
* **Introducir los resultados:** Permite registrar las puntuaciones de los partidos, validando los equipos involucrados (`<<Include>> validar equipo`).
* **Ver informes:** Acceso a los datos y estadísticas del torneo.
* **consultar equipos:** Este caso de uso es central para la gestión de participantes y tiene varios puntos de extensión (`extension points`):
  * `<<Extend>> Crear equipos`
  * `<<Extend>> modificar equipos`
  * `<<Extend>> eliminar equipos`

---

## ⚙️ Requisitos Funcionales (RF)
Los requisitos funcionales detallan las acciones específicas que el sistema debe permitir realizar a los actores[cite: 23]:

* **RF-01 Gestión de Acceso:** Permitir el registro e inicio de sesión de administradores y usuarios.
* **RF-02 y RF-03 Gestión de Participantes:** El administrador debe poder crear, consultar, modificar y eliminar equipos y jugadores.
* **RF-04 y RF-05 Reglas de Equipo:** Cada equipo tendrá entre 2 y 6 jugadores. Un jugador no puede pertenecer a más de un equipo ni cambiar una vez asignado.
* **RF-06 y RF-07 Fase de Grupos:** Distribuir equipos en grupos de cuatro y generar automáticamente los enfrentamientos de la fase de grupos sin repeticiones.
* **RF-08 Publicación:** El administrador publicará el calendario, fecha, hora y mesa de cada partido.
* **RF-09 Cierre de Inscripción:** Al generar el calendario, se bloquea la modificación de equipos y jugadores.
* **RF-10 y RF-11 Resultados:** Solo los administradores pueden introducir resultados. La clasificación se actualizará automáticamente al registrar un resultado.
* **RF-12 Criterios de Desempate:** Ordenar la clasificación por puntos y, en caso de empate, por enfrentamiento directo.
* **RF-13 y RF-14 Fase Eliminatoria:** Clasificar automáticamente a los dos primeros de cada grupo y generar los enfrentamientos, calendario y horarios de la fase eliminatoria.
* **RF-15 Consultas:** Los usuarios podrán consultar equipos, calendario, resultados y clasificación.

## 🛡️ Requisitos No Funcionales (RNF) y Restricciones
Estos requisitos definen los atributos de calidad, seguridad y consistencia que debe cumplir la aplicación[cite: 24, 25]:

* **Seguridad y Accesos (RNF-02, 03, 04, 05):** Distinción clara de roles. Solo los administradores modifican datos; los usuarios solo consultan. Las contraseñas deben almacenarse de forma segura. Solo los administradores añaden resultados[cite: 24, 25].
* **Integridad de Datos (RNF-06 a RNF-10):** Validación de todos los datos introducidos[cite: 24]. Control estricto de las plantillas (2 a 6 jugadores, un equipo por jugador, bloqueo tras generar calendario)[cite: 24, 25]. Obligatoriedad de que cada equipo tenga un entrenador[cite: 25].
* **Consistencia del Torneo (RNF-11, 12, 13):** Impedir enfrentamientos repetidos en la misma fase[cite: 24, 25]. Evitar que un equipo juegue dos partidos a la misma fecha y hora[cite: 24, 25]. La fase de grupos se juega a una sola vuelta[cite: 25]. Actualización automática de la clasificación[cite: 24]. Solo los dos mejores de cada grupo pasan a la eliminatoria[cite: 25].
* **Usabilidad y Rendimiento (RNF-01, 14, 15):** Interfaz intuitiva, respuesta rápida en consultas y almacenamiento seguro y persistente de los datos[cite: 24].