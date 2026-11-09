# 3. Aplicación de Consola (Java)

Esta página documenta el programa interactivo de consola desarrollado en la Fase 1 para el módulo de Programación (PROG), centrado en la validación de entrada de datos.

## Funcionalidad Principal
El programa principal está implementado en el archivo `Main.java` mediante la clase `Main`. Funciona a través de un bucle `do-while` que muestra un menú interactivo con las siguientes opciones:
- **[1] Crear Equipo:** Inicia el registro de los datos del equipo y, secuencialmente, pide los datos del entrenador.
- **[2] Crear Jugador:** Solicita todos los datos requeridos de un jugador (nombre, apellidos, nacionalidad, fecha de nacimiento, sueldo, rol y posición).
- **[0] Salir:** Termina la ejecución del programa.

## Lógica de Validaciones
El código incluye métodos específicos para garantizar que la información introducida por consola cumple estrictamente con las reglas de negocio, interceptando errores mediante bloques `try-catch` y bucles de repetición:

### 1. Validación de Textos (`pedirTextoValido`)
- Se utiliza la expresión regular `^[a-zA-ZáéíóúÁÉÍÓÚñÑ\s\-]+$` para los campos de nombres, apellidos y nacionalidad.
- Esto garantiza que los textos solo contengan letras (incluyendo tildes y la ñ), espacios y guiones, bloqueando números o caracteres especiales.

### 2. Validación de Fechas (`pedirFechaFundacion` y `pedirFechaNacimiento`)
- Se usa `DateTimeFormatter` con el patrón `dd/MM/yyyy` para estandarizar el formato de entrada.
- **Restricción de Futuro:** Ninguna fecha (nacimiento o fundación) puede ser posterior a la fecha actual (`LocalDate.now()`).
- **Edades mínimas:** Utilizando `ChronoUnit.YEARS.between`, el sistema exige que el entrenador tenga un mínimo de **18 años** y el jugador un mínimo de **16 años**.
- **Antigüedad de equipo:** La fecha de fundación de un equipo no puede ser anterior al año **1980**.

### 3. Validación Salarial (`pedirSueldo`)
- El programa define una constante `SMI = 1300.0`.
- Si la cifra introducida es menor o igual al SMI, el programa lanza una excepción y obliga a introducir el sueldo de nuevo, garantizando que todos los sueldos sean strictly superiores a 1300.0 €.

### 4. Roles y Posiciones (`pedirRolBasico` y `pedirPosicionBasica`)
- **Roles:** Se restringe la entrada exclusivamente a los valores `Cap`, `Titu` o `Sup` (ignorando mayúsculas y minúsculas mediante `equalsIgnoreCase`).
- **Posiciones:** Se restringe la entrada a los valores `der` o `izq` (forzando la conversión a minúsculas con `toLowerCase()`).