La información de GLI internacional necesaria para poder tener actualizado el dashboard de QlikSense son las siguientes:

> ****Server****: SFEDWH01
> **DB**: Gnm_DWH
> **Table**: [Hist_Consolidacion_Internacional]

**Descripción**: Tabla en la cual se encuentra la información de consolidada internacional, se actualiza semanalmente el día depende del cierre de cada país, esta integrada por 11 columnas entre los que se encuentran los IDs unicos de fecha, cliente y productos asi como Unidades y Montos de desplazamiento e Inventario de quienes cuenten con esta información.

***
> **Server**: SFEDWH01
> **DB**: Gnm_MasterOp
> **Table**: [GnmTiposComProd]

**Descripción**: Tabla con la cual se puede identificar el nombre de país, para el caso de México el ID es "1" pero hay que renombrar el campo de "Canal Nacional" a "México" el campo llave es [TipoComProd]
***
> **Server**: SFEDWH01
> **DB**: Gnm_MasterOp
> **Table**: [CatSemanas]

**Descripción**: Tabla catalogo de Semanas el campo llave es [SemID] y se obtiene los campos de Semana, Año, Mes y Trimestre alineados al calendario GLI.
***
> **Server**: SFEDWH01
> **DB**: Gnm_MasterOp
> **Table**: [ComGrupos]

**Descripción**: Tabla en la cual se identifica el nombre del cliente campo llave [GrpID]
***
> **Server**: SFEDWH01
> **DB**: Gnm_MasterOp
> **Table**: [vw.EstructuraProductosTotalPaises]

**Descripción**: Vista en la cual se obtiene la estrucutra de productos GLI, campo llave [ProPstID], para el caso especial de la Clasificación de los productos por Business Unit se renombraran los datos de la columna [MrcLiderMarca]
***
> **Server**: SfeCluSql08\ODS
> **DB**: Gnm_ODS
> **Table**: [Cat_ConversionMoneda]

**Descripción**: Tabla que contiene los tipo de cambio que se necesitan para visualisar los montos en USD y MXN, se debe de filtrar por País [TipoComProd] ; Año / Mes [FechaIni] y tomar el campo [TipoCambio] el cual se multiplica con el campo [SoutMontoDesp] el cual es el Monto desplazado en moneda local para el caso de CARICAM la moneda local ya esta en USD por regla de negocio para la región.
***

Se utilizara un catalgo aparte para indicar la segmentación por Tipo de Cliente en la cual relacionaremos el [GrpID] con los campos [Tipo] y [TipoVenta] los cuales actualmente no se encuentran en alguna DB.