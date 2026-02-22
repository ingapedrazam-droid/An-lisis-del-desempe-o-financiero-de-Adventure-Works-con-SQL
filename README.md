# ANÁLISIS DE DESEMPEÑO FINANCIERO CON SQL
El objetivo de este proyecto fue preparar un análisis que muestra prioridades de mercado, optimización de presupuesto y rentabilidad, entendiendo en que mercados se generan más ingresos y rentabilidad para decidir en base a los datos donde invertir el presupuesto de marketing.
# Herramientas del proyecto
SQL, Limpieza de Datos, Análisis de Datos, Visualización de Datos

# Preguntas a resolver
- ¿En qué mercados se generan más ingresos y rentabilidad para decidir dónde invertir el presupuesto?
- ¿Cuánto estamos ganando por país?
- ¿Qué tan rentable es cada mercado considerando los gastos de marketing?

# Metodologia
- Exploración inicial: exploración de los datasets a utilizar, identificación de columnas clave.
- Unificación de la información: Navegar un esquema relacional y escribir JOINs para combinar tablas.
- Limpieza de datos: Extraer, filtrar y limpiar datos con SQL (manejo de NULLs, casting de tipos, estandarización de categorías).
- Calculo de indicadores financieros clave: ingresos, costos, beneficio bruto, margen y ROI.
- Validación y control de calidad (QA): comprobaciones de totales y márgenes.
- Informe ejecutivo: metodologia usada contexto → Hallazgo → Implicación (C→F→I).

# Conclusiones
- Se trabajo con 5 tablas diferentes para resumir la información de la tabla final, se busco calcular por pais el ingreso y costo total de cada uno al igual que la inversion total de marketing, para luego calcular los KPIS financieros.
- El pais mas rentable como se puede ver en la tabla es Estados Unidos con un Beneficio Bruto de $1.454.468, mientras que Canada tiene el Beneficio Bruto más bajo $317.879, pese a que los dos tienen un costo de inversión en camapañas de marketing muy similar.
- Australia mostro la eficiencia de ventas (Margen_pct) más baja 41.75% en comparación con otros paises, mientras que Canada mostro el porcentaje más alto 44.76% siendo el país con mayor porcentaje de ganancia bruta.
- Estados Unidos muestra un ROI de 75.75%, lo cual indica un excelente retorno sobre campañas de marketing, con una inversión no mayor a la de otros paises, Canada por su parte con una inversión en campañas muy similar a la de USA no muestra un buen ROI 17.43, y pasies como Reino Unido y Alemania que tuvieron inversiones más altas en campañas que los dos antes mencionados, presentan un ROI igualmente bajo 22.05% y 20.31% respectivamente.

# Recomendaciones
- Los costos de Estados Unidos y Canada superan la mitad de sus ingresos, sería importante analizar los costos de operación en estos paises con el fin de minimizarlos y obtener una mejor ganancia sin afectar los procesos o la calidad.
- En paises como Reino Unido, Alemania y Francia se hace una inversión importante en campañas de marketing superando los $2.200.000 c/u, pero obteniendo un retorno sobre campañas relativamente bajo entre 22.05% y 17.96% en comparación a USA que tienen menor inversión y mayor retorno, se aconseja analizar el tipo de campañas que se estan implementando allí con el fin de hacer una inversión más inteligente que permita aumentar el ROI.

# Diccionario de datos
TABLAS: 
- ventas_2017
- productos
- productos_categorias
- territorios
- campanas
  
CLAVES DE UNIÓN: 
- ClaveProducto
- ClaveTerritorio
- IDCampana

NUEVAS COLUMNAS: 
- Ingreso_total → precio de cada producto × cantidad pedida.
- Costo_total → costo de cada producto × cantidad pedida.
- Beneficio Bruto → ganancia antes de marketing
- Margen % → eficiencia de ventas
- ROI % → retorno sobre campañas 
