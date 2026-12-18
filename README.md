# Análisis de ventas de videojuegos

Análisis de patrones de ventas de juegos en Norteamerica, Europa y Japón, con pruebas estadísticas para evaluar diferencias de percepción entre géneros y plataformas.

## Objetivo general

Analizar los patrones de consumo de videojuegos y su relación con las calificaciones de los usuarios, con el fin de identificar los factores que inciden en el éxito de un juego.

## Objetivos específicos

- Identificar cómo el género y la plataforma inciden en las calificaciones promedio de los usuarios.
- Determinar qué hace exitoso a un videojuego.
- Analizar patrones regionales de consumo.
- Evaluar si existen diferencias significativas de percepción entre plataformas y géneros.

## Dataset y metodología

El dataset fue proporcionado por la plataforma educativa TripleTen. Contiene registros de ventas de videojuegos con columnas como nombre del juego, plataforma, género, región, ventas clasificadas por región, calificaciones de usuarios y críticos, año de lanzamiento, etc.

La metodología a través de la cual se abordó el proyecto se basó en realizar un preprocesamiento de los datos, análisis exploratorio, análisis de datos, pruebas de hipótesis y conclusiones finales.

## Insights clave

- Las 5 plataformas líderes en ventas (2012-2016) son: PS4, PS3, X360, 3DS, XOne, con más de 150 millones de dólares vendidos.
- Las reseñas de profesionales influyen más en los consumidores que las reseñas de usuarios/jugadores. Sin embargo, esto no implica causalidad; de modo que, no hay una garantía de que todos los juegos de PS4 bien calificados por profesionales vayan a tener ventas altas.
- Los géneros más rentables son: Action, Shooter, Role-Playing y Sports. Los menos rentables son: Adventure, Strategy y Puzzle.
- Se debe resaltar que PS3 y PS4 son plataformas bien posicionadas en las 3 regiones analizadas (Norteamerica, Europa y Japón).

## Algunas conclusiones de negocio

- Los menores de 17 años son los usuarios que más consumen Action y Shooter en Norteamérica y Europa. Esto ayuda a los mercaderistas a saber hacía qué público enfocar sus campañas y qué géneros impulsar más, así como a los desarrolladores a crear juegos destinados a este tipo de consumidores.
- Los juegos Grand Theft Auto V y Call of Duty, pertenecientes a los géneros Action y Shooter son los más consumidos. Lo que indica que los géneros con mayores ventas suelen coincidir con los más populares globalmente, reflejando tendencias del mercado y preferencias del consumidor.
- Las plataformas no son siempre determinantes para que el usuario consuma videojuegos. La elección puede estar influenciada por la accesibilidad, calidad del juego, etc.

## Herramientas usadas

Python:
- Pandas
- Numpy
- Scipy
- Matplotlib
- Seaborn
