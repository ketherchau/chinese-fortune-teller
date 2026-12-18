<p align="center"><img src="logo.png" alt="ParallelU" width="120"></p>

<h1 align="center">Adivinho Chinês</h1>

<p align="center"><sub>奇門算命師</sub></p>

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

<p align="center"><b>Nada de app de horóscopo. Pergunte ao seu agente e receba uma leitura de um mapa real.</b></p>

<p align="center">Uma skill de agente para Qimen Dunjia (奇門遁甲) e BaZi (八字): seu dia, uma decisão, seu mapa da vida, compatibilidade ou um sonho. O mapa é calculado no seu computador; seu agente escreve a leitura, no seu idioma.</p>

<p align="center">
  <a href="#quick-start">Início rápido</a> ·
  <a href="../SKILL.md">A skill</a> ·
  <a href="#just-talk">O que perguntar</a> ·
  <a href="#privacy">Privacidade</a> ·
  <a href="https://parallelu.vitapia.app">ParallelU</a>
</p>

<p align="center"><a href="hero.mp4"><img src="hero.webp" width="720" alt="Ao perguntar sobre o dia, o tabuleiro dos nove palácios se preenche e as melhores direções se acendem"></a></p>

<p align="center"><sub>O mapa mostrado é a saída do script para 16 de dezembro de 2026, 09:00. A resposta é um exemplo resumido.</sub></p>

## Por que o Adivinho Chinês?

Peça uma leitura de Qimen a um chatbot e ele não tem nenhum mapa para ler, então preenche a lacuna com palpites. Esta skill dá primeiro ao seu agente o mapa real: um pequeno script em Python o calcula, e seu agente o lê com modelos de prompt testados.

- **Sem app, sem conta.** Funciona no Claude, Claude Code, Codex, Cursor e em qualquer agente compatível com skills.
- **Calculado, não adivinhado.** Seu agente só pode usar os troncos, estrelas, portas e espíritos que o script retorna, e um aviso grave pesa mais que uma pontuação alta.
- **Fica no seu computador.** O script não faz requisições de rede. Sem servidor e sem chave de API.

<a id="quick-start"></a>
## Início rápido

