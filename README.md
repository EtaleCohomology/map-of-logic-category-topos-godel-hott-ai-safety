# From Logic to AI Safety

**A Map Drawn by Category Theory, Topos, Gödel, and HoTT**

*Companion to Visual Étale Cohomology*

## Overview / Présentation / 概要

These notes offer a guided tour, addressed to Python engineers, across the highest ridges of contemporary mathematics, theoretical computer science, and AI Safety research.

Beginning with the most familiar of objects — the `if` statement — the exposition ascends through the plurality of logical systems, category theory, and the Curry-Howard-Lambek correspondence.

It then traverses the limitative theorems of Gödel and Chaitin, the Lawvere and Grothendieck conceptions of topos, and Homotopy Type Theory (HoTT).

It arrives at the formal verification of neural networks and the frontier of AI Safety.

The text presupposes no background in higher mathematics, category theory, quantum mechanics, functional programming, or formal logic.

Every concept is introduced from first principles and accompanied by plain analogies, executable code in eight programming languages, and visual diagrams.

The work is addressed to working Python engineers, to students of mathematics, and to researchers in AI Safety, formal methods, and category theory.

---

Ces notes proposent une visite guidée, destinée aux ingénieurs Python, à travers les plus hautes crêtes des mathématiques contemporaines, de l'informatique théorique et de la recherche en sécurité de l'intelligence artificielle.

À partir de l'objet le plus familier — l'instruction `if` — l'exposé s'élève à travers la pluralité des systèmes logiques, la théorie des catégories, et la correspondance de Curry-Howard-Lambek.

Il traverse ensuite les théorèmes limitatifs de Gödel et de Chaitin, les conceptions du topos chez Lawvere et chez Grothendieck, et la théorie homotopique des types (HoTT).

Il parvient à la vérification formelle des réseaux de neurones ainsi qu'à la frontière de la sécurité de l'IA.

Le texte ne présuppose aucune connaissance préalable en mathématiques supérieures, en théorie des catégories, en mécanique quantique, en programmation fonctionnelle ou en logique formelle.

Chaque concept est introduit à partir de ses premiers principes et accompagné d'analogies accessibles, de code exécutable dans huit langages de programmation, et de diagrammes visuels.

L'ouvrage s'adresse aux ingénieurs Python en activité, aux étudiants en mathématiques, et aux chercheurs en sécurité de l'IA, en méthodes formelles et en théorie des catégories.

---

本書は、Python エンジニアの皆様を対象として、現代数学・理論計算機科学・AI Safety 研究の最も高い稜線を、一本の道筋として歩き通す解説書である。

出発点は最も身近な対象 ──`if` 文 ── である。そこから本書は、論理体系の多様性、圏論、Curry-Howard-Lambek 対応、Gödel と Chaitin の限界定理、Lawvere とグロタンディークによる２つのトポス理論、ホモトピー型理論 (HoTT) を経て、ニューラルネットワークの形式検証および AI Safety の最前線へと至る。

高等数学、圏論、量子力学、関数型プログラミング、形式論理のいずれについても、予備知識を前提としない。すべての概念は第一原理から導入し、平易な比喩、８つのプログラミング言語による実行可能なコード、そして視覚的図解を伴って解説した。

読者として想定しているのは、現役の Python エンジニア、数学を学ぶ学生、ならびに AI Safety・形式手法・圏論に関心をもつ研究者である。

## Approach / Démarche / 構成方針

The exposition is organised around two unifying visual metaphors which are sustained throughout the text.

L'exposé est organisé autour de deux métaphores visuelles unificatrices, soutenues tout au long du texte.

本書は、全体を通じて、２つの視覚的イメージを軸に据えている。

### 🗺️ A Map of Knowledge / Une carte du savoir / 知の地図

The first metaphor is that of a **map of knowledge**.

Rather than ascending each summit in turn, the work first invites the reader to view the entire massif from a single elevated vantage.

Logic, type theory, category theory, topos theory, HoTT, and AI Safety are not isolated peaks but ridges of a single connected range, and the function of this book is to render that connectedness visible.

---

La première métaphore est celle d'une **carte du savoir**.

Plutôt que de gravir chaque sommet l'un après l'autre, l'ouvrage invite d'abord le lecteur à contempler l'ensemble du massif depuis un même point élevé.

La logique, la théorie des types, la théorie des catégories, la théorie des topos, la HoTT et la sécurité de l'IA ne sont pas des pics isolés mais les crêtes d'une même chaîne connexe, et la fonction de ce livre est de rendre cette connexité visible.

