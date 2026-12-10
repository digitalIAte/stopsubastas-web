# Cambios de copy sobre la vista previa del 10 dic

La web de esta carpeta es la **salida compilada** del proyecto del socio (`npm run build` desde `contenido/*.json`).
Los cambios de abajo se han hecho directamente en el HTML: **hay que pasarlos también a `contenido/`**, o el
siguiente `build` los borra.

## Portada

| Dónde | Antes | Ahora | Por qué |
|---|---|---|---|
| `<title>` y `og:title` | STOP Subastas · Que gane tu familia | Defensa ante subastas y ejecuciones hipotecarias \| STOP Subastas | El título es lo que sale en Google: tiene que decir qué se hace, no el eslogan |
| Antetítulo del hero | Asesoría jurídica y financiera | Ejecuciones hipotecarias, subastas y desahucios | Quien llega con una notificación reconoce su problema en el primer vistazo |
| Cómo trabajamos (H2) | Te ayudamos a encontrar la solución. | De la primera llamada a tu situación resuelta. | La frase anterior vale para cualquier negocio; la nueva describe los 4 pasos |
| Cuestionario (H2) | Cuéntanos tu caso. | ¿Qué opciones tienes? | Habla de lo que gana quien responde, no de lo que nos da |
| Cuestionario (entradilla) | Responde a este breve cuestionario para ver qué posibilidades tienes. | Elige tu situación y responde unas preguntas cortas. En dos minutos verás una orientación y, si quieres, te llamamos. | Dice cuánto cuesta (2 min) y qué pasa al final |
| Preguntas frecuentes (H2) | Lo que nos preguntan todas las familias antes de llamarnos. | Lo que casi todos nos preguntan antes de llamar. | Más corto y sin el absoluto «todas» |

## Toda la web

| Dónde | Antes | Ahora | Por qué |
|---|---|---|---|
| FAQ «No puedo pagar la hipoteca» (portada y Preguntas frecuentes) | Casi siempre hay margen para negociar | En muchos casos hay margen para negociar | No prometer lo que no depende de nosotros |
| Tarjeta «Soy avalista» | (sin descripción) | Avalé la hipoteca de otra persona. | Las seis tarjetas iguales; ayuda a elegir |
| Tarjeta «Soy familiar…» | (sin descripción) | La casa es de un familiar y vivo en ella. | Ídem |
| Tarjeta «Soy inquilino» | (sin descripción) | Pago un alquiler y la casa tiene deudas o se ha subastado. | Ídem |
| Tarjeta «Vivo sin contrato…» | (sin descripción) | Busco un alquiler en regla, comprarla o una salida pactada. | Ídem: deja claro que es regularizar, no ocupar |

## Títulos de las páginas de «Tu situación» (SEO)

Antes eran solo «Soy avalista», «Soy inquilino»… Ahora responden a lo que la gente busca:

- Propietario: No puedo pagar la hipoteca: qué hacer si eres el propietario
- Ex propietario: Tu casa ya se subastó: opciones si eres el ex propietario
- Avalista: Avalista de una hipoteca impagada: cómo proteger tus bienes
- Familiar: Vives en la casa de un familiar con deudas: qué puedes hacer
- Inquilino: Inquilino en una vivienda embargada o subastada
- Sin contrato: Vivir sin contrato en una vivienda: cómo regularizar tu situación

## Fuera del copy

- `assets/main.js`: en `*.github.io` el formulario no intenta enviar (allí no hay PHP) y muestra un aviso de vista
  previa con el teléfono. En Hostinger funciona igual que antes.
