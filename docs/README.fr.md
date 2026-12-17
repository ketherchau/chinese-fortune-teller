<p align="center">
  <img src="logo.png" alt="ParallelU" width="120">
</p>

<h1 align="center">Devin chinois</h1>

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

<p align="center"><b>Lectures du jour et de vie par le Qimen Dunjia (奇門遁甲) et le BaZi (八字), pour votre agent IA.</b></p>

<p align="center">Le thème est calculé sur votre machine. Votre agent rédige la lecture.</p>

<p align="center">
  <a href="#quick-start"><img src="https://img.shields.io/badge/Installer_la_skill-12172A?style=for-the-badge" height="40" alt="Installer la skill"></a>&nbsp;
  <a href="https://parallelu.vitapia.app"><img src="https://img.shields.io/badge/Ouvrir_ParallelU_sur_le_web-2E7D66?style=for-the-badge" height="40" alt="Ouvrir ParallelU sur le web"></a>
</p>

<p align="center">
  <a href="#quick-start">Démarrage rapide</a> ·
  <a href="#what-you-can-ask">Que demander</a> ·
  <a href="#how-it-works">Fonctionnement</a> ·
  <a href="#privacy-and-limits">Confidentialité</a> ·
  <a href="https://parallelu.vitapia.app">ParallelU</a>
</p>

<p align="center">
  <a href="hero.mp4"><img src="hero.webp" width="100%" alt="On demande à quoi ressemble la journée : la grille des neuf palais se remplit et les meilleures directions s'illuminent"></a>
</p>

<p align="center"><sub>Le thème affiché est la sortie réelle du script pour le 16 décembre 2026 à 09:00. La réponse est un exemple abrégé.</sub></p>

Interrogez votre agent sur la journée, une décision, votre thème de vie ou un rêve. Un petit script Python dresse le thème Qimen, et l'agent l'interprète avec les modèles de [`references/`](../references). Ni compte, ni serveur, ni clé d'API supplémentaire.

## Façons de l'utiliser

