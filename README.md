# Trabajo Práctico 3 - Simulación Basada en Agentes

Este repositorio contiene los ejercicios realizados para la práctica de Simulación Basada en Agentes (ABS), utilizando NetLogo y Python.

La idea de esta práctica es observar cómo, a partir de reglas simples, los agentes pueden generar diferentes comportamientos colectivos dentro de una simulación.

## Ejercicios

1. **Modelo de Schelling:** simulación de la segregación espacial entre dos grupos de agentes.
2. **Flujo de tráfico:** simulación del movimiento de vehículos y la formación de atascos.
3. **Incendio forestal:** propagación del fuego en un bosque según la probabilidad de propagación.
4. **Hormigas:** búsqueda de alimento mediante rastros de feromonas.
5. **Innovación tecnológica:** simulación de cómo las personas adoptan una nueva tecnología mediante la influencia social y la publicidad.
6. **Pesca sostenible:** simulación de la explotación de recursos naturales y su regeneración.
7. **Modelo Boids:** simulación del movimiento de bandadas mediante separación, alineación y cohesión.

## Herramientas utilizadas

- NetLogo
- BehaviorSpace
- Python
- Pandas
- Matplotlib

## Cómo ejecutar los ejercicios

1. Descargar o clonar el repositorio.
2. Abrir el archivo `.nlogo` del ejercicio que se desea probar.
3. Ajustar los parámetros de la simulación.
4. Presionar `setup` y después `go`.
5. Observar el comportamiento de los agentes y los resultados en los gráficos.

## Análisis de resultados

Para los ejercicios que requieren un análisis estadístico se utiliza BehaviorSpace, realizando 30 réplicas por cada configuración de parámetros.

Los resultados se exportan en archivos CSV y se analizan con Python para obtener promedios, desviaciones estándar y gráficas comparativas.

Para ejecutar los scripts de Python se necesitan las siguientes librerías:

```bash
pip install pandas matplotlib
```

Luego, desde la carpeta del ejercicio correspondiente:

```bash
python analisis.py
```

## Archivos del repositorio

- `.nlogo`: modelos y simulaciones.
- `.csv`: resultados de los experimentos.
- `.py`: procesamiento de datos y generación de gráficas.

## Conclusión

Con esta práctica se pudo comprender cómo las decisiones individuales de los agentes pueden generar comportamientos colectivos sin necesidad de un control centralizado.

También se pudo observar cómo la modificación de distintos parámetros afecta los resultados de cada simulación.

---

Universidad Católica Boliviana "San Pablo"

Ingeniería de Sistemas - 2026
