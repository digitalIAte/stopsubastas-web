# STOP Subastas — nueva portada

Propuestas de portada para [stopsubastas.com](https://stopsubastas.com/), de **STOP Subastas** (Óscar Munar Gisbert) — consultoría de defensa frente a ejecuciones hipotecarias, subastas, desahucios y fondos buitre, en Alicante.

Tres direcciones de portada para que el cliente elija una y sobre ella se desarrolle la web completa.

## Las tres propuestas

| | Idea de partida | Dice de la marca | Capta a |
|---|---|---|---|
| [**Plazo**](plazo/) | La página es el calendario del procedimiento: seis fases, y en cada una qué se puede hacer | Sabemos exactamente dónde estás | Quien acaba de recibir una notificación |
| [**Umbral**](umbral/) | La página empieza por el final: «Vuelve a vivir tranquilo» sobre la casa del logo | Esto va de tu casa, no de tu expediente | Quien está agotado o siente vergüenza |
| [**Balanza**](balanza/) | La página es la cuenta: deuda, quita, venta y lo que te llevas | Aquí hay dinero tuyo; que lo cobres tú | Quien ya ha asumido que vende |

La comparativa para presentar al cliente está en [`index.html`](index.html).

## Cómo verlo

Publicado en GitHub Pages: <https://digitaliate.github.io/stopsubastas-web/>

En local, cualquier servidor estático sirve:

```bash
npx serve -l 3462
```

## Decisiones de partida

- **Objetivo**: que quien tiene una ejecución hipotecaria encima llame o pida el estudio gratuito.
- **Alcance**: solo la portada. Las páginas legales y el resto se desarrollan después, en la dirección elegida.
- **Se tutea**: las tarjetas de visita tutean y la web anterior trataba de usted. Unificado en tú.
- **No es un despacho**: la web anterior vestía de bufete (Cinzel, granate y dorado). Las tres parten del logo real, casa verde y señal de stop, y conservan íntegro el aviso de que la dirección letrada la llevan despachos colegiados independientes.
- **Hechos en lugar de garantías**: las promesas absolutas del texto anterior («absolutamente no», «le garantizamos») se han sustituido por lo verificable.
- **Sin fotografía**: no hay material del cliente. Las tres funcionan sin fotos.
- **Sin dependencias**: HTML y CSS en un solo archivo por propuesta. Lo único externo son las tipografías (Fontshare y Google Fonts).

## Datos pendientes de confirmar con el cliente

Aparecen en las maquetas subrayados con línea de puntos, para no inventarlos:

- Plazo real de respuesta (la web anterior decía 48 horas) y si hay vía urgente con subasta señalada
- Ámbito geográfico de trabajo
- Enlace al perfil de Google Business, para traer reseñas reales
- Número de casos resueltos e importes reales anonimizados
- Logo en vectorial: el de la cabecera es un redibujo provisional a partir de la tarjeta

Las cifras de la cuenta de **Balanza** son un ejemplo ilustrativo y así está rotulado en la maqueta. Hay que sustituirlas por un caso real anonimizado o mantener el rótulo.

## Contenido verificado

La web está en mantenimiento; el contenido sale de la captura de Wayback Machine del 13 de abril de 2026 y de las tarjetas de visita: los siete servicios, los tres públicos (propietario, familiar o inquilino, comprador), el modelo 90/10, el estudio gratuito, los «más de 15 años» y «más de 50 despachos colaboradores», teléfono, correo, horario, dirección y el texto del aviso institucional del pie.

Las descripciones de las seis fases de **Plazo** son redacción nueva, no texto del cliente: conviene que Óscar o uno de los despachos colaboradores las revise antes de publicar.

## Criterios técnicos aplicados

- `prefers-reduced-motion` respetado en las tres.
- Las animaciones de entrada llevan red de seguridad: si el `IntersectionObserver` no llega a dispararse, el contenido se muestra igualmente.
- Objetivos táctiles de 44 px o más; los campos de formulario van envueltos en `<label>`.
- Los formularios son de maqueta y no envían datos.
