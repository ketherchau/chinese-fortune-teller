<p align="center">
  <img src="logo.png" alt="ParallelU" width="120">
</p>

<h1 align="center">Adivino Chino</h1>

<p align="center">
  <a href="../README.md">English</a> ·
  <a href="README.zh-TW.md">繁體中文</a> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.ko.md">한국어</a> ·
  <b>Español</b> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.pt-BR.md">Português</a> ·
  <a href="README.vi.md">Tiếng Việt</a>
</p>

<p align="center"><b>Lecturas diarias y de vida con Qimen Dunjia (奇門遁甲) y BaZi (八字), para tu agente de IA.</b></p>

<p align="center">La carta se calcula en tu equipo. Tu agente escribe la lectura.</p>

<p align="center">
  <a href="#quick-start"><img src="https://img.shields.io/badge/Instalar_la_skill-12172A?style=for-the-badge" height="40" alt="Instalar la skill"></a>&nbsp;
  <a href="https://parallelu.vitapia.app"><img src="https://img.shields.io/badge/Abrir_ParallelU_en_la_web-2E7D66?style=for-the-badge" height="40" alt="Abrir ParallelU en la web"></a>
</p>

<p align="center">
  <a href="#quick-start">Inicio rápido</a> ·
  <a href="#what-you-can-ask">Qué puedes preguntar</a> ·
  <a href="#how-it-works">Cómo funciona</a> ·
  <a href="#privacy-and-limits">Privacidad</a> ·
  <a href="https://parallelu.vitapia.app">ParallelU</a>
</p>

<p align="center">
  <a href="hero.mp4"><img src="hero.webp" width="100%" alt="Al preguntar por el día, la carta de nueve palacios se completa y se iluminan las mejores direcciones"></a>
</p>

<p align="center"><sub>La carta es la salida real del script para el 16 de diciembre de 2026 a las 09:00. La respuesta es un ejemplo abreviado.</sub></p>

Pregunta a tu agente por el día de hoy, una decisión, tu carta de vida o un sueño. Un pequeño script de Python traza la carta Qimen y el agente la interpreta con las plantillas de [`references/`](../references). Sin cuenta, sin servidor y sin claves de API adicionales.

## Formas de usarlo

