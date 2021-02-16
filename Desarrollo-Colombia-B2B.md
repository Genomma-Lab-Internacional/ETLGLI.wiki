La información B2B de Colombia se trabaja con una compañia llamada InStoreView (ISV) la cual se especializa en la automatización en la descarga y transformación de datos desde la plataforma web del cliente, para el caso de Colombia ya se tiene automatizado los clientes que cuentan con estas plataformas, el status por cliente es:

**Alkosto.** Producción

**CAFAM.** Producción

**Olimpica.** Producción

**CENCOSUD.** Producción

**DPJD Dist.** Producción

**DPJD Tradicional.** Producción

**Etico.** Producción

**Exito.** Producción

**Pasteur.** Producción

**Locatel.** Descontinuado

La información se descarga via API que desarrollo el equipo de ISV y está se mapea con los datos internos de GLI para mantener la gobernanza de datos entre paises tomando como campos llave los siguientes:

**SucID.** Campo llave para la estructura de Clientes con la cual se genera ID unico entre paises para el punto de venta que a la vez se relaciona con información de geolocalización y estructural como Cadena, Grupo, Tipo de tienda, etc.

**ProPstID.** Campo llave para la estructura de Productos con la cual se genera ID unico entre paises y se relaciona con datos descriptivos del producto, nombre homologado GLI, estructura de proucto.

**TmpID.** ID unico para identificar Año-Semana a la cual corresponde la información.

Las variables cargadas en la DB son _SOutCantDesp, SOutCantExist, SOutCantCedis, SOutCantTrans, SOutCantStaple, SOutCantInv, SOutMontoDesp, SOutMontoExist, SOutMontoCedis, SOutMontoTrans, SOutMontoStaple, SOutMontoInv_
