<p><b>El programa utiliza expresiones regulares para comprobar los datos introducidos.</b></p>

<h2>Nombre del equipo</h2>

<p><b>Se permiten:</b></p>
<ul>
<li>Letras de la A a la Z, en mayúsculas y minúsculas.</li>
<li>Números.</li>
<li>Espacios.</li>
<li>Puntos, comillas simples y dobles, ampersand, guiones y guiones bajos.</li>
</ul>

<p><b>Ejemplos válidos:</b></p>
<ul>
<li>H3r3t1ks</li>
<li>Ping-Pong FC</li>
<li>Dilan_&_Amigos</li>
</ul>

<p><b>Ejemplos no válidos:</b></p>
<ul>
<li>Equipo@</li>
<li>Club!</li>
<li>Una entrada vacía.</li>
</ul>

<h2>Nombre y apellidos</h2>

<p><b>El nombre y cada apellido se validan por separado.</b></p>

<p>El patrón utilizado hace lo siguiente:</b></p>
<ul>
<li>El primer carácter debe ser una mayúscula entre A y Z.</li>
<li>Debe haber al menos un carácter aparte del inicial.</li>
<li>Después del primer carácter se permiten letras minúsculas, vocales acentuadas, ñ, Ñ y espacios.</li>
<li>También se permiten vocales acentuadas en minúscula después del primer carácter.</li>
</ul>

<p><b>Ejemplos válidos:</b></p>
<ul>
<li>Sergio</li>
<li>García</li>
<li>Muñoz</li>
</ul>

<p><b>Ejemplos no válidos:</b></p>
<ul>
<li>sergio: empieza por minúscula.</li>
<li>García2: contiene un número.</li>
<li>A: solo tiene un carácter.</li>
</ul>

<h2>Comprobación de los datos</h2>

<p><b>Pattern</b> contiene la expresión regular compilada.</p>

<p><b>Matcher</b> aplica ese patrón al texto introducido.</p>

<p>El método <b>matches()</b> comprueba si todo el texto cumple el patrón.</p>

<p>Si no lo cumple, el programa muestra un error y vuelve a pedir el dato.</p>