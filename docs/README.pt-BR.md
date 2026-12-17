<p align="center">
  <img src="logo.png" alt="ParallelU" width="120">
</p>

<h1 align="center">Adivinho Chinês</h1>

<p align="center">
  <a href="../README.md">English</a> ·
  <a href="README.zh-TW.md">繁體中文</a> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <b>Português</b> ·
  <a href="README.vi.md">Tiếng Việt</a>
</p>

<p align="center"><b>Leituras diárias e de vida com Qimen Dunjia (奇門遁甲) e BaZi (八字), para o seu agente de IA.</b></p>

<p align="center">O mapa é calculado no seu computador. Seu agente escreve a leitura.</p>

<p align="center">
  <a href="#quick-start"><img src="https://img.shields.io/badge/Instalar_a_skill-12172A?style=for-the-badge" height="40" alt="Instalar a skill"></a>&nbsp;
  <a href="https://parallelu.vitapia.app"><img src="https://img.shields.io/badge/Abrir_o_ParallelU_na_web-2E7D66?style=for-the-badge" height="40" alt="Abrir o ParallelU na web"></a>
</p>

<p align="center">
  <a href="#quick-start">Início rápido</a> ·
  <a href="#what-you-can-ask">O que perguntar</a> ·
  <a href="#how-it-works">Como funciona</a> ·
  <a href="#privacy-and-limits">Privacidade</a> ·
  <a href="https://parallelu.vitapia.app">ParallelU</a>
</p>

<p align="center">
  <a href="hero.mp4"><img src="hero.webp" width="100%" alt="Ao perguntar como será o dia, o mapa dos nove palácios se preenche e as melhores direções se acendem"></a>
</p>

<p align="center"><sub>O mapa mostrado é a saída real do script para 16 de dezembro de 2026, 09:00. A resposta é um exemplo resumido.</sub></p>

Pergunte ao seu agente sobre o dia de hoje, uma decisão, seu mapa de vida ou um sonho. Um pequeno script em Python monta o mapa Qimen, e o agente o interpreta com os modelos em [`references/`](../references). Sem conta, sem servidor e sem chave de API extra.

## Formas de usar

