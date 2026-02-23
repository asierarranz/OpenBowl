# OpenBowl

🌐 [English](README.md) · **Español** · [中文](README_CN.md)

📖 [Fórmulas](docs/formulas.md) · [Preparación](docs/prep-methods.md) · [Remojo](docs/soaking-protocol.md) · [Biodisponibilidad](docs/bioavailability-hacks.md) · [Datos Nutricionales](docs/nutrition-methodology.md) · [FAQ](docs/faq.md)

**Un bowl nutritivo, denso y open-source para el día a día. Versionado como software, comido como comida.**

<p align="center">
  <img src="assets/setup-overview.jpg" alt="Setup de OpenBowl: máquina Joyoung con tarros de ingredientes" width="600">
</p>

<p align="center">
  <em>Seis ingredientes, un bowl, cero improvisación.</em>
</p>

---

## La Receta

Aquí empieza todo. Una amiga obsesionada con el biohacking y con envejecer de forma saludable me escribió esta fórmula. La probé, me gustó, y pensé: esto lo tiene que conocer más gente. Así que lo puse aquí, con la idea de ir mejorándolo con su ayuda y la de quien quiera sumarse.

| Ingrediente       | Peso en seco | ¿Remojar toda la noche? | Notas                              |
| ----------------- | ------------ | ------------------------ | ---------------------------------- |
| Garbanzos         | 45 g         | Sí                       |                                    |
| Alubias negras    | 45 g         | Sí                       |                                    |
| Alubias blancas   | 45 g         | Sí                       | Tipo navy, cannellini, o similar   |
| Lentejas          | 10 g         | Sí (por simplicidad)     | Se pueden remojar aparte           |
| Semillas de lino  | 20 g         | **No**                   | Gelifican si se remojan, añadir en seco |
| Quinoa            | 20 g         | No (enjuagar bien)       | Enjuagar para quitar saponinas     |

**Agua:** 800–1200 ml, según lo espeso que lo quieras.

<p align="center">
  <img src="assets/dry-mix-detail.jpg" alt="Mezcla de ingredientes secos dentro de la jarra Joyoung" width="360">
</p>

<p align="center">
  <em>185 g de ingredientes secos, listos para agua y un ciclo de cocción.</em>
</p>

### Cómo Prepararlo

No necesitas ningún equipo especial. Una olla y una batidora son suficiente.

1. **Remoja** las legumbres (garbanzos, alubias negras, alubias blancas, lentejas) durante 8–12 horas, toda la noche.
2. **Enjuaga** todo bien, especialmente la quinoa (tiene una capa amarga llamada saponinas).
3. **Cuece** en agua hirviendo unos 45–55 minutos, hasta que todas las legumbres estén completamente blandas.
4. **Añade** las semillas de lino y la quinoa en los últimos 15–20 minutos (o cuécelas aparte).
5. **Tritura** hasta la textura que prefieras.
6. **Ajusta** el agua hasta que quede como quieres.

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

Es la receta que acabas de leer. ~37 g de proteína, ~31 g de fibra, buen hierro, magnesio, folato y más. Es una comida fuerte. No es una dieta completa por sí sola, y no pretende serlo.

**Lo que no cubre:** B12, vitamina D, yodo, omega-3 EPA/DHA, vitamina C (destruida por la cocción), calcio, y dependiendo de lo que comas aparte, vitaminas A/K y colina.

### Fórmula 2, COMPLETA

Toma la Fórmula 1 y añade un pequeño "pack de completado frío" para tapar las carencias. La idea es que sea ridículamente fácil.

| Cuándo    | Qué                                                                         |
| --------- | --------------------------------------------------------------------------- |
| Mañana    | Leche de soja fortificada (calcio, vitamina D) + una pieza de fruta        |
| Comida    | OpenBowl + chorrito de limón, sal yodada, y opcionalmente una cápsula de B12 + aceite de algas |

Eso es todo. Dos momentos en tu día.

### Fórmula 3, PLUS++

Para quienes quieren ir más allá. Módulos opcionales como selenio (nueces de Brasil), colina (lecitina de soja), creatina, verduras específicas y estrategias de timing con polifenoles. Nada de esto es obligatorio.

**Detalles completos de las tres fórmulas:** [docs/formulas.md](docs/formulas.md)

---

## Cobertura Nutricional

| Nutriente           | Fórmula 1 (Base)  | Fórmula 2 (Completa) | Fórmula 3 (Plus++) |
| ------------------- | ----------------- | --------------------- | ------------------- |
| Proteína            | ✅ Fuerte (~37 g)  | ✅ Fuerte              | ✅ Fuerte            |
| Fibra               | ✅ Excelente (~31 g) | ✅ Excelente        | ✅ Excelente         |
| Hierro (no hemo)    | ✅ Bueno (~11 mg)  | ✅✅ + boost Vit C     | ✅✅ Optimizado      |
| Zinc                | ✅ Moderado        | ✅ Moderado            | ✅ Moderado+         |
| Magnesio            | ✅ Bueno (~285 mg) | ✅ Bueno               | ✅ Bueno             |
| Folato              | ✅ Excelente       | ✅ Excelente           | ✅ Excelente         |
| B12                 | ❌ Carencia        | ✅ Cubierto            | ✅ Cubierto          |
| Vitamina D          | ❌ Carencia        | ⚠️ Parcial             | ✅ Cubierto          |
| Vitamina C          | ❌ Se destruye     | ✅ Añadida en frío     | ✅ Añadida en frío   |
| Yodo                | ❌ Carencia        | ✅ Sal yodada          | ✅ Sal yodada        |
| Calcio              | ⚠️ Bajo            | ✅ Leche soja fortif.  | ✅ Cubierto          |
| Omega-3 EPA/DHA     | ⚠️ Solo ALA (lino) | ✅ Aceite de algas     | ✅ Aceite de algas   |
| Selenio             | ⚠️ Variable        | ⚠️ Variable            | ✅ Nuez de Brasil    |
| Colina              | ⚠️ Bajo            | ⚠️ Parcial             | ✅ Lecitina de soja  |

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
