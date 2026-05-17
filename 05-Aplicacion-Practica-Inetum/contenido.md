# Bloque 05 — Aplicación Práctica de Celonis por Inetum
<!-- Contenido extraído automáticamente de las transcripciones de vídeo para uso de agentes de AI -->

---

## Transcripción del vídeo — Sesión 27/04/2026 (Marcos Vega-Sanz, Inetum)

<!-- Fuente: Int. Procesos.vtt -->

---

### Presentación e introducción

En varios tipos de clientes, principalmente trabajamos en el sector público en España. Teníamos pensado daros casos de éxito de Celonis, y hemos pensado, bueno, pues qué mejor que escucharlos de primera, en primera persona por parte de Marcos, de un experto en diferentes tipos de casos de uso que hemos tenido. Y directamente, si os parece, pues le cedo la palabra a Marcos, y cualquier cosa él va a ir contestando todas las dudas que tengáis. Aprovechad también esta ocasión. Me preguntabais alguna duda de los diferentes tipos de entorno el otro día, que si era similar o diferente en los que tenían partners, como en este caso, pues como Inetum. Entonces, también Marcos, pues te lanzo la pregunta para que la respondas en el momento adecuado: si los tipos de licencias que tenéis vosotros son similares o diferentes a las licencias académicas o a las licencias que tienen los clientes, etcétera. Vale, pues nada, Marcos, muchas gracias por estar aquí hoy.

---

### Contexto de Inetum como partner Platinum de Celonis

Vale, bueno, pues nada. Primero de todo, agradeceros por la invitación a participar en esta sesión, y nada, antes de pasar a la acción, pues como decía Eugenio, vamos a poner un poco el contexto de lo que es Inetum-Celonis, Celonis-Inetum.

Bueno, ahora mismo, en esta última semana, Inetum está un poco más presente en las noticias, pero bueno, por un tema laboral y de ajustes y demás. Para que sepáis que Inetum es una consultora tecnológica que ahora mismo somos unos 8.500 trabajadores en España, para que nos pongáis un poco en el radar.

Lo que tenemos que tener claro es el contexto real en el que Celonis se utiliza en proyectos profesionales. Celonis no es una solución que funcione sola ni en abstracto, sino que cuando de verdad tiene un valor añadido es cuando se integra dentro de un ecosistema de partner, como pueda ser Inetum, que son los que, por así decirlo, hacemos llevarlo a los clientes y obtenemos los resultados reales. Muchas veces nosotros somos los que conocemos ya al cliente, conocemos cómo funciona su idiosincrasia. Entonces tenemos esa conexión ya con el negocio, y ayudamos a Celonis en ello.

Para que os hagáis una idea, nosotros llevamos teniendo relación con Celonis desde 2020, es decir, somos uno de los primeros partners que ha tenido Celonis en España para apostar por el Process Mining. A día de hoy somos Partner Platinum, es decir, es una de las categorías más altas que hay de partner para Celonis, si no es la más alta. No sé si hay algún partnership nuevo que sea un poquito más, pero si no es el más, es el segundo más alto.

Esto no solo es por el volumen de proyectos que tengamos con ellos, sino también por el conocimiento que los que trabajamos en el departamento de Celonis para Inetum tenemos de Celonis; es decir, hemos ido adquiriendo una capacidad técnica y cierta madurez ya con la entrega, también a nivel de certificaciones: prácticamente todo el equipo tenemos todas las certificaciones posibles. Entonces vamos teniendo una formación bastante importante en Celonis.

Nosotros no solo nos limitamos a instalar Celonis, sino que participamos en la selección de los casos de uso, que luego comentaremos en profundidad. Muchas veces hay algún cliente que quiere explícitamente minar un proceso concreto, pero muchos otros no tienen claro por dónde empezar. Entonces nosotros participamos en esa definición de los casos de uso, luego en el diseño de las soluciones reales, y en evolucionar la herramienta, porque al final Celonis te muestra esas ineficiencias, pero hay que poner las propuestas de mejora, hay que ponerlas en funcionamiento, y luego es una mejora continua porque hay que ir viendo cómo se va desarrollando el proceso a medida que se van implantando las mejoras.

Igual que Celonis aporta esa tecnología y la capacidad para conectarse a los sistemas y reconstruir los procesos a partir de los datos, nosotros desde Inetum aportamos ese conocimiento funcional, la visión del proceso, la experiencia para acompañar al cliente de principio a fin. No solo es entender el problema, sino también transformar esos insights en acciones concretas de mejora. ¿Por qué? Porque la mayoría de las veces nosotros ya llevamos años trabajando con esos clientes. Entonces conocemos muy bien cómo funcionan.

