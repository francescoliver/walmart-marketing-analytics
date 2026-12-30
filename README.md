# Priorización de una campaña Walmart

**Propensión de compra y estimación de gasto para una campaña de email**  
Caso académico · Python, pandas, scikit-learn y Power BI

Con presupuesto para contactar solo al 10 % de la base, el objetivo era ordenar a los clientes según su probabilidad de compra y estimar cuánto podrían gastar quienes compraran. El análisis compara el ranking con la tasa de compra observada en la muestra completa de prueba.

[Ver la ficha en el portfolio](https://francescoliver.github.io/walmart.html) · [Ampliar el dashboard](archivos/dashboard-walmart.png)

## Resultados en 14.000 clientes de prueba

| Indicador | Resultado | Lectura |
| :--- | ---: | :--- |
| Clientes priorizados | **1.400** | El 10 % de la muestra de prueba. |
| Compradores observados entre los priorizados | **552** | El 26,5 % de los 2.084 compradores de la muestra. |
| Tasa de compra del grupo priorizado | **39,4 %** | La tasa de compra general fue del 14,9 %. |
| Concentración de compradores | **2,65×** | Tasa de compra del grupo priorizado dividida por la tasa general. |
| MAE del gasto medio estimado | **14,41 USD** | Error absoluto medio en compradores reales de prueba con gasto registrado. |

## Dashboard de Power BI

[![Vista de Power BI con indicadores de campaña, propensión de compra y gasto estimado](archivos/dashboard-walmart.png)](archivos/dashboard-walmart.png)

## Qué cambia al ampliar la campaña

| Cobertura de la base | Clientes a contactar | Compradores observados en la selección | Porcentaje de todos los compradores |
| ---: | ---: | ---: | ---: |
| 10 % | 1.400 | 552 | 26,5 % |
| 20 % | 2.800 | 899 | 43,1 % |
| 30 % | 4.200 | 1.177 | 56,5 % |

Pasar del 10 % al 20 % suma 1.400 contactos y alcanza a 347 compradores observados adicionales. Esa diferencia permite valorar cuánto ampliar la cobertura según el coste de contacto. Para estimar las ventas que realmente genera la campaña haría falta comparar con un grupo de control.

## Cómo se construyó

1. **Clasificación.** Usé todos los registros elegibles, compradores y no compradores. Separé un 20 % para prueba con estratificación y ajusté el escalado con el grupo de entrenamiento. Excluí el gasto observado de las variables de entrada y entrené la regresión logística con la distribución original de clases.
2. **Priorización.** Ordené el conjunto de prueba por probabilidad de compra y medí cuántos compradores reales aparecían en los primeros puestos al variar el presupuesto de contacto.
3. **Regresión de gasto.** Entrené y evalué una regresión lineal solo con compradores reales con gasto registrado, dentro de sus respectivos grupos de entrenamiento y prueba. La predicción estima el gasto medio condicionado a que haya compra.
4. **Power BI.** Pasé las puntuaciones y los resultados observados al informe y construí medidas DAX para la cobertura, la concentración de compradores y el error de gasto.

## Archivos del proyecto

| Archivo | Qué contiene |
| :--- | :--- |
| [Dashboard de campaña](archivos/dashboard-walmart.png) | Vista del informe original de Power BI. |
| [Curva de captación (CSV)](archivos/captacion-walmart.csv) | Clientes y compradores observados para distintos niveles de cobertura. |
| [Medidas DAX](archivos/medidas-walmart.dax) | Cálculos de alcance, tasa de compra, captación y gasto. |
