Esta vista se genera por parte del equipo de Datos México por lo que ese equipo se encarga de darle mantenimiento, realiza varios Join entre las tablas individuales de Marca, Arupación Pauta, Producto y Producto Presentación asi como los estatus correspondientes a toda la estructura de marca Genomma.

[País]. _País Nombre_

[MrcID]. _ID unico de la marca_

[MrcNombre]. _Nombre marca_

[MrcCoordinadorEquipo]. _Coordinador de la marca_

[MrcLiderMarca]. _Lider Business Unit_

[MrcCategoria]. _Categoria de la Marca (No se ocupa)_

[MrcPortafolio]. _Sub categoria de la marca (No se ocupa)_

[MrcResponsable]. _Mismo campo que MrcLiderMarca_

[LinID]. _ID unico de la subcategoria linea de la marca_

[LinNombre]. _Nombre de la subcategoria linea de la marca_

[ProID]. _ID unico de la subcategoria Producto de la marca_

[ProNombre]. _Nombre de la subcategoria Producto de la marca_

[EstNegID]. _ID que undica estatus del negocio (identifica principalmente si la marca es Base o Descontinuada)_

[EstNegDescripcion]. _Descripción de estatus del negocio_

[SubEstNegID]. _ID que indica subestatus del negocio (Año lanzamiento o si ya es Linea)_

[SubEstNegDescripcion]. _Nobre subestatus del negocio_

[ClaNombre]. _Nombre de la clasificación del producto (OTC,PC,Alimenticio, etc.)_

**[ProPstID].** _ID unico producto presentación_

[ProPstCodBarras]. _Codigo EAN, identificador del producto_

[ProPstCodigoAtlas]. _Codigo identificador para LATAM, no se encuentra actualizado en todos los paises_

[ProPstNombre]. _Nombre homologado en sistema para el producto presentación_

[StaProID]. _ID estatus del Producto (Linea_Por descontinuar_Etc.)_

[StaProNombre]. _Nombre estatus Producto_

[AgrProID]. _ID de la Agrupación Producto (no se ocupa)_

[AgrProNombre]. _Nombre de la Agrupación Producto (no se ocupa)_

[AgpPautaID]. _ID unico de la Agrupación Pauta (sin actualizar en esta vista)_

[AgpPautaNombre]. _Nombre de la Agrupación Pauta (sin actualizar en esta vista)_

[Condicion]. _Sin identificar_

[Clasificacion]. _Nombre del tipo de producto_

[BrandManager]. _Sin identificar_

[Grouper]. _Sin identificar_

[DueCuentaAD]. _Sin identificar_

[LidCuentaAD]. _Sin identificar_

[RespCuentaAD]. _Sin identificar_

[AgpPstStatus]. _Sin identificar_

[AgpStatusMedios]. _Sin identificar_

[AgpPautaStatus]. _Sin identificar_

[CategoriaGLI]. _Sin identificar_

[PlanGLI]. _Sin identificar_

[EstatusMedios]. _identifica status medios, se encuentra en pauta o no_

FROM [Gnm_MasterOp].[dbo].[vw_EstructuraProductosTotalPaises]

> > Negrillas: Campos llave

> > ProPstID es el minimo detalle a nivel producto que se tiene, el ID es unico entre paises y es el ID con el cual se conecta toda la estructura de productos con las tablas de Desplazamiento e Inventarios.

>> ProPstNombre sigue ciertas reglas para la generación del nombre: Debe de ir de acuerdo al nombre de origen, la nomenglatura se crea de la siguiente manera "Marca_Se indica si es Pack/Kit se omite si es producto individual_ Linea_Presentación del producto_ Gramaje_Tipo Gramaje_Identificador del pais"