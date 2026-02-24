# OpenBowl

🌐 [English](README.md) · **Español** · [中文](README_CN.md)

📖 [Fórmulas](docs/formulas.md) · [Preparación](docs/prep-methods.md) · [Remojo](docs/soaking-protocol.md) · [Biodisponibilidad](docs/bioavailability-hacks.md) · [Datos Nutricionales](docs/nutrition-methodology.md) · [FAQ](docs/faq.md)

**Un bowl nutritivo, denso y open-source para el día a día. Versionado como software, comido como comida.**

<p align="center">
  <img src="assets/setup-overview.jpg" alt="Setup de OpenBowl: máquina Joyoung con tarros de ingredientes" width="600">
</p>

<p align="center">
  <em>Legumbres, semillas y verduras. Un bowl, cero improvisación.</em>
</p>

---

## La Receta

Aquí empieza todo. Una amiga obsesionada con el biohacking y con envejecer de forma saludable me escribió esta fórmula. La probé, me gustó, y pensé: esto lo tiene que conocer más gente. Así que lo puse aquí, con la idea de ir mejorándolo con su ayuda y la de quien quiera sumarse.

| Ingrediente       | Peso (seco/crudo)        | ¿Remojar toda la noche? | Notas                              |
| ----------------- | ------------------------ | ------------------------ | ---------------------------------- |
| Garbanzos         | 25 g                     | Sí                       |                                    |
| Alubias negras    | 25 g                     | Sí                       |                                    |
| Alubias blancas   | 25 g                     | Sí                       | Tipo navy, cannellini, o similar   |
| Lentejas          | 25 g                     | Sí (por simplicidad)     | Se pueden remojar aparte           |
| Semillas de lino  | 20 g                     | **No**                   | Gelifican; añadir en seco tras la cocción |
| Quinoa            | 15 g                     | No (enjuagar bien)       | Enjuagar para quitar saponinas     |
| Zanahorias        | 2 grandes (~150 g)       | —                        | Peladas, troceadas                 |
| Brócoli           | 3 coronas med-gdes (~200 g) | —                     | Cortado en trozos                  |

**Tras la cocción, añadir en frío:**

| Adición           | Cantidad                 | Por qué                                     |
| ----------------- | ------------------------ | -------------------------------------------- |
| Zumo de limón     | ½ limón                  | Da frescura y potencia la absorción de hierro |
| Sal yodada        | Pellizco al gusto        | No toda la sal de mesa es yodada, revisar etiqueta |

**Agua:** 600–1000 ml (las verduras aportan humedad). Ajustar al espesor deseado.

<p align="center">
  <img src="assets/dry-mix-detail.jpg" alt="Mezcla de ingredientes secos dentro de la jarra Joyoung" width="360">
</p>

<p align="center">
  <em>135 g de ingredientes secos + verduras frescas, listos para agua y un ciclo de cocción. Ración individual.</em>
</p>

### Cómo Prepararlo

No necesitas ningún equipo especial. Una olla y una batidora son suficiente.

1. **Remoja** las legumbres (garbanzos, alubias negras, alubias blancas, lentejas) durante 8–12 horas, toda la noche.
2. **Enjuaga** todo bien, especialmente la quinoa. Pela y trocea las zanahorias.
3. **Cuece** las legumbres y las zanahorias en agua hirviendo unos 45–55 minutos, hasta que las legumbres estén completamente blandas.
4. **Añade** el brócoli y la quinoa en los últimos 15 minutos.
5. **Tritura** hasta la textura que prefieras. Añade las semillas de lino y tritura brevemente (gelifican si se cuecen mucho en líquido).
6. **Termina** con zumo de limón y sal yodada. El limón le da un punto fresco muy agradable que hace el bowl mucho más fácil de comer, y además mejora significativamente la absorción del hierro no hemo.
7. **Ajusta** el agua hasta que quede como quieres.

**Textura objetivo:** crema espesa que se coma con cuchara. La cuchara se sostiene de pie, pero la mezcla sigue húmeda y jugosa. No es un batido.

> **¿Tienes una máquina tipo Joyoung para leche de soja?** También funciona, y de hecho es lo que uso a diario. Ver [docs/prep-methods.md](docs/prep-methods.md) para los detalles. La máquina es cómoda, no obligatoria.

