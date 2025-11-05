# Introducción

Una vez que hemos visto como estructura el contenido y los estilos vamos a hacer el primer ejercicio usando la web original, el ejercicio consiste en crear la estructura de contenido de la página aboout y posicionar los elementos usando la css

# Ejercicio es contestar a las preguntas anteriores
  
Revisar la estrucutura de la web original y representarla a nivel de capas en el about.html, no hace falta que el nivel de hijos sea superior a 3 o 4 niveles.

## La estructura de la web original es la siguiente (a primer nivel)

![nivel 1](./resources/estructura-nivel1.png)


Por lo que podríamos tener el siguiente about.html

```
<html>
	<head>
		<link rel="stylesheet" href="../css/common.css">
		<link rel="stylesheet" href="../css/about.css">
	</head>
	<body>
		<div class="skewed-header">
		</div>
		
		<div class="page-container">
		</div>
		
		<div class="spacer-60">
		</div>
		
		<div class="squares-wrapper">
		</div>
		
		<div class="footer-wrapper">
		</div>
	<body>
</html>
```


## La estructura de la web original es la siguiente para el header (a segundo nivel)

![nivel 2](./resources/estructura-nivel2.png)


Por lo que podríamos tener el siguiente about.html

```
<html>
	<head>
		<link rel="stylesheet" href="../css/common.css">
		<link rel="stylesheet" href="../css/about.css">
	</head>
	<body>
		<div class="skewed-header">
			<div class="header-bg">
			</div>
			<div class="skewed-header-wrapper">
			</div>
		</div>
		
		<div class="page-container">
		</div>
		
		<div class="spacer-60">
		</div>
		
		<div class="squares-wrapper">
		</div>
		
		<div class="footer-wrapper">
		</div>
	<body>
</html>
```


## La estructura de la web original es la siguiente para el header (a tercer nivel)

![nivel 3](./resources/estructura-nivel3.png)


Por lo que podríamos tener el siguiente about.html que es como el nivel 2 pero con un nivel más skewed-header-content

```
<div class="skewed-header">
  <div class="header-bg">
  </div>
  <div class="skewed-header-wrapper">
	<div class="skewed-header-content">
	</div>
  </div>
</div>
```

## La estructura de la web original es la siguiente para el header (a cuarto nivel)

![nivel 4](./resources/estructura-nivel4.png)


Por lo que podríamos tener el siguiente about.html que es como el nivel 3 pero con dos capas dentro heading-wrapper (para meter el titulo) y links-wrapper (para meter los enlaces)

```
<div class="skewed-header">
	<div class="header-bg">
	</div>
	<div class="skewed-header-wrapper">
		<div class="skewed-header-content">
			<div class="heading-wrapper">
			</div>
			<div class="links-wrapper">
			</div>
		</div>
	</div>
</div>
```


## La estructura de la web original es la siguiente para el header (a quinto nivel)

![nivel 5](./resources/estructura-nivel5.png)


Por lo que podríamos tener el siguiente about.html que es como el nivel 4 pero con el título en un H1 y los 4 contenedores de los enlaces al resto de páginas (nav-link)

```
<div class="skewed-header">
	<div class="header-bg">
	</div>
	<div class="skewed-header-wrapper">
		<div class="skewed-header-content">
			<div class="heading-wrapper">
				<h1>About Us</h1>
			</div>
			<div class="links-wrapper">
				<div class="nav-link"></div>
				<div class="nav-link"></div>
				<div class="nav-link"></div>
				<div class="nav-link"></div>
			</div>
		</div>
	</div>
</div>
```

## La estructura de la web original es la siguiente para el header (a sexto y último nivel)

![nivel 6](./resources/estructura-nivel6.png)


Por lo que podríamos tener el siguiente about.html que es como el nivel 5 pero ya con los enlaces

```
<div class="skewed-header">
	<div class="header-bg">
	</div>
	<div class="skewed-header-wrapper">
		<div class="skewed-header-content">
			<div class="heading-wrapper">
				<h1>About Us</h1>
			</div>
			<div class="links-wrapper">
				<div class="nav-link">
					<a href="./home.html">Home</a>
				</div>
				<div class="nav-link">
					<a href="./about.html">About</a>
				</div>
				<div class="nav-link">
					<a href="./menu.html">Menu</a>
				</div>
				<div class="nav-link">
					<a href="./contact.html">Contact</a>
				</div>
			</div>
		</div>
	</div>
</div>
```
Esto sin estilos se vería de la siguiente manera


