# Fuentes de convocatorias y si se pueden consultar de forma automática

> Revisión del 2026-12-04 (Claude, a pedido del PO). Para cada sitio se revisó: **dónde publica las ofertas**, su **robots.txt** y, cuando se encontraron, sus **términos de uso**. No es asesoría legal. Regla del proyecto (D2): solo se automatiza lo que robots.txt **y** los términos permiten; lo demás va por carga manual con enlace, por convenio o por el formulario «Publica tu práctica».

## Resumen

| Fuente | Dónde están las ofertas | robots.txt | Términos | Veredicto |
|--------|-------------------------|------------|----------|-----------|
| **Alcaldía de Medellín — Centro de Prácticas** | Excel descargable por semestre (Excelencia y Específica), en `medellin.gov.co/es/wp-content/uploads/…`. Convocatoria 2027-1 (revisada el 2026-12-04): 43 necesidades de Excelencia + 36 de Específica (≈ 92 cupos), con secretaría, sede, modalidad, nivel, hasta 3 programas y actividades. Semestres anteriores anunciaron 160–265 por modalidad | ✅ Permite (solo bloquea `/bancooportunidades*` y otras rutas que no usamos) | Información «de carácter público»; prohíbe copiar «para distribución comercial» y publicar contenido en otros sitios sin autorización previa | 🟡 **La mejor fuente encontrada.** Pedir autorización por escrito al Centro de Prácticas; con ella, se carga el Excel cada semestre (es un archivo, no hay que recorrer páginas) |
| **Grupo Bancolombia** — `empleo.grupobancolombia.com` | Portal propio (SAP SuccessFactors) con «Practicantes universitarios» y «Aprendices técnicos y tecnólogos» | ✅ Permite las páginas de ofertas (bloquea `/applybutton/`, `/services/`…). Ojo: `bancolombia.com` bloquea `?ofertaId` | Sin cláusula sobre robots, pero prohíbe «publicar, retransmitir o comercializar» el contenido sin autorización escrita; copia solo para uso personal | 🟡 Pedir autorización. Mientras tanto: carga manual con datos básicos, resumen propio y enlace |
| **Gobernación de Antioquia — Prácticas de Excelencia** | `centrodepracticas.antioquia.gov.co` + noticias en `antioquia.gov.co` | ⛔ El centro de prácticas responde 403 a robots.txt (se trata como «no permitido»). Las noticias sí están permitidas | PDF de términos no legible en esta revisión | 🟡 Solo manual, una vez por semestre (200–270 plazas por convocatoria) |
| **EPM** | Convocatorias semestrales en `epm.com.co` (sección institucional) y proyectos de práctica publicados por universidades (p. ej. PDF del Pascual Bravo) | ✅ `epm.com.co` permite; `pascualbravo.edu.co` permite `/wp-content/uploads/` | No revisados | 🟡 Manual por semestre; revisar términos antes de automatizar |
| **UdeA — Comunicaciones, convocatorias de práctica** | Página pública de la facultad | ✅ Permite | No revisados | 🟡 Manual (pocas ofertas, una sola facultad) |
| **Empresas en Greenhouse/Lever** (Power Digital, Clara, Cobre, Wizeline, La Haus, Yuno, BTG Pactual) | API pública de tableros | ✅ Permiten | APIs hechas para publicar empleos | ✅ **Ya automatizado** (`npm run ingest -- --ats`). Pocas prácticas del Valle de Aburrá |
| **Grupo Argos y Celsia** — `jobs.grupoargos.com` | Portal propio | ⛔ robots.txt responde 403 | — | ❌ No automatizar. Manual con enlace o autorización |
| **SURA** — `trabajaconnosotros.sura.com` | Portal propio vacío (0 ofertas); sus prácticas están en Magneto | ✅ Permite | Sin términos en el portal | ❌ Sus prácticas están en Magneto |
| **Grupo Éxito, Haceb** | Magneto | — | Magneto no permite automatizar | ❌ Solo manual con enlace o convenio con Magneto |
| **EAFIT** (convocatorias de práctica) | Magneto | — | — | ❌ Igual que Magneto |
| **ISAGEN** | — | ⛔ Bloquea todo (`Disallow: /`) | — | ❌ |
| **SENA / Servicio Público de Empleo** | SISE (caído desde el 1/11/2026) | `sena.edu.co` permite; `serviciodeempleo.gov.co` no respondió bien | — | ⏸ Retomar cuando vuelva la plataforma |
| **Jooble, Careerjet** | API para aliados | — | Prohíben guardar sus ofertas | ❌ Descartados (ver `docs/automatizacion-fuentes.md`) |

**Sin verificar todavía** (timeout o error de certificado): Grupo Nutresa, ISA, Postobón, Comfama (empleo), Comfenalco, ITM, Función Pública (Estado Joven).

## Conclusiones

1. **Ninguna fuente grande es «automatizable sin preguntar».** Las que tienen buen volumen (Alcaldía, Bancolombia) permiten el acceso técnico, pero sus términos piden autorización para republicar su contenido. La vía correcta es **pedir permiso por escrito**; es probable que lo den, porque PrácticasCol es gratuito, sin ánimo de lucro y lleva al estudiante al enlace oficial.
2. **La Alcaldía de Medellín es la prioridad:** publica decenas de plazas por semestre (≈ 92 cupos en 2027-1) en un Excel ordenado, así que con su autorización basta un lector de ese archivo, sin recorrer páginas.
3. **Las convocatorias públicas semestrales** (Alcaldía, Gobernación, EPM) llegan dos veces al año: una carga manual en cada ciclo es poco trabajo y cubre cientos de plazas.
4. Una IA que recorra páginas «oferta por oferta» solo tiene sentido en sitios con robots.txt y términos que lo permitan. Hoy no hay ninguno grande en esa categoría; esa rutina no se construye hasta tener una lista de sitios autorizados.

## Fuentes consultadas
- Alcaldía de Medellín, Centro de Prácticas: https://www.medellin.gov.co/es/secretaria-de-gestion-humana/centro-de-practicas/inscripcion-estudiantes-centro-de-practicas-de-la-alcaldia-de-medellin/
- Alcaldía de Medellín, política de uso del portal: https://www.medellin.gov.co/es/transparencia/politica-de-tratamientos-de-datos/
- Grupo Bancolombia, portal de empleo: https://empleo.grupobancolombia.com/bancolombia · condiciones de uso: https://www.bancolombia.com/personas/condiciones-de-uso
- Gobernación de Antioquia, Practicantes de Excelencia: https://antioquia.gov.co/oculto-secretaria-talento-humano/la-gobernacion-de-antioquia-abre-convocatoria-a-practicantes-de-excelencia-para-el-segundo-semestre-del-ano
- EPM, proyectos de práctica 2026-2 (Pascual Bravo): https://pascualbravo.edu.co/wp-content/uploads/2026/04/PROYECTOS_PRACTICAS_PROFESIONALES_2026-2_EPM.pdf
- UdeA, convocatorias de práctica de Comunicaciones: https://www.udea.edu.co/wps/portal/udea/web/inicio/unidades-academicas/comunicaciones/estudiar-facultad/practicas-academicas/Contenido/asMenuLateral/Convocatorias-Vigentes
- SURA, portal de empleo: https://trabajaconnosotros.sura.com/
- robots.txt revisados directamente en cada dominio (2026-12-04).
