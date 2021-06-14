## Conexiones
***
Las conexiones para este Dashboard se encuentran en AWS:
* URL: [streamlinePTPlanMateriales](https://genommalab-supplychain.s3.amazonaws.com/dashboardStreamline/Dashboard+Streamline+Abril+2021.xlsx)
* URL: [streamlinePTAvance](https://genommalab-supplychain.s3.amazonaws.com/dashboardStreamline/Avance+Facturaci%C3%B3n+-+Entregas.xlsx)

Los nombres de las conexiones de QlikSense se llaman:
* #### **streamlinePTPlanMateriales**
* #### **streamlinePTAvance**
Y corresponden a las URLs respectivamente.

## Mapping
* MarcaNecMapping: Estandarización de nombres de marcas NEC _Bio Electro, Losec A y Medicasp_.
* MarcaMapping: Estandarización de nombres de marcas _SISTEMA GB, XL-3, POMADA DE LA CAMPANA, LOMECAN V, DERMOPRADA, SILKAMEDIC, SILUET 40, MEDICASP, COLONIA SANBORNS_.
* CompradorMapping: Estandarización de nombres de compradores _'Yumiko Martínez', 'Enrique Celada','Bibiana Peralta','Raquel Juárez','Rene/Mario','Raquel/Mario'','Ismael Dávila','Mario'','Israel Rodríguez','Oscar René Salazar','Saul Gomez'_.

## Schemas
***
* Schema para joinItemCodeMiscelanea
    > * BU
    > * **ApplyMap** ('MarcaMapping',Marca) **AS** Marca,
    > * Item code,
    > * Supplier,
    > * "Nal/Exp",
    > * Comprador,
    >* **if**("Jun 2021">"Jun 20213",'Volúmen menor al solicitado',
    >* **if**("Jun 2021"<"Jun 20213",'Volúmen mayor al solicitado',
    >* **if**("Jun 2021"="Jun 20213", 'Volúmen igual al solicitado', null()))) as validacion,
    >* Description,
    >* "On hand",
    >* **"Days of supply"** as "**Days of supply"**,
    >*  "To ship",
    >* "To receive",
    >* **"Lead time days"** as **"Lead time, days"**,
    >* **"Order cycle months"** as **"Order cycle, months"**,
    >*  "Min lot",
    >*  **"Safety stock periods"** as **"Safety stock periods**",
    >*  **"Safety stock"** as **"Safety stock"**,
    >*  "Marca ABC",
    >*  "SKU ABC",
    >*  "Meses en OC"

* Schema para orderingPlan:



## Script
El script se compone de 9 secciones:
* Mapping:Estandarización y creación de relaciones entre columnas
* streamline
* streamlineCrossTables
* materials
* materialsCrossTables
* stockout
* cumplimiento
* cumplimientoCrossTables
* % Avance

## Fórmulas
***

