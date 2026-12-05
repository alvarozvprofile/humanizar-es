# humanizar-es

[English](README.en.md) · Español

Una skill para agentes de IA que reescribe en español los textos con rasgos de IA para que se lean como escritos por una persona, sin cambiar lo que afirman. También trae un modo para interfaces, que filtra el slop visual de maquetas, apps y dashboards.

```
/humanizar-es  <pega aquí tu texto>
```

## Por qué existe

Los modelos de lenguaje escriben en español con un acento propio. Cualquiera que haya leído suficientes textos generados lo reconoce en dos líneas: "No es solo una herramienta, es una revolución". "Cabe destacar que". Tres adjetivos seguidos donde bastaba uno. Un gerundio al final de cada párrafo, "contribuyendo así a fortalecer" algo que nadie definió. Rayas en todas partes.

Las herramientas que corrigen esto suelen estar pensadas para el inglés. Sus listas hablan de *delve*, *tapestry* y pares con guion, y no ven los vicios que son propios del español: el gerundio de posterioridad, los calcos como "hacer sentido" o "jugar un rol", la mayúscula en cada palabra de los títulos. Tampoco distinguen entre un tic de IA y una fórmula protocolar legítima como "Junto con saludar".

humanizar-es junta dos proyectos con licencia MIT que ya resolvían bien cada mitad del problema, los traduce y los ajusta al idioma:

- [blader/humanizer](https://github.com/blader/humanizer) para la prosa: los patrones basados en la guía [Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) de Wikipedia, con un sistema de fuerza de señales.
- [miqdadbadjuber/anti-slop](https://github.com/miqdadbadjuber/anti-slop) para las interfaces: reglas absolutas, técnica con propósito y un piso de vitalidad para que el diseño no quede genérico.

El objetivo es el lector. No está hecha para engañar a detectores de IA.

## Instalación

**Claude Code**

```
/plugin marketplace add alvarozvprofile/humanizar-es
/plugin install humanizar-es@humanizar-es
```

**Claude Code, Codex y otros agentes** con [skills.sh](https://skills.sh):

```bash
npx skills add alvarozvprofile/humanizar-es --global --agent claude-code
npx skills add alvarozvprofile/humanizar-es --global --agent codex
npx skills add alvarozvprofile/humanizar-es --global --agent '*'
```

Sin `--global`, queda instalada solo en el proyecto actual.

**Claude.ai y Claude Desktop:** descarga este repositorio, comprime la carpeta `skills/humanizar-es` en un ZIP y súbelo como skill desde la configuración.

**Otros agentes:** copia la carpeta `skills/humanizar-es` en la carpeta de skills del agente.

## Uso

- Escribe `/humanizar-es` y pega el texto, o pídelo en lenguaje natural: "revisa este correo con humanizar-es".
- Pásale la ruta de un archivo y editará solo la prosa. Deja intactos el código, los datos, el frontmatter, los enlaces y las citas de leyes.
- Agrega una muestra de tu redacción y la seguirá: largo de frases, vocabulario, puntuación.
- Para una maqueta, app o dashboard, se activa el modo interfaz y entrega además un reporte PASA/FALLA.

Con texto pegado, la salida tiene tres partes: el borrador, las señales que sobrevivieron y la versión final.

## Ejemplos

**Anuncio interno**

> **Antes.** ¡Estamos emocionados de anunciar el lanzamiento de nuestra nueva plataforma! 🚀 No es solo una herramienta, es una revolución en la forma de gestionar tus solicitudes. Rápida, intuitiva y segura, potencia la productividad de tu equipo y marca un antes y un después. ¿El resultado? Menos papeleo. Más tiempo. Mejores decisiones.

> **Después.** Lanzamos una plataforma nueva para gestionar las solicitudes. La idea es que el equipo pase menos tiempo en papeleo.

Señales corregidas: 22, 1, 6, 12, 13, 16, 28 y 2. Antes de publicar, la skill preguntaría qué solicitudes cubre y desde cuándo funciona, porque el original no lo dice y no lo va a inventar.

**Párrafo de informe**

> **Antes.** En el dinámico contexto actual, la gestión de datos se erige como un pilar fundamental para las organizaciones. Cabe destacar que el nuevo sistema de seguimiento no solo agiliza los procesos, sino que también promueve la transparencia, la eficiencia y la colaboración, contribuyendo así a fortalecer la toma de decisiones. Diversos estudios demuestran que las organizaciones basadas en datos son más exitosas.

> **Después.** El nuevo sistema de seguimiento agiliza los procesos y hace más visible su avance.

Señales corregidas: 22, 18, 12, 4, 1, 6, 15 y 17. La frase sobre "diversos estudios" se elimina porque no nombra ninguna fuente.

**Oficio**

"Junto con saludar", "Por medio del presente" y "Sin otro particular" se conservan. Son convenciones del género, no señales de IA.

## Qué detecta

Los patrones 1 a 5, el 22 y el 28 se corrigen al primer caso. Los marcados como débiles solo cuentan si aparecen junto a otras señales.

| # | Patrón | Ejemplo |
|---|---|---|
| **A** | **Escenificar en vez de afirmar** | |
| 1 | Contraste "no X, sino Y" | No es solo un tablero, es una herramienta de gestión |
| 2 | Cierres dramáticos y fragmentos | Sin papeles. Sin demoras. Sin excusas. |
| 3 | Frases que suenan profundas | Los datos son el nuevo petróleo |
| 4 | Preámbulos | Cabe destacar que, La conclusión es clara: |
| 5 | Discutir con nadie | Algunos podrían pensar que... nada más lejos de la realidad |
| 27 | Metáforas forzadas | los datos son la savia que hace florecer las decisiones |
| 28 | Preguntas que se responden solas | ¿El resultado? Menos papeleo. |
| **B** | **Ritmo por regla** | |
| 6 | Tríadas forzadas | eficiencia, transparencia y excelencia |
| 7 | Aperturas repetidas | Además... Asimismo... Por otra parte... |
| 8 | Rayas | cualquier — en la versión final |
| 9 | Cautelas apiladas (débil) | podría eventualmente, en cierta medida |
| 10 | Calcos del inglés (débil) | hacer sentido, jugar un rol, a nivel de |
| 11 | Pasiva sin actor (débil) | se realizarán mejoras |
| 29 | Tics de apertura (débil) | Curiosamente, Básicamente, En definitiva |
| **C** | **Inflación y autoridad prestada** | |
| 12 | Vocabulario vacío | potenciar, robusto, sinergia, de vanguardia |
| 13 | Importancia inflada | marca un hito, un nuevo paradigma |
| 14 | Conexiones vagas | guarda relación con |
| 15 | Gerundios colgantes | ..., contribuyendo así a fortalecer |
| 16 | Lenguaje de venta | Descubre, Comenzar, Saber más |
| 17 | Autoridad prestada | diversos estudios demuestran |
| 18 | Evitar "ser" y "tener" | se erige como, ostenta |
| **D** | **Formato por regla** | |
| 19 | Énfasis decorativo | negritas y MAYÚSCULAS sin razón |
| 20 | Títulos decorativos | Mayúscula En Cada Palabra, emojis |
| 21 | Comillas como énfasis (débil) | el "nuevo" sistema |
| **E** | **Restos del chat y del borrador** | |
| 22 | Residuo de chatbot | ¡Excelente pregunta!, Espero que te sea útil |
| 30 | Cierres tranquilizadores | Y está bien. No tiene nada de malo. |
| 23 | Avisos de límite de conocimiento | según mi última actualización |
| 24 | Título repetido en la primera frase | |
| 25 | Escribir sobre el documento | En esta sección se abordará |
| **F** | **Lector equivocado** | |
| 26 | Reexplicar lo que el lector ya sabe | |

Los patrones 27 a 30 llegaron en la versión 1.1 y se ubican dentro de su familia para no cambiar la numeración anterior. La definición completa de cada patrón está en [`SKILL.md`](skills/humanizar-es/SKILL.md).

## Qué no toca

- Citas, nombres propios, títulos de obras y términos jurídicos.
- Fórmulas protocolares de cartas, oficios y resoluciones.
- Comillas tipográficas, curvas o angulares. No se consideran señal.
- Textos informales, salvo que acumulen dos señales distintas.
- Textos anteriores al 30 de noviembre de 2022.

Y en ningún caso agrega cifras, nombres, fechas ni fuentes que no estén en el original. Si falta un dato, pregunta.

## Modo interfaz

Para maquetas HTML, apps y dashboards, la skill lee [`references/interfaces.md`](skills/humanizar-es/references/interfaces.md). Ahí hay 19 reglas absolutas (contraste WCAG AA calculado, estados vacío, de carga y de error, teclado, ningún botón que no haga nada, ninguna cifra sin fuente), una lista de técnicas que solo se permiten con una razón escrita y un piso de vitalidad con tres diales: energía, ritmo y movimiento. Termina con un reporte PASA/FALLA, y la entrega no sale con una FALLA pendiente.

## Diferencias con humanizer

- Los ejemplos y la lista de vocabulario están escritos para el español.
- El patrón 10 revisa calcos del inglés, en vez de pares con guion.
- El patrón 15 corrige también el gerundio de posterioridad.
- El patrón 21 revisa comillas usadas como énfasis. Las comillas curvas no se marcan.
- Reconoce fórmulas protocolares y lenguaje normativo como convenciones.
- Incluye el modo interfaz, adaptado de anti-slop.

## Créditos y licencia

MIT. Ver [LICENSE](LICENSE).

- Patrones de prosa: [blader/humanizer](https://github.com/blader/humanizer) (MIT), a su vez basado en [Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) de WikiProject AI Cleanup.
- Modo interfaz: [miqdadbadjuber/anti-slop](https://github.com/miqdadbadjuber/anti-slop) (MIT).

Las sugerencias y los reportes de falsos positivos en español son bienvenidos como issues o pull requests.
