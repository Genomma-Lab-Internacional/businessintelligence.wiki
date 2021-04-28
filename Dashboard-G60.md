![](https://img.shields.io/static/v1?label=version&message=1.0&color=blue)
![](https://img.shields.io/static/v1?label=dashaboard&message=g60FromZeroToHeroOPTIMIZED(1)(1)(1)&color=red)
![](https://img.shields.io/static/v1?label=area&message=InteligenciaArficial&color=green)
![](https://img.shields.io/static/v1?label=fechaUltimaActualizacion&message=28042021&color=orange)


## Conexiones

- Las conexiones para este dashboard se encuentran en AWS
  - `genommalab-business-intelligence.s3.amazonaws.com/DashboardG60`

- Los nombres de las conexiones en Qliksense se llaman:
  - **g60** (*Formato G60_v3.xlsx*)
  - **g60BU1** (*DashboardG60_BU.xlsx*)
  - **g60BB_COL** (*Building Blocks_2021 Col.xlsx*)
  - **g60BB_PER** (*Building Blocks_2021 Peru.xlsx*)
  - **g60BB_ECU** (*Building Blocks_2021 Ecuador.xlsx*)
  - **g60BB_BRA** (*BR10_Building Blocks_022021.xlsx*)
  - **g60BB_ARG** (*Building Blocks_2021 Argentina.xlsx	*)
  - **g60BB_CA** (*Building Blocks_2021 CA.xlsx*)
  - **g60BB_USA** (*Building Blocks_2021 USA.xlsx*)
  - **g60BB_CHL** (*Building Blocks_2021 Chile.xlsx*)
  - **g60BB_CONOSUR** (*Building Blocks_2021 Cono Sur.xlsx*)
  - **g60TipoDeCambio** (*Tipos de Cambio.xlsx*)
  - **g60InventarioBU** (*Inventarios BU.xlsx*)


### Mapping
- g60PaisesMapping; Estandarización de nombres de países
- g60CurrencyMapping; Se convirtió el moneda MXN a MXP
- g60DateMapping; Se convirtió el mes (`string`) a mes (`int`)
- g60QsMapping; Se convirtió el mes (`string`) a su respectivo trimestre (Q1,Q2,Q3,Q4)
- g60BUDateMapping; Se convirtió el mes (`string`) a mes (`int`)
- g60BUPaisesMapping; Estandarización de nombres de países
- g60BBDateMapping; Estandarización de nombres de mes (todos los nombres en minusculas, `string`)
- g60BBMarcaMapping; Estandarización de nombres de marcas
- g60BBSubMarcaMapping; Estandarización de nombres de submarcas
- g60BBNegocioMapping; Estandarización de nombres de negocio
- g60BBTipoBBMapping; Estandarización de nombres de Tipo BB
- g60BBECUDateMapping; Estandarización de mes para Ecuador - NOTA: dejar un mapping que abarque todas las tablas
- g60BBBUDateMapping; Estandarización de nombres de Business Units
- g60BBBrasilCorrienteG60Mapping; Relación de tipos de cambio con mes y año
- g60BBBrasilCorrienteRealMapping; Relación de tipos de cambio con mes y año
- g60BBBrasilConstanteG60Mapping; Relación de tipos de cambio con mes y año
- g60BBBrasilConstanteRealMapping; Relación de tipos de cambio con mes y año
- g60BBEcuadorCorrienteG60Mapping; Relación de tipos de cambio con mes y año
- g60BBEcuadorCorrienteRealMapping; Relación de tipos de cambio con mes y año
- g60BBEcuadorConstanteG60Mapping; Relación de tipos de cambio con mes y año
- g60BBEcuadorConstanteRealMapping; Relación de tipos de cambio con mes y año
- g60BBColombiaCorrienteG60Mapping; Relación de tipos de cambio con mes y año
- g60BBColombiaCorrienteRealMapping; Relación de tipos de cambio con mes y año
- g60BBColombiaConstanteG60Mapping; Relación de tipos de cambio con mes y año
- g60BBColombiaConstanteRealMapping; Relación de tipos de cambio con mes y año
- g60BBPeruCorrienteG60Mapping; Relación de tipos de cambio con mes y año
- g60BBPeruCorrienteRealMapping; Relación de tipos de cambio con mes y año
- g60BBPeruConstanteG60Mapping; Relación de tipos de cambio con mes y año
- g60BBPeruConstanteRealMapping; Relación de tipos de cambio con mes y año
- g60BBArgentinaCorrienteG60Mapping; Relación de tipos de cambio con mes y año
- g60BBArgentinaCorrienteRealMapping; Relación de tipos de cambio con mes y año
- g60BBArgentinaConstanteG60Mapping; Relación de tipos de cambio con mes y año
- g60BBArgentinaConstanteRealMapping; Relación de tipos de cambio con mes y año
- g60BBCACorrienteG60Mapping; Relación de tipos de cambio con mes y año
- g60BBCACorrienteRealMapping; Relación de tipos de cambio con mes y año
- g60BBCAConstanteG60Mapping; Relación de tipos de cambio con mes y año
- g60BBCAConstanteRealMapping; Relación de tipos de cambio con mes y año
- g60BBUSACorrienteG60Mapping; Relación de tipos de cambio con mes y año
- g60BBUSACorrienteRealMapping; Relación de tipos de cambio con mes y año
- g60BBUSAConstanteG60Mapping; Relación de tipos de cambio con mes y año
- g60BBUSAConstanteRealMapping; Relación de tipos de cambio con mes y año
- g60BBChileCorrienteG60Mapping; Relación de tipos de cambio con mes y año
- g60BBChileCorrienteRealMapping; Relación de tipos de cambio con mes y año
- g60BBChileConstanteG60Mapping; Relación de tipos de cambio con mes y año
- g60BBChileConstanteRealMapping; Relación de tipos de cambio con mes y año
- g60BBConoSurCorrienteG60Mapping; Relación de tipos de cambio con mes y año
- g60BBConoSurCorrienteRealMapping; Relación de tipos de cambio con mes y año
- g60BBConoSurConstanteG60Mapping; Relación de tipos de cambio con mes y año
- g60BBConoSurConstanteRealMapping; Relación de tipos de cambio con mes y año
- g60BBMexicoCorrienteG60Mapping; Relación de tipos de cambio con mes y año
- g60BBMexicoCorrienteRealMapping; Relación de tipos de cambio con mes y año
- g60BBMexicoConstanteG60Mapping; Relación de tipos de cambio con mes y año
- g60BBMexicoConstanteRealMapping; Relación de tipos de cambio con mes y año


- Schema para SellOut de los países (excepto México), SOInternacional{#nombrePais}:


- Schema para SellOut México:


- Schema para las tablas de GRP's:
