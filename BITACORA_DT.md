# Bitácora — parte Decision Transformer

Aporte a la bitácora del grupo.

## 1. Contribución

| Integrante | Aporte |
|---|---|
| Flavia Quiroga | DT: implementación (tokens de retorno, estado y acción, máscara causal, predicción de a_t desde el token del estado), prueba de que el objetivo no se filtra al contexto, entrenamiento con 3 semillas, elección del retorno pedido en validación, diagnóstico de qué aprendió el modelo, condicionamiento por retorno agregado y por grupo (`decision_transformer.ipynb`) |

## 2. Decisiones verificadas

| # | Qué decidimos | Por qué | Cómo lo chequeamos |
|---|---|---|---|
| 1 | Usar los mismos episodios y la misma división train/validación que IQL | Para que DT e IQL se puedan comparar | Salen los mismos números: 73.827 episodios de train y 8.275 de validación |
| 2 | Representar cada paso con tres tokens: retorno que falta (R̂), estado y acción | Es el esquema del Decision Transformer: el modelo recibe "cuánto falta conseguir" y elige la película | Revisamos el orden de los tokens en el código: R̂₀, s₀, a₀, R̂₁, s₁, a₁, … |
| 3 | Que el estado sea el grupo (o "desconocido") y la nota de la película anterior | Es lo que el sistema sabe al recomendar. La nota de la película actual todavía no se conoce | La nota se corre un paso: en el paso t sólo entra la nota del paso t − 1 |
| 4 | Predecir la película del paso t desde el token del estado del paso t, con máscara causal | Si la película a predecir estuviera en lo que el modelo ve, copiaría la respuesta | Prueba sin fuga: cambiamos la película del paso 7 y las siguientes, y la predicción del paso 7 no cambió (`True`) |
| 5 | No usar relleno (padding) | Todos los episodios tienen exactamente 20 pasos. Al recomendar se pasan sólo los pasos ya vistos | Revisamos los tamaños de los lotes y de las secuencias en la evaluación |
| 6 | No dejar que el modelo recomiende películas ya mostradas | El protocolo no permite repetir | En el entrenamiento se anulan esas opciones en la pérdida, y en la evaluación las descarta el protocolo |
| 7 | Dividir el retorno por 100 antes de dárselo al modelo | Los retornos van de 26 a 97: así quedan en una escala cómoda para la red | — |
| 8 | En el 30 % de los episodios de entrenamiento, ocultar el grupo | Si no, el modelo nunca aprende qué hacer cuando no sabe el grupo | Igual que en IQL. Medimos la pérdida de validación con el grupo visible (6,588) y oculto (6,598) |
| 9 | Elegir la época por la pérdida de validación, guardar ese modelo y las curvas completas | Para no quedarnos con un modelo sobreajustado y poder reproducirlo | Se guardan `mejor.pt`, `curvas.csv` y `config.json` por semilla. Mejor época: 15, 14 y 14 |
| 10 | No juzgar el modelo por la pérdida | Con logs al azar, la pérdida casi no puede bajar de log(752) = 6,623: la película mostrada no depende del retorno. Una pérdida baja no prueba que recomiende bien | La pérdida quedó en 6,586. Las conclusiones salen de la evaluación con el protocolo |
| 11 | Elegir el retorno pedido (100) mirando los resultados en validación | La consigna lo pide, y test queda reservado para el final | Barrido en validación: el resultado normalizado sube de −0,50 (pidiendo 46) a ≈ 0,56 (pidiendo 100 o 110) |
| 12 | Verificar qué aprendió el modelo antes de seguir | Al principio pensamos que recomendaba las películas más frecuentes | Medimos la correlación de sus puntajes en el paso 0: con la frecuencia de cada película ≈ 0, con la nota media del grupo entre 0,49 y 0,90. La hipótesis de la frecuencia quedó descartada: aprendió qué le gusta a cada grupo |
| 13 | Proteger las celdas de entrenamiento con banderas (`ENTRENAR = False`) | Un "Run All" accidental reentrenó el modelo a medias y lo sobrescribió: el barrido dio ≈ 0 | Reentrenamos la semilla 0 y desde entonces esas celdas sólo leen lo guardado |
| 14 | Entrenar con 3 semillas | Para saber cuánto cambia el resultado por azar | Pérdida de validación 6,5863 ± 0,0016. En test, el desvío entre semillas es de 0,003 a 0,007 |
| 15 | Usar la evaluación oficial del protocolo | Es la referencia común: mismos usuarios, mismas sesiones y mismas líneas base | Usamos directamente `protocolo.evaluar.evaluate`, con las semillas de sesión 0, 1 y 2 |
| 16 | No mirar test hasta tener todo decidido | Si elegimos mirando test, el resultado final está inflado | Test se corrió una sola vez, al final, con el retorno pedido ya fijado en 100 |

**Qué encontramos (warm-up 0, salvo donde se indica):**

| | Grupo visible | Grupo oculto |
|---|---:|---:|
| `item_mean` (mismo ranking para todos), test | 0,689 | 0,689 |
| `group_mean` (promedio por grupo), test | 0,742 | 0,689 |
| DT, test (3 semillas) | 0,685 ± 0,004 | 0,646 ± 0,007 |
| DT, test, warm-up 5 (3 semillas) | 0,698 ± 0,003 | 0,675 ± 0,004 |
| IQL π, test | 0,697 | 0,631 |
| DT, validación (3 semillas) | 0,578 ± 0,003 | 0,541 ± 0,003 |
| `item_mean` / `group_mean`, validación | 0,560 / 0,655 | 0,560 / 0,560 |

- **DT frente a las líneas base:** en validación, con el grupo visible, superó a `item_mean` (0,578 frente a 0,560). En test quedó empatado con `item_mean`: la diferencia (−0,004) es del tamaño del desvío entre semillas, así que no es una mejora ni un empeoramiento. En ningún caso alcanza a `group_mean`. Los valores de validación y de test no se comparan entre sí: los usuarios son distintos.
- **DT frente a IQL:** con el grupo visible, IQL π rinde un poco más. Con el grupo oculto, el DT rinde más que IQL π (0,646 frente a 0,631), aunque los dos quedan por debajo de `item_mean`.
- **Warm-up de 5 ítems:** mejora al DT en las dos condiciones, sobre todo con el grupo oculto. Ver cinco notas le da información sobre el usuario.
- **Condicionamiento por retorno (validación):** el retorno obtenido sigue al pedido hasta ≈ 65 y después se estanca en ≈ 81 (grupo visible) y ≈ 80 (oculto). Por grupo pasa lo mismo: sigue lo pedido dentro del rango de retornos que el grupo tiene en entrenamiento y se estanca en su borde superior (≈ 91, 85, 81, 75, 93, 80, 84 y 60 para los grupos 0 a 7). Pedir más de lo que existe en los datos no produce más: el modelo no extrapola.

## 3. Uso de IA

Se utilizó Claude (Anthropic) como asistente para escribir el código de `decision_transformer.ipynb` y confeccionar los esqueletos de los análisis.

Se comprobó:
- que la evaluación usa la función oficial del protocolo y que las líneas base coinciden con la tabla de `PROTOCOLO.md`;
- que la época y el retorno pedido se eligieron sólo con validación;
- con el diagnóstico de correlaciones, qué aprendió el modelo. Una hipótesis inicial sugerida durante el trabajo (que recomendaba por frecuencia) resultó falsa y se descartó con esa medición.

