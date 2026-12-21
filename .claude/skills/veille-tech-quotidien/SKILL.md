---
name: veille-tech-quotidien
description: >
  Veille technologique et IA adaptée à la maturité de la Nouvelle-Calédonie,
  automatisée et publiée sur GitHub Pages : note quotidienne en 5 blocs
  (repères IA utilisables, optimisation des processus métiers par l'IA,
  gestion de la donnée, infrastructure/sécurité/conformité, marché et
  opportunités locales) sur 5 jours glissants avec dédoublonnage, et dossier
  hebdomadaire de fond en 10 sections. Chaque information est classée selon
  trois niveaux de maturité (prêt à l'emploi, avec un intégrateur, projet
  structuré). Conçue pour une exécution sans supervision (Routine Claude Code
  planifiée à 08h00 UTC+11), pas pour un usage conversationnel manuel.
  Distincte de `veille-marche` (volets commerciaux NC) : ne pas fusionner les
  deux, ne pas publier sur la même page GitHub Pages.
---

# veille-tech-quotidien

Deux publications sur la même page GitHub Pages (`veille-tech.html`), destinées à la direction et aux équipes commerciales et techniques d'Office Plus :

- **Note quotidienne** : actualités des 5 derniers jours, en 5 blocs, sans répétition de ce qui a déjà été publié.
- **Dossier hebdomadaire** (le lundi) : analyse de fond en 10 sections, hypothèses chiffrées, orientations de décision.

La confidentialité n'est pas un critère de ce projet : la page est publique, c'est un choix assumé.

**Périmètre géographique et linguistique** : actualité utile à la Nouvelle-Calédonie, avec la France et l'Europe en priorité comme sources, et l'actualité mondiale majeure. Sources en français en priorité ; sources primaires anglophones (éditeurs, laboratoires, recherche) acceptées et résumées en français.

---

## Filtre de maturité : l'IA à l'échelle de la Nouvelle-Calédonie

Toute information des blocs 1 à 3 de la note, et toutes les sections du dossier hebdomadaire, sont lues à travers ce filtre. Chaque cas d'usage, outil ou pratique est étiqueté avec l'un des trois niveaux suivants (`<span class="niv niv-1">Niveau 1</span>`, etc.), traités à égalité (sauf pour le bloc 2, voir son critère calédonien) :

| Niveau | Nom | Définition | Exemples |
|---|---|---|---|
| 1 | Prêt à l'emploi | Utilisable sans développement ni intégrateur ; peu ou pas de compétences internes | Copilot dans Microsoft 365, assistants de type ChatGPT ou Claude, fonctions IA intégrées aux logiciels déjà en place |
| 2 | Avec un intégrateur | Nécessite un prestataire (local ou à distance), sans équipe de data scientists | Automatisation de processus, recherche dans les documents de l'entreprise, Power BI et Fabric, préparation de données, IA intégrée à l'ERP |
| 3 | Projet structuré | Équipe technique ou budget de projet important | Ingénierie de données, modèles dédiés ou hébergés en propre, infrastructure IA |

Critères pour évaluer l'accessibilité en Nouvelle-Calédonie : disponibilité du produit et du support en français, prix et devise de facturation, dépendance à la connectivité internationale, compétences locales nécessaires, hébergement des données, cadre juridique applicable (à vérifier sur source, jamais affirmé sans elle). Les organisations visées sont majoritairement de petite ou moyenne taille, avec peu ou pas de compétences data internes. Le niveau est une évaluation, justifiée en une phrase, jamais une mesure.

Écarter toute information sans application possible pour une organisation calédonienne, à aucun des trois niveaux.

---

## Périmètre — note quotidienne (5 blocs)

