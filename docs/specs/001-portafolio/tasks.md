# Tareas 001 — Portafolio [A]nkordev v1

> Una tarea a la vez. Marca `[x]` al terminar y haz commit. `[P]` = puede hacerse en paralelo con la anterior.
> Si hay retrasos: se recortan la versión EN (F6) y el proyecto 003 (F5). Tests y seguridad no se recortan.
> **Orden acordado 2026-11-02:** hasta pasar a Vercel Pro no se despliega nada comercial (servicios, precios, CTA ni formulario). Se adelantan las tareas que no lo son: T14 → T21–T23 → Fase 5. Esperan a Pro: el resto de T12 y T24–T26.
> **Cambio 2026-11-06:** el hosting pasa a Cloudflare Workers Free (T09c), que admite uso comercial, y se descarta Vercel Pro. Lo que esperaba a Pro queda libre cuando producción esté en Cloudflare **y** el proyecto de Vercel desconectado: mientras siga conectado, cada push a `main` también despliega en Vercel Hobby.
> **Replanificado 2026-11-13:** sin fecha fija de lanzamiento; se prioriza hacer cada parte bien. Orden: primero lo que queda del propio portafolio (Fase 6: T31 → T33 → T34), después los proyectos (Fase 5: T28 → T29 → T30, cada uno sin prisa) y al final T35.
> **Fecha de lanzamiento 2026-11-14:** sábado 21 de noviembre de 2026, en el dominio propio `ankordev-portafolio.dev` (lo compra el dueño). Fase 5 desde hoy y a principios de semana; después, el dominio (T34b), el pulido y T35 el día 21. Si no da tiempo, se aplica la regla de arriba: se recorta el proyecto 003 (T29).
> **Lanzamiento 2026-11-29:** publicado y revisado en `ankordev-portafolio.ankordev.workers.dev` (T35); T34b (dominio propio) sigue aplazada sin fecha.

## Fase 1 — Base (objetivo: 2 nov)

