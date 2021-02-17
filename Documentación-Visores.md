# Visor Internacional Sell Out

## Bases
- vw_EstructuraProductosTotalPaíses
- Hist_Consolidación_Internacional
- vw_EstructuraSucursalesTotal
- Calendar


## Relaciones
- Vw_EstructuraProductosTotalPaíses **ProID** *Hist_Consolidación_Internacional*
- Hist_Consolidación_Internacional **SemID** *Calendar*
- vw_EstructuraSucursalesTotal **GrpID** *Hist_Consolidación_Internacional*

## Calculo de KPI's

- Donde:
  - i=Semana actual - 52
  - n= Semana actual
  - j=Semana actual año anterior - 52
  - m=Semana actual año anterior



## Qliksense Dashboard SOutInternational

 ### Formulas


