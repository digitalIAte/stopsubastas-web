# STOP Subastas — nueva portada

Propuestas de portada para [stopsubastas.com](https://stopsubastas.com/), de **STOP Subastas** (Óscar Munar Gisbert) — consultoría de defensa frente a ejecuciones hipotecarias, subastas, desahucios y fondos buitre, en Alicante.

Tres direcciones de portada para que el cliente elija una y sobre ella se desarrolle la web completa.

**Estado (13 oct 2026): el cliente ha elegido Plazo.** A petición suya se ha retirado de esa propuesta toda referencia a la gestión de venta a éxito (se ofrece en persona, caso a caso) y se ha añadido un bloque breve de «Quiénes somos» a la espera de la foto del despacho. Umbral y Balanza quedan como estaban, descartadas.

## Web completa (vista previa 10 dic 2026)

En [`web/`](web/): la web entera que montó el socio (13 páginas, cuestionario por situación, formulario con
`enviar.php` para Hostinger), con un repaso de copy encima. Los cambios y el porqué están en
[`web/COPY.md`](web/COPY.md). Es HTML compilado: los cambios hay que llevarlos también a su `contenido/*.json`.

En GitHub Pages el formulario no envía (no hay PHP) y lo avisa; en Hostinger funciona.

**Datos que hay que confirmar con Óscar antes de publicar** (salen de la vista previa y chocan con lo anterior
o no tienen fuente):

- Despachos colaboradores: la web dice **+15**; la web antigua y las tarjetas, **más de 50**. Y los «más de 15 años» de la marca han desaparecido.
- Dirección: la web pone **Sant Bartomeu 35, El Campello**; las propuestas (de las tarjetas), **Astrónomo Comas Solá 1, Alicante**.
- «+25 años» de los abogados senior, docentes de la Universidad de Alicante, Outman Amal como socio director, nota del fundador.
- Datos registrales del aviso legal (hoja A-206121, marca M4419700).
- «Te llamamos en menos de 24 h» y «Atendemos en toda España»: seguían pendientes.
- Fotos: socios juntos, cada socio y el despacho.

## Las tres propuestas

| | Idea de partida | Dice de la marca | Capta a |
|---|---|---|---|
| [**Plazo**](plazo/) | La página es el calendario del procedimiento: notificación anotada a boli y seis fases con un indicador fijo del margen de maniobra | Sabemos exactamente dónde estás | Quien acaba de recibir una notificación |
| [**Umbral**](umbral/) | La página empieza por el final: una casa que se enciende, un interruptor antes/después y tres puertas que se abren | Esto va de tu casa, no de tu expediente | Quien está agotado o siente vergüenza |
| [**Balanza**](balanza/) | La página es la cuenta: un simulador con deslizadores y una balanza que se inclina según el resultado | Aquí hay dinero tuyo; que lo cobres tú | Quien ya ha asumido que vende |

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

El simulador de **Balanza** arranca con cifras de ejemplo (120.000 € de deuda, 145.000 € de valor, quita del 40 %) y está rotulado como simulación orientativa. Conviene que Óscar valide los rangos de los deslizadores, sobre todo el de la quita (0–60 %), y el texto legal que lo acompaña.

## Contenido verificado

La web está en mantenimiento; el contenido sale de la captura de Wayback Machine del 13 de abril de 2026 y de las tarjetas de visita: los siete servicios, los tres públicos (propietario, familiar o inquilino, comprador), el modelo 90/10, el estudio gratuito, los «más de 15 años» y «más de 50 despachos colaboradores», teléfono, correo, horario, dirección y el texto del aviso institucional del pie.

Las descripciones de las seis fases de **Plazo** y las frases del antes/después de **Umbral** son redacción nueva, no texto del cliente: conviene que Óscar o uno de los despachos colaboradores las revise antes de publicar.

## Criterios técnicos aplicados

- `prefers-reduced-motion` respetado en las tres.
- Las animaciones de entrada llevan red de seguridad: si el `IntersectionObserver` no llega a dispararse, el contenido se muestra igualmente.
- Sin JavaScript todo el contenido es visible: las pestañas, las puertas y el antes/después se muestran abiertos.
- Objetivos táctiles de 44 px o más; los campos de formulario van envueltos en `<label>`.
- Los formularios son de maqueta y no envían datos.
