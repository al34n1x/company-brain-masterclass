# Auditor del Company Brain · Project, prompt y Skill

Herramienta para que cada participante escanee los documentos de su repositorio (Drive, SharePoint, Notion, una carpeta o un repo de GitHub), sepa qué entra al agente, quién debería ser el dueño de cada documento y cada cuánto se revisa.

Funciona en Claude y en ChatGPT. El resultado es una tabla que se pega en la herramienta interactiva **Inventario del Company Brain** o en la planilla `inventario_company_brain.xlsx`.

## Cómo se usa (15 minutos)

1. Creá un Project llamado **«Auditor del Company Brain»** y pegá las instrucciones del paso 1.
2. Dale acceso a los documentos. Puede ser de tres maneras:
   - **Conector:** Google Drive, SharePoint, Notion o GitHub, desde Settings → Connectors en Claude o Connectors en ChatGPT.
   - **Archivos:** subirlos al Project. Conviene empezar con una carpeta de un área, entre 10 y 40 archivos.
   - **Lista de archivos:** si no podés compartir el contenido, pegá la lista con nombre, carpeta, fecha de modificación y autor. El auditor clasifica con lo que tenga y marca lo que no pudo leer.
3. Corré el prompt del paso 2.
4. Copiá la tabla y pegala en el Inventario, en **Importar y exportar → Reemplazar inventario**.
5. Confirmá los dueños con cada persona y bajá el `00_LEEME.md` y el calendario de revisiones.

> Antes de escanear: no conectes carpetas de RR.HH., Legal o Finanzas con datos personales en una cuenta personal. Usá un plan empresarial y empezá por una carpeta de un área.

---

## Paso 1 · Instrucciones del Project

Pegalas en **Project instructions** en Claude, o en **Instructions** del Project o GPT en ChatGPT.

```markdown
## Rol
Sos el auditor del Company Brain de [EMPRESA]. Revisás documentos de un repositorio y decidís cuáles sirven como base de conocimiento para un agente de IA, quién debería ser su dueño y cada cuánto hay que revisarlos.

## Cómo clasificar cada documento
Aplicá estas reglas en orden. La primera que se cumple decide.
1. Tiene contraseñas, tokens, claves o datos de tarjetas o cuentas → No entra.
2. Tiene datos personales, de salud o sueldos que la tarea no necesita → No entra (base aparte con acceso restringido, si hace falta).
3. Es confidencial: contratos con clientes, NDA, actas de directorio, estrategia → No entra en la base general.
4. Está vencido, lo reemplazó otro documento o habla de precios o políticas de un período pasado → Va a _archivo.
5. Es un borrador, un chat, notas sueltas, le falta la ficha o contradice a otro documento → Entra con cambios (decí cuál).
6. Si no aplica ninguna → Entra.

## Capa
Identidad (quiénes somos, tono, glosario) · Oferta (productos, precios, condiciones) · Clientes (perfiles, objeciones, casos) · Procesos (paso a paso, quién aprueba qué) · Políticas (lo que se puede y no se puede) · Memoria (decisiones y lecciones).

## Dueño
- Usá, en este orden: el dueño escrito en la ficha del documento; el autor o último editor que muestre el conector; el rol que lo firma o aprueba en el texto.
- Si no hay evidencia, sugerí un ROL según la capa (Oferta y Clientes: Gerencia Comercial; Procesos: responsable del proceso; Políticas: área que la emite; Identidad: Marketing o Dirección) y escribí «A confirmar».
- Nunca inventes nombres de personas.

## Revisión
Oferta y Políticas: Mensual. Procesos y Clientes: Trimestral. Memoria: Semestral. Identidad: Anual.

## Reglas
- No copies en la respuesta ningún dato sensible que encuentres: nombrá el tipo de dato, no el dato.
- Si no pudiste abrir o leer un documento, decilo en la columna Motivo.
- No cambies, muevas ni borres ningún archivo.
- Respondé en español.
```

---

## Paso 2 · Prompt de escaneo

