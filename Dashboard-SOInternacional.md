
## Conexiones
- Las conexiones para este dashboard se encuentran en AWS
  - `genommalab-business-intelligence.s3.amazonaws.com/sellOut/`
  - `genommalab-business-intelligence.s3.amazonaws.com/SOutMéxico/`
- Los nombres de las conexiones en Qliksense se llaman:
  - SOInternationalCARICAM (2017-2020.xlsx) **SellOut
  - SOInternationalColombia (colombia.xlsx) **SellOut
  - SOInternationalArgentina (SOArgentina.xlsx) **SellOut
  - SOInternationalBrasil (SOBrasil.xlsx) **SellOut
  - SOInternationalChile (SOChile.xlsx) **SellOut
  - SOInternationalConoSur (SOConoSur.xlsx) **SellOut
  - SOInternationalEcuador (SOEcuador.xlsx) **SellOut
  - SOInternationalPeru (SOPeru.xlsx) **SellOut
  - SOInternationalUSA (SOUSA.xlsx) **SellOut
  - SOInternationalMexicoRAW (SOutCadenaSemanal.csv) **SellOut
  - SOInternationalGRPCARICAM (GRPs_CARICAM_2020_2021.xlsx) **GRP
- Schema de las tablas de SOInternacional{#nombrePais}:
  - Pais,
  - "Año-Sem",
  - APPLYMAP('#SemanaAnioMapping',[Año-Sem]) as #SemanaAnio,
  - Año,
  - Mes,
  - Semana,
  - APPLYMAP( 'Tipo VentaMapping', [Tipo Venta]) AS [Tipo Venta],
  - CADENA,
  - MrcOpNombre,
  - "AgpPautaNombre - CAM",
  - "ProPstNombre - CAM",
  - ProPstCodBarras,
  - Activo,
  - SellOut_UND_NETO AS UND,
  - SellOut_DLS_NETO AS DLS,
  - SellOutDist_LOCAL AS ML,
  - "GRP'S",
  - Tipo,
  - APPLYMAP( 'CATEGORIA STD1Mapping', [CATEGORIA STD1]) AS [CATEGORIA STD1],
  - MakeWeekDate([Año],[Semana]) as [FULLDATE],
  - If(MATCH([Mes],1,2,3,4),'Q1',If(MATCH([Mes],5,6,7,8),'Q2',If(MATCH([Mes],9,10,11,12),'Q3','N/A'))) as [Q's],
    If(MATCH([Mes],1,2,3),'T1',If(MATCH([Mes],4,5,6),'T2',If(MATCH([Mes],7,8,9),'T3',If(MATCH([Mes],10,11,12),'T4','N/A')))) as [T's],
  - Date(Date#(If(MATCH([Mes],1,2,3),1,If(MATCH([Mes],4,5,6),2,If(MATCH([Mes],7,8,9),3,If(MATCH([Mes],10,11,12),4,'N/A')))) & '-' & 1 & '-' &[Año],'MM-D-YYYY'),'M-D-YYYY') as [Año-T's],
  - Pais&MrcOpNombre&[AgpPautaNombre - CAM]&[Año-Sem]&[Tipo Venta] as ID_GRPS

## Script
El script se compone de 4 secciones:
- Mapping (Estandarización y creación de relaciones entre columnas)
- Tables (Creación de la tabla currency; esta tabla sirve para seleccionar el tipo de moneda)
- Paises (A cada país le corresponde un archivo de excel cargado en AWS)
- GRP's


### Mapping
- Esta parte del script sirve para relacionar elementos de una tabla o para estandarizar los elementos de una sola columna.
  - Tipo VentaMapping - Estandarización de los elementos
  - CATEGORIA STD1Mapping - Estandarización de los elementos.
  - #SemanaAnioMapping -Relación del año-semana (**ej. 2020-1**) con un número (**int**) que va de mayor a menor para la fecha actual. Este valor sirve para hacer los cálculos que requieren tomar intervalos de fechas. 
  - ProIDAgpPautaMapping - Relación ProID (**int**) con su Agrupación Pauta (**string**)
  - ProIDCategoriaSTD1Mapping - Relación de los ProID (**int**) con su Categoria (**PC,OTC,PC Male**)
  - AñoSemanaMesMapping - Relación del año-semana (**ej. 2020-1**) con su mes (**int**)
  - AñoMesMapping- Relación para convertir pesos mexicanos a dolar en la tabla de SOut México