| Opção | Ideal para | Como começar |
|---|---|---|
| **Comando skills** | Claude Code, Codex, Cursor e outros agentes compatíveis com skills | `npx skills add ketherchau/chinese-fortune-teller` |
| **Plugin do Claude Code** | Gerenciar com `/plugin` | `/plugin marketplace add ketherchau/chinese-fortune-teller` e depois `/plugin install chinese-fortune-teller@parallelu` |
| **Pasta de skills** | Qualquer agente que leia uma pasta de skills | `git clone https://github.com/ketherchau/chinese-fortune-teller ~/.claude/skills/chinese-fortune-teller` (Codex: `~/.codex/skills/`) |
| **Sem agente** | Nada para instalar (requer login) | [parallelu.vitapia.app](https://parallelu.vitapia.app) |

> **Uma só biblioteca:** Python 3.10 ou mais recente, mais `pip install sxtwl==2.0.7`. Alguns sistemas, incluindo Macs com Apple Silicon, a compilam e precisam de um compilador C++ (no Mac: `xcode-select --install`). Seu agente pergunta antes de instalar qualquer coisa.

<a id="get-started"></a>
## Comece passo a passo

Cada passo pode ser dito ao seu agente exatamente assim.

1. **Instale a skill:** `npx skills add ketherchau/chinese-fortune-teller`
2. **Adicione a biblioteca:** “Instale o que a skill do adivinho precisa.”
3. **Teste:** “Rode o autoteste do adivinho.” (`python3 scripts/test_reading.py` na pasta da skill)
4. **Crie um space:** “Crie o space interativo 奇門算命師.” Só se o seu agente puder criar apps ou spaces.
5. **Pergunte sobre hoje:** “Como vai ser o meu dia?”
6. **Vá mais fundo:** “Leia meu mapa da vida: nasci em 15 de maio de 1990, às 14:30, mulher.”

Ou cole isto uma vez:

```text
Instale a skill chinese-fortune-teller (https://github.com/ketherchau/chinese-fortune-teller), confira se funciona, crie o space interativo dela se puder e depois me dê a leitura de hoje. Pergunte antes de instalar qualquer coisa.
```

- Informe sua hora exata de nascimento se souber. Se não souber, diga: a leitura fica bem menos confiável, e seu agente nunca deve inventar uma.
- A hora de nascimento é a hora local do relógio onde você nasceu.

<a id="just-talk"></a>
## É só conversar com seu agente

<table>
  <tr>
    <td width="25%" align="center" valign="top"><img src="card-today.jpg" alt="Nascer do sol sobre montanhas com uma bússola" width="100%"><br><b>Hoje</b><br><sub>“Como vai ser o meu dia?”</sub></td>
    <td width="25%" align="center" valign="top"><img src="card-decision.jpg" alt="Uma bifurcação iluminada por duas lanternas" width="100%"><br><b>Uma decisão</b><br><sub>“Devo aceitar a oferta esta semana?”</sub></td>
    <td width="25%" align="center" valign="top"><img src="card-match.jpg" alt="Duas carpas koi circulando uma à outra" width="100%"><br><b>Compatibilidade</b><br><sub>“Combinamos?”</sub></td>
    <td width="25%" align="center" valign="top"><img src="card-dream.jpg" alt="Uma lua crescente sobre uma onda" width="100%"><br><b>Sonhos</b><br><sub>“Sonhei com uma enchente. 解夢”</sub></td>
  </tr>
</table>

| Você diz | Seu agente |
|---|---|
| “Como vai ser o meu dia?” | Monta o mapa da faixa de duas horas atual, ordena as direções e escreve sua previsão |
| “Devo aceitar a oferta esta semana?” | Monta o mapa do momento em que você pergunta e o lê para a sua pergunta |
| “Leia meu mapa da vida: nasci em 15 de maio de 1990, às 14:30, mulher.” | Lê seus quatro pilares, seu mapa da vida (終身盤) e seus ciclos de sorte |
| “Que tipo de parceiro combina comigo?” | Descreve seu parceiro ideal a partir do seu mapa natal |
| “Quais anos são bons para o amor?” | Percorre seus momentos para o amor ano a ano |
| “Combinamos?” | Monta o mapa das duas pessoas e os compara; precisa das duas horas de nascimento |
| “Sonhei com uma enchente ontem à noite. 解夢” | Lê o sonho com hexagramas da flor de ameixeira |
| “Me dê uma leitura rápida de autorreflexão.” | Faz algumas perguntas de escolha dupla e lê suas respostas |
| “Mostre como página.” | Desenha o tabuleiro dos nove palácios, cartões de leitura e uma tabela de direções |

- **Cartões, tabelas ou texto.** Se o seu agente puder mostrar uma página (artifact, canvas, navegador), `scripts/render.py` desenha o tabuleiro, a leitura em cartões e uma tabela de direções ordenada. No chat ele usa tabelas Markdown; em outros lugares, listas curtas.
- **Qualquer idioma.** Os modelos estão em chinês e inglês; seu agente escreve no seu idioma e mantém os termos de Qimen e BaZi em caracteres chineses com uma breve explicação.

### O space interativo

Se o seu agente puder criar apps ou spaces, ele oferece criar um na instalação, e só cria se você disser sim.

- **Quatro abas:** 命盤 (mapa), 方位 (direções), 解讀 (leituras) e 問事 (perguntar), com rótulos no seu idioma.
- **Pergunte lá dentro:** sua pergunta fica como 等候解讀中 (aguardando leitura). Seu agente verifica mais ou menos a cada 15 minutos e coloca a resposta no mesmo lugar, então não é instantâneo.
- **Um só space, leituras reais:** reinstalar atualiza o space que você já tem, e ele começa com uma leitura real, nunca com dados de demonstração.

Sem suporte a apps, seu agente mostra a página visual no lugar.

### Como uma leitura é feita

```mermaid
flowchart LR
  A["Você pergunta"] --> B["reading.py<br>calcula o mapa"]
  B --> C["O agente escolhe um<br>modelo em references/"]
  C --> D["Leitura no seu idioma"]
```

Rode o script você mesmo para ver o que seu agente vê:

```bash
python3 scripts/reading.py --at "1990-05-15 14:30" --gender female --lang en
```

Ele imprime JSON com os quatro pilares (八字), os nove palácios, uma pontuação e notas de padrões (格局) por direção, hexagramas da flor de ameixeira e, com `--gender`, os ciclos de sorte. Omita `--at` para o momento atual.

<a id="privacy"></a>
## Privacidade e limites honestos

### O que fica no seu computador
- **O mapa:** o script funciona offline, sem conta e sem servidor.
- **A página visual:** um arquivo autossuficiente que não executa scripts e está impedido de carregar qualquer coisa da web.

### Limites honestos
- **Seu provedor de modelo vê seu chat** com o agente, incluindo o mapa e os dados de nascimento.
- **O space guarda suas perguntas,** e os dados de nascimento que você der com elas, no app do seu agente. Não digite senhas nem outros segredos.
- **Sem correção para o tempo solar verdadeiro.** As horas são tratadas como hora local do relógio.
- **As pontuações são uma classificação aproximada.** Um padrão muito desfavorável como 六儀擊刑 vai para os avisos, seja qual for a pontuação.
- **Para reflexão e entretenimento,** não é conselho médico, jurídico ou financeiro.

## Licença

[MIT-0](../LICENSE): use como quiser, sem necessidade de crédito.

---

<p align="center">Do <a href="https://parallelu.vitapia.app">ParallelU</a>.<br><sub>Ilustrações e fundo do cabeçalho feitos com o <a href="https://gemini.google.com/">Gemini</a>; cabeçalho animado com <a href="https://github.com/heygen-com/hyperframes">HyperFrames</a>.</sub></p>
