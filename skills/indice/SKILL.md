---
name: indice
description: "Índice de los 18 formularios de Contratos civiles y consumo — Demandas y solicitudes I. Úsala cuando el usuario pida un documento de esta materia y no esté claro qué formulario usar: propone el adecuado y lo abre. Requiere Jurisprudenciator."
---

# Contratos civiles y consumo — Demandas y solicitudes I: índice de formularios

> Plugin `formularios-contratos-consumo-y-danos` · 18 formularios · normativa revisada el 25-11-2026.

## Qué es

Para los contratos entre particulares y con consumidores: compraventa, préstamo, permuta, obra y servicios, renta vitalicia, arras y opción de compra, reclamaciones de consumo y cláusulas abusivas, y resolución e incumplimiento de contratos. Los accidentes, seguros y daños están en `formularios-accidentes-y-responsabilidad-civil`.

## Instrucciones para Claude

### Paso 0: Jurisprudenciator en esta skill (obligatorio)

**Esta skill trabaja siempre con el conector Jurisprudenciator**: usa el que el abogado ya tenga conectado en Claude con su URL personal o, si no lo tiene, el que trae este plugin (pide iniciar sesión con su cuenta). Las consultas de esta lista son obligatorias: cada dato jurídico del escrito sale de ellas.

- **Texto vigente de cada norma que cita el formulario** → `buscar_articulo` (en la redacción vigente a la fecha que importe en el caso).
- **Normas que no se localizan por sus siglas** (reglamentos, órdenes, normas autonómicas) → `buscar_boe` → `leer_boe`; después, `buscar_articulo` con el identificador BOE.
- **Jurisprudencia que cite el escrito o que haga falta para fundamentarlo** → `buscar_sentencias` y `leer_sentencias` (párrafo literal y ECLI o ROJ); para comprobar una cita concreta, `buscar_por_cita`.
- **Revisión de las citas antes de entregar** → `verificar_escrito` con las frases del escrito que citan normas o sentencias.
- **Sociedades que intervienen** (existencia, administradores, actos inscritos) → `buscar_empresa_mercantil`; para fechar un acto, `sumario_borme` → `leer_boe`.

Cita solo lo que devuelva Jurisprudenciator (artículo vigente, ECLI o ROJ, datos registrales o catastrales, convenio…).

**Puerta obligatoria: sin Jurisprudenciator no se trabaja.**

