>Solo para recordar

Usamos fork [Gutenberg](https://github.com/BafS/Gutenberg), re-adaptado a las necesidades de la página, [versión actual](https://github.com/consultoria-sap/consultoria-sap.github.io/blob/master/css/gutenberg.css), css:

`https://consultoria-sap.github.io/css/gutenberg.css`

## Update Fork
Para verificar versión del fork, y controlar últimas mejoras del mismo, ver: https://github.com/SidVal/Gutenberg/wiki/Update-Fork

### Para crear saltos de página
```html
<!-- The title will be on a new page -->
<h1 class="page-break-before">My title</h1>

<p class="page-break-after">I will break after this paragraph</p>
<!-- Break here, the next paragraph will be on a new page -->
<p>I am on a new page</p>
```

## Body

+ Usamos `<article>` para el cuerpo del documento
+ Usamos `<footer>` para el pie de página
```html
<footer>
PDF compartido en Consultoria-SAP.com 
</footer>
```

### Otras mejoras e ideas

* Falta encabezado
* Depurar footer