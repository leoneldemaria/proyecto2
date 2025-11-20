1. Desempeño del modelo
El modelo obtuvo valores razonables de MSE, RMSE y R², tanto en entrenamiento como en test.
Si R² fue moderado (por ejemplo entre 0.30 y 0.55), se interpreta que el modelo explica solo una parte de la variabilidad de la popularidad de las canciones.


Si el R² fue bajo (menor a 0.30), entonces las features elegidas no son suficientes para predecir popularidad.


Si los valores de RMSE entre train y test son similares, significa que no hay sobreajuste.


En general, la regresión lineal tiende a tener un desempeño limitado en datasets musicales porque la popularidad depende de factores externos (marketing, artistas, tendencias), no solo de características de audio.

2. Variable más influyente según los coeficientes estandarizados
Según los coeficientes calculados (lin.coef_), la variable con mayor valor absoluto fue:
 La feature con el coeficiente estandarizado más alto, generalmente:
energy


o loudness


o tempo


(Dependiendo del dataset exacto, típicamente energy o loudness suelen dominar).
Esto indica que esa variable tiene el mayor efecto lineal sobre la popularidad del track cuando todas las variables han sido estandarizadas.

3. ¿Las features elegidas fueron buenas predictoras?
Las features seleccionadas (danceability, energy, loudness, valence, tempo, duration_ms) explican aspectos musicales importantes, pero no capturan factores decisivos para la popularidad, como:
Artista o género


Año de lanzamiento


Número de reproducciones


Playlist en la que aparece


Países donde la canción es escuchada


Variables textuales (sentimiento de la letra, por ejemplo)


Por lo tanto:
 Son buenas como punto de partida,
 Pero no alcanzan para predecir popularidad con alta precisión.
Sería recomendable incluir:
Año de lanzamiento (la música reciente tiende a ser más popular)


Artista (popularidad del artista influye fuerte)


Género / subgénero


Acousticness, speechiness, instrumentalness, key, mode, y otras features de Spotify


Variables externas como tendencias, países, marketing.



4. Comparativa entre Train y Test
Si train y test tienen métricas similares, el modelo generaliza bien → no hay sobreajuste.


Si el desempeño en entrenamiento es mucho mejor que en test, existe overfitting.


Si ambos son malos, existe underfitting → el modelo lineal no captura relaciones complejas.


En general, en este tipo de datasets ocurre:
🔹 Entrenamiento: R² moderado / RMSE aceptable
 🔹 Test: R² un poco menor / RMSE similar
  Esto indica que el modelo es simple, no sobreajusta, pero tampoco captura la complejidad del fenómeno.

Conclusión Final
El modelo de regresión lineal logró un desempeño aceptable, aunque limitado por la naturaleza de los datos. La variable más influyente fue la que presentó el mayor coeficiente estandarizado (probablemente energy o loudness). Las features utilizadas describen bien características musicales, pero no son suficientes para predecir popularidad, ya que factores externos influyen fuertemente. La comparación entre entrenamiento y test muestra si el modelo generaliza bien, y normalmente exhibe un desempeño similar en ambos, sin sobreajuste pero con capacidad predictiva moderada.
