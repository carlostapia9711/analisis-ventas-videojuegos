# Análisis de ventas de videojuegos

Análisis del mercado de videojuegos hasta 2016 para decidir en qué plataformas, géneros y regiones conviene enfocar las campañas de 2017.

## Qué hice

- **Limpieza y preparación:** nombres de columnas, tipos de datos, `tbd` tratado como valor ausente y una columna de ventas globales.
- **Tendencias:** juegos lanzados por año, ventas por plataforma y ciclo de vida de las consolas, para definir un periodo reciente y representativo (2013 en adelante).
- **Ventas por plataforma:** plataformas líderes, en crecimiento y en caída, con diagramas de caja en escala normal y logarítmica.
- **Reseñas y ventas:** relación de la calificación de críticos y usuarios con las ventas.
- **Perfil por región (NA, UE, JP):** plataformas, géneros y clasificación ESRB que más venden en cada mercado.
- **Pruebas de hipótesis (t de Welch, alfa 0.05):** la calificación de usuarios de Xbox One y PC no es significativamente distinta; la de Acción y Deportes sí lo es.

## Conclusión

Las ventas se concentran en pocos títulos y pocas plataformas, y cada región compra distinto, así que las campañas deberían planearse por mercado y no con un promedio global.

## Cómo correrlo

```bash
pip install -r requirements.txt
jupyter notebook analisis_ventas_videojuegos.ipynb
```

Datos: `data/games.csv`. Proyecto del bootcamp de análisis de datos de TripleTen.
