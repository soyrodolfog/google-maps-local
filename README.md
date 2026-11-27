# google-maps-local

Una skill para Claude que ayuda a un negocio local a aparecer más y mejor en Google Maps, siguiendo las directrices oficiales de Google.

Está en español y pensada para quien gestiona el perfil de un negocio: el propio dueño, un autónomo o una agencia pequeña.

## Qué hace

- **Diagnóstico** del negocio frente a los tres competidores que le ganan en el mapa.
- **Revisión del Perfil de Empresa** campo a campo, con los textos ya escritos.
- **Sistema de reseñas:** cómo pedirlas, a quién, con qué mensajes y cómo responder.
- **Datos, web y citaciones:** coherencia de nombre, dirección y teléfono, directorios y datos estructurados.
- **Plan de 4 semanas** y revisión mensual.
- **Consulta de directrices** y pasos ante una suspensión.

## En qué se diferencia

- **Separa lo que dice Google de lo que dice el sector.** Las reglas se comprobaron en las páginas oficiales y cada una lleva su enlace.
- **No recomienda atajos que arriesgan el perfil:** nada de palabras clave en el nombre, reseñas incentivadas o selectivas, fotos geoetiquetadas ni páginas clonadas por ciudad.
- **No inventa datos.** Si no puede consultar una cifra, lo dice.
- **No depende de ninguna herramienta de pago.** Trabaja con lo que haya en la sesión o con lo que aporte el usuario.
- **No promete posiciones.** Mide en llamadas, rutas y clics.

## Instalación

Copia la carpeta en tu directorio de skills:

```bash
git clone https://github.com/soyrodolfog/google-maps-local.git ~/.claude/skills/google-maps-local
```

## Uso

Habla con Claude con normalidad:

- "Quiero que mi clínica aparezca más en Google Maps."
- "Revisa el perfil de Google de mi taller."
- "¿Cómo pido reseñas a mis clientes sin incumplir las normas?"
- "Me han suspendido la ficha de Google, ¿qué hago?"
- "Prepárame el informe mensual del negocio."

La primera vez te pedirá los datos del negocio para rellenar una ficha.

## Estructura

```
google-maps-local/
├── SKILL.md                      Cómo trabajar y qué leer en cada caso
├── references/
│   ├── reglas-google.md          Lo que Google afirma, con enlaces
│   ├── diagnostico.md            Auditoría contra tres competidores
│   ├── perfil.md                 El perfil, campo a campo
│   ├── resenas.md                Sistema de reseñas
│   ├── web-y-citaciones.md       Datos, directorios, web y enlaces
│   └── plan-4-semanas.md         Plan de trabajo y revisión mensual
└── assets/
    ├── ficha-negocio.md          Plantilla de datos del negocio
    └── informe-diagnostico.md    Plantilla del informe
```

El `README.md` y la `LICENSE` acompañan al repositorio; Claude no los necesita.

## Vigencia

Google cambia las funciones del perfil a menudo. Las directrices de esta skill se comprobaron en noviembre de 2026. Si encuentras algo desactualizado, abre una incidencia.

## Fuentes

Las reglas provienen de la documentación pública de Google, enlazada en `references/reglas-google.md`. El resto recoge prácticas habituales del sector del SEO local, redactadas de nuevo para esta skill.

## Licencia

[MIT](LICENSE) © 2026 Rodolfo Gallardo

## Aviso

Proyecto independiente, sin relación con Google. Seguir estas prácticas no garantiza ninguna posición: Google no permite solicitar ni pagar un mejor ranking local.