| | Indicado para | Começar |
|---|---|---|
| **Seu agente de código** | Claude Code, Codex, Cursor e outros agentes com suporte a skills | `npx skills add ketherchau/chinese-fortune-teller` |
| **Plugin do Claude Code** | Gerenciar com `/plugin` | [Comandos do plugin](#quick-start) |
| **Página visual** | Tabuleiro, cartões e tabelas em um artifact, canvas ou navegador | `python3 scripts/render.py --out chart.html` |
| **Só o script** | Obter o mapa em JSON | `python3 scripts/reading.py` |
| **ParallelU na web** | Nada para instalar (requer login) | [parallelu.vitapia.app](https://parallelu.vitapia.app) |

<a id="what-you-can-ask"></a>

## O que perguntar

<table>
  <tr>
    <td width="25%" align="center" valign="top"><img src="card-today.jpg" alt="Nascer do sol nas montanhas com uma bússola" width="100%"><br><b>Hoje</b><br><sub>"Como vai ser o meu dia?"</sub></td>
    <td width="25%" align="center" valign="top"><img src="card-decision.jpg" alt="Um caminho que se divide entre duas lanternas" width="100%"><br><b>Uma decisão</b><br><sub>"Devo aceitar a proposta nesta semana?"</sub></td>
    <td width="25%" align="center" valign="top"><img src="card-match.jpg" alt="Duas carpas nadando em círculo" width="100%"><br><b>Compatibilidade</b><br><sub>"Nós combinamos?"</sub></td>
    <td width="25%" align="center" valign="top"><img src="card-dream.jpg" alt="Uma lua crescente sobre uma onda" width="100%"><br><b>Sonhos</b><br><sub>"Sonhei com uma enchente"</sub></td>
  </tr>
</table>

| Leitura | Experimente dizer | Precisa de |
|---|---|---|
| Hoje ou as próximas duas horas | "Como vai ser o meu dia?" | nada |
| Uma decisão | "Devo aceitar a proposta nesta semana?" | sua pergunta |
| Mapa de vida (終身盤) | "Leia meu mapa de vida: nasci em 15/05/1990 às 14:30, mulher." | data, hora de nascimento e sexo |
| Parceiro ideal | "Que tipo de parceiro combina comigo?" | seus dados de nascimento |
| Amor ano a ano | "Quais anos são bons para o amor?" | seus dados de nascimento |
| Compatibilidade | "Nós combinamos?" | os dois horários de nascimento |
| Sonho | "Sonhei com uma enchente ontem à noite." | o sonho |
| Questionário de autorreflexão | "Faça uma leitura curta de autorreflexão." | suas respostas |

As leituras vêm no seu idioma. Os modelos estão em chinês e inglês; para outros idiomas, o agente usa o modelo em inglês e escreve no seu.

<a id="quick-start"></a>

## Início rápido

**1. Instale a skill.** Com a linha de comando [skills](https://skills.sh):

```bash
npx skills add ketherchau/chinese-fortune-teller
```

Como plugin do Claude Code:

```text
/plugin marketplace add ketherchau/chinese-fortune-teller
/plugin install chinese-fortune-teller@parallelu
```

Ou clone na pasta de skills do seu agente (no Codex, use `~/.codex/skills/`):

```bash
git clone https://github.com/ketherchau/chinese-fortune-teller ~/.claude/skills/chinese-fortune-teller
```

**2. Adicione a única biblioteca.** É preciso Python 3.10 ou mais recente.

```bash
pip install sxtwl==2.0.7
```

O `sxtwl` não tem pacote pré-compilado para alguns sistemas, incluindo Macs com Apple Silicon, então o pip o compila. É preciso um compilador C++ (no Mac: `xcode-select --install`).

**3. Pergunte.** Por exemplo: _Como vai ser o meu dia?_

Se o seu agente consegue criar apps ou spaces, ele vai oferecer na instalação a criação do space interativo 奇門算命師: mapa, direções e leituras em abas, com uma caixa 問事 em que você pergunta dentro do space e a resposta aparece lá. Para pedir diretamente, diga: _Revise e instale esta skill e crie o space interativo dela._

Para conferir a instalação, execute na pasta da skill:

```bash
python3 scripts/test_reading.py
```

<a id="how-it-works"></a>

## Como funciona

```mermaid
flowchart LR
  A["Você pergunta"] --> B["reading.py<br>calcula o mapa"]
  B --> C["O agente escolhe um<br>modelo em references/"]
  C --> D["Leitura no seu idioma"]
```

Execute o script para ver o que o agente vê:

```bash
python3 scripts/reading.py --at "1990-05-15 14:30" --gender female --lang en
```

Ele imprime em JSON os quatro pilares (八字), o mapa dos nove palácios, uma pontuação e notas de padrão (格局) por direção, hexagramas da flor de ameixeira e, com `--gender`, os ciclos de sorte. Sem `--at`, usa o momento atual.

## Por que esta skill

- **Calculado, não inventado.** O agente é instruído a usar apenas os símbolos que aparecem na saída do script.
- **Alertas contam.** Uma direção bem pontuada com um padrão muito desfavorável, como 六儀擊刑, entra como cuidado, não como recomendação.
- **Calculado no seu computador.** O script não faz nenhuma requisição de rede.
- **Livre para reutilizar.** MIT-0, sem necessidade de crédito.

<a id="privacy-and-limits"></a>

## Privacidade e limites

- O provedor do modelo do seu agente ainda vê o que você digita e o mapa, como em qualquer conversa.
- Os horários são a hora local do local de nascimento; não há correção de hora solar verdadeira.
- As pontuações de direção são uma classificação aproximada.
- As leituras são para reflexão e entretenimento, não são orientação médica, jurídica ou financeira.

## Licença

[MIT-0](../LICENSE): use como quiser.

---

<p align="center">Do <a href="https://parallelu.vitapia.app">ParallelU</a>.<br><sub>Ilustrações e fundo do cabeçalho gerados com o Google Gemini; cabeçalho animado com HyperFrames.</sub></p>