- [x] T01 Crear proyecto Astro 7 (ver plan §1) con TypeScript estricto, Tailwind 4 y `@astrojs/vercel`
- [x] T02 Configurar Vitest y Playwright; script `npm test`
- [x] T03 `global.css` con tokens de los 4 temas + script anti-parpadeo en `<head>`
- [x] T04 Fuentes con `@fontsource` y escala tipográfica fluida
- [x] T05 `BaseLayout`, `Nav`, `Footer` (con reloj de Caracas) y `ThemeSwitcher`
- [x] T06 Test e2e: el tema cambia y persiste al recargar
- [x] T07 [P] `vercel.json` con cabeceras, `.env.example`, `.gitignore`
- [x] T08 [P] `ci.yml` y `dependabot.yml`
- [x] T09 Conectar repo a Vercel y verificar despliegue (https://ankordev-portafolio.vercel.app)
- [x] T09b Hardening (plan §8): cabeceras ampliadas, `security.txt` + `SECURITY.md`, `.npmrc` de cadena de suministro, Actions por SHA y ajustes de seguridad de GitHub
- [x] T09c Migrar a Cloudflare Workers Free (plan §1, §8): adaptador, `wrangler.jsonc`, `public/_headers`, tests; desplegar con Workers Builds, actualizar URL (`security.txt`, `SECURITY.md`, Turnstile) y desconectar Vercel — *en línea en https://ankordev-portafolio.ankordev.workers.dev; hostname añadido a Turnstile y proyecto de Vercel borrado (2026-11-06; `vercel.app` responde 404)*

**Hecho cuando:** sitio en línea, CI en verde, T06 pasa.

## Fase 2 — Contenido (objetivo: 3 nov)

- [x] T10 Sistema i18n (`es.json`, `en.json`, `utils.ts`) + test unitario
- [x] T11 Content Collection `projects` con los 4 proyectos (placeholders)
- [x] T11b Identidad de marca (spec §6): paleta «Terminal cálida» y logo «Cursor», elegidos el 2026-11-06 entre los bocetos de `samples/`; favicon con el monograma; contraste AA en píxeles y `DESIGN.md` al día — *también se regeneraron las portadas provisionales con la paleta nueva*
- [x] T12 Secciones del inicio: Hero, Proyectos (lista y cuadrícula sin animación), Servicios, Proceso, Sobre mí, Contacto (solo maquetado) — *hecha 2026-11-07: CTA «Hablemos» y «Disponible para proyectos» en el hero; Proceso con la línea ligada al scroll (spec §7); Sobre mí con foto real; Contacto con WhatsApp y email (el formulario es T25). Nombre, WhatsApp y email salen de las variables de build `PUBLIC_OWNER_*` (fuera de git, plan §7); las redes y el stack, de `src/lib/site.ts`. Vacíos no se muestran. Lenis ya no gestiona los enlaces a secciones (devolvía la página atrás en la última)*
- [x] T13 Página `proyectos/[slug]` y `404`
- [x] T14 Tests e2e 1, 4, 8, 9 + axe en los 2 temas — *1 y 4 ya estaban en `smoke.spec.ts` y `projects.spec.ts`; nuevos `no-js.spec.ts` (8), `keyboard.spec.ts` (9) y `a11y.spec.ts` (axe)*

**Hecho cuando:** navegable y legible sin JS; axe sin violaciones serias.

## Fase 3 — Movimiento (objetivo: 3–4 nov)

- [x] T15 `animations.ts` con guardia de reduced-motion; Lenis + ScrollTrigger
- [x] T16 SplitText en hero y títulos; scramble en etiquetas
- [x] T17 Botones magnéticos y cursor (solo puntero fino)
- [x] T18 Toggle lista/cuadrícula + imagen flotante
- [x] T19 View Transitions con reinicio de animaciones
- [x] T20 Tests e2e 3 y 7
- [x] T20b Fondo de gradiente (plan §6.1): animado con ShaderGradient en escritorio, estático en móvil y con reduced-motion; contraste AA medido en píxeles + tests
- [x] T20c Temas Oscuro/Claro con interruptor (plan §4): fondo azul noche y blanco + naranja, luz 3d sin HDR y grano CSS (plan §6.1); contraste AA medido también en móvil

**Hecho cuando:** fluido en un teléfono real; reduced-motion lo desactiva todo.

## Fase 4 — Contacto (objetivo: 4 nov)

- [x] T21 Crear tabla `leads` en Supabase (SQL del plan) y verificar RLS — *`supabase/leads.sql`; `anon` solo inserta las columnas del formulario; verificado con la API (inserción, `check`, sin lectura/edición/borrado) y Security Advisor sin avisos*
- [x] T21b Keep-alive de Supabase: `supabase/keepalive.sql` (`ping()`) + workflow programado `keepalive.yml` (plan §7) — *lunes y jueves; si Supabase no responde, falla y GitHub avisa por email*
- [x] T22 `contact-schema.ts` + tests unitarios (escribir tests primero) — *cuenta caracteres como Postgres; un test vigila que coincida con `supabase/leads.sql`*
- [x] T23 `rate-limit.ts` + `turnstile.ts` + tests unitarios — *ventana deslizante con memoria acotada; Turnstile falla cerrado (red, timeout o respuesta inválida = no verificado)*
- [x] T23b `notify.ts`: aviso por email de cada contacto con Resend + tests unitarios (plan §7) — *responder le escribe a quien envió el contacto; verificado con un envío real (entregado, reply-to correcto)*
- [x] T24 `api/contact.ts` + tests de integración (todos los códigos del plan) — *hecha 2026-11-08: lógica en `contact-handler.ts` y guardado en `leads.ts`; contrato en el plan §7 (JSON y POST nativo con 303). 25 tests de integración + 6 unitarios de `leads` + e2e de la ruta en workerd. Logs del Worker activados (`observability`)*
- [x] T25 `ContactForm` con Turnstile, honeypot, estados y fallback sin JS; página `gracias` — *hecha 2026-11-08: sin JS no se ofrece (Turnstile lo necesita) y remite a WhatsApp/email; Turnstile se carga al primer foco; validación en el navegador idéntica a la del servidor (test de coherencia); `/gracias/` y `/en/thanks/` con `noindex`. Verificado con el Turnstile real (clave de prueba): sin errores de CSP y sin peticiones a Cloudflare hasta tocar el formulario*
- [x] T26 Test e2e 6; envío real verificado en `leads` — *hecha 2026-11-08: e2e 6 (`contact-form.spec.ts`, 14 casos × móvil/escritorio) con API y Turnstile simulados; envío real en local (Supabase y Resend reales, Turnstile de prueba) y en producción desde la web publicada, recibido en el email. Configuración de producción documentada en el plan §7*

**Hecho cuando:** todos los tests del contacto pasan y un envío real aparece en la tabla.

### Correcciones de la auditoría de seguridad (run-1, 2026-11-10)

Auditoría de solo código fuente con la skill security-audit: 0 hallazgos confirmados, 6 pistas por validar y notas de endurecimiento. Informe fuera del repo (`~/security-audit-skill/sdd-portafolio/run-1/`).

- [x] T26b Patrón del email lineal y corte por longitud antes de evaluarlo — *el patrón anterior tardaba un tiempo cuadrático con un dominio lleno de puntos; `abort` en el límite de longitud; `leads.sql` con el `alter` para la tabla ya creada (lo aplica el dueño en Supabase)*
- [x] T26c Logs sin coste para el atacante: sin log del honeypot ni de Turnstile fallido, `invocation_logs: false` — *un test vigila `wrangler.jsonc`; el plan §7 explica qué se registra y por qué*
- [x] T26d Cabeceras de seguridad también en las respuestas que genera el Worker (`src/middleware.ts`) — */_image servía el SVG sin CSP ni `nosniff`; lista única en `server-headers.ts`, que también usa `/api/contact`; e2e sobre `/_image` y `/_server-islands`*
- [x] T26e Límite de envíos por prefijo /64 en IPv6 (`rateLimitKey`) — *un cliente IPv6 suele tener el /64 entero; una IPv4 escrita como IPv6 cuenta como la IPv4*
- [x] T26f Tope de avisos por email: como mucho 80 en 24 horas, contados en Supabase (`leads_count_24h()`) — *el binding Rate Limiting no servía (periodos de 10 o 60 s, por ubicación); pasado el tope se guarda sin email; si no se puede contar, se avisa igual. La función la crea el dueño en el SQL Editor*

### Comprobación de las correcciones (run-2, 2026-11-13)

Auditoría `quick` de solo código fuente sobre el diff de T26b–T26f (`02603a48..a352885`): 0 hallazgos confirmados; cierra las pistas del patrón del email, de los logs sin coste y de los logs de invocación. Queda una por validar, que corrige T26g. Informe en `~/security-audit-skill/sdd-portafolio/run-2/`.

- [x] T26g Aviso único de «tope alcanzado» al dueño — *una sola fuente con unos 81 tokens válidos podía llenar el tope y los contactos reales siguientes se guardaban sin que el dueño se enterase; el primero que pasa el tope manda un email sin datos del visitante (`notifyCapReached`); nunca más de 81 emails en 24 horas*

## Fase 5 — Proyectos (objetivo: 14–18 nov)

- [x] T27 Proyecto 001 restaurante — *repo propio en `../restaurante/` (café ficticio «Molienda», Mérida), con su spec, plan y tareas en `docs/specs/001-sitio/`; M00–M10 hechas (revisión final de impeccable aprobada, `DESIGN.md`, Lighthouse móvil 99–100/100/100/100). 2026-11-17: rediseño oscuro y despliegue (M11–M17, spec §10 del restaurante); el caso de estudio va en T30*
- [x] T28 Proyecto 002 tienda — *repo propio en `../tienda/` (marca ficticia «Don Pascal», Guanare, decidido 2026-11-14), con su spec, plan y tareas en `docs/specs/001-tienda/`: catálogo, carrito con pedido por WhatsApp y asistente con IA (Claude Opus 5.5) que solo responde con datos de la base de datos. Hecha 2026-11-15: en línea en https://don-pascal.ankordev.workers.dev (repo público RomPirsZ/don-pascal-tienda, Workers Builds), E00–E11 y E14–E17 hechas; Lighthouse móvil 100/96/99 y 100 en lo demás. Abiertas en la tienda: E12 (batería contra la API real, falta crédito; mientras, el chat remite a WhatsApp) y E13 (WhatsApp, aplazada por decisión del usuario). Caso de estudio en el portafolio (ES y EN, `src/content/projects/*/002-tienda.md`): publicado, con portada y 4 capturas reales de producción, stack, enlaces al sitio y al código, y lo pendiente dicho tal cual; sin conversación inventada en la captura del chat. Las listas del texto van como párrafos con entrada en negrita (el estilo del caso no da formato a listas). `projects.spec.ts` actualizado*
- [x] T29 Proyecto 003 reservas — *repo propio en `../reservas/` (barbería ficticia «Navaja del Puerto», Puerto Cabello), con su spec, plan y tareas en `docs/specs/001-reservas/`; reserva real sin backend (API simulada en el navegador). R00–R11 y R13–R19 hechas; rediseño carbón/hueso/rojo con hero a todo el ancho el 2026-11-21. En línea en https://navaja-del-puerto.ankordev.workers.dev (repo público RomPirsZ/navaja-del-puerto, Workers Builds). 119 unitarios y 80 e2e; Lighthouse móvil sobre la URL real 97–99/100/100/100 (una primera pasada en frío dio 78 de rendimiento). El caso de estudio es R12 = T30*
- [x] T30 Casos de estudio con capturas y enlaces reales — *el de la tienda (002) ya está hecho con T28 (2026-11-15); el del restaurante (001), «Molienda», el 2026-11-17 tras su rediseño oscuro, en línea en https://molienda-cafe.ankordev.workers.dev (repo público RomPirsZ/molienda-cafe); el de la app de reservas (003), «Navaja del Puerto», el 2026-11-21 con capturas nuevas del rediseño tomadas en producción (portada, servicios, reserva, comprobante y ritual), enlaces al sitio y al repo, ES y EN. `projects.spec.ts` y `transitions.spec.ts` con el título nuevo*

## Fase 6 — Pulido (hecha 2026-11-14)

- [x] T31 Traducción EN completa + test e2e 5 — *hecha 2026-11-13: las páginas EN no dejan ver ningún texto que solo exista en español (texto, alt, aria-label, title, placeholder) y muestran la tarifa internacional; el selector lleva a la página equivalente en los 5 pares; se pule el subtítulo del hero en inglés; los comentarios de desarrollo ya no salen en el HTML. e2e 5 en `i18n.spec.ts`. Los casos de estudio siguen provisionales en ambos idiomas hasta T30*
- [x] T32 SEO: metadatos, OG, sitemap, robots, JSON-LD — *hecha 2026-11-13, adelantada a T28–T31 a petición del usuario (Meta Explorer daba 74 de SEO): description, canonical, hreflang, Open Graph y Twitter en cada página; imágenes OG por idioma; `@astrojs/sitemap` 3.7.4; `robots.txt`; JSON-LD en el inicio. Detalle en el plan §10; e2e en `seo.spec.ts`*
- [x] T33 Lighthouse CI con umbrales de la constitución — *hecha 2026-11-13: `npm run lighthouse` y paso bloqueante en la CI (móvil, mediana de 5 pasadas en `/`, `/en/` y un caso). El inicio daba 87 de rendimiento por TBT; el arranque de las animaciones ahora va por pasos (titular primero, sin cambios visibles) y queda en 98. Accesibilidad, buenas prácticas y SEO: 100. Detalle en el plan §8*
- [x] T34 Checklist manual de seguridad y móvil (ver plan §9) — *hecha 2026-11-14: cabeceras de producción idénticas a `_headers` y `server-headers.ts`; securityheaders.com A+ (su aviso sobre `publickey-credentials-create` y `window-management` es de su lista desfasada: Chromium 156 las reconoce); Security Advisor sin errores y 2 avisos intencionales (plan §7); Android real con datos móviles sin fallos; envío real desde el móvil con email recibido; vista previa en WhatsApp con imagen en ES y EN*

## Fase 7 — Lanzamiento (en `workers.dev`)

- [ ] T34b *(aplazada sin fecha el 2026-11-23 por decisión del usuario: se lanza en `ankordev-portafolio.ankordev.workers.dev` y se migra al dominio cuando avise)* Dominio propio `ankordev-portafolio.dev`: dominio personalizado del Worker; `SITE_URL` (plan §10); hostname en Turnstile; `Canonical` de `security.txt` y `SECURITY.md`; `from` de Resend con el dominio verificado; token de Workers Builds limitado a la zona y regla de rate limiting en `/api/contact` (riesgos 1 y 2 del plan §1); decidir qué pasa con `workers.dev`. Tests y plan al día
- [x] T35 Revisión final, publicar y anunciar — *hecha 2026-11-29: `astro check` (0 errores), `npm run audit` limpio, tests unitarios/integración y 248 e2e en verde, `npm run build` OK; `npm run lighthouse` local (medianas 96–97/100/100/100) y Lighthouse móvil en producción 100/100/100/100 (LCP 1,4 s, CLS 0). Cabeceras de producción idénticas a `_headers` y `server-headers.ts` (incluido `/_image`); ES/EN, los 3 casos publicados, los 3 repos en GitHub, `sitemap`, `robots`, `security.txt` y 404 comprobados; `004-iglesia` (`draft: true`) devuelve 404 y no sale en el sitemap. Nota: las URLs `workers.dev` de las 3 demos no se pudieron comprobar desde esta máquina porque el DNS local las bloquea (resuelven a `0.0.0.0`/`::`). Textos del anuncio preparados para publicar*
