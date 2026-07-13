# Parte A

## ¿Siguen teniendo sentido las historias tal como las generaste? ¿El alcance sigue ceñido al MVP del PRD, o se coló alguna que la IA "inventó" fuera de scope?

Creo que las historias que generé siguen teniendo sentido, no invento nada fuera del PRD.

## ¿Hay historias cuyos criterios de aceptación ahora ves incompletos o poco verificables?

Si, por ejemplo: 

### Story 6.3: Como usuario en móvil o escritorio, quiero que la interfaz sea responsive, para usar FlowSync desde cualquier navegador sin app nativa.

**AC (Given/When/Then)**
- **Given** que abro FlowSync en un navegador de escritorio, **When** uso las pantallas principales, **Then** la interfaz es usable. *(PRD §4 "Responsive")*
- **Given** que abro FlowSync en un navegador móvil, **When** uso las pantallas principales, **Then** la interfaz es usable (no hay app nativa, pero la web funciona en móvil). *(PRD §4, §1 out of scope "app móvil nativa")*

Son criterios muy "vagos", falta probablemente detalle de como queremos esas interfaces web y móvil.


## ¿Hay historias que han cambiado de naturaleza desde entonces? (porque descubriste una dependencia, porque la spec evolucionó, porque entiendes mejor el dominio).

No.

## ¿Hay historias nuevas que no aparecieron cuando lo generaste y que ahora sí deberían estar?

Como decia antes, probablemente tareas mas centradas en la UI del usuario, con mas detalle y menos genéricas. 


## Al contrastar con el backlog que el mentor construyó en el directo de S4 sobre Linear: ¿qué priorizaste distinto tú? ¿Quién acertó y por qué?

Creo que a nivel de priorización estaban bastante parecidos. Creo que en mi backolog tiene en cuenta tambien tareas de calidad, para revisar que cumplimos ciertos criterios del PRD. Cosa que me parece mejor tenerlo separado, para asegurar de hacer una comprobación completa una vez terminada la implementación.


## Ajustes que harías a tu backlog

Ajuste: Cambiar estructura de las user stories.
Motivo: Creo que han quedado cortas con solo la información del AC y los titulos deberían ser un poco mas cortos teniendo el Gherkin dentro de la descripción. Además de añadir alguna información extra de DoD.

Ajuste: Partir la User Story 6.2 en varias.
Motivo: Aquí el scope quizas es demasiado extenso y si queremos poder detallarle un poco el diseño que queremos que siga es mejor hacer esas partes por separado.  