| | Ideal para | Empezar |
|---|---|---|
| **Tu agente de código** | Claude Code, Codex, Cursor y otros agentes compatibles con skills | `npx skills add ketherchau/chinese-fortune-teller` |
| **Plugin de Claude Code** | Gestionarlo con `/plugin` | [Comandos del plugin](#quick-start) |
| **Página visual** | Tablero, tarjetas y tablas en un artifact, canvas o navegador | `python3 scripts/render.py --out chart.html` |
| **El script por sí solo** | Obtener la carta en JSON | `python3 scripts/reading.py` |
| **ParallelU en la web** | Sin instalar nada (requiere iniciar sesión) | [parallelu.vitapia.app](https://parallelu.vitapia.app) |

<a id="what-you-can-ask"></a>

## Qué puedes preguntar

<table>
  <tr>
    <td width="25%" align="center" valign="top"><img src="card-today.jpg" alt="Amanecer sobre montañas con una brújula" width="100%"><br><b>Hoy</b><br><sub>«¿Cómo se presenta mi día?»</sub></td>
    <td width="25%" align="center" valign="top"><img src="card-decision.jpg" alt="Un camino que se bifurca entre dos faroles" width="100%"><br><b>Una decisión</b><br><sub>«¿Acepto la oferta esta semana?»</sub></td>
    <td width="25%" align="center" valign="top"><img src="card-match.jpg" alt="Dos carpas nadando en círculo" width="100%"><br><b>Compatibilidad</b><br><sub>«¿Hacemos buena pareja?»</sub></td>
    <td width="25%" align="center" valign="top"><img src="card-dream.jpg" alt="Una luna creciente sobre una ola" width="100%"><br><b>Sueños</b><br><sub>«Soñé con una inundación»</sub></td>
  </tr>
</table>

| Lectura | Prueba a decir | Necesita |
|---|---|---|
| Hoy o las próximas dos horas | «¿Cómo se presenta mi día?» | nada |
| Una decisión | «¿Acepto la oferta esta semana?» | tu pregunta |
| Carta de vida (終身盤) | «Lee mi carta de vida: nací el 15 de mayo de 1990 a las 14:30, mujer.» | fecha, hora y sexo al nacer |
| Pareja ideal | «¿Qué tipo de pareja me conviene?» | tus datos de nacimiento |
| Amor año por año | «¿Qué años son buenos para el amor?» | tus datos de nacimiento |
| Compatibilidad | «¿Hacemos buena pareja?» | las dos horas de nacimiento |
| Sueño | «Anoche soñé con una inundación.» | el sueño |
| Cuestionario de reflexión | «Hazme una lectura breve de autorreflexión.» | tus respuestas |

Las lecturas llegan en tu idioma. Las plantillas están en chino e inglés; para otros idiomas el agente parte de la plantilla en inglés y escribe en el tuyo.

<a id="quick-start"></a>

## Inicio rápido

**1. Instala la skill.** Con la línea de comandos [skills](https://skills.sh):

```bash
npx skills add ketherchau/chinese-fortune-teller
```

Como plugin de Claude Code:

```text
/plugin marketplace add ketherchau/chinese-fortune-teller
/plugin install chinese-fortune-teller@parallelu
```

O clónala en la carpeta de skills de tu agente (en Codex, usa `~/.codex/skills/`):

```bash
git clone https://github.com/ketherchau/chinese-fortune-teller ~/.claude/skills/chinese-fortune-teller
```

**2. Añade la única biblioteca.** Necesitas Python 3.10 o posterior.

```bash
pip install sxtwl==2.0.7
```

`sxtwl` no tiene paquete precompilado para algunos sistemas, incluidos los Mac con Apple Silicon, así que pip lo compila. Necesitas un compilador de C++ (en Mac: `xcode-select --install`).

**3. Pregunta.** Por ejemplo: _¿Cómo se presenta mi día?_

Si tu agente puede crear apps o spaces, al instalar la skill te propondrá crear el space interactivo 奇門算命師: carta, direcciones y lecturas en pestañas, con un buzón 問事 donde preguntas dentro del space y la respuesta aparece allí. Para pedirlo directamente, di: _Revisa e instala esta skill y crea su space interactivo._

Para comprobar la instalación, ejecuta esto desde la carpeta de la skill:

```bash
python3 scripts/test_reading.py
```

<a id="how-it-works"></a>

## Cómo funciona

```mermaid
flowchart LR
  A["Preguntas"] --> B["reading.py<br>calcula la carta"]
  B --> C["El agente elige una<br>plantilla de references/"]
  C --> D["Lectura en tu idioma"]
```

Ejecuta el script para ver lo mismo que ve el agente:

```bash
python3 scripts/reading.py --at "1990-05-15 14:30" --gender female --lang en
```

Imprime en JSON los cuatro pilares (八字), la carta de los nueve palacios, una puntuación y notas de patrón (格局) por dirección, hexagramas de flor de ciruelo y, con `--gender`, los ciclos de suerte. Sin `--at` usa el momento actual.

## Por qué esta skill

- **Calculado, no inventado.** Se indica al agente que use solo los símbolos que aparecen en la salida del script.
- **Las advertencias cuentan.** Una dirección con puntuación alta pero con un patrón muy desfavorable, como 六儀擊刑, se presenta como precaución, no como recomendación.
- **Se calcula en tu equipo.** El script no hace ninguna petición de red.
- **Libre para reutilizar.** MIT-0, sin necesidad de atribución.

<a id="privacy-and-limits"></a>

## Privacidad y límites

- El proveedor del modelo de tu agente sigue viendo lo que escribes y la carta, como en cualquier conversación.
- Las horas son la hora local del lugar de nacimiento; no hay corrección de hora solar verdadera.
- Las puntuaciones de dirección son una clasificación aproximada.
- Las lecturas son para reflexionar y entretenerse, no son consejo médico, legal ni financiero.

## Licencia

[MIT-0](../LICENSE): úsalo como quieras.

---

<p align="center">De <a href="https://parallelu.vitapia.app">ParallelU</a>.<br><sub>Ilustraciones y fondo de cabecera generados con Google Gemini; cabecera animada con HyperFrames.</sub></p>
