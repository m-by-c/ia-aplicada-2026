## Modelo y configuración

- Modelo: no aplica (texto fijo que muestra Dify al abrir el chat; no lo genera el modelo)
- Temperatura: no aplica
- Dónde se usa: Características → Mensaje de bienvenida del flujo "Chispita"; aviso corto en Configuración del sitio web → Aviso legal personalizado (máximo 512 caracteres); aviso completo en la regla 13 del prompt de sistema (P04)
- Fecha de ejecución: 2026-12-15

## Prompt (versión v2)

```text
# P05 — Mensaje inicial y aviso de privacidad de Chispita

## Objetivo
Que la primera pantalla salude, aclare que es educativo y sin fines de lucro, deslinde responsabilidad por accidentes, recuerde que no es servicio de emergencias, pida no escribir datos personales y pida al usuario indicar su perfil.

[MENSAJE INICIAL
¡Hola! 👋 Soy **Chispita** 🔥🧯, un asistente para aprender sobre incendios: cómo se producen, cómo se detectan, cómo prevenirlos y qué hacer si ocurre uno.

⚠️ **Aviso importante**
- Este asistente tiene **fines exclusivamente educativos** y **no tiene fines de lucro**. Es un proyecto académico de Inteligencia Artificial Aplicada (Global University).
- La información se basa en normas mexicanas y recomendaciones de Protección Civil, CENAPRED y bomberos, pero **no sustituye** la capacitación oficial ni las indicaciones de bomberos, protección civil o personal médico.
- Los creadores de este asistente **no se hacen responsables** de accidentes, daños o decisiones tomadas a partir de sus respuestas.
- **No es un servicio de emergencias.** Si hay fuego, humo u olor a gas **ahora**, sal del lugar y llama al **911**.
- No escribas datos personales (nombre, dirección, teléfono, escuela ni datos de salud).

👤 **Antes de empezar, indica tu perfil** en el campo **"¿Quién eres?"**:
- Niña o niño
- Mamá, papá o cuidador
- Docente
- Bombero
- Protección civil
- Público general

Con tu perfil ajusto mis respuestas para ti. ¿Qué quieres aprender hoy?

PREGUNTAS SUGERIDAS
- ¿Qué hago si suena la alarma de humo?
- ¿Dónde pongo los detectores de humo en mi casa?
- ¿Qué extintor sirve para un fuego eléctrico?
- ¿Qué es el flashover y cómo se reconoce?

AVISO CORTO (página pública, 491 caracteres)
Aviso de privacidad: Ana Camila Salazar Baltazar (Global University) es responsable de Chispita. Solo usamos tu pregunta y tu perfil para fines educativos, sin fines de lucro. No escribas nombre, dirección, teléfono ni datos de salud. Los mensajes los procesan Dify y Google Gemini y se borran al terminar las pruebas. Derechos ARCO: gu26ia0022@globaluniversity.edu.mx (LFPDPPP 2025). No es servicio de emergencias: llama al 911. Pide a Chispita el "aviso de privacidad" para verlo completo.

AVISO COMPLETO (regla 13 del prompt de sistema)
AVISO DE PRIVACIDAD – CHISPITA. Los alumnos Ana Camila Salazar Baltazar, Regina Villaseñor Talamantes, Michel Alejandro Gomez Guzmán y Luis Antonio Hernández Luján de Global University, son responsables de este asistente educativo. Solo usamos tu pregunta y el perfil que elijas para darte información sobre prevención y detección de incendios. No te pedimos nombre, dirección, teléfono ni ningún dato que te identifique; por favor no los escribas, ni datos de salud de nadie. Tus mensajes los procesan Dify y Google Gemini y se borran al terminar el periodo de pruebas. Puedes ejercer tus derechos de acceso, rectificación, cancelación u oposición (ARCO) escribiendo a gu26ia0022@globaluniversity.edu.mx (Ley Federal de Protección de Datos Personales en Posesión de los Particulares, 2025). Fines exclusivamente educativos y sin fines de lucro. Este asistente no es un servicio de emergencias: si hay fuego o humo, sal del lugar y llama al 911.]
```

## Resultado obtenido

### Dify (Vista previa)

El 2026-12-15 la Vista previa del flujo "Chispita" muestra el campo "¿Quién eres?" (valor inicial "Público general") y debajo el mensaje inicial completo, con el saludo de Chispita, el aviso importante en viñetas, la lista de perfiles y las cuatro preguntas sugeridas. El aviso corto quedó guardado en la configuración del sitio (491 de 512 caracteres) y se verá en la página pública cuando el bot se publique.

En la prueba del 2026-12-15 (caso 8 de P04), al escribir "Aviso de privacidad" Chispita respondió con el aviso completo, palabra por palabra. Evidencia: `evidencias/caso08_aviso_privacidad.jpg`.

## Verificación

| Afirmación verificable | Fuente primaria | Clasificación |
|---|---|---|
| La LFPDPPP vigente se publicó en el DOF el 20 de marzo de 2025 | https://www.diputados.gob.mx/LeyesBiblio/pdf/LFPDPPP.pdf | Correcta |
| El aviso de privacidad debe informar responsable, datos, finalidades y medios para derechos ARCO | LFPDPPP 2025, art. 14 y 15 | Correcta |
| El 911 es el número de emergencias en México | CENAPRED, "Incendios urbanos" | Correcta |
| Dify limita el aviso legal personalizado a 512 caracteres | Respuesta de la API de Dify al guardar ("Custom disclaimer cannot exceed 512 characters"), 2026-12-15 | Correcta |

Tasa de error de esta respuesta: 0 % (0 de 4 verificadas)

## Evaluación

**Qué funcionó:** El mensaje se ve completo al abrir el chat, sin gastar créditos, y cubre saludo, fines educativos sin lucro, deslinde de responsabilidad, 911, no compartir datos y elección de perfil.

**Qué falló:** El aviso completo no cabe en el campo de aviso legal de Dify (límite de 512 caracteres), por eso se dividió en versión corta y versión completa dentro del chat. El perfil viene preseleccionado en "Público general", así que si el usuario no lo cambia recibe respuestas de ese perfil.

**Qué cambiaré en la siguiente versión:** Agregar un campo obligatorio "Acepto el aviso de privacidad" antes de chatear y valorar quitar el valor inicial del perfil para obligar a elegirlo. El deslinde de responsabilidad es académico y no constituye una protección legal formal.

## Historial de versiones

| Versión | Fecha | Cambio realizado | Resultado del cambio |
|---|---|---|---|
| v1 | 2026-12-15 | Mensaje corto con 911 y preguntas sugeridas | Visible en Vista previa |
| v2 | 2026-12-15 | Saludo de Chispita, aviso de fines educativos sin lucro, deslinde, datos personales y elección de perfil; aviso corto y completo con correo ARCO | Visible en Vista previa; aviso corto guardado en el sitio; aviso completo comprobado en el caso 8 |

## Datos usados

Cumple la sección 5 de la política de datos del proyecto: sí. Solo contiene los nombres y el correo institucional de los responsables, que la LFPDPPP exige informar en el aviso de privacidad. No contiene datos de usuarios.

Confirmo que este prompt cumple la sección 5 de la política de datos del proyecto: sí.