Hoy en general, cuando trabajemos con Celonis, no solo es una herramienta técnica, sino es una solución que tiene sentido dentro del contexto de un proyecto real. Con esto que os estoy contando, quiero hacer ver esa relación estrecha que tenemos entre Celonis e Inetum, que hace que sumemos para aportar valor a la relación que tenemos entre Inetum y el cliente al cual le implantamos la solución de Celonis. Este es un poco el contexto que tenemos de relación de partnership con Celonis.

---

### Caso de uso 1: Selección de procesos a minar — el tramitador de administración pública

Y ahora, después de contar esto, yo creo que lo mejor es que pasemos un poco a la acción y veáis la herramienta y cómo estamos trabajando ahora mismo. Os voy a enseñar primero cómo se analiza una administración pública. En este caso les ayudamos a escoger un proceso, porque hay veces que nosotros la manera de acercarnos al cliente es a partir de una prueba de concepto: nos comentan, oye, pues es que yo tengo un problema en una red hospitalaria con el tema de asignación de citas, o tengo un problema para dar una subvención en concreto.

Pero hay otras veces que nos dan un set de datos de un tramitador de una administración pública y dicen: tenemos que empezar por un proceso, porque luego queremos hacer un análisis de 20 o no sabemos por dónde empezar. Vamos a ver qué top 3 procesos nos dais para luego nosotros analizarlo en interno y ver si analizamos uno más en concreto para luego hacer un caso de uso de principio a fin.

Lo que tenemos es un minado de un tramitador. El cliente nos ha pasado todos los datos de un tramitador que tiene y nos ha dicho: no sabemos por dónde empezar, ¿nos podéis ayudar también en la selección de ese primer procedimiento que vamos a minar?

Esta herramienta tiene una primera visualización con cuatro pestañas: analítica, detalle, datos, y el gemelo digital. El gemelo digital es lo que ya se llama el explorador de procesos, el Process Explorer. Aquí, en este tramitador en bruto, tenemos un montón de datos: 244 órganos, 619 procedimientos, 352.000 expedientes.

#### El algoritmo de idoneidad

Para ayudar a los clientes en la detección de procesos para minar, hemos desarrollado un cálculo de idoneidad, un algoritmo de idoneidad para los procedimientos. Tenemos una serie de informaciones referentes a cada uno de los procesos: el número de expedientes, las actividades que tiene cada proceso, el tiempo del proceso, el tiempo entre trámites, cuántos expedientes se acaban resolviendo, cuántas variantes tiene, la última vez que se ha tocado un expediente de ese proceso, si tiene retrabajo, etcétera.

Además, añadimos una serie de tooltips para informar al cliente, al tramitador o a la persona responsable de qué se está midiendo. La idoneidad tiene un overlay que deja la traza de cómo hemos calculado: los criterios y los pesos de cada variable — el expediente resuelto tiene un 30%; el tiempo de proceso, un 20%; el tiempo medio entre trámites, etcétera. A medida que vamos desarrollando para distintos clientes, vamos depurando un poco más el modelo para cada vez estar más finos y que la ayuda sea todavía mejor la que le ofrecemos al cliente.

Esta tabla está ordenada por la idoneidad y el número de expedientes. Entonces vemos, por ejemplo, el más idóneo: una solicitud para la concesión de ayudas a personas desempleadas, ayudas al alquiler, bono social o el alquiler del bono joven. Aquí vamos a tener los 619 procedimientos con el cálculo de la idoneidad y la salud, es decir, si hay un riesgo alto, medio o elevado — la salud que tiene el procedimiento, que viene desglosada dependiendo de la saturación.

Una vez que se filtra por el primer procedimiento seleccionado, los KPIs cambian: ya solo tenemos un órgano, un procedimiento. Este proceso consta de 947 expedientes, 244 días es el tiempo que tarda de media de principio a fin la gestión en esta solicitud, hay un 28% de retrabajo, el 79% de resoluciones telemáticas. Esto nos permite conocer más del proceso.

Aparte, tenemos un enlace que, si le damos a "más info", nos da acceso directo al análisis de ese proceso en concreto.

#### La salud del procedimiento y la tasa de saturación

