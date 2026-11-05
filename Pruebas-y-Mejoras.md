<h1>Pruebas y mejoras</h1>

<h2>Casos de prueba</h2>

<p>Los siguientes casos permiten comprobar si las validaciones del programa funcionan correctamente. El resultado esperado debe compararse con el resultado obtenido al ejecutar cada prueba.</p>

<table>
        <tr>
            <th>Campo</th>
            <th>Entrada</th>
            <th>Resultado esperado</th>
        </tr>
        <tr>
            <td>Equipo</td>
            <td>Equipo 1</td>
            <td>Aceptar</td>
        </tr>
        <tr>
            <td>Equipo</td>
            <td>Equipo@</td>
            <td>Rechazar y volver a pedir</td>
        </tr>
        <tr>
            <td>Equipo</td>
            <td>Entrada vacía</td>
            <td>Rechazar y volver a pedir</td>
        </tr>
        <tr>
            <td>Nombre</td>
            <td>Sergio</td>
            <td>Aceptar</td>
        </tr>
        <tr>
            <td>Nombre</td>
            <td>sergio</td>
            <td>Rechazar y volver a pedir</td>
        </tr>
        <tr>
            <td>Primer apellido</td>
            <td>García</td>
            <td>Aceptar</td>
        </tr>
        <tr>
            <td>Segundo apellido</td>
            <td>Muñoz</td>
            <td>Aceptar</td>
        </tr>
        <tr>
            <td>Apellido</td>
            <td>García2</td>
            <td>Rechazar y volver a pedir</td>
        </tr>
</table>

<h2>Comportamiento ante errores</h2>
<p>Cuando una entrada <b>no</b> cumple el patrón:</p>
<ol>
    <li>Se muestra un mensaje de error.</li>
    <li>Se vuelve a solicitar el mismo dato.</li>
    <li>No se continúa al siguiente campo hasta introducir una entrada válida.</li>
</ol>

<h2>Limitaciones actuales</h2>

<ul>
    <li>No se guardan los datos en un archivo ni en una base de datos.</li>
    <li>Solo se registra un jugador por ejecución.</li>
    <li>El patrón de equipo no permite letras con tilde ni ñ.</li>
    <li>No se eliminan los espacios iniciales o finales.</li>
</ul>

<h2>Posibles mejoras</h2>
<ul>
    <li>Ampliar los patrones para admitir más nombres y apellidos.</li>
    <li>Controlar los espacios sobrantes.</li>
    <li>Permitir registrar varios jugadores.</li>
    <li>Guardar los registros en un archivo.</li>
</ul>