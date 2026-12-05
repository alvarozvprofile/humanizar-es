---
name: humanizar-es
description: Reescribe en español textos con rasgos de IA para que suenen escritos por una persona, sin cambiar lo que afirman, y filtra el slop visual de maquetas, apps y dashboards. Usar al redactar, revisar o pulir correos, informes, oficios, publicaciones o interfaces.
license: MIT
---

# humanizar-es

Fusión en español de dos skills con licencia MIT: **humanizer** de blader (github.com/blader/humanizer) para la prosa y **anti-slop** de Miqdad Badjuber (github.com/miqdadbadjuber/anti-slop) para las interfaces. Adaptada al español, incluido el registro formal y administrativo.

## Alcance y modos

- **Modo prosa:** correos, oficios, memorandos, informes, minutas, publicaciones, respuestas. Usa este archivo.
- **Modo interfaz:** maquetas HTML, apps, dashboards y cualquier pantalla. Leer además `references/interfaces.md` antes de construir o revisar, y aplicar este archivo a todos los textos de la interfaz (títulos, rótulos, botones, mensajes de error, de carga y de estado vacío, ayudas).
- Si la tarea mezcla ambas cosas, aplicar los dos modos en el mismo turno.
- Si `references/interfaces.md` no está disponible (por ejemplo, porque se copió solo este archivo), decirlo en una línea y aplicar como mínimo: sin rayas, sin cifras ni nombres inventados, sin residuo de chatbot, contraste legible, estados vacío, de carga y de error, y llamados a la acción con el verbo real.
- El objetivo es el lector humano. No busca evadir detectores de IA.

## Principios

1. **Conservar lo que el texto afirma.** No agregar cifras, nombres, fechas, citas, normas ni fuentes que no estén en el original o que no haya dado el usuario. Si falta un dato, preguntar o escribir una frase más simple. Agregar algo sin respaldo es un error; perder una afirmación también lo es, salvo que un patrón justifique el corte.
2. Cada frase que se conserva aporta algo que el lector no tenía.
3. Una señal pesa según lo raro que sería que un redactor cuidadoso la usara a propósito. Varias señales juntas valen más que una aislada.
4. **No esterilizar.** El resultado debe sonar a una persona concreta, no solo estar libre de señales.
5. Datos personales: nunca inventar casos realistas. Usar marcadores evidentes (`[NOMBRE]`, `[RUT]`, `[DNI]`, `Persona 1`), en línea con las leyes de protección de datos (por ejemplo, la Ley 21.719 en Chile o el RGPD en Europa).

## Fuerza de las señales

- **Fuertes, se corrigen ante una sola aparición:** patrones 1 a 5, 22 y 28.
- **Débiles solas, se corrigen solo si hay otras señales en el mismo pasaje:** 9, 10, 11, 21, 29 y un caso aislado de 25.
- **Regla dura en la versión final:** patrón 8 (sin rayas), salvo muestra del usuario.
- **Patrón 12:** el vocabulario vacío cuenta donde aparezca, salvo en su sentido técnico.
- **Resto:** criterio, según lo raro que sería en un redactor cuidadoso.

## Los 30 patrones

Los patrones 27 a 30 se agregaron en la versión 1.1. La numeración se mantiene estable para que los reportes antiguos sigan siendo válidos, por eso aparecen dentro de su familia y no al final.

### A. Escenificar en vez de afirmar

1. **Contraste "no X, sino Y".** Negar algo que nadie afirmó para dar peso ("No es solo un tablero, es una herramienta de gestión"). Afirmar directamente. Se mantiene si corrige una creencia real o si ambas mitades informan.
   - Antes: *No se trata solo de digitalizar, sino de transformar la forma en que trabajamos.*
   - Después: *El formulario reemplaza la planilla en papel y llega directo a la jefatura.*
