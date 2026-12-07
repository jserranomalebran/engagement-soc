# Diccionario de la base de la encuesta

Cada fila de datos representa a una persona. El CSV incluye 11 campos sociodemográficos y laborales, 57 ítems del cuestionario y un campo de mes de recolección. Las tablas conservan el orden y la ortografía de los encabezados del CSV, incluida la grafía `Cultrura3`. [Abrir el CSV](../datos/AGING%20DATASET.csv)

## Perfil de los participantes

| Variable | Descripción o codificación |
|---|---|
| `Nacimiento` | Año de nacimiento. |
| `Edad` | Edad en años. |
| `Genero_text` | Género declarado en texto. |
| `Genero` | Código de género en esta base. 1 = Mujer, 2 = Hombre. |
| `Nivel_Acad_text` | Nivel académico finalizado, registrado como categoría de texto. |
| `País_texto` | País de trabajo en texto. |
| `País` | Código de país en el CSV. 1 = Chile, 2 = Ecuador. Las salidas identifican los grupos con las etiquetas DD y XX. |
| `Institución a la que pertenece` | Institución declarada en la encuesta (texto). |
| `Tipo de Institución a la que pertenece` | Tipo de institución. Privada, privada de rol público o pública. |
| `Nivel del cargo que ocupa actualmente` | Cargo declarado. Académico/a de jornada completa, académico/a de media jornada o personal no docente. |
| `Antigüedad en la Institución en años` | Antigüedad en la institución, expresada en años. |

## Ítems del cuestionario

Los enunciados proceden del formulario de la encuesta. Los bloques de selección, optimización, compensación, cultura y estrés usan una escala de frecuencia de 1 (nunca) a 7 (siempre). Los bloques de engagement, liderazgo y comportamiento innovador usan una escala de acuerdo de 1 (completamente en desacuerdo) a 7 (completamente de acuerdo). En la base hay una celda vacía en `Cultura8`.

