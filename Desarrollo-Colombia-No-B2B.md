La automatización de clientes No B2B se realiza en dos procesos para Colombia uno interno desarrollo interno del equipo de IT en _Visual Basic_ y otro en el cual se transforma vía _Python_  para tener un layout que nos indico el equipo de ISV para su carga en la plataforma que ellos manejan, los clientes No B2B y su status son los siguientes:

**Copservir.** Python / Producción
 
**Coopidrogas.** Visual Basic / Producción

**Farmatodo.** Visual Basic / Producción

**Multidrogas.** Visual Basic / Producción

**Roma.** Visual Basic / Producción

**Tradicional.** Python / Desarrollo

**AXA.** Visual Basic / Producción (No han enviado información real las ultimas semanas por lo que no se esta cargando)

**Unidrogas.** Producción

**EVE.** TBD

**Internacional de Drogas.** TBD

**Cruz Verde.** TBD

**Colsubsidio.** TBD

Para los procesos realizados en Python, se tiene que realizar un cruce con catalogo de precios que no se encuentra en una DB para calcular los montos y enviarlos, ese catalogo que se encuentra en un archivo se debe ir actualizando de acuerdo a lo indicado por el BI del país.

Los procesos via Visual Basic para calcular el Monto se hace un cruce con una matriz de precios que se encuentra en la DB la cual se va actualizando de acuerdo a las indicación del BI del país.


