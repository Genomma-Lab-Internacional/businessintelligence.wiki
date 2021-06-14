![](https://img.shields.io/static/v1?label=version&message=1.0&color=blue)
![](https://img.shields.io/static/v1?label=dashaboard&message=SOut_Internacional&color=red)
![](https://img.shields.io/static/v1?label=area&message=InteligenciaArficial&color=green)
![](https://img.shields.io/static/v1?label=fechaUltimaActualizacion&message=28042021&color=orange)

## Conexiones

- Las conexiones para este dashboard se encuentran en AWS
  - `genommalab-business-intelligence.s3.amazonaws.com/sellOut/`
  - `genommalab-business-intelligence.s3.amazonaws.com/SOutMéxico/`

- Los nombres de las conexiones en Qliksense se llaman:
  - **SOInternationalCARICAM** (*2017-2020.xlsx*) **SellOut
  - **SOInternationalColombia** (*colombia.xlsx*) **SellOut
  - **SOInternationalArgentina** (*SOArgentina.xlsx*) **SellOut
  - **SOInternationalBrasil** (*SOBrasil.xlsx*) **SellOut
  - **SOInternationalChile** (*SOChile.xlsx*) **SellOut
  - **SOInternationalConoSur** (*SOConoSur.xlsx*) **SellOut
  - **SOInternationalEcuador** (*SOEcuador.xlsx*) **SellOut
  - **SOInternationalPeru** (*SOPeru.xlsx*) **SellOut
  - **SOInternationalUSA** (*SOUSA.xlsx*) **SellOut
  - **SOInternationalMexicoRAW** (*SOutCadenaSemanal.csv*) **SellOut
  - **SOInternationalMexicoNoMonitoreado** (*SOutCadenaSemanalNoMonitoreado.csv*) **SellOut
  - **SOInternationalGRPCARICAM** (*GRPs_CARICAM_2020_2021.xlsx*) **GRP

### Mapping
- Tipo VentaMapping; Estandarización de nombres de Tipo Venta (DISTRIBUIDOR a Distribuidor)
- CATEGORIA STD1Mapping; Estandarización de nombres de Categoría (PC Male a PC)
- HDSemanaAnioMapping; Estandarización de fechas (2020-9 a 2020-09, etc)
- #SemanaAnioMapping; Se convirtió la fecha a un número identificador que va de mayor a menor
- ProIDAgpPautaMapping; Se convirtió el proId (`int`) a su nombre correspondiente (`string`)
- ProIDCategoriaSTD1Mapping; Se convirtió el proId (`int`) a su categoría correspondiente (`string`)
- AñoSemanaMesMapping; Se convirtió el año-sem (`2020-52`) a su mes correspondiente (`12`)
- AñoMesMapping; Se asoció el año-sem a su tipo de cambió, solo aplica México
- semIDAnioMapping; Se convirtió semId (`993`) a su año correspondiente (`2019`)
- semIDSemanaMapping; Se convirtió semId (`993`) a su año correspondiente (`1`)
- cadIDCadenaNombreMapping; Se convirtió el cadId (`int`) a su Cadena correspondiente (`string`)
- proPstIDMarcaNombreMapping; Se convirtió el proPstId (`int`) a su Marca correspondiente (`string`)
- proPstIDProIDMapping; Se asoció el proPstID a su ProID
- proPstIDTipoEstNombreMapping; Se convirtió el proPstId (`int`) a su TipoEstNombre correspondiente (`string`)


## Schemas
- Schema para SellOut de los países (excepto México), SOInternacional{#nombrePais}:
  - *Pais*,
  - *"Año-Sem"*,
  - **APPLYMAP**('#SemanaAnioMapping',*[Año-Sem]*) as *#SemanaAnio*,
  - *Año*,
  - *Mes*,
  - *Semana*,
  - **APPLYMAP**( 'Tipo VentaMapping', *[Tipo Venta]) AS *[Tipo Venta]*,
  - *CADENA*,
  - *MrcOpNombre,
  - *"AgpPautaNombre - CAM"*,
  - *"ProPstNombre - CAM"*,
  - *ProPstCodBarras*,
  - *Activo*,
  - SellOut_UND_NETO AS *UND*,
  - SellOut_DLS_NETO AS *DLS*,
  - SellOutDist_LOCAL AS *ML*,
  - *"GRP'S"*,
  - *Tipo*,
  - 'MONITOREADO' as Monitoreado,
  - **APPLYMAP**( 'CATEGORIA STD1Mapping', *[CATEGORIA STD1]*) AS *[CATEGORIA STD1]*,
  - **MakeWeekDate**(*[Año]*,*[Semana]*) as *[FULLDATE]*,
  - **If**(**MATCH**([Mes],1,2,3,4),'Q1',**If**(**MATCH**([Mes],5,6,7,8),'Q2',**If**(**MATCH**([Mes],9,10,11,12),'Q3','N/A'))) as *[Q's]*,
    **If**(**MATCH**([Mes],1,2,3),'T1',**If**(**MATCH**([Mes],4,5,6),'T2',**If**(**MATCH**([Mes],7,8,9),'T3',**If**(**MATCH**([Mes],10,11,12),'T4','N/A')))) as *[T's]*,
  - **Date**(**Date#**(**If**(**MATCH**([Mes],1,2,3),1,**If**(**MATCH**([Mes],4,5,6),2,**If**(**MATCH**([Mes],7,8,9),3,**If**(**MATCH**([Mes],10,11,12),4,'N/A')))) & '-' & 1 & '-' &[Año],'MM-D-YYYY'),'M-D-YYYY') as [Año-T's],
  - Pais&MrcOpNombre&[AgpPautaNombre - CAM]&[Año-Sem]&[Tipo Venta] as ID_GRPS

- Schema para SellOut México:
  - 'México' as *Pais*,
  - *SOutAnio&'*-'&*SOutSemana* as "Año-Sem",
  - **APPLYMAP**('#SemanaAnioMapping',*SOutAnio*&'-'&*SOutSemana*) as *#SemanaAnio*,
  - SOutAnio as *Año*,
  - **APPLYMAP**('AñoSemanaMesMapping',*SOutAnio*&'-'&*SOutSemana*) as *Mes*,
  - SOutSemana as *Semana*,
  - 'Distribuidor' as *[Tipo Venta]*,
  - CadNombre as *CADENA*,
  - MrcNombre as *MrcOpNombre*,
  - **APPLYMAP**('ProIDAgpPautaMapping',ProID) as *[AgpPautaNombre - CAM]*,
  - 'X' as *"ProPstNombre - CAM"*,
  - *ProPstCodBarras*,
  - 'Activo' as *Activo*,
  - SOutUnidadesDesp  AS *UND*,
  - SOutMontoDesp * **APPLYMAP**('AñoMesMapping',*SOutAnio*&'-'&**APPLYMAP**('AñoSemanaMesMapping',*SOutAnio*&'-'&*SOutSemana*))  AS *DLS*,
  - SOutMontoDesp  AS *ML*,
  - TipoEstNombre as *Tipo*,
  - 'MONITOREADO' as Monitoreado,
  - **APPLYMAP**('ProIDCategoriaSTD1Mapping',ProID) as *[CATEGORIA STD1]*,
  - **MakeWeekDate**([SOutAnio],[SOutSemana]) as *[FULLDATE]*,
  - **If**(**MATCH**(**APPLYMAP**('AñoSemanaMesMapping',SOutAnio&'-'&SOutSemana),1,2,3,4),'Q1',**If**(**MATCH**(**APPLYMAP**('AñoSemanaMesMapping',SOutAnio&'-'&SOutSemana),5,6,7,8),'Q2',**If**(**MATCH**(**APPLYMAP**('AñoSemanaMesMapping',SOutAnio&'-'&SOutSemana),9,10,11,12),'Q3','N/A'))) as *[Q's]*,
  - **If**(**MATCH**(**APPLYMAP**('AñoSemanaMesMapping',SOutAnio&'-'&SOutSemana),1,2,3),'T1',**If**(**MATCH**(**APPLYMAP**('AñoSemanaMesMapping',SOutAnio&'-'&SOutSemana),4,5,6),'T2',**If**(**MATCH**(**APPLYMAP**('AñoSemanaMesMapping',SOutAnio&'-'&SOutSemana),7,8,9),'T3',**If**(**MATCH**(**APPLYMAP**('AñoSemanaMesMapping',SOutAnio&'-'&SOutSemana),10,11,12),'T4','N/A')))) as *[T's]*,
  - **Date**(**Date#**(If(MATCH(APPLYMAP('AñoSemanaMesMapping',SOutAnio&'-'&SOutSemana),1,2,3),1,
  - **If**(**MATCH**(**APPLYMAP**('AñoSemanaMesMapping',SOutAnio&'-'&SOutSemana),4,5,6),2,**If**(**MATCH**(**APPLYMAP**('AñoSemanaMesMapping',SOutAnio&'-'&SOutSemana),7,8,9),3,**If**(**MATCH**(**APPLYMAP**('AñoSemanaMesMapping',SOutAnio&'-'&SOutSemana),10,11,12),4,'N/A')))) & '-' & 1 & '-' &SOutAnio,'MM-D-YYYY'),'M-D-YYYY') as *[Año-T's]*,
  - 'México'&MrcNombre&APPLYMAP('ProIDAgpPautaMapping',ProID)&**APPLYMAP**('HDSemanaAnioMapping',SOutAnio&''&SOutSemana)&'Distribuidor' as *IDGRPS*

- Schema para las tablas de GRP's:
  - *País*&*[Marca STD]*&*AgrupacionPauta*&**APPLYMAP**('HDSemanaAnioMapping',*SemGLI*)&**APPLYMAP**('Tipo VentaMapping',*Tipo*) as *IDGRPS*,
  - *GRPs*,
  - *Target*

- Schema para SellOut México No Monitoreado:
  - 'México' as Pais,
  -  APPLYMAP('semIDAnioMapping',SemID)&'-'&APPLYMAP('semIDSemanaMapping',SemID) as "Año-Sem",
  - APPLYMAP('#SemanaAnioMapping',APPLYMAP('semIDAnioMapping',SemID)&'-'&APPLYMAP('semIDSemanaMapping',SemID)) as #SemanaAnio,
  - APPLYMAP('semIDAnioMapping',SemID) as Año,
  - APPLYMAP('AñoSemanaMesMapping',APPLYMAP('semIDAnioMapping',SemID)&'-'&APPLYMAP('semIDSemanaMapping',SemID)) as Mes,
  - APPLYMAP('semIDSemanaMapping',SemID) as Semana,
  - 'Distribuidor' as [Tipo Venta],
  - APPLYMAP('cadIDCadenaNombreMapping',CadID) as CADENA,
  - APPLYMAP('proPstIDMarcaNombreMapping',ProPstID) as MrcOpNombre,
  - APPLYMAP('ProIDAgpPautaMapping',APPLYMAP('proPstIDProIDMapping',ProPstID)) as [AgpPautaNombre - CAM],
  - 'X' as "ProPstNombre - CAM",
  - 'X' as ProPstCodBarras,
  - 'ACTIVO' as Activo,
  - Unidades  AS UND,
  - AVGL4WNeto * APPLYMAP('AñoMesMapping',APPLYMAP('semIDAnioMapping',SemID)&'-'&APPLYMAP('AñoSemanaMesMapping',APPLYMAP('semIDAnioMapping',SemID)&'-'&APPLYMAP('semIDSemanaMapping',SemID)))  AS DLS,
  - AVGL4WNeto  AS ML,
  - APPLYMAP('proPstIDTipoEstNombreMapping',ProPstID) as Tipo,
  - 'NO MONITOREADO' as Monitoreado,
  - APPLYMAP('ProIDCategoriaSTD1Mapping',APPLYMAP('proPstIDProIDMapping',ProPstID)) as [CATEGORIA STD1],
  - MakeWeekDate(APPLYMAP('semIDAnioMapping',SemID),APPLYMAP('semIDSemanaMapping',SemID)) as [FULLDATE],
  - If(MATCH(APPLYMAP('AñoSemanaMesMapping',APPLYMAP('semIDAnioMapping',SemID)&'-'&APPLYMAP('semIDSemanaMapping',SemID)),1,2,3,4),'Q1',
  If(MATCH(APPLYMAP('AñoSemanaMesMapping',APPLYMAP('semIDAnioMapping',SemID)&'-'&APPLYMAP('semIDSemanaMapping',SemID)),5,6,7,8),'Q2',
    If(MATCH(APPLYMAP('AñoSemanaMesMapping',APPLYMAP('semIDAnioMapping',SemID)&'-'&APPLYMAP('semIDSemanaMapping',SemID)),9,10,11,12),'Q3','N/A'))) as [Q's],
  - If(MATCH(APPLYMAP('AñoSemanaMesMapping',APPLYMAP('semIDAnioMapping',SemID)&'-'&APPLYMAP('semIDSemanaMapping',SemID)),1,2,3),'T1',
   If(MATCH(APPLYMAP('AñoSemanaMesMapping',APPLYMAP('semIDAnioMapping',SemID)&'-'&APPLYMAP('semIDSemanaMapping',SemID)),4,5,6),'T2',
    If(MATCH(APPLYMAP('AñoSemanaMesMapping',APPLYMAP('semIDAnioMapping',SemID)&'-'&APPLYMAP('semIDSemanaMapping',SemID)),7,8,9),'T3',
    If(MATCH(APPLYMAP('AñoSemanaMesMapping',APPLYMAP('semIDAnioMapping',SemID)&'-'&APPLYMAP('semIDSemanaMapping',SemID)),10,11,12),'T4','N/A')))) as [T's],
  - Date(Date#(If(MATCH(APPLYMAP('AñoSemanaMesMapping',APPLYMAP('semIDAnioMapping',SemID)&'-'&APPLYMAP('semIDSemanaMapping',SemID)),1,2,3),1,
   If(MATCH(APPLYMAP('AñoSemanaMesMapping',APPLYMAP('semIDAnioMapping',SemID)&'-'&APPLYMAP('semIDSemanaMapping',SemID)),4,5,6),2,
   If(MATCH(APPLYMAP('AñoSemanaMesMapping',APPLYMAP('semIDAnioMapping',SemID)&'-'&APPLYMAP('semIDSemanaMapping',SemID)),7,8,9),3,
   If(MATCH(APPLYMAP('AñoSemanaMesMapping',APPLYMAP('semIDAnioMapping',SemID)&'-'&APPLYMAP('semIDSemanaMapping',SemID)),10,11,12),4,'N/A')))) & '-' & 1 & '-' &APPLYMAP('semIDAnioMapping',SemID),'MM-D-YYYY'),'M-D-YYYY') as [Año-T's],
  -  
'México'&APPLYMAP('ProIDAgpPautaMapping',APPLYMAP('proPstIDProIDMapping',ProPstID))&APPLYMAP('HDSemanaAnioMapping',APPLYMAP('semIDAnioMapping',SemID)&'-'&APPLYMAP('semIDSemanaMapping',SemID))&'Distribuidor' as IDGRPS

- Schema para las tablas de GRP's:
  - *País*&*[Marca STD]*&*AgrupacionPauta*&**APPLYMAP**('HDSemanaAnioMapping',*SemGLI*)&**APPLYMAP**('Tipo VentaMapping',*Tipo*) as *IDGRPS*,
  - *GRPs*,
  - *Target*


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


### Formulas

#### Tabla Categorías
  - **Categoria**; `=[CATEGORIA STD1]`
  - **Participación**
  - **L52W**
  - **26W**
  - **13W**
  - **L4W**
  - **LW**
  - **YTD Moneda($)**
  - **YTD Moneda(%)**
  - **YTD UND(%)**
  - **L52W AvgSORunningRate**
  - **L26W AvgSORunningRate**
  - **L13W AvgSORunningRate**
  - **L4W AvgSORunningRate**
  - **LW AvgSORunningRate**
  - **LW Actual LW - 2021**
  - **L4W Avg LW - 2021**
  - **SW LY LW - 2021**
  - **Q Act vs YP LW - 2021**
  - **Q vs Q Mov Prev LW - 2021**

#### Tabla PC
  - **Categoria**; `=if([CATEGORIA STD1]='PC',[MrcOpNombre])`
  - **Participación**; Misma formula que Tabla Categorías, pero se agrega el filtro [CATEGORIA STD1]={'PC'}
  - **L52W**; Misma formula que Tabla Categorías
  - **26W**; Misma formula que Tabla Categorías
  - **13W**; Misma formula que Tabla Categorías
  - **L4W**; Misma formula que Tabla Categorías
  - **LW**; Misma formula que Tabla Categorías
  - **YTD Moneda($)**; Misma formula que Tabla Categorías
  - **YTD Moneda(%)**; Misma formula que Tabla Categorías
  - **YTD UND(%)**; Misma formula que Tabla Categorías
  - **L52W AvgSORunningRate**; Misma formula que Tabla Categorias
  - **L26W AvgSORunningRate**; Misma formula que Tabla Categorias
  - **L4W AvgSORunningRate**; Misma formula que Tabla Categorias
  - **LW Actual LW - 2021**; Misma formula que Tabla Categorias
  - **L4W Avg LW - 2021**; Misma formula que Tabla Categorias
  - **SW LY LW - 2021**; Misma formula que Tabla Categorias
  - **Q Act vs YP LW - 2021**; Misma formula que Tabla Categorias
  - **Q vs Q Mov Prev LW - 2021**;​ Misma formula que Tabla Categorias

#### Tabla PC MALE
  - **Categoria**; =if([CATEGORIA STD1]='PC Male',[MrcOpNombre])
  - **Participación**; Misma formula que Tabla Categorías, pero se agrega el filtro [CATEGORIA STD1]={'PC Male'}
  - **L52W**; Misma formula que Tabla Categorías
  - **26W**; Misma formula que Tabla Categorías
  - **13W**; Misma formula que Tabla Categorías
  - **L4W**; Misma formula que Tabla Categorías
  - **LW**; Misma formula que Tabla Categorías
  - **YTD Moneda($)**; Misma formula que Tabla Categorías
  - **YTD Moneda(%)**; Misma formula que Tabla Categorías
  - **YTD UND(%)**; Misma formula que Tabla Categorías
  - **L52W AvgSORunningRate**; Misma formula que Tabla Categorías
  - **L26W AvgSORunningRate**; Misma formula que Tabla Categorías
  - **L4W AvgSORunningRate**; Misma formula que Tabla Categorías
  - **LW Actual LW - 2021**; Misma formula que Tabla Categorías
  - **L4W Avg LW - 2021**; Misma formula que Tabla Categorías
  - **SW LY LW - 2021**; Misma formula que Tabla Categorías
  - **Q Act vs YP LW - 2021**; Misma formula que Tabla Categorías
  - **Q vs Q Mov Prev LW - 2021**;​ Misma formula que Tabla Categorías

#### Tabla OTC
  - **Categoria**; =if([CATEGORIA STD1]='OTC',[MrcOpNombre])
  - **Participación**; Misma formula que Tabla Categorías, pero se agrega el filtro [CATEGORIA STD1]={'OTC'}
  - **L52W**; Misma formula que Tabla Categorías
  - **26W**; Misma formula que Tabla Categorías
  - **13W**; Misma formula que Tabla Categorías
  - **L4W**; Misma formula que Tabla Categorías
  - **LW**; Misma formula que Tabla Categorías
  - **YTD Moneda($)**; Misma formula que Tabla Categorías
  - **YTD Moneda(%)**; Misma formula que Tabla Categorías
  - **YTD UND(%)**; Misma formula que Tabla Categorías
  - **L52W AvgSORunningRate**; Misma formula que Tabla Categorías
  - **L26W AvgSORunningRate**; Misma formula que Tabla Categorías
  - **L4W AvgSORunningRate**; Misma formula que Tabla Categorías
  - **LW Actual LW - 2021**; Misma formula que Tabla Categorías
  - **L4W Avg LW - 2021**; Misma formula que Tabla Categorías
  - **SW LY LW - 2021**; Misma formula que Tabla Categorías
  - **Q Act vs YP LW - 2021**; Misma formula que Tabla Categorías
  - **Q vs Q Mov Prev LW - 2021**;​ Misma formula que Tabla Categorías

#### Tabla TIPO VENTA
  - **Tipo Venta**; =if([Tipo Venta]='VENTA DIRECTA' or [Tipo Venta]='Distribuidor', [Tipo Venta])
  - **Participación**; Misma formula que Tabla Categorías
  - **L52W**; Misma formula que Tabla Categorías
  - **26W**; Misma formula que Tabla Categorías
  - **13W**; Misma formula que Tabla Categorías
  - **L4W**; Misma formula que Tabla Categorías
  - **LW**; Misma formula que Tabla Categorías
  - **YTD Moneda($)**; Misma formula que Tabla Categorías
  - **YTD Moneda(%)**; Misma formula que Tabla Categorías
  - **YTD UND(%)**; Misma formula que Tabla Categorías
  - **L52W AvgSORunningRate**; Misma formula que Tabla Categorías
  - **L26W AvgSORunningRate**; Misma formula que Tabla Categorías
  - **L4W AvgSORunningRate**; Misma formula que Tabla Categorías
  - **LW Actual LW - 2021**; Misma formula que Tabla Categorías
  - **L4W Avg LW - 2021**; Misma formula que Tabla Categorías
  - **SW LY LW - 2021**; Misma formula que Tabla Categorías
  - **Q Act vs YP LW - 2021**; Misma formula que Tabla Categorías
  - **Q vs Q Mov Prev LW - 2021**;​ Misma formula que Tabla Categorías

#### Tabla Pais
  - **Pais**; =[Pais]
  - **Participación**; Misma formula que Tabla Categorías
  - **L52W**; Misma formula que Tabla Categorías
  - **26W**; Misma formula que Tabla Categorías
  - **13W**; Misma formula que Tabla Categorías
  - **L4W**; Misma formula que Tabla Categorías
  - **LW**; Misma formula que Tabla Categorías
  - **YTD Moneda($)**; Misma formula que Tabla Categorías
  - **YTD Moneda(%)**; Misma formula que Tabla Categorías
  - **YTD UND(%)**; Misma formula que Tabla Categorías
  - **L52W AvgSORunningRate**; Misma formula que Tabla Categorías
  - **L26W AvgSORunningRate**; Misma formula que Tabla Categorías
  - **L4W AvgSORunningRate**; Misma formula que Tabla Categorías
  - **LW Actual LW - 2021**; Misma formula que Tabla Categorías
  - **L4W Avg LW - 2021**; Misma formula que Tabla Categorías
  - **SW LY LW - 2021**; Misma formula que Tabla Categorías
  - **Q Act vs YP LW - 2021**; Misma formula que Tabla Categorías
  - **Q vs Q Mov Prev LW - 2021**;​ Misma formula que Tabla Categorías

#### Tabla Cadena / Distribuidor
  - **Tipo**; `=if([Tipo Venta]='Distribuidor' or [Tipo Venta]='DISTRIBUIDOR' ,[Tipo])`
  - **Cadena**; `=if([Tipo Venta]='Distribuidor' or [Tipo Venta]='DISTRIBUIDOR' ,[CADENA])`
  - **Participación**; Misma formula que Tabla Categorías, se modifica filtro `[Tipo Venta]={'Distribuidor','DISTRIBUIDOR'}`
  - **L52W**; Misma formula que Tabla Categorías, se modifica filtro `[Tipo Venta]={'Distribuidor','DISTRIBUIDOR'}`
  - **26W**; Misma formula que Tabla Categorías, se modifica filtro `[Tipo Venta]={'Distribuidor','DISTRIBUIDOR'}`
  - **13W**; Misma formula que Tabla Categorías, se modifica filtro `[Tipo Venta]={'Distribuidor','DISTRIBUIDOR'}`
  - **L4W**; Misma formula que Tabla Categorías, se modifica filtro `[Tipo Venta]={'Distribuidor','DISTRIBUIDOR'}`
  - **LW**; Misma formula que Tabla Categorías, se modifica filtro `[Tipo Venta]={'Distribuidor','DISTRIBUIDOR'}`
  - **YTD Moneda($)**; Misma formula que Tabla Categorías, se modifica filtro `[Tipo Venta]={'Distribuidor','DISTRIBUIDOR'}`
  - **YTD Moneda(%)**; Misma formula que Tabla Categorías, se modifica filtro `[Tipo Venta]={'Distribuidor','DISTRIBUIDOR'}`
  - **YTD UND(%)**; Misma formula que Tabla Categorías, se modifica filtro `[Tipo Venta]={'Distribuidor','DISTRIBUIDOR'}`
  - **L52W AvgSORunningRate**; Misma formula que Tabla Categorías, se modifica filtro `[Tipo Venta]={'Distribuidor','DISTRIBUIDOR'}`
  - **L26W AvgSORunningRate**; Misma formula que Tabla Categorías, se modifica filtro `[Tipo Venta]={'Distribuidor','DISTRIBUIDOR'}`
  - **L4W AvgSORunningRate**; Misma formula que Tabla Categorías, se modifica filtro `[Tipo Venta]={'Distribuidor','DISTRIBUIDOR'}`
  - **LW Actual LW - 2021**; Misma formula que Tabla Categorías, se modifica filtro `[Tipo Venta]={'Distribuidor','DISTRIBUIDOR'}`
  - **L4W Avg LW - 2021**; Misma formula que Tabla Categorías, se modifica filtro `[Tipo Venta]={'Distribuidor','DISTRIBUIDOR'}`
  - **SW LY LW - 2021**; Misma formula que Tabla Categorías, se modifica filtro `[Tipo Venta]={'Distribuidor','DISTRIBUIDOR'}`
  - **Q Act vs YP LW - 2021**; Misma formula que Tabla Categorías, se modifica filtro `[Tipo Venta]={'Distribuidor','DISTRIBUIDOR'}`
  - **Q vs Q Mov Prev LW - 2021**;​ Misma formula que Tabla Categorías, se modifica filtro `[Tipo Venta]={'Distribuidor','DISTRIBUIDOR'}`

#### Tabla Venta Directa
  - **Tipo**; `=if([Tipo Venta]='VENTA DIRECTA' ,[Tipo])`
  - **Cadena**; `=if([Tipo Venta]='VENTA DIRECTA' ,[CADENA])`
  - **Participación**; Misma formula que Tabla Categorías, se modifica filtro `[Tipo Venta]={'VENTA DIRECTA'}`
  - **L52W**; Misma formula que Tabla Categorías, se modifica filtro `[Tipo Venta]={'VENTA DIRECTA'}`
  - **26W**; Misma formula que Tabla Categorías, se modifica filtro `[Tipo Venta]={'VENTA DIRECTA'}`
  - **13W**; Misma formula que Tabla Categorías, se modifica filtro `[Tipo Venta]={'VENTA DIRECTA'}`
  - **L4W**; Misma formula que Tabla Categorías, se modifica filtro `[Tipo Venta]={'VENTA DIRECTA'}`
  - **LW**; Misma formula que Tabla Categorías, se modifica filtro `[Tipo Venta]={'VENTA DIRECTA'}`
  - **YTD Moneda($)**; Misma formula que Tabla Categorías, se modifica filtro `[Tipo Venta]={'VENTA DIRECTA'}`
  - **YTD Moneda(%)**; Misma formula que Tabla Categorías, se modifica filtro `[Tipo Venta]={'VENTA DIRECTA'}`
  - **YTD UND(%)**; Misma formula que Tabla Categorías, se modifica filtro `[Tipo Venta]={'VENTA DIRECTA'}`
  - **L52W AvgSORunningRate**; Misma formula que Tabla Categorías, se modifica filtro `[Tipo Venta]={'VENTA DIRECTA'}`
  - **L26W AvgSORunningRate**; Misma formula que Tabla Categorías, se modifica filtro `[Tipo Venta]={'VENTA DIRECTA'}`
  - **L4W AvgSORunningRate**; Misma formula que Tabla Categorías, se modifica filtro `[Tipo Venta]={'VENTA DIRECTA'}`
  - **LW Actual LW - 2021**; Misma formula que Tabla Categorías, se modifica filtro `[Tipo Venta]={'VENTA DIRECTA'}`
  - **L4W Avg LW - 2021**; Misma formula que Tabla Categorías, se modifica filtro `[Tipo Venta]={'VENTA DIRECTA'}`
  - **SW LY LW - 2021**; Misma formula que Tabla Categorías, se modifica filtro `[Tipo Venta]={'VENTA DIRECTA'}`
  - **Q Act vs YP LW - 2021**; Misma formula que Tabla Categorías, se modifica filtro `[Tipo Venta]={'VENTA DIRECTA'}`
  - **Q vs Q Mov Prev LW - 2021**;​ Misma formula que Tabla Categorías, se modifica filtro `[Tipo Venta]={'VENTA DIRECTA'}`

#### Tabla Retail
  - **Cadena**; `=if([Tipo Venta]='Retail',[CADENA])`
  - **Participación**; Misma formula que Tabla Categorías, se modifica filtro `[Tipo Venta]={'Retail'}`
  - **L52W**; Misma formula que Tabla Categorías, se modifica filtro `[Tipo Venta]={'Retail'}`
  - **26W**; Misma formula que Tabla Categorías, se modifica filtro `[Tipo Venta]={'Retail'}`
  - **13W**; Misma formula que Tabla Categorías, se modifica filtro `[Tipo Venta]={'Retail'}`
  - **L4W**; Misma formula que Tabla Categorías, se modifica filtro `[Tipo Venta]={'Retail'}`
  - **LW**; Misma formula que Tabla Categorías, se modifica filtro `[Tipo Venta]={'Retail'}`
  - **YTD Moneda($)**; Misma formula que Tabla Categorías, se modifica filtro `[Tipo Venta]={'Retail'}`
  - **YTD Moneda(%)**; Misma formula que Tabla Categorías, se modifica filtro `[Tipo Venta]={'Retail'}`
  - **YTD UND(%)**; Misma formula que Tabla Categorías, se modifica filtro `[Tipo Venta]={'Retail'}`
  - **L52W AvgSORunningRate**; Misma formula que Tabla Categorías, se modifica filtro `[Tipo Venta]={'Retail'}`
  - **L26W AvgSORunningRate**; Misma formula que Tabla Categorías, se modifica filtro `[Tipo Venta]={'Retail'}`
  - **L4W AvgSORunningRate**; Misma formula que Tabla Categorías, se modifica filtro `[Tipo Venta]={'Retail'}`
  - **LW Actual LW - 2021**; Misma formula que Tabla Categorías, se modifica filtro `[Tipo Venta]={'Retail'}`
  - **L4W Avg LW - 2021**; Misma formula que Tabla Categorías, se modifica filtro `[Tipo Venta]={'Retail'}`
  - **SW LY LW - 2021**; Misma formula que Tabla Categorías, se modifica filtro `[Tipo Venta]={'Retail'}`
  - **Q Act vs YP LW - 2021**; Misma formula que Tabla Categorías, se modifica filtro `[Tipo Venta]={'Retail'}`
  - **Q vs Q Mov Prev LW - 2021**;​ Misma formula que Tabla Categorías, se modifica filtro `[Tipo Venta]={'Retail'}`

## KPI
 - SOut LW
 - LW vs LW-1
 - LW vs L4W AVG
 - LW vs SW LY
 - L4W vs L4W LY
 - 2021 vs YTD 2020
 - Q vs Q MovPrev
 - Q Act vs YP