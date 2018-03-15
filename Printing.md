>Solo para recordar

Usamos fork [Gutenberg](https://github.com/BafS/Gutenberg), re-adaptado a las necesidades de la página, [versión actual](https://github.com/consultoria-sap/consultoria-sap.github.io/blob/master/css/gutenberg.css).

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

***

# Uso general

## Head
```html
<link rel="stylesheet" href="https://consultoria-sap.github.io/css/gutenberg.css" media="print" charset="utf-8">
<link rel="stylesheet" href="https://unpkg.com/gutenberg-css/dist/themes/modern.min.css" media="print" charset="utf-8">
<link href='https://consultoria-sap.github.io/css/resaltar.css' media='print' rel='stylesheet' type='text/css'/>
```

## Body

+ Usamos `<article>` para el cuerpo del documento
  + Si hay que centrar en página, uso: `<div style="padding: 70px 0;">`

+ Usamos `<footer>` para el pie de página
```html
<footer>
PDF compartido en Consultoria-SAP.com 
</footer>
```

### Otras mejoras e ideas

* Falta encabezado
* Depurar footer