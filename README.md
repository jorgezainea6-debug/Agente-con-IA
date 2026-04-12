# Agente SQL para Análisis de Videojuegos

Este taller implementa un agente de inteligencia artificial capaz de interpretar preguntas en lenguaje natural y traducirlas automáticamente a consultas SQL sobre bases de datos de videojuegos.

El agente realiza las siguientes tareas:
- Genera consultas SQL de forma automática
- Ejecuta las consultas en SQLite
- Analiza los resultados obtenidos
- Devuelve respuestas interpretadas en lenguaje natural

---

## Descripción general

El objetivo del agente es permitir la exploración de datos sin necesidad de escribir SQL manualmente. A partir de una pregunta, el sistema identifica la intención, construye la consulta adecuada y presenta los resultados de forma comprensible.

---

## Ejemplos de uso

A continuación se muestran los tres ejemplos de preguntas con el agente junto con un breve análisis de cada consulta.

---

### Ejemplo 1: Comparación entre tablas

Consulta:

```
Compara el total de juegos entre ambas tablas
```

SQL generado:

```sql
SELECT 'vdgames' AS tabla, COUNT(*) AS total FROM vdgames UNION ALL SELECT 'games1', COUNT(*) FROM games1;
```

Análisis:

Esta consulta compara la cantidad total de registros en dos tablas distintas. Se usa `UNION ALL` ya que permite combinar los resultados en una sola salida para facilitar la comparación directa entre ambas fuentes de datos.

Resultado interpretado:

- vdgames: 20,580 juegos  
- games1: 16,598 juegos  

Conclusión:

La tabla `vdgames` contiene aproximadamente 4,000 juegos más que la tabla `games1`, siendo la más grande en términos de registros.

---

### Ejemplo 2: Top juegos por ventas

Consulta:

```
¿Cuáles son los 5 juegos con más ventas globales?
```

SQL generado:

```sql
SELECT NAME, PLATFORM, GLOBAL_SALES FROM games1 ORDER BY GLOBAL_SALES DESC LIMIT 5;
```

Análisis:

La consulta ordena los juegos según sus ventas globales de forma descendente y selecciona los primeros cinco resultados. Esto permite identificar los títulos con mayor éxito comercial dentro del dataset.

Resultado interpretado:

- Wii Sports — 82.74 millones  
- Super Mario Bros. — 40.24 millones  
- Mario Kart Wii — 35.82 millones  
- Wii Sports Resort — 33.00 millones  
- Pokémon Red/Pokémon Blue — 31.37 millones  

Conclusión:

Estos títulos representan los juegos con mayor impacto comercial a nivel global según los datos disponibles.

---

### Ejemplo 3: Distribución por género

Consulta:

```
¿Qué géneros existen y cuántos juegos tiene cada uno?
```

SQL generado:

```sql
SELECT GENRE, COUNT(*) AS total FROM games1 GROUP BY GENRE ORDER BY total DESC;
```

Análisis:

La consulta agrupa los registros por género y cuenta la cantidad de juegos en cada categoría. Luego ordena los resultados de mayor a menor para identificar cuáles son los géneros más representados.

Resultado interpretado:

- Acción: 3316  
- Deportes: 2346  
- Misceláneos: 1739  
- Rol: 1488  
- Disparos: 1310  
- Aventuras: 1286  
- Carreras: 1249  
- Plataformas: 886  
- Simulación: 867  
- Lucha: 848  
- Estrategia: 681  
- Rompecabezas: 582  

Conclusión:

El género Acción es el más frecuente en la base de datos, mientras que Rompecabezas es el menos representado.

---

## Flujo del agente

1. El usuario realiza una pregunta en lenguaje natural  
2. El agente interpreta la intención de la consulta  
3. Se genera una consulta SQL automáticamente  
4. La consulta se ejecuta en SQLite  
5. Se analizan los resultados obtenidos  
6. Se devuelve una respuesta explicativa al usuario  

---

## Notas

- El agente trabaja sobre bases de datos estructuradas en SQLite  
- Las tablas utilizadas en los ejemplos son `vdgames` y `games1`  
- Link de la bases de datos: https://www.kaggle.com/datasets/zahidmughal2343/video-games-sale?resource=download
- Link de la base de datos: https://www.kaggle.com/datasets/shivamvadalia27/video-games/data

---
