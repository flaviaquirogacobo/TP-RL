# Bitácora — parte IQL

Aporte a la bitácora del grupo. Todo el detalle está en `iql.ipynb`.

## 1. Contribución

| Integrante | Aporte |
|---|---|
| Verónica Aráoz | IQL: implementación (V por expectil, Q por TD, π por AWR, red objetivo), selección de τ, β y γ en validación, entrenamiento con 3 semillas, evaluación en test frente a las líneas base, comparaciones γ = 0 / γ > 0 y π / máximo de Q, diagnóstico con grupo oculto, IQL con logs `mixto` (`iql.ipynb`) |

## 2. Decisiones verificadas

| # | Qué decidimos | Por qué | Cómo lo chequeamos |
|---|---|---|---|
| 1 | Usar los mismos episodios y la misma división train/validación que el DT | Para que IQL y DT se puedan comparar | Corrimos el mismo código y salen los mismos números: 73.827 episodios de train y 8.275 de validación |
| 2 | Que el estado sea el grupo, lo que ya se mostró con sus notas y el número de paso | Es lo que el sistema sabe al recomendar. La nota del paso actual no entra porque todavía no se conoce | Revisamos que la recomendación del paso t sólo use datos anteriores a t |
| 3 | Calcular V con expectil | Es lo que propone IQL para estimar un valor "optimista" sin salirse de los datos | Probamos con el ejemplo de la guía (valores 1, 2, 3 y 10): con τ = 0,5 da 4 y con τ = 0,9 da 8, como dice la guía |
| 4 | Entrenar V, Q y π por separado | Si una pérdida modifica la red de otra, el método no funciona como debe | Hicimos una prueba que confirma que cada pérdida sólo cambia su propia red |
| 5 | Tratar el paso 20 como final | Después del último paso no hay más recompensas | Con γ = 0 comprobamos que Q aprende exactamente la nota recibida |
| 6 | Usar una copia de Q que se actualiza despacio (red objetivo) | Sin ella el entrenamiento se vuelve inestable | Está en el código de entrenamiento |
| 7 | Pasar las notas de 1–5 a la escala −1 a 1 | No cambia cuál película es mejor, pero deja los valores en una escala más cómoda | — |
| 8 | En el 30 % de los episodios de entrenamiento, ocultar el grupo | Si no, el modelo nunca aprende qué hacer cuando no sabe el grupo | Igual que en el DT |
| 9 | Elegir τ, β y γ mirando los resultados en validación, no las pérdidas | La consigna lo pide, y además las pérdidas de IQL pueden subir aunque el modelo mejore | Probamos 8 combinaciones. Ganó γ = 0,9, τ = 0,7, β = 10, aunque las diferencias entre todas fueron muy chicas (menos de 0,005) |
| 10 | No mirar test hasta tener todo decidido | Si elegimos mirando test, el resultado final está inflado | Test se corrió una sola vez, al final |
| 11 | Entrenar cada modelo con 3 semillas | Para saber cuánto cambia el resultado por azar | Reportamos el promedio y cuánto varía entre semillas |
| 12 | Evaluar de a muchos usuarios a la vez para que sea más rápido | La evaluación oficial va de a uno y tardaba demasiado | Comparamos con la evaluación oficial y da exactamente lo mismo |
| 13 | Usar las líneas base del protocolo | Son la referencia común para todos los grupos | Nuestros valores coinciden con la tabla oficial (`item_mean` 0,689; `group_mean` 0,742) |
| 14 | Con los logs `mixto`, no cambiar ningún hiperparámetro | Lo pide la consigna, para que la única diferencia sean los datos | Usamos los mismos τ, β y γ |

**Qué encontramos:**

| | Grupo visible | Grupo oculto |
|---|---:|---:|
| `item_mean` (mismo ranking para todos) | 0,689 | 0,689 |
| `group_mean` (promedio por grupo) | 0,742 | 0,689 |
| IQL π | 0,697 | 0,631 |
| IQL eligiendo el máximo de Q (γ = 0) | 0,719 | 0,637 |
| IQL π entrenado con logs `mixto` | 0,737 | 0,679 |
| Sistema anterior que generó los logs `mixto` | 0,593 | 0,542 |

- **γ = 0 frente a γ = 0,9:** γ = 0 anduvo igual o mejor. En este dataset la nota no depende de lo que se mostró antes, así que mirar hacia adelante no aporta.
- **π frente al máximo de Q:** con los logs originales, que son al azar, elegir el máximo de Q funciona mejor que π. Con los logs `mixto` pasa al revés: el máximo de Q empeora y π mejora. Es justamente el problema que IQL busca evitar.
- **Con grupo oculto, IQL rinde peor que `item_mean`:** en cuanto ve la primera nota, cambia demasiado sus recomendaciones.

## 3. Uso de IA

Se utilizó Claude (Anthropic) como asistente para escribir el código de IQL, ejecutar los entrenamientos y redactar las explicaciones de `iql.ipynb`.

Se comprobó:
- con las verificaciones del notebook (§3 y §4): expectil frente al ejemplo de la guía, separación de gradientes, paso terminal y equivalencia de la evaluación por lotes con la evaluación oficial;
- que las líneas base coinciden con la tabla de `PROTOCOLO.md`;
- que la selección de hiperparámetros usó sólo validación.
