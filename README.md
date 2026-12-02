# Company Brain · Masterclass

Materiales para los alumnos del workshop **Company Brain** de Senpai Academy.

Un Company Brain es la base de conocimiento de tu empresa ordenada para que un agente de IA la use: quiénes son, qué venden, cómo trabajan y qué se puede y qué no. En el workshop vas a armar uno con Claude o con ChatGPT, partiendo de documentos desordenados.

> **Todos los datos de este repo son ficticios.** TurnoFácil, sus clientes, sus empleados, sus precios y sus claves no existen. Las «credenciales» y los «sueldos» del kit son parte del ejercicio: sirven para practicar qué **no** se le pasa a una IA.

## Qué hay en el repo

```
01_ejercicios/
├── Guia_Ejercicios_Company_Brain.pdf       Guía completa de ejercicios del workshop
├── Trabajo_Expres_15min_Company_Brain.pdf  Versión corta, para resolver en 15 minutos
├── kit_company_brain_turnofacil/           Documentos de la empresa ficticia TurnoFácil
│   ├── 1_material-crudo/                   Lo que hay hoy: borradores, chats, precios viejos, claves...
│   ├── 2_company-brain/                    Cómo queda ordenado (no abras 05_politicas/ antes del ejercicio 2)
│   └── 3_plantillas/                       Fichas, instrucciones de Project, Skill de ejemplo, preguntas de prueba
└── kit_company_brain_turnofacil.zip        El mismo kit en un zip, para subirlo de una vez

02_auditor/
├── Instructivo_Auditor_Company_Brain.pdf   Paso a paso: instalar el auditor, escanear y asignar dueños
├── auditor_company_brain_prompts.md        Instrucciones del Project, prompt de escaneo y versión ChatGPT
├── auditar-company-brain-plugin.zip        El auditor como plugin de Claude (no lo descomprimas)
├── auditar-company-brain.zip               La misma Skill suelta, por si tu cuenta la sube desde Skills
├── inventario_company_brain.html           Herramienta interactiva: pegás la tabla del auditor y asignás dueños
└── inventario_company_brain.xlsx           La misma tabla en Excel, con estado y próxima revisión
```

## Por dónde empezar

1. **Bajá el repo.** Botón verde **Code → Download ZIP**, o `git clone` si usás Git.
2. **Elegí tu herramienta.** Todo funciona en Claude (Projects y Skills) y en ChatGPT (Projects o GPTs). Para instalar Skills o plugins en Claude necesitás un plan pago.
3. **Seguí la guía.** Abrí `01_ejercicios/Guia_Ejercicios_Company_Brain.pdf`. Si tenés poco tiempo, usá el `Trabajo_Expres_15min`.
4. **Auditá tus propios documentos.** Con `02_auditor/Instructivo_Auditor_Company_Brain.pdf` instalás el auditor, escaneás una carpeta y armás el mapa de dueños en el inventario.

## Cómo instalar las Skills en Claude

1. En **Settings → Capabilities**, activá **Crear y editar archivos** (Code execution and file creation). En Team o Enterprise lo habilita un admin.
2. Abrí **Customize → Plugins → Add → Upload plugin** y subí el `*-plugin.zip` tal como está.
3. En un chat nuevo escribí «/»: tiene que aparecer la Skill.

Si tu cuenta todavía sube Skills sueltas: **Customize → Skills → + → Create skill → Upload a skill**, con el `.zip` que no dice «plugin».

En ChatGPT no hay Skills: creá un GPT con el texto de las instrucciones. Cada PDF explica cómo.

## El inventario interactivo

Abrí `02_auditor/inventario_company_brain.html` en el navegador (doble clic después de bajarlo). Funciona sin instalar nada y guarda los cambios en tu navegador. Desde **Importar y exportar** pegás la tabla del auditor y bajás el `00_LEEME.md` y el calendario de revisiones.

## Antes de usar tus documentos reales

- Empezá por una carpeta de un área, no por todo el Drive.
- Usá una cuenta empresarial. Nunca conectes carpetas de RR.HH., Legal o Finanzas en una cuenta personal.
- Sacá claves, tokens, sueldos y datos personales antes de cargar nada.
- El auditor sugiere; el dueño confirma. Ningún documento entra al agente sin un nombre al lado y una fecha de revisión.

---

Workshop Company Brain · Senpai Academy
