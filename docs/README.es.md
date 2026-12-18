<p align="center"><img src="logo.png" alt="ParallelU" width="120"></p>

<h1 align="center">Adivino Chino</h1>

<p align="center"><sub>奇門算命師</sub></p>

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

<p align="center"><b>Sin app de horóscopos. Pregunta a tu agente y recibe una lectura basada en una carta real.</b></p>

<p align="center">Una skill de agente para Qimen Dunjia (奇門遁甲) y BaZi (八字): tu día, una decisión, tu carta de vida, la compatibilidad o un sueño. La carta se calcula en tu equipo; tu agente escribe la lectura, en tu idioma.</p>

<p align="center">
  <a href="#quick-start">Inicio rápido</a> ·
  <a href="../SKILL.md">La skill</a> ·
  <a href="#just-talk">Qué puedes preguntar</a> ·
  <a href="#privacy">Privacidad</a> ·
  <a href="https://parallelu.vitapia.app">ParallelU</a>
</p>

<p align="center"><a href="hero.mp4"><img src="hero.webp" width="720" alt="Al preguntar por el día, el tablero de nueve palacios se completa y se iluminan las mejores direcciones"></a></p>

<p align="center"><sub>La carta es la salida del script para el 16 de diciembre de 2026, 09:00. La respuesta es un ejemplo abreviado.</sub></p>

## ¿Por qué Adivino Chino?

Si pides una lectura de Qimen a un chatbot, no tiene ninguna carta que leer y rellena el hueco con suposiciones. Esta skill da primero a tu agente la carta real: un pequeño script de Python la calcula y tu agente la lee con plantillas de prompt probadas.

- **Sin app ni cuenta.** Funciona en Claude, Claude Code, Codex, Cursor y cualquier agente compatible con skills.
- **Calculado, no adivinado.** Tu agente solo puede usar los troncos, estrellas, puertas y espíritus que devuelve el script, y una advertencia grave pesa más que una puntuación alta.
- **Se queda en tu equipo.** El script no hace peticiones de red. Sin servidor ni clave de API.

<a id="quick-start"></a>
## Inicio rápido