La salud del procedimiento va en función de la tasa de saturación. La tasa de saturación va en función de los expedientes que es capaz de tramitar. Por ejemplo, imagínate que tú ahora mismo estás tramitando 120 expedientes por día y entran 1.000 de golpe; ese proceso va a estar en riesgo porque no vas a poder hacer frente a una nueva convocatoria. Así, más que un cuello de botella en actividades del procedimiento, te está mostrando un cuello de botella general: este procedimiento está en riesgo porque no tienes capacidad para gestionar los expedientes.

#### La vista directiva en el análisis comparativo

Nosotros a día de hoy lo que estamos intentando estandarizar para analizar los procesos, sobre todo para administración pública pero también para la privada, es que siempre hay un perfil más directivo que quiere ver unos datos más generales, a grandes rasgos, para conocer de un primer vistazo cómo va su proceso. Este tiene una serie de indicadores generales: análisis de tiempos, cierre, retrabajo y gestión de resoluciones. Esto es más para que esas personas de nivel directivo vean de un vistazo cómo está yendo su proceso.

Nosotros de manera genérica ponemos estos 3 casos: tiempo medio, retrabajo y resoluciones, pero luego hay casos en los cuales hacemos un desarrollo ad hoc porque a lo mejor el retrabajo no les importa tanto y sí que tienen una carga documental muy amplia. Entonces dicen: quiero que me analices los documentos que se presentan en esta solicitud. ¿Por qué? Porque quiero ver cuántas veces se hace una solicitud de documentación, si se presentan documentos erróneos, si hay duplicidad de documentación. Pues eso, siempre y cuando esté la traza y esté la información bien documentada, se puede analizar.

---

### El Process Copilot con inteligencia artificial

Estamos desarrollando ahora en Inetum unas funcionalidades nuevas de Celonis que tienen que ver con la inteligencia artificial: es la posibilidad de conocer cualquiera de estos procesos y procedimientos que tenemos en el análisis global, para que a través de una herramienta de IA que ha desarrollado Celonis, que es el Insight Explorer, podamos interactuar con ella y nos muestre información sobre estos procesos.

Hay una funcionalidad que es como un copilot del Insight Explorer. Nos salen algunas preguntas predefinidas, pero también puedes preguntar libremente. Por ejemplo, esta pregunta predefinida: "¿Qué procedimientos administrativos que tenemos en el sistema consideras que son los más idóneos para minar? ¿Me puedes dar el top 5?" Nos sale el procedimiento — la solicitud que hemos visto antes, ayudas bono alquiler, procedimiento para la obtención del reconocimiento de la asistencia — con su idoneidad.

También podemos hacerle preguntas adicionales como: "¿Me puedes decir el tiempo de proceso de cada uno de ellos?" y nos lo dice. Esto se quiere evolucionar hasta tener, por ejemplo, la capacidad de preguntar en cuánto tiempo se va a resolver un expediente, qué tiempo tarda un expediente en pasar desde la resolución hasta el pago o hasta la firma.

Esto está ahora mismo en pleno desarrollo. De momento no hemos implementado todavía que en función de una posible oportunidad de mejora, el Process Copilot te diga automáticamente qué deberías hacer. Pero sí sirve para preguntar cualquier cosa relacionada con el minado: tiempo medio del proceso, número de expedientes, número de expedientes rechazados, etcétera.

---

### Caso de uso 2: Análisis profundo de un proceso — Gestión de ayudas públicas

Después de ver cómo seleccionamos un proceso, vamos a mostraros lo que es el análisis más profundo de uno de estos procesos, donde vamos a tener información que ya hemos visto antes por encima y que luego también veremos las propuestas de mejora que nosotros planteamos para esa mejora continua que te da Celonis.

Celonis al final tiene un Discover, análisis, mejoras, y seguimiento de esas mejoras en el proceso de mejora continua. Celonis no es solo "muéstrame dónde hay un problema"; es "te analizo, te muestro dónde hay un problema, te propongo cómo resolverlo, y una vez que se hacen esas propuestas de mejora, hay que seguir analizando para ver si están dando su fruto o no".

Tenemos un minado desarrollado para lo que sería el proceso de gestión de ayudas públicas en la administración pública. El happy path debería ser: un ciudadano presenta una solicitud, se revisa la solicitud, se analiza si requiere subsanación, se evalúa, y se paga o concede la ayuda — serían como 5 pasos muy sencillos.

#### Vista directiva

Un perfil directivo entraría en una primera visualización y vería los KPIs generales:

