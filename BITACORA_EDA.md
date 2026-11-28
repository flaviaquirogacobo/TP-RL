# Bitácora de elaboración del EDA de Netflix

Esta bitácora documenta mi trabajo con Codex, el asistente de IA que utilicé para completar la exploración de Netflix en [tp_rl_notebook.ipynb](./tp_rl_notebook.ipynb). Al iniciar la colaboración, la notebook ya cargaba los usuarios, separaba entrenamiento y validación y construía una tabla de interacciones con grupo, posición, ítem y rating. También contenía dos análisis iniciales sobre el rating medio por posición y la relación entre frecuencia y rating medio de cada ítem.

## 1. Distribución de ratings

**Mi aporte.** Definí dos escalas de análisis. Quería conocer la distribución de puntuaciones en todo el conjunto de entrenamiento y examinar si la proporción de ratings bajos o altos cambiaba entre grupos.

**Aporte de Codex.** Generó una tabla con frecuencias absolutas y porcentajes globales, y un gráfico de barras apiladas con los porcentajes calculados dentro de cada grupo. Así, cada barra suma 100 % aunque los grupos aporten diferentes cantidades de valoraciones. Al ejecutar las celdas sobre entrenamiento, comprobó que el rating más frecuente era 4, con 397.640 valoraciones (24,61 %).

## 2. Cantidad de ítems distintos por usuario

**Mi aporte.** Pedí medir cuántas películas distintas había valorado cada usuario. Al revisar el primer histograma, solicité intercambiar los ejes. La versión horizontal seguía siendo ambigua para mí porque una barra reunía varias cantidades de películas. Aclaré la pregunta que quería poder responder al leer el gráfico: «¿Cuántos usuarios valoraron exactamente esta cantidad de ítems distintos?».

**Aporte de Codex.** Contó los identificadores de película distintos por usuario mediante `len(set(u.items))`. La primera versión agrupaba los conteos en 25 intervalos. Tras mi devolución, cambió el gráfico a un intervalo de ancho 1 centrado en cada entero. En la versión final, el eje X indica películas distintas por usuario y el eje Y indica cantidad de usuarios.

**Comprobación.** Codex contrastó la altura de cada barra con el conteo directo de usuarios. Por ejemplo, 79 usuarios valoraron exactamente 25 películas y 80 valoraron exactamente 200. Cada uno de los 14.400 usuarios de entrenamiento aporta una observación.

## 3. Similitud de preferencias entre grupos

**Mi aporte.** Propuse comparar los grupos mediante la correlación entre sus ratings medios por ítem. Después de ver la tabla, agregué un mapa de calor para recorrer los cruces visualmente y fijé el umbral de Pearson en **r ≥ 0,6** para describir las similitudes más notables. La correlación permite identificar si las mismas películas tienden a destacarse en ambos grupos, incluso cuando un grupo puntúa más alto en promedio.

**Aporte de Codex.** Calculó un rating medio por película y grupo, y luego la correlación de Pearson para cada par usando las películas valoradas por ambos. Generó la tabla ordenada, el mapa de calor de 8 × 8 con los coeficientes anotados. 

**Comprobación.** Codex verificó que el mapa coincidiera con la tabla en los 28 pares distintos. Todos compartieron 752 películas y 11 pares alcanzaron el umbral. Los grupos 1 y 3 tuvieron la mayor correlación (0,810). Los grupos 0, 2, 4 y 6 superaron el umbral en sus seis cruces, mientras que el grupo 5 quedó por debajo en todos los suyos.

## 4. Variables, particiones, trayectorias y retorno

**Mi aporte.** Pedí completar «Variables y significado» con una inspección de los ratings, los identificadores, los grupos y las particiones. También pedí explicar cómo pasar de los registros de un usuario a una trayectoria y cómo calcular el retorno acumulado futuro.

**Aporte de Codex.** Consultó el cargador y las funciones de episodios del proyecto. Documentó los campos y su origen, añadió tablas por partición y grupo, y aclaró dos detalles de interpretación. Los identificadores de test se asignan al leer su archivo, de modo que una coincidencia numérica entre archivos no identifica a la misma persona. En test las películas aparecen en orden de catálogo, mientras que en entrenamiento se conserva el orden registrado. [Código de datos y episodios](./tp/protocolo/datos.py)

**Comprobación.** Las tablas dieron 14.400 usuarios de entrenamiento, 1.600 de validación y 1.600 de test. Para ilustrar el retorno, Codex tomó los primeros cinco pasos de un usuario real del archivo de entrenamiento y ejecutó `returns_to_go()`. Los ratings `[4, 3, 4, 3, 5]` produjeron los retornos `[19, 15, 12, 8, 5]`. El ejemplo de cinco pasos permite revisar cada suma a mano. Los episodios del experimento tienen 20 pasos.

## 5. Interpretación discutida a partir del EDA

Al leer el análisis de retornos, pregunté por qué pedir un retorno alto al Decision Transformer podía favorecer recomendaciones asociadas al grupo 4. Codex revisó los episodios de entrenamiento y calculó que ese grupo representaba el 12,4 % del total, pero aportaba 978 de los 1.004 episodios con retorno de al menos 89. La explicación quedó en la conversación como apoyo para interpretar la notebook. Ese conteo mide una asociación en los datos de entrenamiento. Para medir cómo responde el modelo a la consigna de retorno hace falta variar el retorno pedido manteniendo fijo el historial.
