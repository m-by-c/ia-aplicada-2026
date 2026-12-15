## Modelo y configuración

- Modelo: Claude (Anthropic), con búsqueda web y acceso al navegador para Dify
- Temperatura: por defecto
- Fecha de ejecución: 2026-12-15

## Prompt (versión v3)

```text
# P06 — Base de conocimiento de incendios con normativa mexicana

## Objetivo
Obtener la base de conocimiento del agente sobre incendios y detección, apoyada en normas mexicanas vigentes y en fuentes oficiales dadas por la alumna, separada en secciones para que Dify la fragmente por tema.

[v1: Usando mi cuenta de Dify necesito que me ayudes a crear un agente chat box de aprendizaje sobre incendios y detección dirigido a bomberos, protección civil, padres, niños, etc. Utiliza lo aprendido en los laboratorios.
v2: Utiliza normas regidas por México etc. para el knowledge.
v3: Fuentes: dof.gob.mx/normasOficiales/4228/stps/stps.htm; amraci.org NMX-S-066-SCFI-2015; platiica.economia.gob.mx/normalizacion/nom-002-stps-2010; proteccioncivil.cdmx.gob.mx (¿Qué hacer ante un incendio y cómo prevenirlo?); gob.mx/cenapred (Si observas fuego cercano a tu vivienda...); consulmex.sre.gob.mx infografía de incendio; platiica.economia.gob.mx/normalizacion/nom-154-scfi-2005; hdi.com.mx/blog/prevencion/como-usar-un-extintor]
```

## Resultado obtenido

### Claude

Entregó la guía "Guía educativa de incendios y detección con normativa mexicana (GID-MX-01)" de 28 secciones, una por tema, separadas por línea en blanco, y la subió a Dify como base de conocimiento (separador "\n\n", máximo 2000 tokens, 28 fragmentos). Contenido principal:

- Clases de fuego A, B, C, D y K y fuego incipiente según la NOM-002-STPS-2010 (4.11 y 4.12), y qué agente sirve para cada clase (Guía de Referencia VII).
- Extintores en centros de trabajo: 1 por cada 300 m² (riesgo ordinario) o 200 m² (alto), distancias máximas de 23, 15 y 10 m, altura máxima de 1.50 m, revisión mensual y mantenimiento anual con la NOM-154-SCFI-2005.
- Detectores: 1 por cada 80 m² con separación máxima de 9 m (Guía IV) y periodos de prueba (Guía VI).
- Rociadores automáticos (NMX-S-066-SCFI-2015, voluntaria, basada en NFPA 13).
- Fases del fuego, sábana blanca, azotea, sal o bicarbonato para aceite y distancia de 1 m (Protección Civil CDMX y CENAPRED); 7 pasos del extintor (Bomberos CDMX vía HDI); plan familiar y adultos mayores (SRE).
- Correcciones detectadas al investigar: la NOM-003-SEGOB-2011 ahora se llama NOM-003-SSPC-2011, y la NOM-015-SEMARNAT/SAGARPA-2007 fue sustituida por la NOM-015-SEMARNAT/AGRICULTURA-2023.
- Aclaró que las NOM de la STPS aplican a centros de trabajo y que para casas no hay NOM que obligue a tener detectores (se presentan como recomendación).

Nota de Claude: la página del CENAPRED "Si observas fuego cercano a tu vivienda..." no pudo abrirse y solo se usó su mensaje principal; de la NMX-S-066 solo se leyó la primera parte del documento.

## Verificación

| Afirmación verificable | Fuente primaria | Clasificación |
|---|---|---|
| Un extintor por cada 300 m² en riesgo ordinario y 200 m² en riesgo alto | NOM-002-STPS-2010, 7.17: https://dof.gob.mx/normasOficiales/4228/stps/stps.htm | Correcta |
| Altura máxima del extintor 1.50 m | NOM-002-STPS-2010, 7.17 f | Correcta |
| Simulacros: 1 al año en riesgo ordinario y 2 en riesgo alto | NOM-002-STPS-2010, 5.7 y capítulo 10; Guía informativa STPS | Correcta |
| Riesgo alto desde 3,000 m² construidos o 1,400 L de líquidos inflamables | NOM-002-STPS-2010, Apéndice A, Tabla A.1 | Correcta |
| Prueba hidrostática cada 5 años y vida útil de 20 años en CO2 | NOM-002-STPS-2010, Guía de Referencia VII | Correcta |
| NOM-154-SCFI-2005 vigente para mantenimiento y recarga de extintores | https://platiica.economia.gob.mx/normalizacion/nom-154-scfi-2005/ | Correcta |
| NOM-003-SEGOB-2011 cambió su nomenclatura a NOM-003-SSPC-2011 | PROY-NOM-003-SSPC-2026, Catálogo Mexicano de Normas | Correcta |
| NOM-015-SEMARNAT/AGRICULTURA-2023 publicada el 1-12-2023, en vigor el 29-5-2024 | https://platiica.economia.gob.mx/normalizacion/nom-015-semarnat-agricultura-2023/ | Correcta |
| NMX-S-066-SCFI-2015: RTI de 50 o menos para respuesta rápida, alarma en 5 minutos | https://amraci.org/wp-content/uploads/2018/02/NMX-S-066-SCFI-2015-FINAL.pdf | Correcta |
| En México los incendios urbanos se originan principalmente por fallas eléctricas y fugas de gas L.P. | CENAPRED, infografía "Incendios urbanos" | Correcta |
| Los extintores de CO2 no tienen manómetro | Protección Civil CDMX y CENAPRED, "¿Qué hacer ante un incendio y cómo prevenirlo?" | Correcta |
| Dejar el extintor acostado indica que debe recargarse | HDI Seguros (con información de Bomberos CDMX): https://www.hdi.com.mx/blog/prevencion/como-usar-un-extintor/ | Parcialmente correcta (fuente secundaria) |

Tasa de error de esta respuesta: 0 % de afirmaciones incorrectas (0 de 12); 1 de 12 apoyada en fuente secundaria

## Evaluación

**Qué funcionó:** Al pedir normas mexicanas y dar fuentes concretas, la guía pasó de recomendaciones generales a números con numeral de norma. La investigación detectó dos normas que habían cambiado de nombre o sido sustituidas.

**Qué falló:** La primera carga partió algunas secciones en dos fragmentos (límite de 1000 tokens) y la búsqueda por palabras clave no siempre encuentra la sección correcta. Una página de CENAPRED no pudo abrirse.

**Qué cambiaré en la siguiente versión:** Subir el límite a 2000 tokens (ya aplicado), pasar a índice de Alta calidad (aplicado el 2026-12-15 en la cuenta nueva, ver P04 y P08) y verificar la página del CENAPRED directamente.

## Historial de versiones

| Versión | Fecha | Cambio realizado | Resultado del cambio |
|---|---|---|---|
| v1 | 2026-12-15 | Guía general de 24 secciones sin normas específicas | 26 fragmentos; búsqueda débil |
| v2 | 2026-12-15 | Normas mexicanas vigentes con numerales | 27 secciones; NOM-003 y NOM-015 corregidas |
| v3 | 2026-12-15 | Fuentes de la alumna integradas y sección de rociadores | 28 secciones, 28 fragmentos; después se separó en 3 bases por perfil (P08) |

## Datos usados

Cumple la sección 5 de la política de datos del proyecto: sí, porque solo usa normas y publicaciones públicas; no contiene datos personales.

Confirmo que este prompt cumple la sección 5 de la política de datos del proyecto: sí.