- **Número de expedientes totales**
- **Tiempo medio efectivo de la concesión**: lo llamamos "efectivo" porque corresponde a todos esos expedientes que han finalizado o están en curso. Los que no finalizan te están generando días adicionales al tiempo de proceso.
- **Tiempo medio de finalización**: concretamente para aquellos que han finalizado.
- **Tiempo medio de pago**: desde que se resuelve la solicitud hasta que se paga. En la administración pública este KPI es especialmente relevante por la naturaleza de las ayudas.
- **Cumplimiento**: un KPI bastante importante porque prácticamente todos los procesos administrativos tienen un plazo establecido por ley; lo enfrentamos al tiempo para ver si de verdad se está cumpliendo.

Luego, 3 grandes grupos de información: tiempo medio, cumplimiento, y optimización de documentación.

En cumplimiento y revisión, vemos qué porcentaje tenemos de aprobados, cuántos hay denegados, desistidos, y sin resolución. "Sin resolución" quiere decir que se ha presentado la documentación y ahí siguen. Un perfil directivo puede ver: ¿por qué está pasando con los que no se están resolviendo? ¿O un 5% de denegación — la tasa es alta o es baja? Son datos que le pueden llamar la atención para de un vistazo decir: oye, ¿qué está pasando con esto? Si tienes un 90% de aprobados el proceso está yendo bien; pero si tienes un 63% de aprobados y un 25% sin resolución y después también faltan manos para poder gestionar expedientes, eso hay que analizarlo.

#### Análisis de documentación

Cuando disponemos de información relacionada con la documentación que se tiene que aportar, la analizamos. Se puede ver si hay documentación errónea o faltante. Esto ayuda mucho a reducir tiempos, porque cuando hay documentación errónea o documentación requerida no presentada, muchas veces puede ser simplemente porque de antemano el ciudadano no sabe qué información presentar o lo ha presentado mal. Ahí son puntos donde se puede actuar antes de que el ciudadano lo presente y luego agilice el proceso.

#### Vista ejecutiva

A la vista ejecutiva se va a dar acceso a unos perfiles más operativos. La información es la misma que tiene el directivo desde los KPIs principales hasta las gráficas, pero si os fijáis, hay unos botones donde viene el análisis de tiempos, el análisis de expedientes y la documentación. Es decir, es lo mismo, pero tiene un paso más.

**Análisis de tiempos — Oportunidades de mejora en secuencias de trámites:**

Aquí nosotros tenemos un explorador de procesos con toda la tramitación de estas ayudas: por dónde van, por registro, revisión administrativa, evaluación. Pero el paso que nosotros damos más allá es las oportunidades de mejora, es decir, aquí vamos a poder ver una serie de secuencias de trámites donde se podría actuar para mejorar ese proceso.

Por ejemplo, entre "pendiente de justificación" y "presentación de la justificación" tenemos 121 días y 4.224 expedientes que han pasado por ahí. Nos está diciendo que hay un gran gap de tiempo, un cuello de botella de 121 días. ¿Qué pasa? Que este tiempo está ahora mismo en manos del ciudadano: el ciudadano ha hecho su solicitud, la administración le ha dicho "me tienes que justificar para que yo te pueda dar la ayuda", pasa a estar en pendiente de justificación, y tiene que presentar el ciudadano esa justificación.

Por eso nosotros proponemos ese action flow para que automáticamente, cada 20 días, envíe a todos esos ciudadanos que están justamente con su expediente en esa secuencia de trámites un recordatorio: "Presenta la justificación si quieres que se revise el expediente para que se pueda tramitar tu ayuda."

**Pregunta de un alumno (sobre el tiempo dependiente del externo):**

Se tiene en cuenta para lo que es un análisis: para el análisis yo te tengo que poner el tiempo que tarda. Luego tú, si fueras mi cliente, me puedes decir "Marcos, calcúlame el tiempo excluyendo todos esos tiempos que no dependen de la administración pública." Eso también nos ha pasado. Al final, Celonis te permite calcular los tiempos que tú quieras.

Muchas veces el tiempo de concesión va hasta que se ha notificado la resolución, y luego la finalización hasta que se hace la resolución final. Pero sí, eso se puede convenir con lo que quiera el cliente.

**Análisis de expedientes — Gestión priorizada:**

Para expedientes activos proponemos:

