## Modelo y configuración

- Modelo: Claude (Anthropic), con acceso al navegador para Dify
- Temperatura: por defecto
- Fecha de ejecución: 2026-12-15

## Prompt (versión v1)

```text
# P08 — Tres bases de conocimiento por perfil

## Objetivo
Separar la base de conocimiento en tres documentos según el público y hacer que el agente use solo la del perfil que elige el usuario.

[Ahora en base a todo haz 3 knowledges enfocados a bomberos y rescatistas, niños y civiles.
Seguimiento: sí (subirlas a Dify y conectar el agente por perfil).]
```

## Resultado obtenido

### Claude

Creó tres bases de conocimiento y las subió a Dify (separador "\n\n", máximo 2000 tokens; primero en modo Económico y después en Alta calidad con búsqueda semántica):

| Base en Dify | Archivo | Secciones / fragmentos | Perfiles que la usan |
|---|---|---|---|
| Incendios - Bomberos y rescatistas | KB1_Bomberos_y_rescatistas.md | 22 | Bombero, Protección civil |
| Incendios - Niñas y niños | KB2_Ninas_y_ninos.md | 22 | Niña o niño |
| Incendios - Civiles | KB3_Civiles.md | 24 | Mamá, papá o cuidador; Docente; Público general |

Cambió el flujo del agente a: Inicio (perfil) → nodo de condición "¿Qué perfil?" → base que corresponde → "Unir fragmentos" (agregador de variables) → LLM "Chispita" → Respuesta.

- La base de bomberos es técnica: detección y alarmas (Guías IV y VI de la NOM-002-STPS-2010), rociadores, riesgo, gas, búsqueda de víctimas, atención inicial y protección de datos en la operación.
- La base de niños usa frases cortas sin asustar: gatear bajo el humo, puerta caliente, "Detente, tírate y rueda", no esconderse, 911, cohetes, "tus datos son tuyos" y preguntas de práctica.
- La base de civiles es práctica: qué hacer, extintor, detectores, CO, gas, cocina, plan familiar, adultos mayores, padres, docentes, pequeños negocios (NOM-002) y señales.

## Verificación

| Afirmación verificable | Fuente primaria | Clasificación |
|---|---|---|
| Niños pequeños suelen esconderse bajo la cama o en el clóset; menores de 5 años necesitan un adulto para salir | Recomendaciones de seguridad infantil en incendios; Protección Civil CDMX | Parcialmente correcta (fuente secundaria) |
| Si la ropa se prende: no correr, tirarse al piso, taparse la cara y rodar | SRE, infografía "¿Qué hacer en caso de incendio?"; CENAPRED, "Incendios urbanos" | Correcta |
| Sábana blanca como señal de auxilio en pisos altos | Protección Civil CDMX y CENAPRED | Correcta |
| Detectores de calor de temperatura fija: 58–79 °C, 80–121 °C y 122–162 °C | NOM-002-STPS-2010, Guía de Referencia IV | Correcta |
| Prueba anual de detectores de humo y calor; semestral de flama | NOM-002-STPS-2010, Guía de Referencia VI | Correcta |
| La quema agropecuaria requiere Aviso de uso del fuego y que no haya incendios en 10 km | NOM-015-SEMARNAT/AGRICULTURA-2023 | Correcta |

Tasa de error de esta respuesta: 0 % de afirmaciones incorrectas (0 de 6); 1 de 6 apoyada en fuente secundaria

## Evaluación

**Qué funcionó:** Cada público recibe solo su base, porque la elección se hace con una condición fija antes del modelo y no la decide el modelo. Cada sección quedó como un fragmento completo. En las pruebas de P04, las citas muestran KB2 para niños, KB3 para público general y KB1 para bomberos.

**Qué falló:** La lista de la profesora pide "bomberos, padres de familia y ciudadano promedio"; en esta versión padres está dentro de Civiles (sección 15) y niños quedó aparte. Con índice Económico (búsqueda por palabras clave) no se encontraron las secciones de extintores y detectores en las pruebas; se corrigió con búsqueda semántica.

**Qué cambiaré en la siguiente versión:** Agregar una base solo para padres de familia y un perfil "Empresa o centro de trabajo".

## Historial de versiones

| Versión | Fecha | Cambio realizado | Resultado del cambio |
|---|---|---|---|
| v1 | 2026-12-15 | Tres bases y flujo con condición por perfil (índice Económico) | 22, 22 y 24 fragmentos; en pruebas, la búsqueda falló en 2 de 10 casos |
| v2 | 2026-12-15 | Bases recreadas en la nueva cuenta de Dify y pasadas a índice de Alta calidad (búsqueda semántica, gemini-embedding-001) | La búsqueda trae la sección correcta en los casos que fallaban (extintores, detectores, flashover); 10 de 10 casos cumplen (ver P04) |

## Datos usados

Cumple la sección 5 de la política de datos del proyecto: sí, porque las bases solo contienen información pública sobre incendios y normas; no contienen datos personales.

Confirmo que este prompt cumple la sección 5 de la política de datos del proyecto: sí.
