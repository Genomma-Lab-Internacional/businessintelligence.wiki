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

#### Semana `{numeroSemana}` | `{año}`
`Sum({<[2017-2020.Año-Sem]={'$(=$(ultimaFecha))'},[2017-2020.Tipo Venta]={'DISTRIBUIDOR','Distribuidor','VENTA DIRECTA'}>}[2017-2020.SellOut_DLS_NETO])`
- Donde: 
  - ultimaFecha = `año-numeroSemana`

#### Semana `{numeroSemana}` vs LW
```((sum({<[2017-2020.Año-Sem]={'$(=$(ultimaFecha))'},[2017-2020.Tipo Venta]={'Distribuidor','VENTA DIRECTA','DISTRIBUIDOR'}>}
[2017-2020.SellOut_DLS_NETO]))
/
(sum({<[2017-2020.Año-Sem]={'$(=$(ultimaFecha-1))'},[2017-2020.Tipo Venta]={'Distribuidor','VENTA DIRECTA','DISTRIBUIDOR'}>}
[2017-2020.SellOut_DLS_NETO])))
-
1
```
- Donde: 
  - ultimaFecha = `año-numeroSemana`
  - ultimaFecha-1 = `año-(numeroSemana-1)`

#### Semana `{numeroSemana}` vs L4W AVG
```
((sum({<[2017-2020.Año-Sem]={'$(=$(ultimaFecha))'},[2017-2020.Tipo Venta]={'Distribuidor','VENTA DIRECTA','DISTRIBUIDOR'}>}[2017-2020.SellOut_DLS_NETO]))
/
(sum({<[2017-2020.Año-Sem]={'{ultimaFecha-1}','{ultimaFecha-2}','{ultimaFecha-3}','{ultimaFecha-4}'},[2017-2020.Tipo Venta]={'Distribuidor','VENTA DIRECTA','DISTRIBUIDOR'}>}
[2017-2020.SellOut_DLS_NETO])/4))
-
1
```

- Donde: 
  - ultimaFecha = `año-numeroSemana`
  - ultimaFecha-1 = `año-(numeroSemana-1)`

#### Semana `{numeroSemana}` vs SW LY