- **Expedientes con más de 120 días (solicitudes vencidas)**: 2.595 solicitudes vencidas. Se propone una gestión priorizada desde Celonis de estos expedientes, con el objetivo de atenderse de manera prioritaria y un envío de notificación al solicitante. Con un botón se activaría el action flow para que se haga ese envío de notificaciones.
- **Solicitudes en riesgo de incumplimiento**: expedientes que van a pasar el tiempo límite establecido por ley o en la convocatoria para la tramitación del expediente.
- **Tramitación de pago**: expedientes que han llegado al punto donde solo queda pagar y que le llegue el dinero al beneficiario. En algunos casos hemos llegado a ver problemas cuando se va a hacer el pago: verificación de datos bancarios, que no se lee bien la cuenta en el documento aportado, que hay un problema con la información del titular. Lo que proponemos es tener una integración con el sistema para poder verificar esos datos bancarios y que se automatice la generación de las propuestas de pago. En la administración pública estos pagos suelen ir con remesas de pago, no se actualiza uno y se paga individualmente.

**Optimización de la documentación:**

Aquí, cuando disponemos de esa información relacionada con la documentación que se tiene que aportar para la gestión de la solicitud de esta ayuda, teníamos una serie de documentos que al analizarlos ponían la traza de si se había adjuntado o no el documento, y de los que se adjuntaron, si estaba ok el documento o no.

Por ejemplo, había un problema donde tenía que venir una firma en la documentación relacionada con la potencia fotovoltaica. La propuesta es: en el momento en el que se presenta la documentación y se analiza, poder notificar al usuario de una manera semiautomática o automática de que tiene errores en la documentación.

Para documentos no presentados: cuando tú analizas la solicitud y hay documentos que no están presentados, la automatización de un nuevo requerimiento, una nueva solicitud para que te envíen esa documentación faltante.

---

### Perfiles de usuario y vistas diferenciadas

Esto es lo que nosotros planteamos como análisis de un proceso completo para un nivel directivo y un nivel ejecutivo, los 2 perfiles que van a acabar teniendo acceso a Celonis. Ambos perfiles sí que tienen acceso a lo que es el análisis del proceso, al gemelo digital.

Nosotros a día de hoy lo que estamos intentando estandarizar para analizar los procesos, sobre todo para administración pública pero también para la privada, es que siempre hay un perfil más directivo que quiere ver unos datos más generales, a grandes rasgos, para conocer de un primer vistazo cómo va su proceso. Y un perfil ejecutivo, más operativo, que necesita información más detallada.

---

### El gemelo digital y el explorador de procesos (Object Centric Process Mining)

El gemelo digital, que es el explorador de procesos, cuando le damos al play vemos que es interactivo y se ven pasar las bolitas. Se ven pasar las bolitas de cómo van los expedientes, y cuando se hacen las bolas más grandes es porque hay mayor número de expedientes y la velocidad por la que transcurren. Esto nos permite ver cómo transcurren todas las solicitudes que se han hecho.

En este explorador de procesos, nosotros aquí ya en vez de ser el Celonis case-centric (donde solo analizas un caso que hace un recorrido), lo tenemos en lo que ahora Celonis llama OCPM (Object Centric Process Mining), donde podemos ver 3 entornos distintos para una misma subvención: dónde ha pasado por el tramitador, por las subvenciones, o por el entorno de SAP (que es un entorno mucho más contable). Esto nos permite meter más información de cada expediente.

---

### Análisis de variantes, dimensiones y comparador

Luego tenemos el patrón de comportamiento, que es el explorador de variantes. Por ejemplo, este proceso que tiene 3.000-1.100 variantes: con las 10 primeras cogemos el 39%, es decir, está bastante definido o estandarizado el proceso, aunque luego tiene infinidad de variantes. Bueno, tampoco tienen infinidad de variantes, pero con no muchas variantes estamos cogiendo la mayoría de los casos del proceso.

El análisis de dimensiones nos permite ver que esta convocatoria constaba de 2 convocatorias. Si queremos ver por separado la primera y la segunda, a través de los filtros de gráfica aplicamos y se traslada al minado, cambian los KPIs y nos permite analizar por separado las 2 ayudas correspondientes al mismo procedimiento.

También les ponemos a los clientes un comparador. Donde siguen teniendo los KPIs principales y aquí por los distintos filtros vamos seleccionando por las distintas dimensiones: convocatoria, modalidad, tipo de documento, resultado, comisión. En la segunda convocatoria el tiempo medio efectivo es menor que en la primera, pero el de finalización es más grande, y el cumplimiento está siendo un 10% más en la nueva convocatoria. Esto nos permitiría mirar y revisar por el explorador de procesos para ver si hay diferencias operativas sustanciales que nos hagan determinar por qué se está cumpliendo más que en la convocatoria pasada o por qué el tiempo medio efectivo ahora mismo es menor y el de finalización ahora mismo es mayor.

