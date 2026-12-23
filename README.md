# Perceptrón IBM 704 — simulador

Aplicación web interactiva para entender el perceptrón de Frank Rosenblatt tal como se simuló en un IBM 704 en 1957-58, y qué son las capas de una red neuronal.

## Qué incluye

- **Simulador entrenable paso a paso**: una sola neurona que aprende de sus errores, con cinco ejercicios (dos grupos, AND, OR, XOR y círculo), frontera dibujada en directo, cálculo de cada ejemplo y corrección de pesos desglosada número a número. El plano lleva ejes cartesianos con referencias cada 0,1 en x₁ y x₂, zoom con la rueda del ratón centrado en el cursor, desplazamiento arrastrando y botón para restablecer la vista. Debajo, una vista tridimensional sincronizada muestra la lámina z sobre el plano x₁–x₂, su corte con z = 0 y la proyección naranja/azul sobre la base, girando con el ratón y moviéndose con cada ejemplo.
- **El decálogo**: las dos fórmulas siempre a la vista — la de la neurona, z = w₁x₁ + w₂x₂ + b (respuesta 1 si z > 0), y la de corrección, w ← w + η·(y−ŷ)·x.
- **Explorador de capas**: de 0 a 3 capas ocultas, ancho variable, y qué papel hace cada capa.
- **Laboratorio XOR**: una capa contra una capa oculta de dos neuronas, con geometría y tabla de verdad.
- **El diseño original S–A–R** y por qué era «de una sola capa» pese a tener tres grupos de unidades.
- Historia breve 1943–1986 y tres preguntas de comprobación.

Es una reconstrucción simplificada con fines educativos, no el código original de Rosenblatt.

## Uso

Es una página estática: abre `index.html` en el navegador o despliégala en cualquier alojamiento estático (Vercel, GitHub Pages, Netlify).

También está en https://jpecina.duckdns.org/perceptron/