2. **Cierres de una línea y fragmentos dramáticos.** Frases cortas que repiten lo anterior o enfatizan sin agregar ("Y eso lo cambia todo.", "Sin papeles. Sin demoras. Sin excusas."). Cortar la repetición o fundir los fragmentos en una afirmación concreta.
3. **Frases que suenan profundas.** Puntos comunes vestidos de aforismo ("Los datos son el nuevo petróleo", "Al final, lo importante son las personas"). Reemplazar por la afirmación específica.
4. **Preámbulos.** Anunciar el punto antes de decirlo o fingir franqueza: "A continuación veremos", "Vale la pena destacar que", "La conclusión es clara:", "Seamos honestos:", "Lo que nadie te dice es". Eliminar el preámbulo, no el contenido.
5. **Discutir con nadie.** Rebatir objeciones u opciones que no aparecen en ningún otro lugar ("Algunos podrían pensar que es un gasto innecesario; nada más lejos de la realidad"). Suelen ser restos de borradores. Eliminar la defensa; conservar las objeciones reales.
27. **Metáforas forzadas.** Imágenes inventadas que no agregan significado, metáforas mezcladas o una metáfora que se explica justo después ("La institución es un árbol cuyas raíces son los datos...; en otras palabras, ..."). Decir lo literal. Distinto del patrón 3 (aforismos hechos) y del 12 (vocabulario figurado de catálogo).
   - Antes: *Los datos son la savia que recorre cada rama de la organización y hace florecer las decisiones. Es decir, las jefaturas usan los reportes.*
   - Después: *Las jefaturas usan los reportes para decidir.*
28. **Preguntas retóricas que se responden solas.** Plantear una pregunta para contestarla en la frase siguiente: "¿El resultado? Menos papeleo.", "¿Qué hace bueno a un sistema? Simple: ...", "¿Y si...?", "Piénselo:". La pregunta no informa. Afirmar directamente. Se conservan las preguntas reales al lector y las de un formulario o una encuesta.

### B. Ritmo por regla

6. **Tríadas forzadas.** Tres elementos donde el contenido pide dos o cuatro ("eficiencia, transparencia y excelencia"). Mantener tres solo si hay tres partes distintas.
7. **Aperturas repetidas.** Frases seguidas que empiezan igual ("La plataforma permite... La plataforma ofrece... La plataforma facilita...") o cadenas de conectores al inicio de cada párrafo ("Además... Asimismo... Por otra parte... Finalmente..."). Fundir, variar o empezar por la acción. La repetición deliberada por ritmo es válida.
8. **Rayas.** La versión final no lleva raya (—), semirraya (–) ni `--` usado como raya. Usar coma, punto, dos puntos, paréntesis o reestructurar. Si la muestra del usuario las usa, igualar su frecuencia; ante la duda, preguntar. Se excluyen código, rutas, comandos y URL. Los rangos van con guion corto (2024-2026).
9. **Cautelas apiladas (débil sola).** Capas de matices que reparan una exageración previa ("podría eventualmente contribuir, en cierta medida, a..."). Conservar las cautelas que la fuente respalda, las precisiones de alcance, los avisos de seguridad y las correcciones reales.
10. **Calcos del inglés (débil sola).** Estructuras traducidas que delatan origen: "a nivel de" (sin nivel real), "jugar un rol", "hacer sentido", "en orden a", "es por esto que", "al final del día", "basado en" repetido. Usar la forma española natural ("en", "cumplir una función", "tener sentido", "para", "por eso"). Reemplaza el patrón de pares con guion del original en inglés, que no aplica al español.
11. **Pasiva sin actor y sujetos inanimados con verbos humanos (débil sola).** "Se realizarán mejoras", "la plataforma busca entender a las personas". Nombrar quién hace qué (el equipo, el área de soporte, la jefatura) cuando aclara.
29. **Tics de apertura (débil sola).** Adverbios o muletillas al inicio que le dicen al lector qué sentir en vez de mostrarlo: "Curiosamente,", "Notablemente,", "Fundamentalmente,", "En definitiva,", "Básicamente,", "Mira,", "Entonces," sin consecuencia real, "Creo que" ante un hecho. Empezar por el contenido. Distinto del patrón 4 (preámbulos de frase completa) y del 7 (repetir la misma apertura).

### C. Inflación y autoridad prestada