---

### Explorador de expedientes y análisis de tramitadores

El explorador de expedientes (Case Explorer en Celonis): donde tenemos información para cada uno de los 10.000 expedientes que hay. Pinchando en cada identificador nos va a salir la información de cada uno de ellos, y podemos ver por dónde ha pasado cada expediente.

Dependiendo de la información que nos quieran trasladar los clientes, se puede tener los distintos usuarios o el único usuario que tramita cada una de las subvenciones. Hay clientes que también les interesa saber y conocer cómo se hace la gestión de los expedientes y sacar KPIs de rendimiento y de análisis para cada uno de los integrantes de su equipo. ¿Por qué? Porque puede haber un tramitador que tenga un exceso de carga de trabajo. Se pueden implementar algoritmos de balanceo de esa carga de trabajo, porque si hay alguno que a lo mejor está haciendo 5 expedientes de media diarios y otro hace 20, te da pie a analizar: no es simplemente que este trabaje menos que el que hace 20; a lo mejor es que el que tiene esos 5 expedientes tienen una complejidad mayor.

Luego tenemos un listado de trámites: tramitador, subvenciones y SAP — los 3 entornos distintos por los cuales pasa un expediente. Por si se quiere ver algún trámite en concreto que haya dado una alerta en el gemelo digital.

---

### El modelo de análisis estandarizado y el enfoque de Inetum

Esto es cómo nosotros estamos tratando la minería de procesos y cómo analizamos los procesos principalmente en la administración pública. Pero también en gestión privada hemos hecho proyectos y tenemos pendientes.

Lo que nosotros hemos intentado hacer con el paso de estos años — llevamos trabajando con Celonis desde que llegaron en 2020 aquí a España — es poder hacer, no un plug and play, pero sí tener un desarrollo, un approach a lo que el cliente tiene en sus datos para que pueda ver esa información. Luego, ya una vez empiezas a analizar el proceso en profundidad, pues todo esto se va tocando a medida según lo que quiere el cliente.

Si yo voy a presentarle las bondades de Celonis para analizar una serie de procesos, ya voy con esta información que él me ha pasado, te enseño, y luego ya: "Oye Inetum, vamos a analizar más procesos o vamos a desarrollar este proceso de principio a fin, pues ya ahí hablaríamos contigo. ¿Qué necesitas? Pues necesito esto, esto y esto o me vale así."

---

### Preguntas y debate

#### Sobre la idoneidad y el conformance rate (Rubén)

La idoneidad es un indicador que hemos definido para cuando un cliente nos da un volumen masivo de procedimientos a analizar: cuál es más idóneo por el cual empezar. Hemos tenido un caso real de uso que por eso surgió esto, y ahora lo estamos implantando en otros 2 clientes más, que son comunidades autónomas donde ellos nos han pasado un tramitador con ayudas a la dependencia, a las placas solares, al vehículo eléctrico, a guarderías, a infinidad de cosas, como en este caso con 619 procedimientos. Con la idoneidad ponderamos el tiempo de cada proceso, la última vez que se ha tocado un expediente, el número de expedientes, y otras 2 o 3 variables más.

La idoneidad va en relación con el Process Address Manager y con el conformance rate. Eso es otra cosa que también estamos desarrollando ahora con el Process Address Manager. Hay veces que un cliente que está un poquito más avanzado en el tema de los procesos o con su departamento que se dedica a la gestión de los procesos internos tiene el BPMN. Este te lo pasan, tú lo metes aquí y ves cómo está de adherido el proceso con lo que es el camino ideal. Pero eso también lo analizamos.

#### Sobre la salud del procedimiento (Rubén)

La salud del procedimiento va en función de la tasa de saturación. La tasa de saturación va en función de los expedientes que es capaz de tramitar. Tiene un cálculo por detrás que va: imagínate que tú ahora mismo estás tramitando 120 expedientes por día y entran 1.000 de golpe; ese proceso va a estar en riesgo porque no vas a poder hacer frente a una nueva convocatoria. Más que un cuello de botella en actividades del procedimiento, te está mostrando un cuello de botella general: oye, este está en riesgo porque tú ya no tienes capacidad para gestionar los expedientes.

#### Sobre las recomendaciones (Rubén)

Las recomendaciones las ponemos nosotros en base a lo que llevamos trabajando. De momento no hemos implementado todavía que el Process Copilot te diga, en función de una posible oportunidad de mejora, qué deberías hacer.