![header](./resources/cabecera-estructura.png)

## Si ahora quisieramos ver qué el lo que hemos hecho hasta ahora de la estrucutura está ok podríamos hacer lo siguiete

 1. Revisar en la web original los estilos que usa
 
 ```
<link href="https://fonts.googleapis.com/css?family=Roboto" rel="stylesheet">
<link href="https://fonts.googleapis.com/css?family=Ubuntu+Condensed" rel="stylesheet">
<link href="https://fonts.googleapis.com/css?family=Roboto+Slab" rel="stylesheet">
<link rel="stylesheet" href="https://use.fontawesome.com/releases/v5.2.0/css/all.css">
<link rel="stylesheet" href="styles/common.css">
<link rel="stylesheet" href="styles/nav.css">
<link rel="stylesheet" href="styles/footer.css">
<link rel="stylesheet" href="styles/skewed-header.css">
<link rel="stylesheet" href="styles/page-container.css">
<link rel="stylesheet" href="styles/square-grid.css">
<link rel="stylesheet" href="styles/helpers.css">
<link rel="stylesheet" href="styles/media-queries.css">
```

 1. referencialos en nuestar web
 
```
<link href="https://fonts.googleapis.com/css?family=Roboto" rel="stylesheet">
<link href="https://fonts.googleapis.com/css?family=Ubuntu+Condensed" rel="stylesheet">
<link href="https://fonts.googleapis.com/css?family=Roboto+Slab" rel="stylesheet">
<link rel="stylesheet" href="https://use.fontawesome.com/releases/v5.2.0/css/all.css">
<link rel="stylesheet" href="https://jordanhudgens.github.io/digital-literacy-html-css/styles/common.css">
<link rel="stylesheet" href="https://jordanhudgens.github.io/digital-literacy-html-css/styles/nav.css">
<link rel="stylesheet" href="https://jordanhudgens.github.io/digital-literacy-html-css/styles/footer.css">
<link rel="stylesheet" href="https://jordanhudgens.github.io/digital-literacy-html-css/styles/skewed-header.css">
<link rel="stylesheet" href="https://jordanhudgens.github.io/digital-literacy-html-css/styles/page-container.css">
<link rel="stylesheet" href="https://jordanhudgens.github.io/digital-literacy-html-css/styles/square-grid.css">
<link rel="stylesheet" href="https://jordanhudgens.github.io/digital-literacy-html-css/styles/helpers.css">
<link rel="stylesheet" href="https://jordanhudgens.github.io/digital-literacy-html-css/styles/media-queries.css">
```

quedando la web así

![website](./resources/web-external-css.png)


## Poscionaremos los elementos de la cabecera en el sitio que queremos

Para hacer esto lo que tenemos que vamos a hacer es usar los estilos de las capas contenedoras. En el caso de texto H1 About Us usaremos el contenedor que lo contiene (skewed-header-content) y el que contiene a este, porque about se tiene que relacionar con el otro elemento de la cabecera que es el conjunto de enlaces. Por lo tanto lo que haremos será crear dos estilos en common

```
.skewed-header-content {
  width: 1000px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.skewed-header-wrapper {
  display: flex;
  justify-content: center;
  position: absolute;
  width: 100vw;
}
```

Es importante entender que significa width: 100vw y display: flex, lo que indica es que el ancho del wrapper se ajustará al tamaño de la ventana y tomará el 100% de la misma. Lo que quiere decir flex es que los contenedores dentro de este wrapper se pueden posicioar libremente sin tener en cuenta la posición del wrapper para poder usar en los hijos
justify-content o align-items

Ahora el about está en el sitio que queremos... pero el menu nav-link todavía no exactamente.. para ello haremos lo mismo, identificar los dos nivels de que lo contienen y aplicar estilos de posicionamiento a esos niveles

```
.links-wrapper {
  justify-content: space-between;
  align-items: center;
}

.nav-link {
  width: 70px;
  text-align: center;
}
```





