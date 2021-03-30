Tabla que se actualiza de manera mensual por el equipo de BI, en la cual se indica el tipo de cambio a USD promedio mensual compartido por el equipo de finanzas para aplicarlo a los diferentes visores, para el caso de no tener un mes cerrado, se replica el periodo anterior y se actualiza en cuanto se tenga la información disponible, para poder realizar el cruce se debe realizar un campo llave entre TipoComProd y el mes correspondiente.

**[TipoComProd].** _ID identificador del país_

[MonID_Destino]. _Sin Actualizar_

[StaGenID]. _Sin Actualizar_

[TipoCambio]. _Tipo de cambio a USD_

[FechaIni]. _Fecha con el cual se identifica el Mes correspondiente, tomar el Mes sin considerar dia_

[FechaFin]. __Sin Actualizar__

[FecRegistro]. _Fecha en la cual se realizo el registro_

[FecActualizacion]. _Fecha en la cual se realizo actualización del registro_

FROM [Gnm_ODS].[dbo].[Cat_ConversionMoneda]


> > Negrillas: Campo llave