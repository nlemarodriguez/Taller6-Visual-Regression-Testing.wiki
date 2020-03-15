# Resolución de preguntas

## Sobre Cypress
### Ve usted algún problema con los screenshots tomados por Cypress al intentar hacer Visual Regression Testing ? Agregue su respuesta al documento de la entrega.

Uno de los problemas que observé en los screenshots tomados con Cypress, es que no son los pantallazos habituales que uno acostumbra a tomar en windows, estos pantallazos son varias imágenes seguidas con las que se busca dar cobertura completa a una página y cuando esta es muy extensa, junta varias imágenes hacia abajo, creando una foto muy grande verticalmente pero que en cada fragmento se puede visualizar la barra de "Header" que tenga la página.

Otro problema que tienen los screenshots de Cypress, es que cuando un elemento está superpuesto (como es el caso del "modal" con el que la página de los estudiantes presenta el login y el registro) el pantallazo muestra siempre ese modal y si la página era muy grande y necesitaba de scroll, entonces Cypress crea una imagen verticalmente muy grande en la que cada fragmento muestra el modal superpuesto.

En los pantallazos en los que se presenten estos problemas es muy difícil realizar VRT, pues la imagen cambiará mucho dependiendo si Cypress corta la imagen o superpone un modal.


## Sobre ResembleJS
### ¿Qué información puedo obtener de una imagen al usar resembleJS y que significado tiene cada uno de los componentes de la respuesta?.
Para comparar una imagen usando resembleJS se hace uso del método resemble(file) y lo que devuelve el método es:

* Los valores RGB de la imagen
* El brillo de la imagen

Estos valores son entregados en un formato JSON asi:
```javascript
{
    red: 255,
    green: 255,
    blue: 255,
    brightness: 255
}
```
### ¿Qué información puedo obtener al comparar dos imágenes?

Para comparar dos imágenes se hace uso del método: resemble(file).compareTo(file2) y este método devuelve la información de la comparación en un formato JSON así:
```javascript
{
    misMatchPercentage : 100, // %
    isSameDimensions: true, // or false
    dimensionDifference: { width: 0, height: -1 }, // defined if dimensions are not the same
    getImageDataUrl: function(){}
}
```
Así como también una tercer imagen que contiene resaltadas en fucsia las áreas que son diferentes entre las dos imágenes.

### ¿Qué opciones se pueden seleccionar al realizar la comparación?
Las opciones que se pueden seleccionar al realizar la comparación son:
* scaleToSameSize(): iguala el tamaño de las dos imágenes
* ignoreNothing(): ignorar nada
* ignoreColors(): ignorar colores
* ignoreAlpha(): ignorar alpha
* ignoreAntialiasing(): ignorar antialias
* También mediante fronteras de cajas en las imágenes es posible especificar solo el área que se quiere comparar o el área que se quiere excluir de la comparación.
* También es posible excluir un color de la comparación de las imágenes, así, cualquier píxel que cumpla con ese color será excluido.

## Bitácora de funcionamiento
### Demostración 1:
[[bitacora.gif]]


### Demostración 2 (más lenta y se puede apreciar más detalle):
[[bitacora2.gif]]