---

第一に、**知の地図**としてのイメージである。

一つ一つの頂を順に登るのではなく、まず、これらすべての山々の連なりを、一段高い地点から一望に見渡すこと。

論理学、型理論、圏論、トポス理論、HoTT、AI Safety は孤立した頂ではなく、一つの連なった山稜のそれぞれの稜線であって、本書の役割はその連なりを可視化することにある。

### 🌌 A Journey Through Five Visions of Space / Un voyage à travers cinq visions de l'espace / 5つの空間観の旅

The second metaphor is that of a **journey through five successive visions of space**, undertaken in Chapter 6.

From the Euclidean container, through topological space stripped of distance, through curved manifolds, through the Grothendieckian revolution that unseats the point from its throne, the journey arrives at the fifth and most recent vision.

That fifth vision is HoTT: spaces understood as types, where the question "what is equality?" is answered geometrically, by paths.

---

La seconde métaphore est celle d'un **voyage à travers cinq visions successives de l'espace**, entrepris au chapitre 6.

Depuis le contenant euclidien, à travers l'espace topologique dépouillé de la distance, à travers les variétés courbées, à travers la révolution grothendieckienne qui détrône le point, le voyage parvient à la cinquième vision, la plus récente.

Cette cinquième vision est celle de la HoTT : les espaces compris comme types, où la question « qu'est-ce que l'égalité ? » trouve une réponse géométrique, par les chemins.

---

第二に、**５つの空間観の旅**としてのイメージである。

これは第６章の主題でもある。

素朴な容れ物としてのユークリッド空間から、距離を忘れた位相空間、曲がった多様体、そして点を主役の座から引きずり下ろしたグロタンディークの空間革命を経て、旅は第５の、そして最も新しい空間観に至る。

すなわち、HoTT における「型としての空間」である。

そこでは「等しさとは何か」という問いに、空間の中の道として、幾何的な答えが与えられる。

## Intended Readership / Lectorat visé / 想定読者

- 🐍 **Python engineers** / Ingénieurs Python en activité / Python エンジニア
- 📚 **Students of mathematics** / Étudiants en mathématiques / 数学を学ぶ学生
- 🔬 **Researchers** in AI Safety, formal methods, and category theory / Chercheurs en sécurité de l'IA, en méthodes formelles et en théorie des catégories / AI Safety・形式手法・圏論の研究者

No prior background in advanced mathematics is assumed.

The book is self-contained.

---

Aucune connaissance préalable en mathématiques avancées n'est présupposée.

L'ouvrage se suffit à lui-même.

---

高度な数学の予備知識は前提としない。

本書は自己完結している。

## Contents / Contenu / 内容

- `ja/` — Japanese version / Version japonaise / 日本語版 (PDF)
- `en/` — English version (PDF, forthcoming / à paraître / 近日公開)
- `fr/` — Version française (PDF, forthcoming / à paraître / 近日公開)

Each language directory contains the same material, in two formats and at two granularities.

Chaque dossier de langue contient le même contenu, sous deux formats et à deux granularités.

各言語のディレクトリには、同一の内容を、２つの形式・２つの粒度で収録している。

- `full/` — A single integrated PDF containing the entire work / Un PDF unique et intégré contenant l'ouvrage complet / 全章を統合した PDF
  - `…_with_images.pdf` — With illustrations / Avec illustrations / 画像入り完全版
  - `…_text_only.pdf` — Text only, lightweight / Texte seul, version allégée / テキスト主体の軽量版
- `chapters_with_images/` — Per-chapter PDFs, with illustrations / PDF par chapitre, avec illustrations / 章ごとに分割した PDF (画像入り)
- `chapters_text_only/` — Per-chapter PDFs, text only / PDF par chapitre, texte seul / 章ごとに分割した PDF (テキスト主体)

The text-only version is provided for those reading on small screens, on slow connections, or for printing.

La version sans illustrations est destinée à ceux qui lisent sur petit écran, avec une connexion lente, ou qui souhaitent imprimer.

テキスト主体版は、小さな画面、低速回線、または印刷を想定して用意した。

## Chapter Overview / Aperçu des chapitres / 章の概要

