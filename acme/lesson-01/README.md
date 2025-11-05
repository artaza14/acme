# Introducción (plantear una posible solución)

 * Qué estructura planterías para replicar la web?

# Ejercicio es contestar a la preguntas anterior
  
 * Crearía una primera página como la de about y luego la usaría de plantilla para replicar las otras dos de menú y contact. Una vez terminado esto crearía la home a partir de lo aprendido en las otras tres.
 
 * La estructura de la primera página sería algo como lo siguiente
 
 ```html
  <div>
    <div class="header-wrapper" style="color:red; height:100px; border: solid 1px">
        <div class="header">AQUI va la cabecera</div>
    </div>
    <div class="content-wrapper" style="color:green; height:100px; border: solid 1px">
        <div class="content">AQUI va el contenido</div>
    </div>
    <div class="footer-wrapper" style="color:black; height:100px; border: solid 10px">
        <div class="footer">AQUI va el pie</div>
    </div>
  </div>
  ```
Que se visualizaría así, se puede jugar con esta estructura en esta [web](https://html.onlineviewer.net/) y ver como se comporta al cambiar el borde y el resto de estilo

![capas](./resources/capas01.png)


Como ejercicios se podría hace 
 * que la cabecera tenga un ancho de 200px, el contenido de 100px y el footer de 200px
 * que el texto "AQUI va el pie" esté centrado
 * escribir un texto más largo usando la web (https://es.lipsum.com/)[https://es.lipsum.com/] en el contenido
 * si se añade más texto en el contenido se pueden llegar a superponer las capas de contenido y de footer (para evitarlo se podría usar min-height en vez de height
 
con height

![capas](./resources/capas02.png)

con min-height

![capas](./resources/capas03.png)