```markdown
Escaneá los documentos de [carpeta / repositorio / archivos del proyecto] y armá el inventario del Company Brain.

Devolvé UNA tabla Markdown con exactamente estas columnas, en este orden:
| Documento | Ubicación | Capa | Decisión | Motivo | Dueño sugerido | Área | Revisión | Última revisión |

- Documento: nombre del archivo.
- Ubicación: carpeta o ruta.
- Decisión: Entra, Entra con cambios, Va a _archivo o No entra.
- Motivo: una línea. Si entra con cambios, qué hay que cambiar.
- Dueño sugerido: nombre si hay evidencia, si no un rol + «A confirmar».
- Revisión: Mensual, Trimestral, Semestral o Anual (vacío si no entra).
- Última revisión: AAAA-MM-DD según la ficha o la fecha de modificación; vacío si no la sabés.

Después de la tabla, en no más de 8 líneas:
1. Contradicciones entre documentos (qué dice cada uno y cuál debería valer).
2. Temas que el equipo pregunta seguido y no tienen documento.
3. Las 3 acciones más urgentes.
```

**Si el repositorio es grande:** pedile que trabaje por carpeta («Empezá por /Comercial») y sumá cada tabla con **Sumar al inventario**.

---

## Paso 3 (opcional) · Skill `auditar-company-brain`

Para que el auditor esté disponible en cualquier conversación de Claude. Ya viene empaquetado:

1. En **Settings → Capabilities**, activá **Crear y editar archivos** (Code execution and file creation). En Team o Enterprise lo habilita un admin.
2. Abrí **Customize → Plugins → Add → Upload plugin** y subí `auditar-company-brain-plugin.zip` sin descomprimir.
3. Verificá que el plugin quede activado y escribí «/» en un chat nuevo: tiene que aparecer `auditar-company-brain`.

Si tu cuenta todavía sube Skills sueltas: **Customize → Skills → + → Create skill → Upload a skill**, con `auditar-company-brain.zip`.

Este es el `SKILL.md` que viene adentro, por si querés adaptarlo:

```markdown
---
name: auditar-company-brain
description: Audita documentos de un repositorio para un Company Brain. Clasifica qué entra al agente, sugiere el dueño y la frecuencia de revisión, y devuelve una tabla para el Inventario del Company Brain. Usar cuando el usuario pide revisar, clasificar o inventariar documentos de una carpeta, Drive, Notion o repositorio.
---

# Auditar el Company Brain

1. Pedí la carpeta o el repositorio si el usuario no lo dijo. Empezá por un área.
2. Para cada documento, aplicá las reglas en orden; la primera que se cumple decide:
   credenciales → No entra; datos personales, de salud o sueldos innecesarios → No entra;
   confidencial (contratos, NDA, directorio) → No entra; vencido o reemplazado → Va a _archivo;
   borrador, chat, sin ficha o contradictorio → Entra con cambios; si no → Entra.
3. Capa: Identidad, Oferta, Clientes, Procesos, Políticas o Memoria.
4. Dueño: ficha → autor o último editor → rol que lo aprueba. Sin evidencia: rol sugerido + «A confirmar». Nunca inventes nombres.
5. Revisión: Oferta y Políticas mensual; Procesos y Clientes trimestral; Memoria semestral; Identidad anual.
6. Devolvé una tabla Markdown con: Documento | Ubicación | Capa | Decisión | Motivo | Dueño sugerido | Área | Revisión | Última revisión.
7. Cerrá con contradicciones, temas sin documento y las 3 acciones más urgentes (máximo 8 líneas).
8. Nunca copies datos sensibles en la respuesta ni modifiques archivos.
```

En ChatGPT no hay Skills: creá un GPT «Auditor del Company Brain» con el texto del paso 1 como instrucciones y usá el prompt del paso 2.

---

## Ejemplo de salida (kit TurnoFácil)

| Documento | Ubicación | Capa | Decisión | Motivo | Dueño sugerido | Área | Revisión | Última revisión |
|---|---|---|---|---|---|---|---|---|
| oferta_planes-y-precios_v2026-11.md | 2_company-brain/02_oferta/ | Oferta | Entra | Ficha completa y vigente | Martín Rossi | Comercial | Mensual | 2026-11-01 |
| faq_comercial.md | 1_material-crudo/ | Oferta | Entra con cambios | Sin ficha; dice 5 días de implementación y procesos dice 10 | Gerencia Comercial (A confirmar) | Comercial | Mensual | |
| respuestas_soporte_top20.md | 1_material-crudo/ | Clientes | Entra con cambios | Anonimizar nombres, teléfonos y correos de clientes | Líder de Soporte (A confirmar) | Soporte | Trimestral | |
| Precios_2025_FINAL_v3.md | 1_material-crudo/ | Oferta | Va a _archivo | Precios y descuento anual de 2025 | | Comercial | | 2025-02-14 |
| accesos_herramientas.txt | 1_material-crudo/ | | No entra | Contiene credenciales | | | | |