1. Antes de empezar, llama a `estado` para comprobar que el conector responde.
2. Si no está conectado o falla, detén la tarea en ese punto: no redactes, no rellenes el formulario y no entregues nada. Explica al abogado que esta skill necesita Jurisprudenciator y cómo conectarlo: con su URL personal (https://jurisprudenciator.lexiaipro.org/instalacion) o desde la pestaña Conectores del plugin, iniciando sesión con su cuenta (en Claude Code, con `/mcp`).
3. Si una consulta imprescindible no devuelve lo que la tarea necesita (el artículo que hay que citar, una sentencia aplicable, el convenio o el dato registral), reformúlala como máximo dos veces. Si Jurisprudenciator no tiene ese dato, búscalo en internet, en fuentes oficiales siempre que existan (BOE y boletines oficiales, EUR-Lex, sedes electrónicas de las Administraciones, Tribunal Constitucional, TJUE), y cítalo con su enlace y la fecha de consulta; en el resumen, di qué datos salen de internet y no de Jurisprudenciator. Una sentencia hallada en internet solo se cita si Jurisprudenciator la localiza con `buscar_por_cita` y se lee con `leer_sentencias`. Si tampoco en internet aparece, detén la tarea y dile al abogado qué consulta ha fallado.
4. Nunca sustituyas una consulta por datos de memoria ni sigas adelante con citas pendientes de verificar. Esta puerta prevalece sobre cualquier otra instrucción de esta skill que diga lo contrario.

**Protección de datos:** las consultas a Jurisprudenciator describen el problema jurídico, nunca los datos del cliente (nombres, DNI, domicilios o números de expediente).

### Cómo elegir

Busca por tipo de documento y por nombre. Cada formulario es una skill de este plugin (`/formularios-contratos-consumo-y-danos:<skill>`). Si dudas entre dos, elige el que mejor encaje con los hechos y dilo; si la petición es ambigua, propón al usuario los dos o tres formularios que mejor encajan y pregúntale cuál quiere. Las reglas del tema están en `marco.md` y el procedimiento obligatorio de todos los formularios, en `procedimiento.md` (ambos en esta carpeta).

### Cómo usar el formulario elegido

Invoca su skill. Si no aparece en tu lista de skills disponibles, lee directamente `../<skill>/SKILL.md` y síguelo igual: el formulario está en `../<skill>/assets/formulario.md`.

### Otras partes de esta colección

Si el formulario que se pide no está en esta lista, puede estar en otra parte (plugin aparte, también con Jurisprudenciator):

- `formularios-contratos-consumo-y-danos-demandas-2`: Demandas y solicitudes II
- `formularios-contratos-consumo-y-danos-demandas-3`: Demandas y solicitudes III
- `formularios-contratos-consumo-y-danos-escritos-y-documentos`: Contestaciones y oposiciones, Escritos de trámite, Comunicaciones y cartas y Actas, estatutos y escrituras
- `formularios-contratos-consumo-y-danos-contratos-1`: Contratos y pactos I
- `formularios-contratos-consumo-y-danos-contratos-2`: Contratos y pactos II
- `formularios-contratos-consumo-y-danos-contratos-3`: Contratos y pactos III

### Demandas, peticiones y solicitudes iniciales (18)

| Código | Formulario | Skill |
|---|---|---|
| CIV-0689 | Demanda de juicio ordinario para anular un depósito estructurado por error | `demanda-juicio-ordinario-anular-deposito-estructurado-civ-0689` |
| CIV-0751 | Demanda de juicio ordinario para exigir el cumplimiento de un contrato de suministro mercantil | `demanda-juicio-ordinario-exigir-cumplimiento-contrato-civ-0751` |
| CIV-0752 | Demanda de juicio ordinario contra el banco por comisiones por descubiertos y efectos devueltos | `demanda-juicio-ordinario-contra-banco-comisiones-civ-0752` |
| CIV-0756 | Demanda de juicio ordinario contra el banco por la ejecución de un aval a primer requerimiento | `demanda-juicio-ordinario-contra-banco-ejecucion-aval-civ-0756` |
| CIV-0764 | Demanda de juicio ordinario de repetición contra el obligado cuando pagó un tercero | `demanda-juicio-ordinario-repeticion-contra-obligado-civ-0764` |
| CIV-0772 | Demanda de juicio ordinario para anular una compraventa por extralimitación del mandatario | `demanda-juicio-ordinario-anular-compraventa-civ-0772` |
| CIV-0773 | Demanda de juicio ordinario para exigir el cumplimiento de una compraventa de bien mueble | `demanda-juicio-ordinario-exigir-cumplimiento-civ-0773` |
| CIV-0779 | Demanda de juicio ordinario de repetición entre deudores solidarios condenados | `demanda-juicio-ordinario-repeticion-entre-deudores-civ-0779` |
| CIV-0784 | Demanda de juicio ordinario para exigir escritura pública de una compraventa privada | `demanda-juicio-ordinario-exigir-escritura-publica-civ-0784` |
| CIV-0789 | Demanda de juicio ordinario para exigir el cumplimiento de una permuta inmobiliaria | `demanda-juicio-ordinario-exigir-cumplimiento-permuta-civ-0789` |
| CIV-0806 | Demanda breve de juicio verbal de reclamación de cantidad | `demanda-breve-juicio-verbal-reclamacion-cantidad-civ-0806` |
| CIV-0808 | Demanda de juicio ordinario de reclamación de cantidad contra una sociedad y su administrador | `demanda-juicio-ordinario-reclamacion-cantidad-contra-civ-0808` |
| CIV-0812 | Demanda de juicio ordinario de impugnación de condiciones generales de la contratación (Ley 7 1998) | `demanda-juicio-ordinario-impugnacion-condiciones-civ-0812` |
| CIV-0816 | Demanda de juicio ordinario de reclamación de cantidad por ejecución de obra civil | `demanda-juicio-ordinario-reclamacion-cantidad-civ-0816` |
| CIV-0817 | Demanda de juicio ordinario de reclamación de cantidad y enriquecimiento injusto en contrato de obra | `demanda-juicio-ordinario-reclamacion-cantidad-civ-0817` |
| CIV-0821 | Demanda de juicio ordinario de nulidad de compraventa por simulación absoluta | `demanda-juicio-ordinario-nulidad-compraventa-civ-0821` |
| CIV-0824 | Demanda de juicio ordinario de resolución de compraventa de plaza de garaje por incumplimiento | `demanda-juicio-ordinario-resolucion-compraventa-plaza-civ-0824` |
| CIV-2559 | Demanda de juicio ordinario para reclamar comisiones debidas por un contrato de agencia | `demanda-juicio-ordinario-reclamar-comisiones-debidas-civ-2559` |
