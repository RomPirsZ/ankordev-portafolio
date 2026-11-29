# Spec 001 — Portafolio personal [A]nkordev v1

> Qué se construye y por qué. Los detalles técnicos están en `plan.md`.
> Marca: **[A]nkordev**, con corchetes (decidida 2026-11-01).
> Estado: publicada · Lanzada el **2026-11-29** en workers.dev (dominio propio pendiente, T34b)

---

## 1. Objetivo

Un portafolio de marca personal que transmita sensación de **laboratorio creativo**, muestre proyectos con casos de estudio, explique servicios y paquetes, y convierta visitas en contactos.

**Público:** negocios locales en Venezuela (español) y clientes internacionales (inglés), visitando mayormente desde el teléfono.

**Métrica de éxito:** primer cliente pagado antes del 30 de noviembre de 2026.

## 2. Referencias (principios, no copia)

| Referencia | Qué tomamos |
|---|---|
| exp.fiddle.digital | Sensación de laboratorio, animación de letras, selector de temas de color, vista lista/cuadrícula |
| dennissnellenberg.com | Tipografía grande, scroll suave, botones magnéticos, transiciones entre páginas |
| onform.studio | Paquetes con precio y plazo, casos de estudio con contexto, CTA claro |

## 3. Historias de usuario

1. **Como dueño de negocio local**, quiero ver rápidamente qué haces, cuánto cuesta y ejemplos, para decidir si te contacto.
2. **Como cliente internacional**, quiero leer el sitio en inglés y ver casos de estudio con decisiones técnicas, para evaluar tu nivel.
3. **Como visitante interesado**, quiero contactarte por formulario o WhatsApp en pocos pasos.
4. **Como visitante**, quiero alternar entre tema claro y oscuro, para leer el sitio como me resulte más cómodo y que la experiencia se sienta de "laboratorio".
5. **Como visitante con movimiento reducido activado**, quiero leer todo sin animaciones.

## 4. Páginas

- **Inicio** (una página con secciones)
- **Caso de estudio** por proyecto
- **Página de gracias** tras enviar el formulario
- **404**
- Todas con versión en inglés

## 5. Secciones del inicio (en orden)

1. **Navegación:** logo, enlaces (Proyectos, Servicios, Sobre mí, Contacto), interruptor claro/oscuro, cambio ES/EN.
2. **Hero:** titular animado letra por letra («Diseño con carácter. Desarrollo a la medida.», elegido el 2026-11-03), subtítulo, botón «Hablemos» y etiqueta de disponibilidad.
3. **Proyectos:** alternar entre vista **Lista** (filas grandes con imagen que sigue al cursor) y **Cuadrícula** (tarjetas).
4. **Servicios y paquetes** (precios en USD; la versión en inglés muestra la tarifa internacional):
   - **Landing** — 1 página, 5–7 días, desde **$300** (ES) · **$500** (EN)
   - **Sitio para negocio** — hasta 5 páginas, 2–3 semanas, desde **$750** (ES) · **$1,300** (EN)
   - **Tienda / App web** — a medida, 3–6 semanas, desde **$1.500** (ES) · **$2,600** (EN)
5. **Proceso:** Descubrir → Especificar → Construir → Lanzar.
6. **Sobre mí:** foto o ilustración, texto corto, stack, redes.
7. **Contacto:** formulario (nombre, email, tipo de proyecto, presupuesto aproximado, mensaje), WhatsApp y email, con aviso breve de privacidad. Cada envío válido me llega por email y, al responderlo, le escribo directamente a quien lo envió.
8. **Footer:** reloj en vivo con hora de Venezuela, redes, año.

## 6. Identidad visual

### Temas de color

Paleta **«Terminal cálida»** (elegida el 2026-11-06 entre tres propuestas):

| Tema | Fondo | Superficie | Texto | Secundario | Acento | Código | Gradiente del fondo |
|---|---|---|---|---|---|---|---|
| Oscuro (por defecto) | `#1C1A18` | `#292624` | `#F3EEE6` | `#BEB8AF` | coral `#FF5B37` | turquesa `#3FD0BE` | carbón y turquesa: `#141616`, `#123A36`, `#1A1C1C` |
| Claro | `#F5F0E8` | `#EAE2D6` | `#1C1A18` | `#4F4943` | coral hondo `#B3381C` | turquesa honda `#07524C` | blanco y coral: `#FFFFFF`, `#FFAD93`, `#F5F0E8` |