| Variable | Bloque | Enunciado |
|---|---|---|
| `SELEC1` | SOC · selección | Concentro toda mi energía en pocas cosas |
| `SELEC2` | SOC · selección | Me enfoco en la meta más importante en un tiempo determinado |
| `SELEC3` | SOC · selección | Cuando pienso en lo que quiero en la vida, me auto comprometo con una o dos metas importantes |
| `SELEC4` | SOC · selección | Cuando las cosas no van tan bien como antes, elijo una o dos metas importantes |
| `SELEC5` | SOC · selección | Cuando no puedo hacer algo importante de la forma como lo he logrado antes, busco una nueva meta |
| `SELEC6` | SOC · selección | Cuando no puedo hacer algo tan bien como lo hacía antes, pienso sobre lo que es realmente importante para mi |
| `OPTI1` | SOC · optimización | Me mantengo trabajando en lo que he planeado hasta que lo logro |
| `OPTI2` | SOC · optimización | Hago todo el esfuerzo para lograr una meta dada |
| `OPTI3` | SOC · optimización | Si hay algo que me importa, me dedico total y completamente a ello |
| `Compensacion1` | SOC · compensación | Cuando las cosas no van tan bien como antes, lo intento de otras formas hasta que logre los mismos resultados |
| `Compensacion2` | SOC · compensación | Cuando algo en mi vida no está funcionando tan bien como lo hacía, le pido a otros por su consejo o ayuda |
| `Compensacion3` | SOC · compensación | Cuando empieza a ser mas difícil para mi obtener los mismos resultados, hago un mayor esfuerzo hasta que lo pueda hacer tan bien como antes |
| `Cultura1` | Cultura organizacional | Las personas que trabajan en diferentes departamentos tienen una visión común. |
| `Cultura2` | Cultura organizacional | Tenemos valores éticos que nos ayudan a diferenciar lo correcto de lo incorrecto y guían nuestro comportamiento. |
| `Cultrura3` | Cultura organizacional | Tenemos un sistema de valores que determina la forma de hacer negocios que tiene un valor claro y consistente. |
| `Cultura4` | Cultura organizacional | Mi organización da libertad a los empleados para desviarse de las reglas. |
| `Cultura5` | Cultura organizacional | Nuestros empleados tienen la oportunidad de presentar sus ideas antes de que la dirección de la Institución tome decisiones. |
| `Cultura6` | Cultura organizacional | Existe un código ético que guía nuestro comportamiento y nos dice lo que está bien de lo que está mal. |
| `Cultura7` | Cultura organizacional | Mi organización tiene una cultura muy fuerte. |
| `Cultura8` | Cultura organizacional | En mi organización es fácil llegar a un acuerdo, incluso en temas difíciles. |
| `Cultura9` | Cultura organizacional | En mi organización hay un acuerdo claro sobre la forma correcta e incorrecta de hacer las cosas. |
| `Cultura10` | Cultura organizacional | Las personas de diferentes partes de esta organización comparten una visión común. |
| `Estres1` | Estrés | ¿se ha sentido molesto por algo que sucedió inesperadamente? |
| `Estres2` | Estrés | ¿no ha podido controlar las cosas importantes de su vida? |
| `Estres3` | Estrés | ¿se ha sentido nervioso y “estresado”? |
| `Estres4` | Estrés | ¿se ha sentido seguro de su capacidad para manejar sus problemas personales? |
| `Estres5` | Estrés | ¿ha sentido que las cosas iban como usted quería? |
| `Estres6` | Estrés | ¿ha descubierto que no podía hacer frente a todas las cosas que tenía que hacer? |
| `Estres7` | Estrés | ¿ha podido controlar las irritaciones de su vida? |
| `Estres8` | Estrés | ¿ha sentido que tenía todo bajo control? |
| `Estres9` | Estrés | ¿se ha enfadado por cosas que estaban fuera de su control? |
| `Estres10` | Estrés | ¿ha sentido que las dificultades se acumulaban tanto que no podía superarlas? |
| `EC1` | Engagement cognitivo | Estoy realmente concentrado cuando trabajo. |
| `EC2` | Engagement cognitivo | Me concentro en mi trabajo cuando estoy en mi lugar de trabajo. |
| `EC3` | Engagement cognitivo | Le presto mucha atención a las responsabilidades laborales de mi trabajo. |
| `EC4` | Engagement cognitivo | Cuando estoy en mi tiempo de trabajo me concentro en mis labores. |
| `ECOTRO1` | Engagement emocional | Trabajar en mi organización actual tiene un gran significado personal para mí. |
| `ECOTRO2` | Engagement emocional | Tengo un alto sentido de pertenencia hacia mi trabajo. |
| `ECOTRO3` | Engagement emocional | Creo en la misión y en el propósito de mi organización actual. |
| `ECOTRO4` | Engagement emocional | Me importa el futuro de mi organización. |
| `ECOTRO5` | Engagement conductual | Me esfuerzo por trabajar más allá de lo que se espera de mí. |
| `ECOTRO6` | Engagement conductual | Estoy dispuesto a hacer un esfuerzo adicional sin que me lo pidan. |
| `ECOTRO7` | Engagement conductual | A menudo voy más allá de lo que se espera de mí para ayudar a mi equipo a tener éxito. |
| `ECOTRO8` | Engagement conductual | Trabajo más de lo que se espera de mí para ayudar a que mi organización sea exitosa. |
| `LIDER1` | Liderazgo | Los directivos de nuestra organización valoran tanto los resultados laborales actuales como el rendimiento general de sus empleados. |
| `LIDER2` | Liderazgo | Los directivos de nuestra organización dan a sus empleados libertad para diseñar su trabajo. |
| `LIDER3` | Liderazgo | Los directivos de nuestra organización invierten tiempo en sus empleados. |
| `LIDER4` | Liderazgo | Los directivos de nuestra organización se ocupan de las necesidades personales y las condiciones de vida de sus empleados. |
| `LIDER5` | Liderazgo | Los directivos de nuestra organización apoyan sinceramente a sus empleados en su desarrollo profesional y personal. |
| `LIDER6` | Liderazgo | Los directivos de nuestra organización se interesan por el bienestar de sus empleados. |
| `CINNOVA1` | Comportamiento innovador | Yo genero nuevas ideas para mejoras |
| `CINNOVA2` | Comportamiento innovador | Yo descubro nuevos métodos, técnicas o instrumentos de trabajo |
| `CINNOVA3` | Comportamiento innovador | Yo genero soluciones originales para los problemas |
| `CINNOVA4` | Comportamiento innovador | Yo movilizo apoyo para las ideas innovadoras |
| `CINNOVA5` | Comportamiento innovador | Yo hago que miembros importantes de la organización se entusiasmen por ideas innovadoras |
| `CINNOVA6` | Comportamiento innovador | Yo transformo ideas innovadoras en aplicaciones útiles |
| `CINNOVA7` | Comportamiento innovador | Yo evalúo la utilidad de ideas innovadoras |

## Mes de recolección

| Variable | Formato | Interpretación |
|---|---|---|
| `FECHA` | Texto AAAA-MM | Mes de recolección informado. Para 38 registros se incorporó la corrección de marzo a abril comunicada por el investigador. |

El CSV abarca más ítems que el modelo estructural. Los bloques de estrés y comportamiento innovador forman parte de la encuesta. Los cuatro constructos del modelo AGING3 son cultura, liderazgo, SOC y engagement. [Consultar la guía de resultados](RESULTADOS.md)