| Opción | Ideal para | Cómo empezar |
|---|---|---|
| **Comando skills** | Claude Code, Codex, Cursor y otros agentes compatibles con skills | `npx skills add ketherchau/chinese-fortune-teller` |
| **Plugin de Claude Code** | Gestionarla con `/plugin` | `/plugin marketplace add ketherchau/chinese-fortune-teller` y luego `/plugin install chinese-fortune-teller@parallelu` |
| **Carpeta de skills** | Cualquier agente que lea una carpeta de skills | `git clone https://github.com/ketherchau/chinese-fortune-teller ~/.claude/skills/chinese-fortune-teller` (Codex: `~/.codex/skills/`) |
| **Sin agente** | Sin instalar nada (requiere iniciar sesión) | [parallelu.vitapia.app](https://parallelu.vitapia.app) |

> **Una sola biblioteca:** Python 3.10 o posterior, más `pip install sxtwl==2.0.7`. Algunos sistemas, como los Mac con Apple Silicon, la compilan y necesitan un compilador de C++ (en Mac: `xcode-select --install`). Tu agente pregunta antes de instalar nada.

<a id="get-started"></a>
## Empieza paso a paso

Cada paso se le puede decir a tu agente tal cual.

1. **Instala la skill:** `npx skills add ketherchau/chinese-fortune-teller`
2. **Añade la biblioteca:** «Instala lo que necesita la skill del adivino.»
3. **Pruébala:** «Ejecuta la autoprueba del adivino.» (`python3 scripts/test_reading.py` en la carpeta de la skill)
4. **Crea un space:** «Crea el space interactivo 奇門算命師.» Solo si tu agente puede crear apps o spaces.
5. **Pregunta por hoy:** «¿Cómo se presenta mi día?»
6. **Profundiza:** «Lee mi carta de vida: nací el 15 de mayo de 1990 a las 14:30, mujer.»

O pega esto una vez:

```text
Instala la skill chinese-fortune-teller (https://github.com/ketherchau/chinese-fortune-teller), comprueba que funciona, crea su space interactivo si puedes y luego dame la lectura de hoy. Pregúntame antes de instalar nada.
```

- Da tu hora exacta de nacimiento si la sabes. Si no, dilo: la lectura será mucho menos fiable y tu agente nunca debe inventarse una.
- La hora de nacimiento es la hora local del reloj donde naciste.

<a id="just-talk"></a>
## Solo habla con tu agente

<table>
  <tr>
    <td width="25%" align="center" valign="top"><img src="card-today.jpg" alt="Amanecer sobre montañas con una brújula" width="100%"><br><b>Hoy</b><br><sub>«¿Cómo se presenta mi día?»</sub></td>
    <td width="25%" align="center" valign="top"><img src="card-decision.jpg" alt="Un camino que se bifurca entre dos farolillos" width="100%"><br><b>Una decisión</b><br><sub>«¿Acepto la oferta esta semana?»</sub></td>
    <td width="25%" align="center" valign="top"><img src="card-match.jpg" alt="Dos carpas koi girando una alrededor de la otra" width="100%"><br><b>Compatibilidad</b><br><sub>«¿Somos compatibles?»</sub></td>
    <td width="25%" align="center" valign="top"><img src="card-dream.jpg" alt="Una luna creciente sobre una ola" width="100%"><br><b>Sueños</b><br><sub>«Soñé con una inundación. 解夢»</sub></td>
  </tr>
</table>

| Tú dices | Tu agente |
|---|---|
| «¿Cómo se presenta mi día?» | Calcula la carta de la franja de dos horas actual, ordena las direcciones y escribe tu pronóstico |
| «¿Acepto la oferta esta semana?» | Calcula la carta del momento en que preguntas y la lee para tu pregunta |
| «Lee mi carta de vida: nací el 15 de mayo de 1990 a las 14:30, mujer.» | Lee tus cuatro pilares, tu carta de vida (終身盤) y tus ciclos de suerte |
| «¿Qué tipo de pareja me conviene?» | Describe tu pareja ideal a partir de tu carta natal |
| «¿Qué años pintan bien para el amor?» | Repasa tus momentos para el amor año por año |
| «¿Somos compatibles?» | Calcula la carta de ambos y las compara; necesita las dos horas de nacimiento |
| «Anoche soñé con una inundación. 解夢» | Lee el sueño con hexagramas de la flor del ciruelo |
| «Dame una lectura rápida de autorreflexión.» | Te hace unas preguntas de opción doble y lee tus respuestas |
| «Muéstramelo como página.» | Dibuja el tablero de nueve palacios, tarjetas de lectura y una tabla de direcciones |

- **Tarjetas, tablas o texto.** Si tu agente puede mostrar una página (artifact, canvas, navegador), `scripts/render.py` dibuja el tablero, la lectura en tarjetas y una tabla de direcciones ordenada. En el chat usa tablas Markdown; en otros lugares, listas breves.
- **Cualquier idioma.** Las plantillas están en chino e inglés; tu agente escribe en tu idioma y mantiene los términos de Qimen y BaZi en caracteres chinos con una breve explicación.

### El space interactivo

Si tu agente puede crear apps o spaces, se ofrece a crear uno al instalar, y solo lo hace si dices que sí.

- **Cuatro pestañas:** 命盤 (carta), 方位 (direcciones), 解讀 (lecturas) y 問事 (preguntar), con etiquetas en tu idioma.
- **Pregunta dentro:** tu pregunta queda como 等候解讀中 (en espera). Tu agente revisa cada 15 minutos aproximadamente y deja la respuesta en el mismo sitio, así que no es instantáneo.
- **Un solo space, lecturas reales:** reinstalar actualiza el space que ya tienes, y empieza con una lectura real, nunca con datos de demostración.

Sin soporte para apps, tu agente muestra la página visual en su lugar.

### Cómo se hace una lectura

```mermaid
flowchart LR
  A["Tú preguntas"] --> B["reading.py<br>calcula la carta"]
  B --> C["El agente elige una<br>plantilla en references/"]
  C --> D["Lectura en tu idioma"]
```

Ejecuta el script tú mismo para ver lo que ve tu agente:

```bash
python3 scripts/reading.py --at "1990-05-15 14:30" --gender female --lang en
```

Imprime JSON con los cuatro pilares (八字), los nueve palacios, una puntuación y notas de patrones (格局) por dirección, hexagramas de la flor del ciruelo y, con `--gender`, los ciclos de suerte. Omite `--at` para el momento actual.

<a id="privacy"></a>
## Privacidad y límites honestos

### Lo que se queda en tu equipo
- **La carta:** el script funciona sin conexión, sin cuenta y sin servidor.
- **La página visual:** un archivo autónomo que no ejecuta scripts y tiene bloqueado cargar nada de la web.

### Límites honestos
- **Tu proveedor de modelo ve tu chat** con tu agente, incluida la carta y los datos de nacimiento.
- **El space guarda tus preguntas,** y los datos de nacimiento que des con ellas, en la app de tu agente. No escribas contraseñas ni otros secretos.
- **Sin corrección de tiempo solar verdadero.** Las horas se toman como hora local del reloj.
- **Las puntuaciones son una clasificación aproximada.** Un patrón muy desfavorable como 六儀擊刑 va a las advertencias, sea cual sea la puntuación.
- **Para reflexión y entretenimiento,** no es consejo médico, legal ni financiero.

## Licencia

[MIT-0](../LICENSE): úsala como quieras, sin necesidad de atribución.

---

<p align="center">De <a href="https://parallelu.vitapia.app">ParallelU</a>.<br><sub>Ilustraciones y fondo de cabecera hechos con <a href="https://gemini.google.com/">Gemini</a>; cabecera animada con <a href="https://github.com/heygen-com/hyperframes">HyperFrames</a>.</sub></p>
