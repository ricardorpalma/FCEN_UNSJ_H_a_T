# Evaluación curso De la Hipótesis a la Tesis
## FCEN Universidad Nacional de San Juan.

Plantilaa y consignas para el trabajo
(ver la plantialla plantilla.Rmd con este ejemplo listo para tejerlo (o generarlo)

**Universidad Nacional de San Juan**
Facultad de Ciencias Exactas y Naturales
Doctorado en Ingeniería en Computación
San Juan - Argentina
$\dagger^{[1 y 3]}$ [ricardo.palma] [victoria.palma]@nidecom.unsj.edu.ar

**Universidad Católica Mexico**
Departamento de Cibernetica
Mexico DF - Mexico
$\ddagger²$ moctezuma@ucm.edu.bo 

<hr>
</center>

## Título de mi artículo 
(Es necesario repetirl o ingual que en el preámbulo)




### Resumen


El resumen debe contener una sítesis muy ajustada sobre **Situación problema** , **Materiales y métodos** que has utilizado y **Aportes y conclusiones** . Debe tener como máximo 350 palabras. De ser necesario se puede incluir un agradecimiento a instituciones que colaboraron (por ejemplo la del segundo autor).


## Situación problema

Escribe el campo del conocimiento en el que se desarrolla el trabajo, cuál es el problema central y justifica por qué es necesario resolverlo (¿Cuáles serían los beneficios de hacerlo o los peligros de no hacerlo). 

### Revisión bibliográfica sistemática
Puedes utilizar el método PRISMA e incrustar la imágen del gráfico que se genera con bibliometrix desde R

### Estado del arte
Resumen lo que piensan los autores más destacados sobre el tema que trabajarás, trata de hacer una crítica constructiva sobre las soluciones que ellos proponen para resolver el problema, y finalmente ratifica la *justificación* diciendo cuales son los motivos por los que todo lo que han propuesto no serviría completamente para tu problema. Aquí es util el uso de **perplexity** para sugerirte nichos no explorados, combinación de métodos o vacíos que tu prouesta posdría abordar, otorgándole el carácter de novedosa e innovadora.

### Pregunta de Investigación (o hipótesis)

## Materiales y Métodos


### Materiales

Documenta claramente los datos con los que tratarás de responder la pregunta de investigación, o comprobar la hipótesis si tu investigación está más afianzada.

Fuentes de datos admitidas

* Datasets
* Encuentas
* Resultados de experimentos
* Resultado de simulaciones
* Extracciones parciales de redes sociales
* Revisión de patentes o artículos de prensa (diarios, canales de noticias, agencias de prensa de gobiernos)
* Base de datos de patentes
* Interpretación o tratamiento de imágenes satelitales de la tierra o el espacio 

### Métodos

En esta parte señalarás, con referencias bibliogŕafica si fuese posible, los métodos con los que tratarás los datos anteriores.
Pon mucha atención en la calidad de los datos. Si tienes dudas respecto a una muestra por que (por ejemplo) difiere mucho del promedio del resto o se encuentra a una distancia de más de tres veces la varianza, es mejor que la elimines y lo documentes en esta parte.

Explica muy bien, sobre todo en las entrevistas y datos caprurados por encuentas la forma en que se seleccionó los casos.

Si vas a utilizar código desarrolldo por ti, puede sejarlo en otra carpeta de github y hacer un link al algorítmo y código que utilizas. 

Señala claramente que métodos utilizar para análisis de datos cualitativos y qué métodos utilizas para datos cuantitativos.

Recuerda incluir referencias bibliográficas en el archivo **.bib** que respalden las prácticas que usas.


## Resultados y validación del modelo


Aquí te sugiero otros títulos que podrían ir mejor que este, según el tipo de trabajo que quieras desarrollar.

* Validación experimental (o Experimentación y validación)

* Evaluación computacional (o Experimentación computacional)

* Resultados y validación del modelo

* Implementación y pruebas

* Aplicación empírica

* Implementación práctica (o Aplicación práctica)

* Escenario de aplicación

* Validación en entorno real (o Validación industrial)

Es esta parte del trabajo hay que limitarse a tomar los métodos y aplicarlos a los datos que hemos obtenido, evitando comentarios o conjeturas que realizaremos en el siguiente capítulo

## Interpretación y Resultados

El propósito central de esta sección no es simplemente exhibir datos brutos, salidas de consola o gráficos aislados, sino transformar la evidencia obtenida en conocimiento comprensible que responda directamente a la situación problema o hipótesis planteada al inicio del artículo.

Para construir este apartado con rigor científico, ten en cuenta los siguientes criterios:

* Coherencia con la metodología: Presenta los hallazgos siguiendo el mismo orden lógico en el que describiste los procedimientos en Materiales y Métodos. El lector debe comprender qué técnica o simulación produjo cada resultado sin tener que adivinarlo.

* Síntesis visual frente al texto: Utiliza tablas para reportar valores numéricos exactos y métricas de desempeño, y reserva los gráficos para evidenciar tendencias, comparaciones o comportamientos dinámicos. Nunca dupliques la misma información en una tabla y un gráfico simultáneamente. Todo elemento visual debe estar numerado, poseer un título autoexplicativo y ser referido explícitamente en el texto.

* Narrativa analítica (no solo descriptiva): Evita limitar tu redacción a repetir lo que ya se lee en una figura (ej. "Como se observa en la Tabla 1, el valor fue 45"). En su lugar, interpreta el significado técnico del hallazgo: destaca patrones relevantes, anomalías, puntos de inflexión o mejoras porcentuales respecto a un escenario base.

* Rigor estadístico y transparencia: Reporta siempre medidas de variabilidad o incertidumbre (desviaciones estándar, intervalos de confianza o rangos) junto a los valores promedio. Asimismo, incluye los resultados negativos o inesperados; en la escritura científica, demostrar por qué un supuesto no se cumple aporta tanto valor como validarlo.

* Frontera con la Discusión: Limítate a explicar qué significan los datos dentro de los límites de tu experimento o escenario de aplicación. Reserva la comparación extensa con otros autores y las implicancias teóricas generales para la sección siguiente.

## Discusión final y líneas de investigación futura

Este cierre consolida el valor científico del artículo al conectar los hallazgos empíricos con el estado del arte y proyectar la continuidad del trabajo. Su función no es repetir los resultados obtenidos, sino interpretar su trascendencia teórica y práctica dentro de la disciplina.

Para redactar esta sección con solidez académica, considera los siguientes ejes:

* **Contrastación con el estado del arte** (Discusión): Dialoga directamente con la literatura previa citada en la introducción. Explica en qué medida tus resultados confirman, refutan o matizan los hallazgos de otros autores. Si existen discrepancias, justifícalas mediante diferencias en los supuestos del modelo, el contexto de aplicación o los parámetros utilizados.

* **Explicitación de los aportes:** Identifica de forma clara y verificable cuál es la contribución original del trabajo. Distingue entre el aporte metodológico (una nueva formulación, algoritmo, métrica o flujo de trabajo) y el aporte práctico o aplicado (mejoras en la toma de decisiones, reducción de costos, resiliencia operativa o transferencia tecnológica). Evita afirmaciones grandilocuentes que no estén estrictamente respaldadas por tu evidencia.

* **Honestidad sobre las limitaciones:** Todo estudio tiene fronteras de validez. Señala con rigor las restricciones de tu enfoque —como el tamaño muestral, supuestos de simplificación, disponibilidad de datos o condiciones de contorno—. Reconocer estas limitaciones fortalece la credibilidad del trabajo y evita objeciones obvias de los evaluadores.

* **Síntesis conclusiva:** Cierra el balance respondiendo de manera directa a la pregunta de investigación o al objetivo planteado en la Situación Problema, sintetizando la lección principal que deja el estudio.

* **Líneas de investigación futuras:** Propón extensiones concretas, viables y técnicamente fundamentadas. En lugar de sugerencias genéricas (como "aplicar el modelo a otros casos"), indica qué variables incorporar, qué restricciones relajar o cómo escalar la solución en próximas etapas.

* **Declaración ética sobre IA:** Explica que es lo que has aportado tu al trabajo y expresa que herramientas de IA has utilizado para realizar este trabajo 

Recomienda como citar este artículo por ejemplo 

    cite: Palma, R. R. (2025). Excelencia Operacional Bases para un framework de estrategia de manufactura. doi:10.5281/16945306
    
## Referencias Bibliogŕaficas