En la secuencia de la relación Inetum-partner de Celonis con el cliente final hay un paso más: nosotros llegamos, presentamos esta propuesta del minado y hacemos esa propuesta de mejora. Luego puede llegarse el caso que ante esa propuesta de mejora el cliente te diga, pues es que nosotros en esta fase del proceso que tú me estás proponiendo, esta propuesta de mejora no se puede hacer. Porque hay una actividad que ya tenemos semiautomática o tiene que ser manual 100% y no hay posibilidad. Pero luego todas estas propuestas de mejora van analizadas y de la mano con el cliente. No es que nosotros le digamos "vas a poner una automatización sí o sí." Nosotros, en base a lo que hemos tratado con otros clientes, te proponemos esto. Si lo ves bien, se pone. Si se analiza y no se puede implementar por H o por B, pues no se puede.

Cuando ya lo haces con un cliente, el botón que activa el action flow ya podría enviar la notificación directamente a los emails. Por ejemplo, nosotros hemos preparado un email tipo con esa serie de expedientes que están próximos a vencer. Al darle a ese botón habría una segunda confirmación, se daría a enviar, y a esos emails que el cliente nos ha dicho que se le envíen se les enviaría la notificación.

#### Sobre los dashboards y los datos (Rubén)

Lo que hemos intentado hacer es tener un desarrollo, un approach a lo que el cliente tiene en sus datos para que pueda ver esa información. Todo esto se va tocando a medida según lo que quiere el cliente.

Los datos nos llegan de varias formas: a veces para una prueba de concepto nos envían excels, los analizamos y la gente del equipo con perfil de data engineer carga los datos y se hace el modelo de datos. Otras veces, cuando ya estamos trabajando con otros clientes para analizar otros procesos, nos conectamos directamente al tramitador, y en contacto con ellos se generan vistas o no hace falta generarlas y te conectas directamente a SAP o lo que sea, y ya haces el modelado de los datos. Generalmente suele estar bastante clara la información por dónde hay que ir, aunque es verdad que hay que pelearse mucho antes de poder tener estas pantallas.

#### Sobre reingeniería de procesos

Sí, estamos trabajando ahora mismo con un cliente que, una vez visto el análisis de Celonis, quieren hacer un tramitador nuevo donde se reflejen los cambios: cómo tiene que ser el nuevo orden de las actividades, si se puede quitar alguna actividad o si una actividad no debería hacerse en ese tiempo sino hacerse después. O si se tiene que hacer una actividad que no tenías en cuenta y sería conveniente que la hagas para que el proceso vaya mejor. Entonces sí que se hace.

Nosotros estamos intentando decirle también a este cliente: muy bien este proceso to-be que te proponemos y que quieres, pero lo suyo es que luego sigas con Celonis para ver si de verdad lo que nosotros te estamos diciendo mejora los tiempos o no.

Las propuestas de mejora van analizadas y de la mano con el cliente. No es que nosotros le digamos "vas a poner una automatización sí o sí." Nosotros, en base a lo que hemos tratado con otros clientes, te proponemos esto. Si lo ves bien, se pone. Si se analiza y no se puede implementar por H o por B, pues no se puede.

#### Sobre el mercado de Process Mining en España

Yo creo que la tendencia es a que las empresas cada vez vayan invirtiendo más, y con el tema de la inteligencia artificial, al final no es que inviertas en inteligencia artificial por invertir, sino tienes que tener también conocimiento sobre tus procesos para poder mejorar, y eso es lo que te da Celonis. Celonis tiene unas licencias que cuestan un dinero, y tienes unas empresas que te implantan Celonis que también cuestan un dinero. Las empresas tienen que ir tomando la decisión de si quieren invertir más o menos en analizar sus procesos. Yo creo que está habiendo una cultura mayor, pero va un poco despacio, o es mi sensación. Al menos en España, en otros sitios de Europa y en Estados Unidos hay mucha más inversión que lo que hay ahora mismo aquí.

---

### Debate sobre IA, Process Mining y RPA

**Eugenio (instructor):**

Uno de los eslóganes que teníamos el año pasado era "No AI without PI" (No AI without Process Intelligence). Como ese interés que vemos también en: ¿cómo vas a automatizar, cómo vas a mejorar un proceso si primero no lo conoces? No tienes que planteártelo desde una primera fase de descubrimiento del proceso — que es lo que estuvimos viendo en una de las primeras sesiones — para entender qué funciona mal, y a partir de ahí ya sí que puedes ir añadiendo automatización, dashboards adecuados a los KPIs de los clientes, inteligencia artificial, etcétera.

