# Estimacion de contagio Covid

El dataset de esta sección contiene datos de los signos vitales tomados a pacientes en un hospital durante una fase critica del Covid19. 

Imagina que formas parte del equipo de ciencia de datos de una red hospitalaria regional en temporada de alta circulación respiratoria. Cada mañana, los servicios de urgencias y triaje reciben decenas de pacientes con síntomas compatibles con infecciones respiratorias agudas —tos, fiebre, malestar general, pérdida del olfato o dificultad para respirar—, pero las pruebas confirmatorias de laboratorio (como PCR o antígeno de alta precisión) tienen capacidad limitada y tiempos de espera que pueden retrasar decisiones clave.

Un diagnóstico oportuno  o una estimación confiable del riesgo ayuda al personal médico a:

* Priorizar el aislamiento de pacientes con alta probabilidad de contagio antes de que compartan espacios de espera.
* Administrar mejor los recursos diagnósticos, destinando las pruebas confirmatorias más rápidas o escasas a los casos más críticos o ambiguos.
* Apoyar el triaje inicial sin sustituir el criterio clínico de los profesionales de la salud.

Tu misión en esta práctica es construir y evaluar un modelo de clasificación binaria mediante Inteligencia Artificial que, a partir de los datos disponibles del paciente al momento de la consulta, estime si el caso corresponde a COVID-19 Positivo (1) o COVID-19 Negativo (0).

## Selección y preparación de variables: 
* De todos los datos disponibles analizar qué atributos aportan señal real y evitar data leakage (filtración de información que no estaría disponible en el momento de la predicción). Tome como criterio que aquellos datos validos deben tener una informacion mutua de mas del 50% con el diagnóstico.

En una primera fase de estimación utilice solo las tres variables sintomatológicas que tienen más relacion con la salida.
Utilice las técnicas: 
* K-Vecinos cercanos
* Perceptron Learning Rule
* SVM

Identifique cual de las técnicas anteriores produce un agente mejor entrenado para estimar el diagnóstico.
> Desarrolle la explicación teórica que justifique por qué se obtiene un mejor resultado que al utilizar las otras técnicas de entrenamiento.

---

* Realice una segunda ronda de entrenamiento utilizando las mismas técnicas pero esta vez incluyendo todas las variables que cumplan con el criterio de más del 50 % de información mutua, determine si los modelos mejoran o empeoran y explique por qué.

## Formato de entrega 

Portada / Encabezado

1. Introducción y contexto del problema: Situación de clasificación de COVID-19 Positivo y objetivo de la práctica.
2. Metodología y selección de variables: Preparación de datos, criterio de información mutua (criterio del 50 %) y configuración de las rondas de entrenamiento.
3. Resultados experimentales: Comparativa de resultados y gráficos entre rondas, indicando claramente si los modelos mejoran o empeoran.
4. Análisis teórico y discusión: Justificación teórica del comportamiento observado, por que en ciertos modelos la estimación mejora o empeora y limitaciones de cada técnica.
5. Conclusiones: Síntesis de hallazgos.
