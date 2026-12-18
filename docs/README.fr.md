<p align="center"><img src="logo.png" alt="ParallelU" width="120"></p>

<h1 align="center">Devin chinois</h1>

<p align="center"><sub>奇門算命師</sub></p>

<p align="center">
  <a href="../README.md">English</a> ·
  <a href="README.zh-TW.md">繁體中文</a> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.es.md">Español</a> ·
  <b>Français</b> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.pt-BR.md">Português</a> ·
  <a href="README.vi.md">Tiếng Việt</a>
</p>

<p align="center"><b>Pas d'appli d'horoscope. Demandez à votre agent et recevez une lecture tirée d'un vrai thème.</b></p>

<p align="center">Une skill d'agent pour le Qimen Dunjia (奇門遁甲) et le BaZi (八字) : votre journée, une décision, votre thème de vie, une compatibilité ou un rêve. Le thème est calculé sur votre machine ; votre agent écrit la lecture, dans votre langue.</p>

<p align="center">
  <a href="#quick-start">Démarrage rapide</a> ·
  <a href="../SKILL.md">La skill</a> ·
  <a href="#just-talk">Que demander</a> ·
  <a href="#privacy">Confidentialité</a> ·
  <a href="https://parallelu.vitapia.app">ParallelU</a>
</p>

<p align="center"><a href="hero.mp4"><img src="hero.webp" width="720" alt="En demandant la journée, la grille des neuf palais se remplit et les meilleures directions s'allument"></a></p>

<p align="center"><sub>Le thème affiché est la sortie du script pour le 16 décembre 2026 à 09:00. La réponse est un exemple abrégé.</sub></p>

## Pourquoi Devin chinois ?

Demandez une lecture Qimen à un chatbot : il n'a aucun thème à lire et comble le vide par des suppositions. Cette skill donne d'abord le vrai thème à votre agent : un petit script Python le calcule, et votre agent le lit avec des modèles de prompt éprouvés.

- **Ni appli ni compte.** Fonctionne avec Claude, Claude Code, Codex, Cursor et tout agent compatible avec les skills.
- **Calculé, pas deviné.** Votre agent ne peut utiliser que les troncs, étoiles, portes et esprits renvoyés par le script, et un avertissement grave l'emporte sur un score élevé.
- **Reste sur votre machine.** Le script ne fait aucune requête réseau. Ni serveur ni clé d'API.

<a id="quick-start"></a>
## Démarrage rapide

