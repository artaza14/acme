# Introducción

En este ejercicio lo que tenemos crear/proponer es la estructura de fichero css/html del proyecto y el árbol de navegación.

# Ejercicio es contestar a las preguntas anteriores
  
  * el árbol de navegación del site es el siguiente (Es decir todas las páginas están enlazadas con todas)
  
![capas](./resources/navegacion.png)
  
   * La estructura de htmls y css podría ser la siguiente. Una página html por cada una de las páginas y que importar una css común para los estilos comunes y una css para cada página para los estilos particulares
   
   
![estructura](./resources/estructura.png)

Una vez hemos hecho este plantemiento, para crear una primera versión de la página web about podríamos tener un hmtl similar al siguiente

```
<html>
	<head>
		<link rel="stylesheet" href="../css/common.css">
		<link rel="stylesheet" href="../css/about.css">
	</head>
	<body>
		<div class="page-wrapper">
			<div class="header-wrapper">
				<div class="header">
					<ul>
						<li><a href="./home.html">Home</a></li>
						<li><a href="./about.html">About</a></li>
						<li><a href="./menu.html">Menu</a></li>
						<li><a href="./contact.html">Contact</a></li>
					</ul>
				</div>
			</div>
			<div class="content-wrapper">
				<div class="content">AQUI va el contenido</div>
			</div>
			<div class="footer-wrapper">
				<div class="footer">AQUI va el pie</div>
			</div>
		</div>
	<body>
</html>
```

y con el siguiente contenido en la css common

```
.header-wrapper {
	color: red;
	min-height: 100px; 
	border: solid 1px;
}

.content-wrapper {
	 color: green;
	 height: 100px;
	 border: solid 1px;
}

.footer-wrapper {
	 color: black;
	 min-height: 100px;
	 border: solid 1px;
}
```

En realidad lo que se ha hecho es usar la estructura de la lección 01 a la que se le han añadido los links a las otras páginas, además se ha pasado los estilos in-line que tenía a estilos en la css externa.

El resultado en le navegador sería algo así

![web](./resources/website.png)


Si se usa ese mismo html para todas las páginas cambiando el import de la css particular para que apunte a la suya propia, ya tendríamos la estrucutura completa del website. Podríamos además añadir lo siguiente a cada página
 * Title en el head
 * Dividir la cabecera dos partes, titulo h1 y los enlaces a las otra páginas

El resultado podría ser algo así

```
<div class="header-wrapper">
  <div class="header">
    <div class="header-title">
      <h1>About</h1>
    </div>
    <div class="header-navigation>">
      <div class="header-navigation-link"><a href="./home.html">Home</a></div>
      <div class="header-navigation-link"><a href="./about.html">About</a></div>
      <div class="header-navigation-link"><a href="./menu.html">Menu</a></div>
      <div class="header-navigation-link"><a href="./contact.html">Contact</a></div>
    </div>
  </div>
</div>
```

quedando algo similar a lo siguiente para la paǵina about

![web](./resources/website.png)


Como ejercicio extra se podría pensar en una estructura alternativa de los fichero que podría ser una carpeta por cada página y en esa capeta estaría tanto la css como el html. ¿Qué implicaría cambiar esto?, ¿a qué elementos afectaría, sería más o menos mantenible esta estructura?