El acento (coral) es relleno: acción principal y cursor del logotipo. El fondo del oscuro es solo carbón y turquesa; el del claro deja ver el coral. *(Ajustado el mismo 2026-11-06 a petición del cliente: el oscuro mostraba un naranja oscuro y el coral del claro casi no se percibía.)* El color de código (turquesa) solo va en las etiquetas de laboratorio y en el «_» del logotipo.

Se cambia de tema con un interruptor claro/oscuro (sol y luna) arriba a la derecha. El tema elegido se recuerda en visitas posteriores. *(2026-11-01: se retiran los temas Petróleo y Militar; quedan dos. Ese mismo día, Carbón y Naranja pasan a ser Oscuro y Claro, con interruptor en lugar de muestras de color: el oscuro deja el marrón por un azul noche y el claro combina blanco y naranja. 2026-11-06: la paleta provisional se sustituye por la de marca, «Terminal cálida».)*

### Logotipo

Logotipo **«Cursor»** (elegido el 2026-11-06 entre seis bocetos de estilo esports): `[Λ]NKORDEV_` en versales angulosas dibujadas a mano, con la A sin travesaño y un cursor de bloque coral en su lugar, y un «_» turquesa al final. Va en el menú. El favicon es su monograma `[Λ]` con el cursor. El nombre de la marca se sigue escribiendo «[A]nkordev» en títulos y textos.

### Fondo

Cada tema tiene un fondo de gradiente en sus colores, con grano fino, al estilo de shadergradient.co. En escritorio está animado (WebGL, librería ShaderGradient); en móvil y con movimiento reducido es estático, sin cargar nada pesado. El texto mantiene contraste AA sobre cualquier punto del fondo. *(Añadido 2026-11-01; el grano, el mismo día.)*

### Tipografía y elementos de laboratorio

- Display grande y fluida (Space Grotesk); etiquetas en monoespaciada (Monaspace Krypton), mayúsculas.
- Retícula fina de fondo, numeración (`001`, `002`), etiquetas tipo `EXP-001` o `[ 01 / SERVICIOS ]`, cursor personalizado (solo en escritorio).

## 7. Movimiento

- Titular del hero: letras que entran escalonadas desde abajo.
- Títulos de sección: se revelan al hacer scroll.
- Etiquetas mono: efecto "scramble" breve al aparecer.
- Botones principales magnéticos.
- Scroll suave y transiciones entre páginas.
- Pasos del proceso con línea de progreso ligada al scroll.

## 8. Proyectos a mostrar

| # | Proyecto | Tipo | Estado |
|---|---|---|---|
| 001 | Restaurante / café local | Negocio local | Por construir |
| 002 | Tienda online | Tienda | Por construir |
| 003 | App de reservas (barbería) | App web | Por construir |
| 004 | LEGO LBN | Iglesia | En progreso |

Cada caso de estudio: **Problema → Solución → Decisiones técnicas → Resultado**, con galería, stack y enlaces.

## 9. Requisitos no funcionales

Los de la constitución (accesibilidad, rendimiento, seguridad, testing, privacidad), más:
- El formulario rechaza spam automatizado y envíos repetidos.
- El enlace se ve bien al compartirlo en WhatsApp y redes (imagen y descripción).

## 10. Criterios de aceptación

- [ ] Todas las secciones visibles y legibles sin JavaScript.
- [ ] Los 2 temas funcionan, cumplen contraste AA y persisten.
- [ ] Vista lista/cuadrícula funciona.
- [ ] Un envío válido del formulario se guarda; uno inválido muestra errores claros.
- [ ] ES e EN completos y enlazados entre sí.
- [ ] Con movimiento reducido no hay animaciones.
- [ ] Umbrales de Lighthouse de la constitución cumplidos en móvil.
- [ ] Publicado el 21 de noviembre de 2026 en el dominio propio `ankordev-portafolio.dev` (cambio 2026-11-14: antes, 11 de noviembre en `workers.dev`).

## 11. Fuera de alcance (v1.1, ODD)

Efectos WebGL (salvo el fondo de §6), sonido de interfaz, sección `/lab` de experimentos y blog. El dominio propio entra en v1 (cambio 2026-11-14).