| # | Bloc | Contenu | Classe CSS |
|---|------|---------|-----------|
| 1 | Repères IA utilisables | Modèles, outils et agents : nouveautés qui changent ce qu'une organisation peut faire (OpenAI, Anthropic, Google, Mistral, Meta, Copilot M365, GitHub Copilot, Gemini Workspace, agents, MCP, RAG, sécurité des agents). Benchmarks seulement s'ils guident un choix | `axis-modeles` |
| 2 | Optimisation des processus métiers par l'IA | Cas d'usage, gains de productivité, leviers de performance (détail ci-dessous) | `axis-ia-ent` |
| 3 | Gestion de la donnée | Données peu ou pas structurées : les préparer pour l'IA, et utiliser l'IA pour les gérer et les gouverner (détail ci-dessous) | `axis-data` |
| 4 | Infrastructure, sécurité et conformité | Infra et réseau (Scale Computing, VMware, Dell, HP, Lenovo, Synology, Wi-Fi), cybersécurité (Fortinet, CVE critiques sur produits courants, SASE, EDR, CERT-FR), infrastructure IA souveraine (GPU, inférence sur site, clouds souverains), réglementation (AI Act, RGPD appliqué à l'IA, CNIL, SecNumCloud, NIS2, DORA). Uniquement ce qui concerne la Nouvelle-Calédonie ou une PME | `axis-infra` |
| 5 | Marché et opportunités locales | ESN et intégrateurs (offres « IA souveraine », annonces de Capgemini, Sopra Steria, Eviden, Orange Business, Numeum), appels d'offres, financements et programmes de soutien à l'IA, actualité calédonienne | `axis-esn` |

### Détail du bloc 2 — Optimisation des processus métiers par l'IA

Objectif : repérer les gains de productivité et les leviers de performance qu'une organisation calédonienne peut obtenir avec l'IA.

**Critère calédonien (prioritaire sur la liste des processus)** : l'IA en entreprise est très peu développée en Nouvelle-Calédonie. Un cas d'usage n'est retenu que si les quatre conditions sont réunies :

1. il est applicable à une PME, sans équipe data ni data scientist ;
2. il relève du niveau 1 ou 2 (un cas de niveau 3 tient en une ligne au plus, en signal de tendance) ;
3. il est éprouvé (en production ou retour client vérifié), pas seulement annoncé ;
4. il peut démarrer avec les données courantes (tableurs, documents, e-mails, logiciel de gestion).

Sont écartés : les cas de très grands groupes (entrepôts robotisés, jumeaux numériques, modèles dédiés), la recherche et les annonces générales sans application concrète. Retenir 5 cas au plus par note. Chaque cas indique le **premier pas** réalisable en moins d'un mois. S'il n'y a aucun cas conforme, l'écrire plutôt que d'élargir.

**Aucune information client** (nom, secteur identifiable, extrait de dossier, opportunité commerciale) ne doit apparaître dans cette veille, qui est publique.

Processus couverts :

- **Logistique et supply chain** : prévision de la demande, planification des approvisionnements, entrepôts (préparation de commandes, picking), tournées et transport, suivi de flotte, prévision des délais, transit et douane, litiges et retours.
- **Commerce et négoce** : prévision des ventes, prévision des achats et réapprovisionnement, stocks et ruptures, tarification et marges, sourcing et évaluation des fournisseurs, analyse des devis, relances et recouvrement, saisie automatisée des commandes et des factures.
- **Grande distribution** : assortiment, prévision par magasin et par rayon, promotions, démarque, caisses, vision en rayon, fidélité.
- **Commerce de proximité** : outils IA accessibles à un commerce indépendant ou une TPE (stock, prévision simple, fiches produits, relation client, caisse et ERP intégrant de l'IA).
- **Fonctions support** : facturation et comptabilité, relation client, administratif, RH, juridique, DSI.
- **Tendances nouvelles** : agents IA d'achat et de commande, commerce agentique, IA générative pour catalogues, prévision probabiliste, jumeaux numériques de la chaîne logistique, IA embarquée sur terminaux mobiles et scanners (inventaire, traçabilité), copilotes d'ERP.
- **Autres cas d'usage du jour** : tout cas d'usage IA nouvellement annoncé et transposable à une organisation calédonienne.

### Détail du bloc 3 — Gestion de la donnée

Public visé : organisations aux données peu ou pas structurées (tableurs, e-mails, PDF, dossiers partagés, bases hétérogènes) qui veulent utiliser leurs données au profit de l'IA, ou utiliser l'IA pour gérer leurs données et leur gouvernance. Deux volets :

- **Préparer la donnée pour l'IA** : inventaire des sources, numérisation, OCR et extraction de documents, nettoyage et dédoublonnage, structuration, premier entrepôt ou premier tableau de bord (Power BI, Fabric), qualité des données, recherche dans les documents (RAG).
- **Utiliser l'IA pour gérer la donnée et sa gouvernance** : classement et étiquetage automatiques, détection de données sensibles, catalogage et lignage, contrôle de la qualité, gestion des droits d'accès, conformité (Microsoft Purview, Fabric, Databricks, Snowflake et alternatives plus légères).

Dans les deux volets, privilégier les approches adaptées à une organisation sans équipe data : outils intégrés à Microsoft 365, solutions clés en main, accompagnement par un intégrateur.

Axes exclus (restent dans `veille-marche` sur demande) : concurrence, clients et secteurs de Nouvelle-Calédonie hors IA.

---

## Périmètre — dossier hebdomadaire (10 sections)

Publié le lundi (fuseau UTC+11), en plus de la note quotidienne. Les 8 sections historiques sont conservées ; deux sections nouvelles sont placées en tête ; le filtre de maturité est appliqué à toutes.

1. **Optimisation des processus métiers par l'IA** (nouveau) : gains de productivité, leviers de performance, par processus et par niveau de maturité.
2. **La donnée en Nouvelle-Calédonie : structurer, gouverner, exploiter** (nouveau) : données peu ou pas structurées, préparer la donnée pour l'IA et utiliser l'IA pour gérer la donnée et sa gouvernance, par niveau de maturité.
3. **Business model d'une ESN à infrastructure IA souveraine** : sources de revenus (abonnement, infogérance IA, projets, licences), structure de coûts (GPU, énergie, hébergement, ingénierie), dimensionnement, risques, comparaison avec les offres concurrentes relevées dans la semaine.
4. **Économie de l'IA** : coût total de possession sur site contre cloud, prix des tokens, tarification des GPU, mouvements de financement du secteur.
5. **Cas d'usage IA en logistique, commerce et négoce** : cas de la semaine regroupés par fonction (prévision des ventes, prévision des achats, stocks, entrepôt et transport, tarification, grande distribution, commerce de proximité), avec le gain annoncé, la maturité et la source ; tendances nouvelles de la semaine.
6. **Cabinets d'expertise, retour sur investissement et adoption** : synthèses publiques de Gartner, McKinsey, BCG, Capgemini Research Institute, IDC, Forrester, Bpifrance, baromètres PME et fédérations du commerce.
7. **Souveraineté des données** : tendances, doctrine (cloud de confiance, SecNumCloud, extraterritorialité), décisions de marché.
8. **Gouvernance de la donnée par l'IA** : tendances de fond.
9. **Veille technologique IA** : ce qui change durablement (architectures, matériel, protocoles), à distinguer du bruit de la semaine.
10. **Synthèse décisionnelle** : points à trancher pour la direction ; arguments utilisables par les équipes commerciales et techniques.

Règle de rigueur du dossier : tout chiffre est soit sourcé (URL), soit marqué « hypothèse » avec la méthode de calcul. Un chiffre sans source n'est jamais présenté comme un fait. Les études payantes (Gartner, Forrester, IDC) ne sont citées que par leurs synthèses et communiqués publics. Cible de volume : 30 Ko maximum par dossier.

---

## Configuration

```
GITHUB_USER      = "poinde08-netizen"
GITHUB_REPO      = "veille-officeplus"
PAGES_URL        = "https://poinde08-netizen.github.io/veille-officeplus"
TARGET_FILE      = "veille-tech.html"
MARKER_START     = "<!-- NOTES-TECH -->"          # notes quotidiennes
MARKER_END       = "<!-- /NOTES-TECH -->"
HEBDO_START      = "<!-- DOSSIERS-HEBDO -->"      # dossiers hebdomadaires
HEBDO_END        = "<!-- /DOSSIERS-HEBDO -->"
MAX_NOTES        = 14
MAX_DOSSIERS     = 12
FENETRE_JOURS    = 5
JOUR_DOSSIER     = lundi (weekday() == 0 en UTC+11)
FUSEAU           = UTC+11 (Nouméa)
POLICE           = Raleway
```

**Accès GitHub** : pas de token en clair dans ce fichier.
- **Exécution via Routine Claude Code** : le dépôt est sélectionné à la création de la Routine ; l'accès en écriture est géré par la connexion GitHub native de la Routine.
- **Test manuel (chat claude.ai)** : exporter `GITHUB_TOKEN` (fine-grained PAT, scope `contents:write` sur ce seul dépôt) avant d'invoquer ce skill, jamais dans un fichier versionné.

---

## Déroulement d'exécution

### 1. Initialisation

```python
from datetime import datetime, timezone, timedelta
utc11 = timezone(timedelta(hours=11))
now = datetime.now(utc11)
seuil = now - timedelta(days=5)
est_lundi = now.weekday() == 0
print(f"MAINTENANT={now.strftime('%Y-%m-%d %H:%M UTC+11')}")
print(f"SEUIL_5J={seuil.strftime('%Y-%m-%d %H:%M UTC+11')}")
print(f"DOSSIER_HEBDO={'oui' if est_lundi else 'non'}")
```

Toute information antérieure à `SEUIL_5J` est écartée (sauf signal faible non daté, explicitement marqué comme tel).

### 2. Lecture de l'existant et dédoublonnage

Avant toute rédaction, lire `veille-tech.html` et extraire des notes quotidiennes déjà publiées les 5 derniers jours :

- la date de chaque note ;
- les URL de sources déjà citées (clé de comparaison principale) ;
- les sujets déjà traités (comparaison sémantique en second recours).

Règles :
- Une information dont l'URL ou le sujet figure déjà dans une note des 4 jours précédents n'est **pas** une nouveauté : elle n'est pas rédigée à nouveau.
- Exception : évolution significative (correctif, démenti, nouvelle donnée, passage de rumeur à annonce officielle). L'information est alors republiée comme nouveauté avec la mention « Mise à jour » et la référence à la note initiale.
- Un même événement couvert par plusieurs sources compte pour une seule information ; citer au plus deux sources.

### 3. Collecte par bloc

Pour chacun des 5 blocs : rechercher dans la fenêtre de 5 jours, vérifier la date de publication, rejeter silencieusement tout résultat antérieur à `SEUIL_5J`, classer par pertinence décroissante. Pour chaque information, distinguer :

- **fait établi / inférence / signal faible** ;
- **annonce officielle / bêta publique / roadmap non confirmée / rumeur**.

**Filtre de maturité en Nouvelle-Calédonie** (voir le périmètre) : pour chaque information des blocs 1 à 3, déterminer le niveau (1, 2 ou 3) et le justifier en une phrase. Écarter toute information sans application possible pour une organisation calédonienne, à aucun des trois niveaux. Pour les blocs 4 et 5, ne retenir que ce qui concerne la Nouvelle-Calédonie ou une PME.

Signaler toute source inaccessible sans en inventer le contenu. Pour la Nouvelle-Calédonie, l'absence d'information est signalée comme telle, jamais comblée.

### 4. Génération de la note quotidienne

```
NOTE_ID = note-tech-{YYYY-MM-DD}
```

```html
<article class="note-tech" id="{NOTE_ID}">
  <div class="note-header">
    <span class="badge badge-tech">VEILLE TECH</span>
    <span class="note-date">{DATE} {HEURE UTC+11} — Fenêtre 5 jours glissants</span>
  </div>
  <div class="note-body">
    <div class="synthese-5j">
      <h3>Synthèse des 5 jours</h3>
      <ul>{3 à 6 points les plus importants, une ligne chacun}</ul>
    </div>
    {BLOC_1} ... {BLOC_5}
    <p class="sans-nouveaute">Sans nouveauté sur : {liste des blocs omis}.</p>
    <div class="confiance">
      <span>Confiance globale</span>
      <span class="conf-bar"><span class="conf-fill" style="width:{CONFIANCE_PCT}%"></span></span>
      <span class="conf-value">{CONFIANCE} / 1,0</span>
    </div>
  </div>
</article>
```

Chaque bloc :

```html
<section class="{AXIS_CLASS}">
  <h3>[N]. [Bloc]</h3>
  <h4>Nouveautés</h4>
  <ul>
    <li>{GABARIT_DU_BLOC}</li>
  </ul>
  <h4 class="alerte">Points d'alerte</h4>
  {ALERTES_EN_HTML}
  <h4>Rappel des jours précédents</h4>
  <ul class="rappel">
    <li>{titre court} — publié le {date de la note d'origine} (voir <a href="#{NOTE_ID_ORIGINE}">note du {date}</a>)</li>
  </ul>
  <div class="conf-row">
    <span class="conf-label">Confiance section</span>
    <span class="conf-bar"><span class="conf-fill" style="width:{CONFIANCE_SECTION_PCT}%"></span></span>
    <span class="conf-value">{CONFIANCE_SECTION} / 1,0</span>
  </div>
</section>
```

Classes CSS des blocs : 1 `axis-modeles`, 2 `axis-ia-ent`, 3 `axis-data`, 4 `axis-infra`, 5 `axis-esn`.

Gabarits d'une entrée :

- **Blocs 1 et 3** :
  `<span class="niv niv-{1|2|3}">Niveau {1|2|3}</span> <strong>{titre court}</strong> — {résumé factuel, 1 à 3 phrases}. <em>Pourquoi ce niveau : {une phrase}.</em> <a href="{URL}">{source}</a> <span class="art-date">{date}</span>`
- **Bloc 2** (cas d'usage et processus) :
  `<span class="niv niv-{1|2|3}">Niveau {1|2|3}</span> <strong>{secteur} / {processus}</strong> — {description factuelle}. Gain annoncé : {valeur ou « non chiffré »} ({type de source : retour client vérifié, communiqué d'éditeur, étude indépendante}). Levier de performance : {délai, marge, stock, qualité, satisfaction…}. Maturité : {annonce | pilote | production}. Transposable en Nouvelle-Calédonie : {oui | avec réserves | non}, {une phrase}. <a href="{URL}">{source}</a> <span class="art-date">{date}</span>`
- **Blocs 4 et 5** :
  `<strong>{titre court}</strong> — {résumé factuel, 1 à 2 phrases}. Concerne la Nouvelle-Calédonie : {oui | PME seulement}. <a href="{URL}">{source}</a> <span class="art-date">{date}</span>`

Règles :
- Un gain chiffré issu d'un communiqué d'éditeur est signalé comme non vérifié de façon indépendante.
- Le niveau de maturité est une évaluation de la Routine, jamais une mesure ; en cas d'hésitation, écrire « Niveau à confirmer » en conservant le niveau le plus probable.
- Les blocs 2 et 3 sont toujours présents, même sans nouveauté (« Aucune nouveauté de moins de 5 jours à la date du [DATE] [HEURE UTC+11] »). Les blocs 1, 4 et 5 sont omis lorsqu'ils n'ont rien à publier, et listés dans la ligne « Sans nouveauté sur ».
- Le bloc « Rappel des jours précédents » liste une ligne par élément (3 au plus par bloc), sans résumé détaillé. Il est omis si le bloc n'a rien à rappeler.
- Une « mise à jour » est signalée dans `<li>` par `<span class="maj">Mise à jour</span>`.
- Le bloc « Points d'alerte » est omis s'il est vide. Les signaux faibles sont intégrés aux nouveautés avec la mention « Signal faible ».
- `{CONFIANCE_SECTION_PCT}` et `{CONFIANCE_PCT}` sont la confiance (0,0–1,0) multipliée par 100, arrondie à l'entier.
- Cible de volume : 12 Ko maximum par note, pour garder la page chargeable avec 14 notes.

### 5. Génération du dossier hebdomadaire (lundi uniquement)

```
DOSSIER_ID = dossier-hebdo-{YYYY-MM-DD}
```

```html
<article class="note-hebdo" id="{DOSSIER_ID}">
  <div class="note-header">
    <span class="badge badge-hebdo">DOSSIER HEBDOMADAIRE</span>
    <span class="note-date">Semaine du {DATE} — {HEURE UTC+11}</span>
  </div>
  <div class="note-body">
    <section class="axis-ia-ent"><h3>1. Optimisation des processus métiers par l'IA</h3>...</section>
    <section class="axis-data"><h3>2. La donnée en Nouvelle-Calédonie : structurer, gouverner, exploiter</h3>...</section>
    <section class="axis-esn"><h3>3. Business model d'une ESN à IA souveraine</h3>...</section>
    <section class="axis-souverain"><h3>4. Économie de l'IA</h3>...</section>
    <section class="axis-ia-ent"><h3>5. Cas d'usage IA : logistique, commerce, négoce</h3>...</section>
    <section class="axis-modeles"><h3>6. Cabinets d'expertise, ROI et adoption</h3>...</section>
    <section class="axis-regl"><h3>7. Souveraineté des données</h3>...</section>
    <section class="axis-data"><h3>8. Gouvernance de la donnée par l'IA</h3>...</section>
    <section class="axis-agents"><h3>9. Veille technologique IA</h3>...</section>
    <section class="axis-ao"><h3>10. Synthèse décisionnelle</h3>
      <h4>Pour la direction</h4>...
      <h4>Pour les équipes commerciales et techniques</h4>...
    </section>
    <div class="confiance">...</div>
  </div>
</article>
```

Les hypothèses chiffrées sont présentées dans un tableau HTML (`<table class="hypotheses">`) avec les colonnes : hypothèse, valeur, méthode ou source, niveau de confiance. Le dossier s'appuie sur les notes quotidiennes de la semaine écoulée (elles sont déjà dans `veille-tech.html`) et sur des recherches complémentaires.

**Filtre de maturité appliqué aux 10 sections** : chaque section se termine par un paragraphe `<p class="echelle-nc">À l'échelle de la Nouvelle-Calédonie : …</p>` qui indique quel(s) niveau(x) (1, 2, 3) est concerné, ce que cela change concrètement pour une organisation calédonienne, et les réserves (absence de source locale, dépendance à un prestataire, connectivité internationale, cadre juridique à vérifier). Aucune affirmation sur le droit applicable en Nouvelle-Calédonie sans source.

**Contenu des deux sections nouvelles**

1. **Optimisation des processus métiers par l'IA** : tableau des cas de la semaine par processus (prévision des ventes, prévision des achats, stocks et approvisionnements, logistique et transport, facturation et comptabilité, relation client, administratif, RH, commerce et négoce, distribution), avec gain de productivité annoncé, levier de performance, niveau de maturité, maturité du cas et source ; classement des 3 leviers les plus accessibles de la semaine ; points de méthode pour mesurer un gain (temps gagné, délai, marge, taux de rupture, taux d'erreur).
2. **La donnée en Nouvelle-Calédonie** : pour des organisations aux données peu ou pas structurées (tableurs, e-mails, PDF, dossiers partagés), deux volets. (a) Préparer la donnée pour l'IA : inventaire, numérisation et extraction, nettoyage et dédoublonnage, structuration, premier entrepôt ou premier tableau de bord. (b) Utiliser l'IA pour gérer la donnée et sa gouvernance : classement et étiquetage automatiques, recherche dans les documents, catalogage, qualité, droits d'accès, conformité. Présenter les étapes par niveau de maturité (que faire au niveau 1, 2 ou 3) et signaler les outils nouveaux de la semaine.

### 6. Publication — accumulation, pas remplacement

**Important** : la mise en forme (CSS par thématique, police Raleway, légende, barres de confiance) vit dans le `<head>` et le début du `<body>` de `veille-tech.html`, en dehors des marqueurs. Le script ne touche jamais cette zone. Ne la régénérer que si le fichier n'existe pas.

```python
import subprocess, os, tempfile, shutil, re

GITHUB_USER  = "poinde08-netizen"
GITHUB_REPO  = "veille-officeplus"
TARGET_FILE  = "veille-tech.html"
PAGES_URL    = f"https://{GITHUB_USER}.github.io/{GITHUB_REPO}"

BLOCS = {
    "note":    ("<!-- NOTES-TECH -->",     "<!-- /NOTES-TECH -->",     r"<article class=\"note-tech\".*?</article>",  14),
    "hebdo":   ("<!-- DOSSIERS-HEBDO -->", "<!-- /DOSSIERS-HEBDO -->", r"<article class=\"note-hebdo\".*?</article>", 12),
}

nouvel_article = """{ARTICLE_HTML}"""          # note quotidienne
dossier_article = """{DOSSIER_HTML}"""         # vide si ce n'est pas lundi

def is_git_repo(path):
    return subprocess.run(["git", "rev-parse", "--show-toplevel"], cwd=path,
                           capture_output=True, text=True).returncode == 0

def inserer(html, cle, article):
    start, end, motif, maxi = BLOCS[cle]
    if start not in html or end not in html:
        raise ValueError(f"Marqueurs {start} introuvables dans {TARGET_FILE}")
    pattern = re.compile(re.escape(start) + r"(.*?)" + re.escape(end), re.DOTALL)
    existants = re.findall(motif, pattern.search(html).group(1), re.DOTALL)
    articles = ([article] + existants)[:maxi]
    bloc = start + "\n" + "\n".join(articles) + "\n" + end
    return pattern.sub(lambda m: bloc, html)

cwd = os.getcwd()
cleanup_dir = None

if is_git_repo(cwd):
    workdir = subprocess.run(["git", "rev-parse", "--show-toplevel"], cwd=cwd,
                              capture_output=True, text=True).stdout.strip()
else:
    token = os.environ.get("GITHUB_TOKEN", "").strip()
    if not token:
        raise RuntimeError("GITHUB_TOKEN absent. Hors contexte Routine, exporter la variable avant d'invoquer ce skill.")
    remote_url = f"https://{GITHUB_USER}:{token}@github.com/{GITHUB_USER}/{GITHUB_REPO}.git"
    workdir = tempfile.mkdtemp()
    cleanup_dir = workdir
    subprocess.run(["git", "clone", "--depth", "1", remote_url, workdir], check=True, capture_output=True)

try:
    target_path = os.path.join(workdir, TARGET_FILE)
    with open(target_path, "r", encoding="utf-8") as f:
        html = f.read()

    html = inserer(html, "note", nouvel_article)
    if dossier_article.strip():
        html = inserer(html, "hebdo", dossier_article)

    with open(target_path, "w", encoding="utf-8") as f:
        f.write(html)

    subprocess.run(["git", "config", "user.email", "veille@officeplus.nc"], cwd=workdir, check=True)
    subprocess.run(["git", "config", "user.name", "Office Plus Veille Tech"], cwd=workdir, check=True)
    subprocess.run(["git", "add", TARGET_FILE], cwd=workdir, check=True)

    note_id = nouvel_article.split('id="')[1].split('"')[0]
    subprocess.run(["git", "commit", "-m", f"veille-tech: {note_id}"], cwd=workdir, check=True)

    result = subprocess.run(["git", "push"], cwd=workdir, capture_output=True, text=True)
    if result.returncode != 0:
        raise RuntimeError(result.stderr)

    print(f"SUCCES|{PAGES_URL}/{TARGET_FILE}#{note_id}")

except Exception as e:
    print(f"ERREUR|{e}")
finally:
    if cleanup_dir:
        shutil.rmtree(cleanup_dir, ignore_errors=True)
```

Lire la sortie :
- `SUCCES|...` : confirmer l'URL.
- `ERREUR|...` : afficher l'erreur brute, livrer la note en texte, ne pas interrompre l'exécution.

Le workflow GitHub `auto-merge-veille-tech.yml` ne fusionne automatiquement que si `veille-tech.html` est le seul fichier modifié : la Routine ne doit donc modifier aucun autre fichier.

### 7. Retour

```
Veille tech publiée : {PAGES_URL}/{TARGET_FILE}#{NOTE_ID}
Dossier hebdomadaire : {PAGES_URL}/{TARGET_FILE}#{DOSSIER_ID}   (lundi uniquement)
```

---

## Sources prioritaires par bloc

Privilégier les sources primaires (éditeur, régulateur, dépôt de code) puis la presse spécialisée. Une source inaccessible est signalée, jamais inventée.

**1. Repères IA utilisables** : blogs et pages d'actualité d'OpenAI, Anthropic, Google DeepMind, Mistral AI, Meta AI, Hugging Face ; blog Microsoft 365, https://github.blog/changelog, blog Google Workspace ; https://modelcontextprotocol.io ; arXiv (cs.AI, cs.CL) ; classements publics (LMArena, Artificial Analysis) ; https://www.usine-digitale.fr, https://www.lemondeinformatique.fr, https://www.journaldunet.com.

**2. Optimisation des processus métiers** :
- presse spécialisée commerce et distribution : https://www.lsa-conso.fr, https://www.retaildive.com ;
- presse spécialisée supply chain : https://www.supplychainmagazine.fr, https://www.supplychaindive.com ;
- éditeurs de planification et de gestion (communiqués et blogs) : SAP, Oracle, Microsoft Dynamics 365, Blue Yonder, Kinaxis, o9 Solutions, Manhattan Associates, Odoo, EBP, Sage ;
- études et synthèses publiques : Gartner (supply chain), McKinsey, BCG, Capgemini Research Institute, Bpifrance, Fédération du e-commerce et de la vente à distance (https://www.fevad.com), Fédération du commerce et de la distribution (https://www.fcd.asso.fr) ;
- presse IT généraliste en complément : https://www.lemondeinformatique.fr, https://www.journaldunet.com, https://www.itforbusiness.fr.

**3. Gestion de la donnée** : blogs Microsoft Fabric, Power BI et Microsoft Purview, Databricks, Snowflake ; CNIL (https://www.cnil.fr) pour la gouvernance et la protection des données ; https://www.lemondeinformatique.fr, https://www.silicon.fr, https://www.lemagit.fr.

**4. Infrastructure, sécurité et conformité** : communiqués Scale Computing, Dell, HP, Lenovo, Synology, Broadcom/VMware, NVIDIA ; pages presse d'OVHcloud, Scaleway, 3DS Outscale, S3NS, Bleu ; CERT-FR (https://www.cert.ssi.gouv.fr), ANSSI (https://cyber.gouv.fr), FortiGuard PSIRT (https://www.fortiguard.com/psirt), CISA Known Exploited Vulnerabilities (https://www.cisa.gov) ; AI Office de la Commission européenne, EUR-Lex (https://eur-lex.europa.eu), CNIL ; https://www.lemagit.fr, https://www.silicon.fr, https://www.itpro.fr.

**5. Marché et opportunités locales** : communiqués Capgemini, Sopra Steria, Eviden, Orange Business ; Numeum (https://numeum.fr) ; BOAMP (https://www.boamp.fr), TED (https://ted.europa.eu), Bpifrance, France 2030 ; sources locales : gouv.nc, province-sud.nc, province-nord.nc, cci.nc, opt.nc, https://www.lnc.nc (Les Nouvelles Calédoniennes), https://la1ere.francetvinfo.fr/nouvellecaledonie.

---

## Règles de confiance

- Fenêtre : 5 jours glissants, avec dédoublonnage (voir étape 2).
- Distinguer fait établi / inférence / signal faible.
- Distinguer annonce officielle / bêta publique / roadmap non confirmée / rumeur.
- Ne jamais présenter une inférence ou une communication d'éditeur non vérifiée comme un fait établi.
- Chaque information porte l'URL de sa source et, pour les blocs 1 à 3, son niveau de maturité.
- Classer les sources par pertinence décroissante.
- Confiance par section et confiance globale (0,0 à 1,0).
- Un chiffre sans source est une hypothèse, et il est marqué comme telle.
- Ne rien affirmer sur le droit applicable en Nouvelle-Calédonie sans source.

---

Créé pour Office Plus SARL, Nouméa (Nouvelle-Calédonie).
Sous-ensemble technologique de `veille-marche`, à usage automatisé exclusivement.
