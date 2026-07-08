# Práctica: Detección de accesos maliciosos en logs de NGINX

Libreta de práctica para los estudiantes del curso CIB-209 Tópicos Especiales de Seguridad de los Datos y Sistemas.

## Objetivo

Aprender a detectar accesos maliciosos en los registros de un API de login, entrenando un detector solo con el comportamiento normal de una semana y usándolo después para señalar las conexiones sospechosas de un día real que contiene ataques. Al terminar se va a poder pasar de un log crudo a un perfil por dirección IP, entrenar un detector de anomalías y evaluar su desempeño con la matriz de confusión.

## Contexto

En seguridad es imposible revisar a mano el enorme volumen de accesos que recibe un servicio. Una estrategia común es aprender cómo se ve la normalidad y dejar que un modelo marque lo que se aparta de ese patrón. En este ejercicio no se generan datos, los archivos ya están listos. Un archivo describe una semana de accesos normales y otro contiene un día con tráfico normal y varios ataques mezclados. El detector aprende solo de la normalidad y luego pone a prueba lo aprendido sobre el día de evaluación.

## Archivos del ejercicio

- access_semana_entrenamiento.log, una semana completa de accesos normales al API de login. Describe cómo se comporta la gente normal.
- access_dia_evaluacion.log, un solo día de accesos que mezcla tráfico normal con varios ataques.
- etiquetas_dia_evaluacion.csv, la respuesta verdadera de ese día. Se usa solo al final para calificar al detector.

## Cómo ejecutar en Binder

1. Abrir el repositorio en Binder con el botón de abajo:

[![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/wrodriguez-cenfotec/deteccion_logs_nginx/HEAD?urlpath=%2Fdoc%2Ftree%2Fdeteccion_logs_nginx.ipynb)

2. La primera carga tarda unos minutos mientras se construye el entorno. Tener paciencia.
3. Ejecutar las celdas en orden, de arriba hacia abajo.
4. La sesión de Binder es temporal. Antes de cerrar, descargar la libreta o guardar capturas de los resultados.

## Qué hace la libreta

- Carga la semana normal y muestra con gráficos a qué horas entra la gente y qué resultado tienen sus intentos de login.
- Convierte los registros crudos en el perfil de cada IP, el total de intentos, el pico de peticiones por minuto, el porcentaje de fallos, la fracción de actividad de madrugada y si usó una herramienta sospechosa.
- Entrena un detector con la normalidad de la semana, sin mostrarle ni un ataque.
- Abre el día de evaluación, marca las conexiones anómalas y las resalta en un mapa de puntos y en una línea de tiempo.
- Califica el resultado con la matriz de confusión y las métricas de precisión, recall y exactitud.

## Qué vas a analizar

Corré las celdas en orden y respondé estas preguntas con lo que observes en los gráficos y las métricas.

1. Según los gráficos del primer paso, cómo se ve la normalidad. En qué horas se concentra la actividad y qué código de estado predomina.
2. En el mapa de puntos, qué valores de pico por minuto y de porcentaje de fallos tienen las IPs marcadas como maliciosas. Qué las hace verse distintas de lo normal.
3. Cuántos ataques detectó el modelo y cuántos se le escaparon. El recall fue alto o bajo, y por qué importa eso en seguridad.
4. El detector marcó como maliciosas algunas IPs que en realidad eran normales. Quiénes son esos falsos positivos y por qué su comportamiento se parece al de un