| | Pour qui | Commencer |
|---|---|---|
| **Votre agent de code** | Claude Code, Codex, Cursor et les autres agents compatibles avec les skills | `npx skills add ketherchau/chinese-fortune-teller` |
| **Plugin Claude Code** | Le gérer avec `/plugin` | [Commandes du plugin](#quick-start) |
| **Page visuelle** | Grille, cartes et tableaux dans un artifact, un canvas ou un navigateur | `python3 scripts/render.py --out chart.html` |
| **Le script seul** | Obtenir le thème en JSON | `python3 scripts/reading.py` |
| **ParallelU sur le web** | Rien à installer (connexion requise) | [parallelu.vitapia.app](https://parallelu.vitapia.app) |

<a id="what-you-can-ask"></a>

## Que demander

<table>
  <tr>
    <td width="25%" align="center" valign="top"><img src="card-today.jpg" alt="Lever de soleil sur des montagnes avec une boussole" width="100%"><br><b>Aujourd'hui</b><br><sub>« À quoi ressemble ma journée ? »</sub></td>
    <td width="25%" align="center" valign="top"><img src="card-decision.jpg" alt="Un chemin qui bifurque entre deux lanternes" width="100%"><br><b>Une décision</b><br><sub>« Dois-je accepter l'offre cette semaine ? »</sub></td>
    <td width="25%" align="center" valign="top"><img src="card-match.jpg" alt="Deux carpes qui tournent l'une autour de l'autre" width="100%"><br><b>Compatibilité</b><br><sub>« Sommes-nous faits l'un pour l'autre ? »</sub></td>
    <td width="25%" align="center" valign="top"><img src="card-dream.jpg" alt="Un croissant de lune au-dessus d'une vague" width="100%"><br><b>Rêves</b><br><sub>« J'ai rêvé d'une inondation »</sub></td>
  </tr>
</table>

| Lecture | Dites par exemple | Informations requises |
|---|---|---|
| Aujourd'hui ou les deux prochaines heures | « À quoi ressemble ma journée ? » | rien |
| Une décision | « Dois-je accepter l'offre cette semaine ? » | votre question |
| Thème de vie (終身盤) | « Lis mon thème de vie : née le 15 mai 1990 à 14h30, femme. » | date, heure de naissance, sexe |
| Partenaire idéal | « Quel type de partenaire me convient ? » | vos données de naissance |
| Amour année par année | « Quelles années sont favorables à l'amour ? » | vos données de naissance |
| Compatibilité | « Sommes-nous faits l'un pour l'autre ? » | les deux heures de naissance |
| Rêve | « J'ai rêvé d'une inondation cette nuit. » | le rêve |
| Quiz d'introspection | « Fais-moi une courte lecture d'introspection. » | vos réponses |

Les lectures arrivent dans votre langue. Les modèles sont en chinois et en anglais ; pour les autres langues, l'agent part du modèle anglais et écrit dans la vôtre.

<a id="quick-start"></a>

## Démarrage rapide

**1. Installez la skill.** Avec la ligne de commande [skills](https://skills.sh) :

```bash
npx skills add ketherchau/chinese-fortune-teller
```

Comme plugin Claude Code :

```text
/plugin marketplace add ketherchau/chinese-fortune-teller
/plugin install chinese-fortune-teller@parallelu
```

Ou clonez-la dans le dossier de skills de votre agent (pour Codex, utilisez `~/.codex/skills/`) :

```bash
git clone https://github.com/ketherchau/chinese-fortune-teller ~/.claude/skills/chinese-fortune-teller
```

**2. Ajoutez l'unique bibliothèque.** Python 3.10 ou plus récent est requis.

```bash
pip install sxtwl==2.0.7
```

`sxtwl` n'a pas de paquet précompilé pour certains systèmes, dont les Mac Apple Silicon : pip le compile alors, ce qui demande un compilateur C++ (sur Mac : `xcode-select --install`).

**3. Demandez.** Par exemple : _À quoi ressemble ma journée ?_

Si votre agent sait créer des applications ou des spaces, il proposera à l'installation de créer le space interactif 奇門算命師 : thème, directions et lectures en onglets, avec une boîte 問事 où vous posez votre question dans le space et où la réponse s'affiche. Pour le demander directement, dites : _Examine et installe cette skill, puis crée son space interactif._

Pour vérifier l'installation, lancez ceci depuis le dossier de la skill :

```bash
python3 scripts/test_reading.py
```

<a id="how-it-works"></a>

## Fonctionnement

```mermaid
flowchart LR
  A["Vous demandez"] --> B["reading.py<br>calcule le thème"]
  B --> C["L'agent choisit un<br>modèle dans references/"]
  C --> D["Lecture dans votre langue"]
```

Lancez le script pour voir ce que voit l'agent :

```bash
python3 scripts/reading.py --at "1990-05-15 14:30" --gender female --lang en
```

Il affiche en JSON les quatre piliers (八字), le thème des neuf palais, une note et des remarques de configuration (格局) par direction, les hexagrammes de la fleur de prunier et, avec `--gender`, les cycles de chance. Sans `--at`, c'est l'instant présent.

## Pourquoi cette skill

- **Calculé, pas deviné.** L'agent a pour consigne de n'utiliser que les symboles présents dans la sortie du script.
- **Les alertes comptent.** Une direction bien notée mais portant une configuration très néfaste, comme 六儀擊刑, est signalée comme précaution et non recommandée.
- **Calculé sur votre machine.** Le script n'envoie aucune requête réseau.
- **Libre de réutilisation.** MIT-0, sans mention obligatoire.

<a id="privacy-and-limits"></a>

## Confidentialité et limites

- Le fournisseur du modèle de votre agent voit tout de même ce que vous saisissez et le thème, comme dans toute conversation.
- Les heures sont les heures locales du lieu de naissance, sans correction en temps solaire vrai.
- Les notes de direction sont un classement approximatif.
- Les lectures servent à la réflexion et au divertissement, pas de conseil médical, juridique ou financier.

## Licence

[MIT-0](../LICENSE) : utilisez-le comme vous voulez.

---

<p align="center">Par <a href="https://parallelu.vitapia.app">ParallelU</a>.<br><sub>Illustrations et fond d'en-tête générés avec Google Gemini ; en-tête animé avec HyperFrames.</sub></p>