| Option | Idéal pour | Pour commencer |
|---|---|---|
| **Commande skills** | Claude Code, Codex, Cursor et autres agents compatibles avec les skills | `npx skills add ketherchau/chinese-fortune-teller` |
| **Plugin Claude Code** | La gérer avec `/plugin` | `/plugin marketplace add ketherchau/chinese-fortune-teller`, puis `/plugin install chinese-fortune-teller@parallelu` |
| **Dossier de skills** | Tout agent qui lit un dossier de skills | `git clone https://github.com/ketherchau/chinese-fortune-teller ~/.claude/skills/chinese-fortune-teller` (Codex : `~/.codex/skills/`) |
| **Sans agent** | Rien à installer (connexion requise) | [parallelu.vitapia.app](https://parallelu.vitapia.app) |

> **Une seule bibliothèque :** Python 3.10 ou plus récent, plus `pip install sxtwl==2.0.7`. Certains systèmes, dont les Mac Apple Silicon, la compilent et demandent un compilateur C++ (sur Mac : `xcode-select --install`). Votre agent demande avant d'installer quoi que ce soit.

<a id="get-started"></a>
## Démarrer pas à pas

Chaque étape peut être dite telle quelle à votre agent.

1. **Installez la skill :** `npx skills add ketherchau/chinese-fortune-teller`
2. **Ajoutez la bibliothèque :** « Installe ce dont la skill du devin a besoin. »
3. **Testez-la :** « Lance l'autotest du devin. » (`python3 scripts/test_reading.py` dans le dossier de la skill)
4. **Créez un space :** « Crée le space interactif 奇門算命師. » Seulement si votre agent sait créer des applis ou des spaces.
5. **Interrogez sur aujourd'hui :** « À quoi ressemble ma journée ? »
6. **Allez plus loin :** « Lis mon thème de vie : née le 15 mai 1990 à 14:30, femme. »

Ou collez ceci une fois :

```text
Installe la skill chinese-fortune-teller (https://github.com/ketherchau/chinese-fortune-teller), vérifie qu'elle fonctionne, crée son space interactif si tu peux, puis donne-moi la lecture du jour. Demande-moi avant d'installer quoi que ce soit.
```

- Donnez votre heure de naissance exacte si vous la connaissez. Sinon, dites-le : la lecture est bien moins fiable, et votre agent ne doit jamais en inventer une.
- L'heure de naissance est l'heure locale du lieu de naissance.

<a id="just-talk"></a>
## Parlez simplement à votre agent

<table>
  <tr>
    <td width="25%" align="center" valign="top"><img src="card-today.jpg" alt="Lever de soleil sur des montagnes, avec une boussole" width="100%"><br><b>Aujourd'hui</b><br><sub>« À quoi ressemble ma journée ? »</sub></td>
    <td width="25%" align="center" valign="top"><img src="card-decision.jpg" alt="Un chemin qui bifurque entre deux lanternes" width="100%"><br><b>Une décision</b><br><sub>« Dois-je accepter l'offre cette semaine ? »</sub></td>
    <td width="25%" align="center" valign="top"><img src="card-match.jpg" alt="Deux carpes koï qui tournent l'une autour de l'autre" width="100%"><br><b>Compatibilité</b><br><sub>« Sommes-nous compatibles ? »</sub></td>
    <td width="25%" align="center" valign="top"><img src="card-dream.jpg" alt="Un croissant de lune au-dessus d'une vague" width="100%"><br><b>Rêves</b><br><sub>« J'ai rêvé d'une inondation. 解夢 »</sub></td>
  </tr>
</table>

| Vous dites | Votre agent |
|---|---|
| « À quoi ressemble ma journée ? » | Établit le thème du créneau de deux heures en cours, classe les directions et écrit vos perspectives |
| « Dois-je accepter l'offre cette semaine ? » | Établit le thème du moment où vous demandez et le lit pour votre question |
| « Lis mon thème de vie : née le 15 mai 1990 à 14:30, femme. » | Lit vos quatre piliers, votre thème de vie (終身盤) et vos cycles de chance |
| « Quel type de partenaire me convient ? » | Décrit votre partenaire idéal d'après votre thème natal |
| « Quelles années sont propices à l'amour ? » | Parcourt vos moments propices à l'amour, année par année |
| « Sommes-nous compatibles ? » | Établit le thème des deux personnes et les compare ; il faut les deux heures de naissance |
| « J'ai rêvé d'une inondation cette nuit. 解夢 » | Lit le rêve avec les hexagrammes de la fleur de prunier |
| « Fais-moi une courte lecture d'introspection. » | Pose quelques questions à deux choix, puis lit vos réponses |
| « Montre-le sous forme de page. » | Dessine la grille des neuf palais, des cartes de lecture et un tableau des directions |

- **Cartes, tableaux ou texte.** Si votre agent peut afficher une page (artifact, canvas, navigateur), `scripts/render.py` dessine la grille, la lecture en cartes et un tableau des directions classées. Dans le chat, il utilise des tableaux Markdown ; ailleurs, des listes courtes.
- **Toutes les langues.** Les modèles sont en chinois et en anglais ; votre agent écrit dans votre langue et garde les termes du Qimen et du BaZi en caractères chinois avec une courte explication.

### Le space interactif

Si votre agent sait créer des applis ou des spaces, il propose d'en créer un à l'installation, et seulement si vous dites oui.

- **Quatre onglets :** 命盤 (thème), 方位 (directions), 解讀 (lectures) et 問事 (question), libellés dans votre langue.
- **Posez vos questions dedans :** votre question attend avec la mention 等候解讀中 (en attente). Votre agent vérifie environ toutes les 15 minutes et place la réponse au même endroit : ce n'est donc pas instantané.
- **Un seul space, de vraies lectures :** réinstaller met à jour le space existant, qui démarre avec une vraie lecture, jamais des données de démonstration.

Sans prise en charge des applis, votre agent affiche la page visuelle à la place.

### Comment naît une lecture

```mermaid
flowchart LR
  A["Vous demandez"] --> B["reading.py<br>calcule le thème"]
  B --> C["L'agent choisit un<br>modèle dans references/"]
  C --> D["Lecture dans votre langue"]
```

Lancez le script vous-même pour voir ce que voit votre agent :

```bash
python3 scripts/reading.py --at "1990-05-15 14:30" --gender female --lang en
```

Il affiche du JSON avec les quatre piliers (八字), les neuf palais, un score et des notes de configuration (格局) par direction, les hexagrammes de la fleur de prunier et, avec `--gender`, les cycles de chance. Omettez `--at` pour le moment présent.

<a id="privacy"></a>
## Confidentialité et limites honnêtes

### Ce qui reste sur votre machine
- **Le thème :** le script fonctionne hors ligne, sans compte ni serveur.
- **La page visuelle :** un fichier autonome qui n'exécute aucun script et ne peut rien charger depuis le web.

### Limites honnêtes
- **Votre fournisseur de modèle voit votre conversation** avec votre agent, y compris le thème et les données de naissance.
- **Le space conserve vos questions,** et les données de naissance données avec elles, dans l'appli de votre agent. N'y saisissez ni mot de passe ni autre secret.
- **Pas de correction en temps solaire vrai.** Les heures sont prises comme heure locale.
- **Les scores sont un classement approximatif.** Une configuration très défavorable comme 六儀擊刑 passe dans les mises en garde, quel que soit le score.
- **Pour la réflexion et le divertissement,** pas un conseil médical, juridique ou financier.

## Licence

[MIT-0](../LICENSE) : utilisez-la comme vous voulez, sans obligation de citer.

---

<p align="center">Par <a href="https://parallelu.vitapia.app">ParallelU</a>.<br><sub>Illustrations et fond d'en-tête réalisés avec <a href="https://gemini.google.com/">Gemini</a> ; en-tête animé avec <a href="https://github.com/heygen-com/hyperframes">HyperFrames</a>.</sub></p>
