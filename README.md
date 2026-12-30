# Priorización de una campaña Walmart

[Ver ficha en el portfolio](https://francescoliver.github.io/walmart.html)

Ranking de clientes por propensión de compra y estimación de gasto para decidir a quién contactar con un presupuesto limitado.

## Pregunta de negocio

¿Cómo elegir al 10 % de clientes que conviene contactar primero?

El ejercicio usa una muestra de prueba de 14.000 clientes. Separé la probabilidad de compra del gasto esperado si el cliente compra.

## Método

1. Comparar regresión logística y XGBoost por propensión y captación en los primeros puestos.
2. Ordenar el conjunto de prueba y seleccionar los 1.400 clientes con mayor propensión.
3. Representar el alcance, el gasto estimado y la concentración de compradores en Power BI.

## Visualización

![Vista agregada del informe original de Power BI](archivos/dashboard-walmart.png)

## Resultados

La regresión logística identificó 552 compradores en el grupo de 1.400. La tasa observada fue del 39,4 % frente al 14,9 % general.

## Aplicación y alcance

El ranking ayuda a asignar un presupuesto de contactos. Para medir ventas adicionales atribuibles a la campaña, compararía la oferta con un grupo de control.

## Archivos

- [Curva de captación](archivos/captacion-walmart.csv)
- [Medidas DAX](archivos/medidas-walmart.dax)