> **Detalles del remojo:** [docs/soaking-protocol.md](docs/soaking-protocol.md) explica qué remojar, qué no, y qué hacer si remojaste todo junto por accidente (no pasa nada, tranquilo).

---

## Por Qué Existe Esto

La mayoría de recetas viven en un blog de comida, envueltas en una historia personal y diecisiete anuncios. Esta vive en GitHub. Suena absurdo, y un poco lo es, pero tiene sentido.

Si este bowl va a ser una de las cosas principales que como, día tras día, quiero saber exactamente qué cambié y cuándo. Quiero trackear qué funciona y qué no. Y quiero que otras personas puedan probarlo, ajustarlo y contarme qué les funcionó.

Las recetas suelen ser "un puñado de esto, ojo clínico, y esperanza." Eso vale para una cena. No vale para algo que comes cada día y que realmente quieres optimizar.

Así que aquí estamos: un repo en GitHub para un bowl de legumbres. Control de versiones, changelogs, problemas conocidos, pull requests. Todo. Biohacking práctico y open-source para una comida diaria.

**¿El objetivo a largo plazo?** Encontrar iterativamente algo cercano al santo grial de la nutrición diaria para envejecer de forma saludable. No con afirmaciones milagrosas ni protocolos de gurú, sino con documentación, pruebas reales y reportes honestos de lo que funciona. Es un experimento científico muy lento y muy delicioso.

---

## El Sistema de Fórmulas

La receta original es muy buena, pero no cubre todo lo que tu cuerpo necesita por sí sola. Eso es esperable y está bien. La idea es construir sobre ella en capas.

| Nivel     | Nombre       | Qué Hace                                  |
| --------- | ------------ | ------------------------------------------ |
| Fórmula 1 | **BASE**     | La receta de arriba. Proteína, fibra, minerales, saciedad. |
| Fórmula 2 | **COMPLETA** | Base + unas pocas adiciones simples para cerrar las carencias más comunes. |
| Fórmula 3 | **PLUS++**   | Completa + extras opcionales avanzados para los curiosos. |

### Fórmula 1, BASE

Es la receta que acabas de leer. ~35 g de proteína, ~31 g de fibra, buen hierro, magnesio, folato, y vitaminas A y K gracias a las verduras. Es una comida fuerte para una sola ración, pensada para complementar una dieta variada el resto del día. No es una dieta completa por sí sola, y no pretende serlo.

**Lo que no cubre:** B12, vitamina D, omega-3 EPA/DHA, y el calcio sigue siendo bajo. Dos nueces de Brasil al día cubren el selenio (importante para la función cerebral y tiroidea); un vaso de leche vegetal fortificada (soja, avena) ayuda con calcio y vitamina D.

### Fórmula 2, COMPLETA

Toma la Fórmula 1 y añade un pequeño "pack de completado frío" para tapar las carencias. La idea es que sea ridículamente fácil.

| Cuándo    | Qué                                                                         |
| --------- | --------------------------------------------------------------------------- |
| Mañana    | Leche vegetal fortificada (calcio, vitamina D) + una pieza de fruta        |
| Comida    | OpenBowl + cápsula de B12 + cápsula de aceite de algas                      |

Eso es todo. Dos momentos en tu día. El limón y la sal yodada ya forman parte de la receta base.

### Fórmula 3, PLUS++

Para quienes quieren ir más allá. Módulos opcionales como selenio (nueces de Brasil), colina (lecitina de soja), creatina, verduras específicas y estrategias de timing con polifenoles. Nada de esto es obligatorio.

**Detalles completos de las tres fórmulas:** [docs/formulas.md](docs/formulas.md)

---

## Cobertura Nutricional