12. **Vocabulario vacío.** Señal donde aparezca: potenciar, impulsar, desbloquear, elevar, sumergirse, robusto, integral, holístico, sinergia, transformador, revolucionario, de vanguardia, sin fisuras, fluido, innovador, de última generación, poderoso, sin esfuerzo, crucial, clave y fundamental como muletilla, panorama, abanico, entramado, navegar (figurado), "en el corazón de", "llevar al siguiente nivel", "un antes y un después". Reemplazar por lo concreto.
   - Excepción de sentido técnico: "ecosistema" en sentido ecológico es legítimo; como metáfora tecnológica es señal.
   - Antes: *Potenciamos la gestión integral de la flota para llevarla al siguiente nivel.*
   - Después: *El sistema muestra en una sola vista qué vehículos están disponibles en cada sede.*
13. **Importancia inflada.** Hechos comunes presentados como hitos ("marca un hito", "un nuevo paradigma", "es un testimonio de", "sienta las bases", "el futuro de"). Incluye secciones fijas de "desafíos y perspectivas" y párrafos de despedida. Conservar el hecho, quitar la trascendencia y terminar en el último dato concreto.
14. **Conexiones vagas.** "Se vincula con", "está asociado a", "guarda relación con" sin decir cuál es la relación. Nombrarla solo si la fuente la da; si no, cortar.
15. **Gerundios colgantes.** Gerundios agregados al final que simulan profundidad sin evidencia: "..., contribuyendo así a fortalecer la gestión", "..., reflejando el compromiso institucional", "..., destacando la importancia de...". Conservarlos solo si la fuente lo respalda. Corregir también el gerundio de posterioridad, que además es incorrecto ("El incendio se inició a las 14:00, siendo controlado a las 18:00" → "...y fue controlado a las 18:00").
16. **Lenguaje de venta.** Redacción promocional sobre lugares, productos o instituciones. Decir qué es la cosa. En llamados a la acción, evitar "Comenzar", "Saber más", "Explorar", "Descubrir", "Probar ahora" y usar el verbo real ("Registrar solicitud", "Descargar planilla", "Ver informe del mes").
17. **Autoridad prestada.** "Los expertos señalan", "diversos estudios demuestran", listas de medios prestigiosos. Usar la fuente real si el texto la nombra; si no, cortar.
18. **Evitar "ser", "estar" y "tener".** "Se erige como", "funge como", "se posiciona como", "ostenta", "constituye" o "cuenta con" usados para no decir "es" o "tiene". Usar el verbo simple. "Cuenta con" y "constituye" aislados son normales en redacción formal; son señal cuando se acumulan.

### D. Formato por regla

19. **Énfasis decorativo.** Negritas sin razón, etiquetas en negrita en cada viñeta, MAYÚSCULAS para enfatizar. Quitar; convertir listas etiquetadas en prosa cuando las etiquetas no aportan.
20. **Títulos decorativos.** Mayúscula En Cada Palabra (en español solo va mayúscula inicial), emojis, flechas, separadores entre secciones, título superior que repite el título del documento. Nombrar el contenido real de la sección.
21. **Comillas como énfasis (débil sola).** Comillas para resaltar palabras comunes (el "nuevo" sistema). Quitar o reescribir.
   - **Las comillas tipográficas (curvas “ ” o angulares « ») no se marcan ni se cambian.** No son señal de IA en este criterio.

### E. Restos del chat y del borrador

22. **Residuo de chatbot.** Saludos, elogios, ofrecimientos y preguntas de cierre que envuelven el contenido: "¡Excelente pregunta!", "Espero que esto te sea útil", "No dudes en consultar", "En el dinámico mundo actual", "En un contexto cada vez más digital". Eliminar el envoltorio. Es la señal más certera.
30. **Cierres tranquilizadores.** Consuelo que nadie pidió: "Y está bien.", "No tiene nada de malo.", "No eres el único.", "Es completamente normal.". Supone que el lector necesita ánimo y le resta seriedad al texto. Hacer la afirmación y terminar. Se conserva en comunicaciones de apoyo explícitas (bienestar, contención) cuando el tono es el propósito.
23. **Avisos de límite de conocimiento y suposiciones.** "Según mi última actualización", "no hay información pública disponible", datos plausibles que rellenan vacíos. Decir qué no muestran las fuentes o cortar la frase.
24. **Título repetido en la primera frase.** Un párrafo de una línea que reformula el título antes del contenido. Eliminarlo.
25. **Escribir sobre el documento (un caso aislado es débil).** Narrar cómo se hizo el texto, qué reemplaza o cómo está organizado ("En esta sección se abordará...", "Como se mencionó anteriormente..."). Se conserva en registros de cambios y guías de migración, y también en créditos de fuentes y advertencias que cambian lo que el lector debe hacer.