Pero la parte más básica de todo eso es el proceso y el contexto que se necesita. Para que una solución de IA como el Process Copilot que está enseñando Marcos funcione bien, es necesario el contexto no solo externo que se pueda encontrar en la web, sino el contexto interno de los datos de las empresas, de los datos del proceso. Una vez se añaden ambos ámbitos, el contexto interno y el externo, ya sí que te puede dar unos resultados muy específicos para utilizar inteligencia artificial, mejorar, hacer más rápido los dashboards, etcétera.

Los clientes están demandando IA, pero también tenemos nosotros que hacerle entender que no solamente es IA por tener IA: que hay veces que hay otro tipo de solución en Celonis que no incorpora IA, que es tan válido como el que la incorpora para lograr lo que el cliente quiere.

Sobre todo ahora con la IA, el tema de la automatización por prompts y la optimización de procesos por lenguaje natural, muchas empresas quieren hacerlo. Pero si no tienes el contexto de cuál es el proceso que falla, dónde, cuáles son los procesos que quieres mejorar, la respuesta de la IA no va a ser tan precisa. O muchas veces la IA exagera y propone cosas que no se pueden luego hacer realmente o son muy costosas.

**Sobre el debate entre Process Mining y RPA:**

Hace unos años hubo un debate bastante interesante comparando Process Mining con RPA (Robotic Process Automation). Pero el fin no es el mismo: con RPA el fin es siempre automatizar; con Process Mining no es automatizar. Sí que hay cosas que se pueden automatizar, pero ahí lo primero que tenemos que hacer es arreglar ese proceso. No vamos a automatizar algo que no funciona, porque simplemente tendríamos algo que no funciona, pero que va más rápido. Hay que analizar a fondo el proceso, entender bien qué funciona y qué no funciona, y a partir de ahí ya decidir como una de las posibles acciones automatizar o cualquier otra.

Esto justo es lo que, por ejemplo, cuando veíamos el análisis de tiempos en las secuencias de trámites: sí que tú puedes hacer una propuesta de que aquí hay un gap grande en esta secuencia de trámites, pues a lo mejor sí se puede meter una automatización, un RPA ahí, y sí que te va a mejorar. Pero claro, primero tienes que ver y detectar esa secuencia de trámites que te está impactando en tu tiempo de proceso, y luego analizar si de verdad es susceptible de meter una automatización con RPA. Una vez se puede meter y se mete, vuelves a analizar a ver si te está dando esa reducción del tiempo del proceso que se prometía antes del RPA. Hay una mejora continua, un proceso de mejora continua que está ahí.

**Eugenio:**

Eso es recordar un poco lo que veíamos también al principio de la microcredencial, todo lo que es la gestión BPM, la definición de los procesos. Recordar que al final toda la tecnología que nos da y todo el paradigma e idea de process mining nos permite minar para empresas que no tienen al final descubiertos esos procesos, no los tienen adecuadamente definidos, etcétera. Te permite pues extraer esa información muy valiosa, que luego efectivamente se mete en un ciclo de mejora en el que hay que tener en cuenta muchas cosas. Y automatizar algo que es ineficiente, como dice la mítica frase de Bill Gates, pues magnificará la ineficiencia normalmente.

---

### Cierre de la sesión y próximas fechas

Pues nada, agradecemos de nuevo a Marcos por ilustrarnos esta tarde con estos casos tan interesantes para que se vea también en marcha las aplicaciones prácticas que puede tener el Process Mining con la herramienta Celonis, y ver cómo se puede mejorar. Se puede mejorar muchísimo un proceso. Es cuestión de hacer un buen análisis, extraer bien esa información y definirte unos cuadros de mando adecuados.

**Plan de las próximas sesiones:**

- El miércoles siguiente: no hay sesión (tiempo libre para avanzar en el trabajo del challenge).
- El lunes siguiente: sesión de trabajo en equipo. Eugenio y Ricardo estarán entrando en los distintos canales de Teams como una sesión de tutorías para aclarar cualquier cosa sobre el challenge.
- El miércoles de la semana siguiente: sesión sobre el futuro del process mining, donde Eugenio nos contará muchas de las cosas que han ido saliendo del tema de la IA, de los action flows, de los Object Centric, etcétera.
- El 11 de mayo: finalización de la microcredencial, dedicado a las presentaciones por equipos de los resultados del challenge.

Así que nos vemos el próximo lunes.