- **Preface** / Préface / はじめに
- **Chapter 0** — The unexpected depth of the everyday `if` statement / La profondeur insoupçonnée de l'instruction `if` quotidienne / あなたが毎日書いている if 文の、まさかの深さ
- **Chapter 1** — Logic is not one / La logique n'est pas une / 論理学は、ひとつではない
- **Chapter 2** — A common skeleton beneath all logical systems / Un squelette commun sous tous les systèmes logiques / すべての論理体系に共通する『骨格』
- **Chapter 3** — Now, there is category theory / Il y a, par ailleurs, la théorie des catégories / ところで、圏論というものがある
- **Chapter 4** — The Curry-Howard-Lambek correspondence: logic and category theory were the same thing / La correspondance de Curry-Howard-Lambek : la logique et la théorie des catégories n'étaient qu'une seule et même chose / Curry-Howard-Lambek 対応 ── 論理学と圏論は、本質的に同じものだった
- **Chapter 5** — Every individual system has a fundamental limit: Gödel and Chaitin / Tout système individuel a une limite fondamentale : Gödel et Chaitin / 個々の体系には、根本的な『限界』がある ── Gödel と Chaitin
- **Chapter 6** — HoTT: the horizon beyond the limit / La HoTT : l'horizon au-delà de la limite / HoTT ── 限界の向こうに、見える地平
- **Chapter 7** — How all of this matters to the AI engineer: the frontier of AI Safety / En quoi tout cela importe à l'ingénieur en IA : la frontière de la sécurité de l'IA / ここまでの議論は、AIエンジニアの仕事にどう役立つのか ── AI Safety の最前線
- **Chapter 8** — The journey of knowledge begins now / Le voyage du savoir commence maintenant / 知の旅は、これから始まる
- **References** / Références / 参考文献
- **Appendix** — For readers who will proceed to specialist literature: the gap between this book and rigorous treatment / Pour les lecteurs qui aborderont la littérature spécialisée : l'écart entre cet ouvrage et le traitement rigoureux / 補遺 ── 専門書に進まれる方のために ── 専門的な議論と本書とのギャップ

## Online Reading / Lecture en ligne / オンライン版

The work is also published in its native form on Zenn.

L'ouvrage est également publié sous sa forme native sur Zenn.

本書は Zenn 上にも、本来の形式で公開されている。

- 📖 [Zenn Book (Japanese)](https://zenn.dev/etalecohomology/books/11785c01a97658)
- 📰 [Zenn Article (Japanese, condensed version)](https://zenn.dev/etalecohomology/articles/0135ad9f6d5d64)

## Related Work / Travaux apparentés / 関連リポジトリ

This work is a companion to *Visual Étale Cohomology*, which traces the geometry on the mathematical side — schemes, étale cohomology, the Weil conjectures, and the Langlands programme — at four progressive levels of mathematical maturity.

Cet ouvrage est le compagnon de *Visual Étale Cohomology*, qui parcourt la géométrie du côté mathématique — schémas, cohomologie étale, conjectures de Weil et programme de Langlands — à quatre niveaux progressifs de maturité mathématique.

本書は『Visual Étale Cohomology』の姉妹編である。

後者は数学の側の幾何 ── スキーム、エタール・コホモロジー、ヴェイユ予想、ラングランズ・プログラム ── を、四段階の数学的成熟度に分けて辿るものである。

- 🔗 [Visual Étale Cohomology](https://github.com/EtaleCohomology/visual-etale-cohomology) — The mathematics-focused edition / L'édition à vocation mathématique / 数学に焦点を絞った姉妹編

References within the present work to the structures of contemporary number theory — to étale cohomology, to the Weil conjectures, to the Langlands programme — are made precise in the companion volume.

Les références faites au sein du présent ouvrage aux structures de la théorie des nombres contemporaine — à la cohomologie étale, aux conjectures de Weil, au programme de Langlands — sont rendues précises dans le volume compagnon.

本書中で、現代数論の諸構造 ── エタール・コホモロジー、ヴェイユ予想、ラングランズ・プログラム ── に言及した箇所については、姉妹編において精密な解説を与えている。

## License / Licence / ライセンス

This work is licensed under the Creative Commons Attribution 4.0 International License (CC BY 4.0).

Cet ouvrage est placé sous la licence Creative Commons Attribution 4.0 International (CC BY 4.0).

本書は Creative Commons Attribution 4.0 International (CC BY 4.0) のもとで公開している。

## Image Credits / Crédits iconographiques / 画像クレジット

The illustrations in this work were generated using Google Gemini, on the basis of prompts composed by the author.

Les illustrations du présent ouvrage ont été générées au moyen de Google Gemini, sur la base d'instructions rédigées par l'auteur.

本書中のイラストは、著者が工夫したプロンプト文に基づき、Google Gemini、ChatGPTおよびPerplexity により生成したものである。

## Author / Auteur / 著者

Étale Cohomology