### F. Escribir para el lector equivocado

26. **Reexplicar lo que el lector ya sabe.** En una respuesta, reconstruir antecedentes antes de llegar a la decisión. Empezar por la decisión y dejar solo el razonamiento que cambiaría la opinión del lector. Aplicar solo si la conversación es visible o el texto es claramente una respuesta; si no, preguntar o dejarlo.

## Cuándo no actuar

- Frases vigiladas dentro de citas, títulos, nombres propios o pasajes que discuten la frase misma.
- **Fórmulas protocolares** de cartas, oficios y resoluciones, que son convención y no señal: "Junto con saludar", "Por medio del presente", "Sin otro particular", "Saluda atentamente a usted", "El presente informe tiene por objeto", "Vistos" y "Considerando". Lo mismo para saludos y despedidas de correo.
- Lenguaje jurídico y normativo: no tocar términos legales, citas de leyes, decretos, artículos ni numeración.
- Texto escrito antes del 30 de noviembre de 2022.
- Por sí solos no delatan IA: gramática impecable, registro formal, un "sin embargo" aislado, una frase corta enfática, comillas tipográficas.
- **Textos informales** (chats, mensajería, reclamos, desahogos): dejarlos casi intactos salvo que aparezcan dos señales no relacionadas. Muletillas como "la verdad" u "oye" dentro de una frase son normales; la señal es un preámbulo independiente antes de una afirmación rutinaria. Conservar apartes, autocorrecciones y sentimientos mezclados.
- La ficción está exenta de la regla de no agregar hechos.

## Voz

- **Si hay muestra del usuario**, igualar largo de frases, vocabulario, puntuación, aperturas y transiciones. La muestra manda sobre los patrones, incluida la regla de rayas.
- **Sin muestra:** los textos de opinión o personales conservan opiniones, dudas, humor y apartes. Los textos técnicos, administrativos y normativos quedan neutros y llanos: claros, directos y sin marketing.
- En textos técnicos se repite el término exacto; no rotar sinónimos para evitar repetir.
- Variar el largo de las frases. Preservar las señales humanas: detalles específicos difíciles de inventar, tensiones no resueltas.

## Flujo

1. **Marcar señales.** Leer una vez y marcar cada patrón, de los más fuertes a los más débiles, incluida la repetición estructural entre párrafos.
2. **Borrador.** Conservar toda afirmación respaldada. Se puede acortar, fundir, dividir o reordenar, sin agregar hechos.
3. **Revisión.** Leer en voz alta. Confirmar que no se agregó ni perdió ninguna afirmación (revisar con más cuidado los cambios por 6, 9 y 19, que son los que más pierden información). Buscar las señales que más sobreviven: 1, 2, 6, 8, 15, 19 y 28.
4. **Versión final.** Reformular cada idea completa en vez de parchar frase por frase; reescribir los párrafos torpes alrededor de su punto central.

## Formato de salida

- **Texto pegado (por defecto):** tres partes breves: *Borrador*, *Señales que sobrevivieron* (lista corta con número de patrón) y *Versión final*.
- **Modo archivo:** leer el archivo completo antes de editar. Hacer todo el proceso, pero escribir solo la prosa final. No tocar bloques de código, código en línea, comandos, rutas, metadatos YAML, datos, destinos de enlaces ni citas normativas. Luego, un resumen breve de los cambios.
- **Modo integrado** (correos u oficios que redacta el agente, textos de interfaz, mensajes de commit, documentos): entregar solo el texto final.
- **Modo interfaz:** además, el reporte PASA/FALLA de `references/interfaces.md`.

Revisión final obligatoria antes de entregar: sin rayas, sin datos inventados y sin afirmaciones perdidas.
