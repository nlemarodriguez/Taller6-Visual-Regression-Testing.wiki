Welcome to the Taller6-Visual-Regression-Testing wiki!

# Resolución de preguntas

## Sobre Cypress
### Ve usted algún problema con los screenshots tomados por Cypress al intentar hacer Visual Regression Testing ? Agregue su respuesta al documento de la entrega.

Uno de los problemas que observé en los screenshots tomados con Cypress, es que no son los pantallazos habituales que uno acostumbra a tomar en windows, estos pantallazos son varias imágenes seguidas con las que se busca dar cobertura completa a una página y cuando esta es muy extensa, junta varias imágenes hacia abajo, creando una foto muy grande verticalmente pero que en cada fragmento se puede visualizar la barra de "Header" que tenga la página.

Otro problema que tienen los screenshots de Cypress, es que cuando un elemento está superpuesto (como es el caso del "modal" con el que la página de los estudiantes presenta el login y el registro) el pantallazo muestra siempre ese modal y si la página era muy grande y necesitaba de scroll, entonces Cypress crea una imagen verticalmente muy grande en la que cada fragmento muestra el modal superpuesto.

En los pantallazos en los que se presenten estos problemas es muy difícil realizar VRT, pues la imagen cambiará mucho dependiendo si Cypress corta la imagen o superpone un modal.


## Sobre ResembleJS
### ¿Qué información puedo obtener de una imagen al usar resembleJS y que significado tiene cada uno de los componentes de la respuesta?.
### ¿Qué información puedo obtener al comparar dos imágenes?
### ¿Qué opciones se pueden seleccionar al realizar la comparación?

## Bitácora de funcionamiento