| Nutriente           | Fórmula 1 (Base)            | Fórmula 2 (Completa)  | Fórmula 3 (Plus++) |
| ------------------- | --------------------------- | --------------------- | ------------------- |
| Proteína            | ✅ Fuerte (~35 g)            | ✅ Fuerte              | ✅ Fuerte            |
| Fibra               | ✅ Excelente (~31 g)         | ✅ Excelente           | ✅ Excelente         |
| Hierro (no hemo)    | ✅ Bueno (~9,5 mg) + limón   | ✅✅ Optimizado        | ✅✅ Optimizado      |
| Zinc                | ✅ Moderado (~6 mg)          | ✅ Moderado            | ✅ Moderado+         |
| Magnesio            | ✅ Bueno (~295 mg)           | ✅ Bueno               | ✅ Bueno             |
| Folato              | ✅ Bueno                     | ✅ Excelente           | ✅ Excelente         |
| Vitamina A          | ✅ Excelente (zanahorias)    | ✅ Excelente           | ✅ Excelente         |
| Vitamina K          | ✅ Excelente (brócoli)       | ✅ Excelente           | ✅ Excelente         |
| Vitamina C          | ⚠️ Parcial (limón)           | ✅ + fruta             | ✅ + fruta           |
| Yodo                | ⚠️ Parcial (sal yodada)      | ✅ Cubierto            | ✅ Cubierto          |
| B12                 | ❌ Carencia                  | ✅ Cubierto            | ✅ Cubierto          |
| Vitamina D          | ❌ Carencia                  | ⚠️ Parcial             | ✅ Cubierto          |
| Calcio              | ⚠️ Bajo-moderado (~310 mg)   | ✅ Leche vegetal fort. | ✅ Cubierto          |
| Omega-3 EPA/DHA     | ⚠️ Solo ALA (lino)           | ✅ Aceite de algas     | ✅ Aceite de algas   |
| Selenio             | ⚠️ Variable                  | ⚠️ Variable            | ✅ Nuez de Brasil    |
| Colina              | ⚠️ Bajo                      | ⚠️ Parcial             | ✅ Lecitina de soja  |

> ✅ = bien cubierto · ⚠️ = parcial o variable · ❌ = carencia notable

---

## Escalas de Reporte

Si lo pruebas y quieres compartir resultados (por favor, hazlo), usa estas escalas:

**Textura (T0–T4):** T0 = sopa, T1 = crema bebible, T2 = crema espesa, **T3 = con cuchara (objetivo)**, T4 = demasiado denso

**Tolerancia digestiva (D0–D3):** D0 = sin problemas, D1 = hinchazón leve, D2 = moderada, D3 = molestia significativa

**Complejidad (C1–C3):** C1 = solo base, C2 = base + pack completo, C3 = stack plus++ completo

**Disponibilidad (A1–A3):** A1 = solo supermercado, A2 = + herboristería, A3 = incluye suplementos

---

## ¿Quieres Ayudar?

Este es un proyecto abierto. Si has probado una variación, encontrado un dato incorrecto, tienes un método de preparación diferente, o simplemente quieres corregir una errata, eres bienvenido/a. Para cosas pequeñas no hace falta formalidad, abre un issue o un PR.

Ver [CONTRIBUTING.md](CONTRIBUTING.md) para algo más de detalle, pero la verdad, el listón es bajo: sé específico/a, amable, y si cambiaste la receta, cuéntanos qué tal fue.

---

## Más Lectura

| Doc | Contenido |
| --- | --------- |
| [docs/formulas.md](docs/formulas.md) | Especificaciones completas de Base, Completa y Plus++ |
| [docs/prep-methods.md](docs/prep-methods.md) | Método Joyoung + método olla y batidora |
| [docs/soaking-protocol.md](docs/soaking-protocol.md) | Qué remojar, qué no, solución de problemas |
| [docs/bioavailability-hacks.md](docs/bioavailability-hacks.md) | Cómo sacar más nutrientes de los mismos alimentos |
| [docs/nutrition-methodology.md](docs/nutrition-methodology.md) | Cómo se estiman los números y dónde pueden fallar |
| [docs/faq.md](docs/faq.md) | Preguntas frecuentes |

---

## Licencia

Código y plantillas: [MIT](LICENSE). Contenido de recetas y documentación: [CC-BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Úsalo, compártelo, mejóralo.

OpenBowl no es consejo médico. Es un proyecto de recetas con estimaciones nutricionales. Tus necesidades son tuyas. Consulta a un profesional si tienes dudas.

---

*Hecho con legumbres, markdown, y un compromiso desmesurado con la reproducibilidad.*

*Receta original inspirada por Mimi, que entregó la fórmula semilla en una servilleta, sin control de versiones.* 😉
