# 3. Aplicación de Consola (Java)

Documentación del programa inicial en consola (`Main_2.java` - Proyecto PingPong) desarrollado para el módulo de Programación (PROG).

## 🚀 Funcionalidad Principal
El programa funciona como un menú interactivo para el registro en memoria de los equipos y jugadores antes del cierre de inscripciones.

### Menú de Opciones:
1. **Crear Equipo:** Pide nombre y fecha de fundación. Valida que el nombre no esté repetido.
2. **Añadir Jugador:** Pide los datos completos. Asigna el jugador al equipo especificado si hay hueco (máx 6).
4. **Salir**

## 🛡️ Validaciones Implementadas (Regex y Lógica)
* **Textos (Nombres, Apellidos):** Uso de Expresiones Regulares (`^[a-zA-ZáéíóúÁÉÍÓÚñÑ ]+$`) para evitar números y símbolos.
* **Fechas:** Control mediante `LocalDate`. No se permiten fechas de nacimiento en el futuro, ni jugadores menores de 16 años.
* **Sueldos:** Bucle de validación (`do-while`) que impide el registro si el `sueldo <= 1300.0` (variable `SMI`).

---