# Journal de l'agent SEO quotidien

## 2026-11-10

**Contrôles**
- https://swissknowhow.ch/, /sitemap.xml, /robots.txt : 200. Sitemap : 2019 URL ; 20 URL tirées au hasard : 20 × 200.
- `node tools/build.mjs` + `check_site.py` : 2059 pages, 0 lien cassé, 0 valeur vide. `git status` : seul `security.txt` (date), remis.
- Audit SEO (docs/) : 0 page sans titre/description/canonical, h1 unique partout, 0 image sans alt, JSON-LD valide, 0 page orpheline, sitemap ↔ pages cohérents (hors noindex : /404.html, /recherche/ ; 38 redirections).

**Problèmes relevés**
- 59 titres dupliqués (articles republiés d'une édition à l'autre, ex. « Aiguilla SA – … » 2019/2020).
- 1360 titres > 70 caractères (titres d'articles longs + « · Swiss Knowhow ») : non traité, à arbitrer (voir ci-dessous).
- Descriptions < 70 car. sur /articles/ (59), /magazines/ (49), /recherche/ (41, noindex) : mineur.

**Correction faite (tools/build.mjs)**
- Titre `<title>` des articles dont l'intitulé existe plusieurs fois : ajout de l'édition, ex. « Aiguilla SA – … (Horlogerie 2019) ». Doublons : 59 → 4. Contenu, h1 et JSON-LD inchangés. Contrepartie : +37 titres > 70 car.
- 4 doublons restants : même série et même année dans deux éditions régionales (Stadt Solothurn ×2, Énergies nouvelles Vaud, ZHK – Direktion).

**Rotation sites d'entreprises** (655 liens « Site web » ; fiches 1 à 30 par ordre alphabétique, de `2b8` à `amt-fuer-kultur-und-sport-solothurn`)
- En panne (domaine inexistant, NXDOMAIN) : abarthel (www.abarthel.ch), agg-bern (www.bve.be.ch), amt-fuer-kultur-und-sport-solothurn (www.aks.so.ch).
- Non vérifiables depuis la session (délai dépassé / TLS / 403 anti-robot / 502, DNS résolu) : a-a-z-emplois, a-carre-architecture-amenagement, adax, adhezion (403), admo-plastique, adtime, aee-suisse (403), afdt, agosi-allgemeine-suisse, alexion-pharma-international (502), alpiq-intec-ticino.
- OK (200) : les 16 autres.
- Reprise au prochain passage : fiche n° 31 (`amt-fuer-staedtebau-winterthur`).

**Actions humaines requises**
- Vérifier/remplacer les sites web de abarthel, agg-bern (l'office BVE bernois a été réorganisé, domaine www.bve.be.ch disparu) et amt-fuer-kultur-und-sport-solothurn. L'agent ne modifie pas les coordonnées.
- Décider de la politique sur les titres > 70 car. (ex. ne plus suffixer « · Swiss Knowhow » sur les articles, ou tronquer au mot) : changement massif, pas fait en autonomie.

## 2026-11-11

**Contrôles**
- https://swissknowhow.ch/, /sitemap.xml, /robots.txt : 200. Sitemap : 2019 URL ; 20 URL tirées au hasard : 20 × 200.
- `node tools/build.mjs` + `check_site.py` : 2059 pages, 0 lien cassé, 0 valeur vide. `git status` : seul `security.txt` (date), remis.
- Audit SEO : 0 page sans titre/description/canonical, h1 unique, 0 image sans alt, JSON-LD valide, 0 orpheline, sitemap ↔ pages cohérents.
- Pris en compte depuis hier (commits humains) : titres ≤ 70 car. quand la marque tient, 3 fiches corrigées, mesure d'audience Umami (exception autorisée, non touchée).

**Problèmes relevés**
- 405 titres > 70 car., dont 110 allongés par le suffixe d'édition ajouté hier (ex. « … (Horlogerie 2019) »).
- 4 titres encore dupliqués (même édition et même année : Stadt Solothurn ×2, Énergies nouvelles Vaud, ZHK – Direktion).
- Descriptions < 70 car. sur /articles/, /magazines/ (et /recherche/, noindex) : mineur, inchangé.

**Correction faite (tools/build.mjs)**
- Titres d'articles en doublon : si « (Série Année) » fait dépasser 70 car. et que l'année suffit à distinguer les éditions, seule l'année est ajoutée, ex. « Aiguilla SA – … (2019) ». Titres > 70 : 405 → 361 ; doublons : 4 (inchangé) ; 104 pages d'articles régénérées, aucune autre.

**Rotation sites d'entreprises** (654 liens « Site web » ; 30 fiches de `amt-fuer-staedtebau-winterthur` à `b-braun-medical`)
- En panne (404/410 ou domaine inexistant) : aucun. Pas de recherche Zefix nécessaire.
- Non vérifiables depuis la session (DNS résolu, mais erreur TLS / délai / 502 du proxy après 2 essais) : amt-fuer-staedtebau-winterthur (bau.winterthur.ch), apex-tool-switzerland, aqc, arcam, astuto, atmos-medical.
- OK (200) : les 24 autres.
- Reprise au prochain passage : première fiche après `b-braun-medical` dans l'ordre alphabétique.

**Actions humaines requises**
- Facultatif : les 4 doublons restants pourraient être distingués par la personne interviewée (ex. « Énergies nouvelles Vaud – Patrick Chiche ») ; à valider avant de le faire.
- Les 361 titres > 70 car. restants sont des titres d'articles longs en eux-mêmes : les raccourcir supposerait de réécrire des titres (hors autonomie).

## 2026-11-12

**Contrôles**
- https://swissknowhow.ch/, /sitemap.xml, /robots.txt : 200. Sitemap : 2019 URL ; 20 URL tirées au hasard : 20 × 200.
- `node tools/build.mjs` + `check_site.py` : 2059 pages, 0 lien cassé, 0 valeur vide. `git status` : seul `security.txt` (date), remis. Pas de nouveau commit ni de changement de consignes depuis hier.
- Audit SEO : 0 page sans titre/description/canonical, h1 unique, 0 image sans alt, JSON-LD valide, 0 orpheline, sitemap ↔ pages cohérents. Titres > 70 car. : 361 (inchangé) ; doublons : 4 (inchangé).

**Problèmes relevés**
- Meta descriptions trop courtes sur /articles/ (59 car.) et /magazines/ (49 car.).

**Correction faite (tools/build.mjs)**
- Descriptions complétées sans changer les faits : /articles/ « … publireportages Swiss Knowhow sur les entreprises suisses, à filtrer par thème, type et magazine. » (124 car.) ; /magazines/ « … : horlogerie, économie régionale, collectivités, santé, énergie, grands travaux. » (128 car., séries réellement présentes dans data/magazines). Descriptions < 70 car. restantes : /recherche/ et /404.html (noindex). 2 pages régénérées.

**Rotation sites d'entreprises** (654 liens ; 30 fiches de `ba-consulting` à `bonalumi-e-ferrari`)
- En panne :
  - ba-consulting (BA ConsultinG SA, Etagnières) : https://www.architectes.ch/baconsulting → 404 (la page n'existe plus sur l'annuaire architectes.ch). Zefix : pas de « BA ConsultinG SA » à Etagnières ; « B.A. Consulting SA », Crissier, CHE-107.991.215, active. Probablement la même société, à confirmer.
  - bcp-tourbillons (BCP Tourbillons SA, La Chaux-de-Fonds) : www.bcpsa.ch → domaine inexistant (NXDOMAIN). Zefix : BCP Tourbillons SA, La Chaux-de-Fonds, CHE-480.215.236, active. Société toujours inscrite, site à retrouver.
- Non vérifiables depuis la session (erreur TLS/proxy après 2 essais, DNS en échec temporaire ou 403 anti-robot) : bandi, bates, bbp (DNS SERVFAIL), bm-entreprise-du-batiment, baselworld (403), bergauer (403).
- OK (200) : les 22 autres.
- Reprise au prochain passage : première fiche après `bonalumi-e-ferrari`.

**Actions humaines requises**
- Trouver le site actuel de BCP Tourbillons SA et de BA ConsultinG / B.A. Consulting SA (vérifier si c'est bien la société de Crissier), puis mettre à jour les fiches. L'agent ne modifie pas les coordonnées.
- baselworld : le salon a pris fin en 2020 (fait connu, non vérifié ici) ; à vérifier si la fiche doit le signaler.
- Toujours en attente : arbitrage des 4 titres en doublon (nom de la personne interviewée ?).

## 2026-11-13

**Contrôles**
- https://swissknowhow.ch/, /sitemap.xml, /robots.txt : 200. Sitemap : 2019 URL ; 20 URL tirées au hasard : 20 × 200.
- `node tools/build.mjs` + `check_site.py` : 2059 pages, 0 lien cassé, 0 valeur vide. `git status` : seul `security.txt` (date), remis. Pas de nouveau commit ni de changement de consignes depuis hier.
- Audit SEO : inchangé (titres > 70 car. : 361, doublons : 4, descriptions < 70 car. : /recherche/ et /404.html seulement, tous deux noindex).
- Contexte (session du 12/11 avec l'éditeur) : sitemap soumis dans Google Search Console et Bing Webmaster Tools. Au 9/11, Google n'avait indexé que 50 URL, toutes de l'ancien WordPress (PDF, anciennes pages, dossiers du thème Divi). Point prévu le 3/12.

**Correction faite (tools/build.mjs)**
- Pages de redirection des anciennes URL WordPress (38) : `<link rel="canonical">` désormais en URL absolue (`https://swissknowhow.ch/contact/` au lieu de `../contact/`), comme le recommande Google ; le meta refresh et le lien « continuer » restent relatifs. 38 pages régénérées, aucune autre.

**Rotation sites d'entreprises** (654 liens ; 30 fiches de `bovard` à `cett-heig-vd`)
- En panne :
  - canton-de-vaud-affaires-exterieures : page www.vd.ch/…/affaires-exterieures → 404 (site vd.ch en ligne, page déplacée). Administration publique, pas de recherche Zefix.
  - ceff-industrie : www.ceff.ch/ceff-industrie → 404 (www.ceff.ch en ligne). École publique, pas de recherche Zefix.
  - cett-heig-vd : www.heig-vd.ch/rad/cett → 404 (www.heig-vd.ch en ligne). Institut de haute école, pas de recherche Zefix.
  - bp-conseils (Genève) : www.bp-conseils.ch → domaine inexistant. Zefix : « BP Conseils, Brigitte Philips », Genève, CHE-201.995.669, **radiée le 2024-03-01**.
  - centre-laser-victor-hugo : www.operation-presbytie.com → domaine inexistant. Zefix : aucune entreprise correspondante (probablement un centre français ; le téléphone de la fiche, « +41 (0)15 573 02 02 », ressemble à un numéro parisien mal converti).
- Non vérifiables (TLS/proxy après 2 essais, DNS résolu) : bryek-horlogerie, casabat, brain-and-behaviour-laboratory, brasport ; celio-costruzioni répond 500 (erreur du serveur, peut-être passagère).
- OK (200) : les 21 autres.
- Reprise au prochain passage : première fiche après `cett-heig-vd`.

**Actions humaines requises**
- bp-conseils : société radiée en 2024, décider du sort de la fiche (mention « radiée », comme pour ABarthel ?).
- centre-laser-victor-hugo : vérifier le site actuel et le numéro de téléphone (format suspect).
- Mettre à jour les liens des 3 institutions publiques (Vaud, ceff, HEIG-VD) vers leurs nouvelles pages.
- À trancher : les pages de redirection portent à la fois `noindex` et une canonical, deux signaux contradictoires pour Google ; retirer le `noindex` serait plus propre (non fait, en attente d'accord).

## 2026-11-14

**Contrôles**
- https://swissknowhow.ch/, /sitemap.xml, /robots.txt : 200. Sitemap : 2019 URL ; 20 URL tirées au hasard : 20 × 200.
- `node tools/build.mjs` + `check_site.py` : 2059 pages, 0 lien cassé, 0 valeur vide. `git status` : seul `security.txt` (date), remis. Pas de nouveau commit ni de changement de consignes depuis hier.
- Audit SEO : inchangé (titres > 70 car. : 361, doublons : 4, descriptions < 70 car. : /recherche/ et /404.html, noindex).
- comconsulting.ch : toujours la page « en construction » d'OVH (redirection pas encore en place).

**Problème relevé**
- Le JSON-LD `Article` des 1184 articles ne contenait que `headline`, `description` et `isPartOf` : ni URL, ni image, ni éditeur, ni langue.

**Correction faite (tools/build.mjs)**
- JSON-LD `Article` complété : `url` et `mainEntityOfPage` (URL canonique), `image` (URL absolue, seulement pour les 704 articles qui ont une image ; 704/704 fichiers vérifiés présents), `inLanguage: fr`, `publisher` (Organization « Com Consulting Sàrl », url du site). Aucune date inventée (seule l'année de l'édition, déjà présente dans `isPartOf`). 1184 pages régénérées, une seule ligne modifiée par page (le bloc JSON-LD) ; 0 JSON-LD invalide.

**Rotation sites d'entreprises** (654 liens ; 30 fiches de `cff-infrastructure-region-sud` à `comptoir-immobilier`)
- En panne (404/410 ou domaine inexistant) : aucun. Pas de recherche Zefix nécessaire.
- Non vérifiables (DNS résolu ; délai, erreur TLS du proxy ou 403 anti-robot après 2 essais) : cinelec, cifom, citroen-suisse-geneve, cff-infrastructure-region-sud (403, ffs.ch), cff-leman-2030 (403, sbb.ch).
- OK (200) : les 25 autres.
- Reprise au prochain passage : première fiche après `comptoir-immobilier`.

**Actions humaines requises**
- Rien de nouveau. Restent en attente : fiches bp-conseils (radiée) et centre-laser-victor-hugo (site et téléphone), liens des 3 institutions publiques en 404, doublon `noindex` + canonical sur les pages de redirection, redirection comconsulting.ch.

## 2026-11-15

**Contrôles**
- https://swissknowhow.ch/, /sitemap.xml, /robots.txt : 200. Sitemap : 2019 URL ; 20 URL tirées au hasard : 20 × 200.
- `node tools/build.mjs` + `check_site.py` : 2059 pages, 0 lien cassé, 0 valeur vide. `git status` : seul `security.txt` (date), remis. Pas de nouveau commit ni de changement de consignes depuis hier.
- Audit SEO : inchangé (titres > 70 car. : 361, doublons : 4, descriptions < 70 car. : /recherche/ et /404.html, noindex).
- comconsulting.ch : toujours la page « en construction » d'OVH.

**Problème relevé**
- Les 31 pages de magazines n'avaient aucun JSON-LD.

**Correction faite (tools/build.mjs)**
- JSON-LD `PublicationIssue` ajouté sur chaque page de magazine : nom, description, URL, année de parution, langues, couverture, éditeur (Com Consulting Sàrl), `isPartOf` Periodical « Swiss Knowhow » et, quand le PDF est public, `encoding` MediaObject (URL absolue, application/pdf). Vérifié : 31 JSON-LD valides, 30 PDF présents sur le site (le 31e numéro n'a pas de PDF public, donc pas d'`encoding`), toutes les couvertures présentes. 31 pages régénérées, une ligne ajoutée par page.

**Rotation sites d'entreprises** (654 liens ; 30 fiches de `concept-cnc-design` à `demhosa`)
- En panne (404/410 ou domaine inexistant) : aucun.
- Non vérifiables (DNS résolu ; erreur TLS ou 502 du proxy après 2 essais) : concept-cnc-design, cornu-cie, corum, cronal, ctm-centre-de-technologies-microtechniques, cyberis, d-tec-dubois, demhosa.
- darwin-airline (Lugano) : le site répond 406 (refus du serveur, non vérifiable). Pour information, Zefix : « Darwin Airline SA in liquidazione », Lugano, CHE-110.176.084, **en liquidation**.
- OK (200) : les 21 autres.
- Reprise au prochain passage : première fiche après `demhosa`.

**Actions humaines requises**
- darwin-airline : société en liquidation au registre du commerce ; décider du sort de la fiche (comme bp-conseils, radiée).
- Toujours en attente : bp-conseils, centre-laser-victor-hugo, liens des 3 institutions publiques en 404, `noindex` + canonical sur les pages de redirection, redirection comconsulting.ch.

## 2026-11-16

**Contrôles**
- https://swissknowhow.ch/, /sitemap.xml, /robots.txt : 200. Sitemap : 2019 URL ; 20 URL tirées au hasard : 20 × 200.
- `node tools/build.mjs` + `check_site.py` : 2059 pages, 0 lien cassé, 0 valeur vide. `git status` : seul `security.txt` (date), remis. Pas de nouveau commit ni de changement de consignes depuis hier.
- Audit SEO : inchangé (titres > 70 car. : 361, doublons : 4, descriptions < 70 car. : /recherche/ et /404.html, noindex).
- comconsulting.ch : toujours la page « en construction » d'OVH.

**Problème relevé**
- La page d'accueil n'avait aucun JSON-LD (identité du site et de l'éditeur absente des données structurées).

**Correction faite (tools/build.mjs)**
- JSON-LD `WebSite` sur l'accueil : nom, URL, langue, description, et `publisher` Organization Com Consulting Sàrl avec les coordonnées déjà publiées sur /contact/ (constante `PUBLISHER`). Pas de `SearchAction` (abandonnée par Google). JSON-LD valide ; 1 page régénérée, 1 ligne modifiée.

**Rotation sites d'entreprises** (654 liens ; 30 fiches de `departement-chemie-universitat-basel` à `effitec`)
- En panne :
  - departement-de-physiologie-unil : www.unil.ch/physiologie → 404 (www.unil.ch en ligne). Université, pas de recherche Zefix.
  - departement-economie-sport-vaud : www.vd.ch/decs → 404 (www.vd.ch en ligne). Administration, pas de recherche Zefix.
  - dgmr-vaud : www.vd.ch/…/dirh/dgmr → 404. Administration, pas de recherche Zefix.
  - departement-de-medecine-genetique-et-developpement-unige : medgen.unige.ch → domaine inexistant (www.unige.ch en ligne). Université, pas de recherche Zefix.
  - ecole-francaise-de-berne (Berne) : www.ecole-francaise-de-berne.ch → domaine inexistant. Zefix : seule « Association de l'Ecole Française de Berne », CHE-109.989.057, **radiée le 2013-12-12** ; l'école peut être exploitée par une autre entité, à vérifier.
  - ecole-minerva (Lausanne) : www.ecole-minerva.ch → domaine inexistant. Zefix : « Ecole Minerva S.à r.l. », Lausanne, CHE-107.035.709, **active** ; site à retrouver.
- Non vérifiables (DNS résolu ; erreur TLS/proxy ou 503 après 2 essais) : des-systemes-de-securite, dssa-dumont-schneider, dm-surfaces (503).
- OK (200) : les 21 autres.
- Reprise au prochain passage : première fiche après `effitec`.

**Actions humaines requises**
- Retrouver les nouvelles adresses : École Minerva (active), École française de Berne (statut à vérifier), et les pages déplacées de l'UNIL, de l'UNIGE et de l'État de Vaud (DECS, DGMR). Les liens vd.ch cassés commencent à s'accumuler (4 fiches) : une passe groupée sur les fiches « Canton de Vaud » serait efficace.
- Toujours en attente : darwin-airline (en liquidation), bp-conseils (radiée), centre-laser-victor-hugo, `noindex` + canonical sur les redirections, redirection comconsulting.ch.

## 2026-11-17

**Contrôles**
- https://swissknowhow.ch/, /sitemap.xml, /robots.txt : 200. Sitemap : 2019 URL ; 20 URL tirées au hasard : 20 × 200.
- `node tools/build.mjs` + `check_site.py` : 2059 pages, 0 lien cassé, 0 valeur vide. `git status` : seul `security.txt` (date), remis. Pas de nouveau commit ni de changement de consignes depuis hier.
- Audit SEO : inchangé (titres > 70 car. : 361, doublons : 4, descriptions < 70 car. : /recherche/ et /404.html, noindex).
- comconsulting.ch : toujours la page « en construction » d'OVH.

**Problème relevé**
- Le fil d'Ariane existait en HTML sur toutes les pages internes mais pas en données structurées.

**Correction faite (tools/build.mjs)**
- JSON-LD `BreadcrumbList` généré automatiquement à partir du fil d'Ariane HTML (même libellés, URL absolues ; dernier élément sans URL, comme Google l'autorise). Vérifié : 2019 pages concernées, exactement une `BreadcrumbList` sur chaque page qui affiche un fil d'Ariane et aucune ailleurs (accueil, 404), toutes les URL pointent vers une page existante. Diff : 2019 fichiers, 1 ligne ajoutée chacun, rien d'autre.

**Rotation sites d'entreprises** (654 liens ; 30 fiches de `eichenberger-futuretech` à `fart`)
- En panne :
  - eichenberger-futuretech (Baar) : www.eb-futuretech.ch → domaine inexistant. Zefix : « Eichenberger Futuretech AG in Liquidation », Baar, CHE-406.513.346, **radiée le 2019-12-19**.
  - ensemble-hospitalier-de-la-cote (Morges) : www.ehc.vd.ch → domaine inexistant. Zefix : Ensemble Hospitalier de la Côte, Morges, CHE-105.940.939, **actif**. Le domaine www.ehc-vd.ch répond 200 : probablement le nouveau site, à confirmer.
- Non vérifiables (DNS résolu ; délai ou erreur TLS du proxy après 2 essais) : engie-services, endetec-neroxis, fart (www.centovalli.ch).
- OK (200) : les 25 autres.
- Reprise au prochain passage : première fiche après `fart`.

**Actions humaines requises**
- eichenberger-futuretech : société radiée en 2019, décider du sort de la fiche.
- ensemble-hospitalier-de-la-cote : vérifier puis remplacer le lien par www.ehc-vd.ch.
- Toujours en attente : écoles Minerva et EFB, liens UNIL/UNIGE/vd.ch (4 fiches), darwin-airline, bp-conseils, centre-laser-victor-hugo, `noindex` + canonical sur les redirections, redirection comconsulting.ch.

## 2026-11-18

**Consignes et contexte**
- `seo/AGENT.md` modifié : interdiction de modifier, résumer ou réécrire les textes des articles (`data/texts`, texte de l'édition imprimée validé par les entreprises) et de réintroduire images ou résumés IA. Appliqué.
- Gros commit humain du 17/11 (`edb0fb5d`) : texte intégral imprimé pour 1 175 articles, photos contrôlées, retrait des images et résumés IA. Les meta descriptions sont désormais un extrait du texte imprimé.

**Contrôles**
- https://swissknowhow.ch/, /sitemap.xml, /robots.txt : 200. Sitemap : 2019 URL ; 20 URL tirées au hasard : 20 × 200.
- `node tools/build.mjs` + `check_site.py` : 2059 pages, 0 lien cassé, 0 valeur vide. `git status` : seul `security.txt` (date), remis.
- Audit SEO : titres > 70 car. 361, titres en double 4 (inchangés). Nouveau : **739 meta descriptions dupliquées** (718 entre une fiche entreprise et son article, la fiche reprenant le même extrait ; 21 entre articles republiés) et 35 descriptions < 70 car. (annonces au texte très court, plus /404.html).
- comconsulting.ch : toujours la page « en construction » d'OVH.

**Correction faite (tools/build.mjs)**
- Meta description des fiches entreprises : « Nom, Ville : » suivi du début du texte imprimé (coupé au mot, ≤ 155 car.), au lieu du même extrait que l'article. Aucun texte réécrit ni résumé : seuls le nom et la ville, déjà sur la fiche, sont ajoutés devant. Doublons : 739 → 54 (restent uniquement des articles republiés à l'identique d'une édition à l'autre). 750 fiches régénérées, seules les lignes description / og:description changent.

**Rotation sites d'entreprises** (654 liens ; 30 fiches de `fasmed` à `geotherm`)
- En panne (domaine inexistant) :
  - fondation-osirix (Genève) : www.foundation.osirixfoundation.com → inexistant. Zefix : Fondation OsiriX, Genève, CHE-114.620.706, **active**. www.osirixfoundation.com répond 200 : lien probablement à corriger (sous-domaine erroné).
  - gems-world-academy-etoy (Etoy) : www.gemsworldacademy-etoy.com → inexistant. Zefix : « GEMS World Academy SA en liquidation », Etoy, CHE-338.023.933, **en liquidation**.
- Non vérifiables : frigaz (DNS en échec temporaire), gainerie-moderne, genevaccord (erreur TLS du proxy), ferring (403 anti-robot).
- OK (200) : les 24 autres.
- Reprise au prochain passage : première fiche après `geotherm`.

**Actions humaines requises**
- fondation-osirix : vérifier puis corriger le lien en https://www.osirixfoundation.com/.
- gems-world-academy-etoy : école en liquidation, décider du sort de la fiche.
- À trancher : les 54 descriptions encore dupliquées concernent des articles republiés mot pour mot (ex. Meyer Sintermetall 2015-2018). Proposition : ajouter l'édition en tête de description, comme pour les titres, ou désigner une édition de référence par canonical.
- Toujours en attente : ehc (nouveau lien probable www.ehc-vd.ch), eichenberger (radiée), écoles Minerva et EFB, liens UNIL/UNIGE/vd.ch, darwin-airline, bp-conseils, centre-laser-victor-hugo, `noindex` + canonical sur les redirections, redirection comconsulting.ch.

## 2026-11-19

**Contrôles**
- https://swissknowhow.ch/, /sitemap.xml, /robots.txt : 200. Sitemap : 2019 URL ; 20 URL tirées au hasard : 20 × 200.
- `node tools/build.mjs` + `check_site.py` : 2059 pages, 0 lien cassé, 0 valeur vide. `git status` : seul `security.txt` (date), remis. Pas de nouveau commit ni de changement de consignes depuis hier.
- Audit SEO : titres > 70 car. 361, titres en double 4, descriptions < 70 car. 35 (annonces au texte court + /404.html), descriptions en double 54.
- comconsulting.ch : toujours la page « en construction » d'OVH.

**Correction faite (tools/build.mjs)**
- Meta description des articles dont l'extrait imprimé est identique à celui d'un autre article (texte republié d'une édition à l'autre) : l'édition est placée en tête, ex. « Horlogerie 2016 : Meyer Sintermetall est une des rares… ». Texte imprimé inchangé, seule l'édition est ajoutée devant. Descriptions en double : 54 → 1 (Stadt Solothurn – Kurt Fluri, même édition et même année dans deux éditions régionales). 141 articles régénérés, seules les lignes description / og:description changent.

**Rotation sites d'entreprises** (654 liens ; 30 fiches de `gepy-papaux` à `henri-badoux`)
- En panne :
  - hastag-zuerich (Birmensdorf) : www.hastag.ch redirige vers une page Jura Materials qui répond 404. Zefix : « HASTAG (Zürich) AG », Birmensdorf, CHE-105.874.811, **radiée le 2012-06-20** ; ses succursales radiées en 2020. Activité probablement reprise par Jura Materials (déduit de la redirection, non vérifié).
  - gs-time (Dongio) : www.gstime-watches.ch → domaine inexistant. Zefix : « GS Time Sagl in liquidazione », Acquarossa, CHE-221.525.858, **radiée le 2024-04-30**.
  - guillod-gunther (La Chaux-de-Fonds) : www.guillod-gunther.ch → domaine inexistant. Zefix : « Guillod-Günther S.A. en liquidation », CHE-101.935.307, **radiée le 2022-05-09**.
- Non vérifiables : griffes-consulting (erreur TLS du proxy), groupe-e (403 anti-robot).
- OK (200) : les 25 autres.
- Reprise au prochain passage : première fiche après `henri-badoux`.

**Actions humaines requises**
- Trois sociétés radiées de plus (HASTAG Zürich, GS Time, Guillod-Günther). Avec bp-conseils, eichenberger (radiées), darwin-airline et gems (en liquidation), cela fait 7 fiches d'entreprises disparues en 6 jours de rotation : une règle générale serait utile (mention « Société radiée » sur la fiche, comme pour ABarthel ?).
- Toujours en attente : liens OsiriX et EHC à corriger, écoles Minerva et EFB, liens UNIL/UNIGE/vd.ch, centre-laser-victor-hugo, `noindex` + canonical sur les redirections, redirection comconsulting.ch.

## 2026-11-20

**Contrôles**
- https://swissknowhow.ch/, /sitemap.xml, /robots.txt : 200. Sitemap : 2019 URL ; 20 URL tirées au hasard : 20 × 200.
- `node tools/build.mjs` + `check_site.py` : 2059 pages, 0 lien cassé, 0 valeur vide. `git status` : seul `security.txt` (date), remis. Pas de nouveau commit ni de changement de consignes depuis hier.
- Audit SEO : titres > 70 car. 361, titres en double 4, descriptions en double 1. Descriptions < 70 car. : 35 (24 fiches entreprises sans article complet, réduites au nom, parfois avec « Non précisé » ou la ville répétée ; 9 annonces/articles très courts ; /recherche/).
- comconsulting.ch : toujours la page « en construction » d'OVH.

**Correction faite (tools/build.mjs)**
- Description de repli des fiches entreprises sans article complet (`companyFallbackDescription`) : nom, secteur (sauf « Non précisé »), ville (sauf si déjà dans le nom), puis uniquement ce que la fiche affiche réellement : « coordonnées » si adresse/téléphone/e-mail, « site web » si lien, et le nombre d'éditions où l'entreprise paraît. Ex. « B. Braun Medical AG — Produits et services médicaux, Sempach : coordonnées, site web et parution dans les magazines Swiss Knowhow. » Descriptions < 70 car. : 35 → 24 (restent les noms très courts et les annonces, dont le texte imprimé ne peut pas être allongé). 35 fiches régénérées, seules les lignes description / og:description changent.

**Rotation sites d'entreprises** (654 liens ; 30 fiches de `henri-robert` à `incabloc`)
- En panne :
  - hestia-constructions (Carouge) : www.hestia.ch → domaine inexistant. Zefix : « HESTIA CONSTRUCTIONS SA », Plan-les-Ouates, CHE-116.281.242, **radiée le 2022-06-29** (probablement la même société après déménagement, non certain).
  - imh (Le Locle) : imhsa.ch → domaine inexistant. Zefix : « I.M.H. Innovations Manufactures Horlogères SA, en liquidation », La Chaux-de-Fonds, CHE-113.657.380, **radiée le 2025-05-13**.
  - iffp (Lausanne) : www.iffp.swiss → domaine inexistant ; www.iffp.ch répond 200 (l'institut a été renommé HEFP, fait connu non vérifié ici). Institution fédérale, pas de recherche Zefix.
  - hiv-biel-seeland : page www.bern-cci.ch/biel-seeland/… → 404 (www.bern-cci.ch en ligne). Association patronale, page déplacée.
- Non vérifiables (DNS résolu ; erreur TLS/proxy ou 403) : hopitaux-universitaires-de-geneve, hygin-debons, ibaarau, id-imagerie-developpement, il-falegname-fabrizio, hktdc (403).
- OK (200) : les 20 autres.
- Reprise au prochain passage : première fiche après `incabloc`.

**Actions humaines requises**
- Deux sociétés radiées de plus (Hestia Constructions, IMH) : 9 fiches d'entreprises disparues en 7 jours de rotation.
- Liens à mettre à jour : IFFP (www.iffp.ch ou nouveau site HEFP), HIV Biel-Seeland (nouvelle page bern-cci.ch).
- Toujours en attente : liens OsiriX et EHC, écoles Minerva et EFB, liens UNIL/UNIGE/vd.ch, centre-laser-victor-hugo, règle pour les sociétés radiées, `noindex` + canonical sur les redirections, redirection comconsulting.ch.

## 2026-11-21

**Contrôles**
- https://swissknowhow.ch/, /sitemap.xml, /robots.txt : 200. Sitemap : 2019 URL ; 20 URL tirées au hasard : 20 × 200.
- `node tools/build.mjs` + `check_site.py` : 2059 pages, 0 lien cassé, 0 valeur vide. `git status` : seul `security.txt` (date), remis. Pas de nouveau commit ni de changement de consignes depuis hier.
- Audit SEO : inchangé (titres > 70 car. 361, titres en double 4, descriptions en double 1, descriptions < 70 car. 24).
- Maillage interne mesuré : toutes les fiches entreprises ont ≥ 3 liens entrants, les magazines ≥ 3 ; seuls 7 annonces n'ont qu'un lien (depuis leur magazine), ce qui est voulu.
- comconsulting.ch : toujours la page « en construction » d'OVH.

**Problème relevé**
- JSON-LD `Organization` des fiches : `addressCountry` en toutes lettres (« Suisse » ×739, « France » ×2, « Hong Kong » ×1) au lieu du code ISO 3166-1 attendu par schema.org/Google.

**Correction faite (tools/build.mjs)**
- Conversion à la génération (`countryIso`) : Suisse → CH, France → FR, Hong Kong → HK (table de correspondance, code à deux lettres conservé tel quel, nom inconnu laissé en clair). Données (`data/`) et texte affiché inchangés. Vérifié : 742 JSON-LD valides (CH 739, FR 2, HK 1) ; 742 fiches régénérées, une seule ligne (le JSON-LD) modifiée par page.

**Rotation sites d'entreprises** (654 liens ; 30 fiches de `infra-suisse` à `la-cible-trefilage-profilage`)
- En panne (domaine inexistant) :
  - itpc (Zürich) : www.itpc.ch. Zefix : « ITPC AG », Zürich, CHE-112.882.365, **radiée le 2022-02-04**.
  - jakob-stiefel (Wetzikon) : www.jstiefelgmbh.ch. Zefix : « Jakob Stiefel GmbH in Liquidation », CHE-106.951.928, **en liquidation** ; il existe aussi « Jakob Stiefel Technik AG », Wetzikon, CHE-103.649.203, **active** (successeur probable, non vérifié).
  - jp-muller (Horgen) : jpmuellerag.ch. Zefix : aucune « J.P. Müller AG » à Horgen trouvée (recherches « J.P. Müller », « J. P. Müller », « JP Mueller ») ; statut inconnu.
  - inselspital-universitatsklinik-hno (Berne) : www.hno.insel.ch inexistant, mais hno.insel.ch (sans « www ») répond 200. Hôpital public : lien à corriger.
- Non vérifiables : joseph-bonvallat (erreur TLS du proxy), interprofession-du-gruyere (403 anti-robot).
- OK (200) : les 24 autres.
- Reprise au prochain passage : première fiche après `la-cible-trefilage-profilage`.

**Actions humaines requises**
- Liens à corriger : Inselspital HNO (https://hno.insel.ch/), puis OsiriX, EHC, IFFP, HIV Biel-Seeland, UNIL/UNIGE/vd.ch.
- Sociétés disparues : ITPC (radiée) ; Jakob Stiefel GmbH (en liquidation, à rattacher éventuellement à Jakob Stiefel Technik AG) ; J.P. Müller AG à vérifier. Total depuis le 13/11 : 11 fiches concernées. Règle générale toujours à décider.
- Toujours en attente : écoles Minerva et EFB, centre-laser-victor-hugo, `noindex` + canonical sur les redirections, redirection comconsulting.ch.

## 2026-11-22

**Contrôles**
- https://swissknowhow.ch/, /sitemap.xml, /robots.txt : 200. Sitemap : 2019 URL ; 20 URL tirées au hasard : 20 × 200.
- `node tools/build.mjs` + `check_site.py` : 2059 pages, 0 lien cassé, 0 valeur vide. `git status` : seul `security.txt` (date), remis. Pas de nouveau commit ni de changement de consignes depuis hier.
- Audit SEO : inchangé (titres > 70 car. 361, titres en double 4, descriptions en double 1, descriptions < 70 car. 24).
- Images : 23 666 balises `<img>` sans `width`/`height` (risque de décalage de mise en page, Core Web Vitals). **Non corrigé en autonomie** : plusieurs règles CSS imposent un `aspect-ratio` sans hauteur (`.article-img`), qu'un attribut `height` écraserait ; l'ajout demande une passe CSS et une vérification visuelle (proposition ci-dessous).
- comconsulting.ch : toujours la page « en construction » d'OVH.

**Correction faite (tools/build.mjs)**
- `og:type` = `article` sur les 1184 pages d'articles (au lieu de `website`), pour les aperçus sur les réseaux sociaux et messageries. Nouveau paramètre `ogType` de `layout()`, `website` par défaut. Diff : 1184 fichiers, exactement 1 ligne changée chacun.

**Rotation sites d'entreprises** (654 liens ; 30 fiches de `la-manufacture-des-franches-montagnes` à `medacta-international`)
- En panne (domaine inexistant) :
  - la-manufacture-des-franches-montagnes (Montfaucon) : www.mfmsa.ch. Zefix : « La Manufacture des Franches-Montagnes S.A. en liquidation », CHE-113.087.040, **radiée le 2019-09-05**.
  - lernpaedagogisches-zentrum (Zürich) : www.lpz-zh.ch. Zefix : « Lernpädagogisches Zentrum AG in Liquidation », CHE-113.290.546, **radiée le 2020-04-09**.
  - le-futur-du-cadran (annonceur, sans ville) : www.le-futur-du-cadran.ch. Zefix : aucune entrée trouvée.
- Non vérifiables (DNS résolu ; délai, TLS/proxy ou 503) : made-in-art, lhc-lausanne-hospitality-consulting, luzi, mecanor, laboroute, ligues-de-sante-du-canton-de-fribourg, meco, manufactures-d-outils-dumont (503).
- OK (200) : les 19 autres.
- Reprise au prochain passage : première fiche après `medacta-international`.

**Actions humaines requises**
- Deux sociétés radiées de plus (Manufacture des Franches-Montagnes, LPZ) + « Le futur du cadran » introuvable : 14 fiches concernées depuis le 13/11. Règle générale toujours à décider.
- Proposition à valider : ajouter `width`/`height` aux images (avec `height: auto` en CSS là où aucune hauteur n'est imposée), avec contrôle visuel des pages types avant mise en ligne.
- Toujours en attente : liens Inselspital HNO, OsiriX, EHC, IFFP, HIV Biel-Seeland, UNIL/UNIGE/vd.ch ; écoles Minerva et EFB ; centre-laser-victor-hugo ; `noindex` + canonical sur les redirections ; redirection comconsulting.ch.

## 2026-11-23

**Contrôles**
- https://swissknowhow.ch/, /sitemap.xml, /robots.txt : 200. Sitemap : 2019 URL ; 20 URL tirées au hasard : 20 × 200.
- `node tools/build.mjs` + `check_site.py` : 2059 pages, 0 lien cassé, 0 valeur vide. `git status` : seul `security.txt` (date), remis. Pas de nouveau commit ni de changement de consignes depuis hier.
- Audit SEO : titres > 70 car. 361, descriptions en double 1, descriptions < 70 car. 24, **titres en double 4**.
- comconsulting.ch : toujours la page « en construction » d'OVH.

**Correction faite (tools/build.mjs)**
- Deuxième passe dans la désambiguïsation des titres d'articles : quand deux pages gardent le même titre après ajout de l'édition (même série, même année), on ajoute la personne interviewée si elle diffère, sinon l'intitulé de l'édition régionale. Résultat :
  - « Énergies nouvelles Vaud – Patrick Chiché » / « – Michel Herzen » ; « Zürcher Handelskammer (ZHK) – Direktion – Beat Zimmermann » / « – Regine Sauter » ;
  - « Stadt Solothurn – … (Fribourg, Berne-Bienne et Tessin, mai 2015) » / « (Genève et La Côte, janvier 2015) » ; idem pour l'interview Kurt Fluri 2014 (Suisse alémanique / Valais et Neuchâtel).
- Titres en double : 4 → 0 ; titres > 70 car. inchangés (361). 8 articles régénérés, seules `<title>` et `og:title` changent.

**Rotation sites d'entreprises** (654 liens ; 30 fiches de `medeco-ch` à `neuenschwander-composants-horlogers`)
- En panne (domaine inexistant) :
  - nat-new-ambrosetti-technologies (Barbengo) : www.newambrosetti-tech.com. Zefix : « NEW AMBROSETTI TECHNOLOGIES SA in liquidazione », Lugano, CHE-105.203.858, **radiée le 2014-11-28**.
  - my-private-care (Genève) : www.myprivatecare.ch. Zefix : « My Private Care SARL », Carouge, CHE-115.815.833, **active** ; site à retrouver.
  - minnovarc (La Chaux-de-Fonds) : www.minnovarc.eu. Zefix : aucune entrée (projet franco-suisse, probablement sans entité au registre).
- Non vérifiables (DNS résolu ; erreur TLS/proxy ou 406) : medileg, merusa, monnier, metafil-lagirolle, mps-micro-precision-systems, meyrincentre (406).
- OK (200) : les 21 autres.
- Reprise au prochain passage : première fiche après `neuenschwander-composants-horlogers`.

**Actions humaines requises**
- NAT New Ambrosetti radiée (2014) ; My Private Care active, nouveau site à trouver ; Minnovarc (projet) probablement terminé. 17 fiches concernées depuis le 13/11.
- Toujours en attente : règle pour les sociétés radiées ; liens Inselspital HNO, OsiriX, EHC, IFFP, HIV Biel-Seeland, UNIL/UNIGE/vd.ch ; écoles Minerva et EFB ; centre-laser-victor-hugo ; width/height des images ; `noindex` + canonical sur les redirections ; redirection comconsulting.ch.

## 2026-11-24

**Contrôles**
- https://swissknowhow.ch/, /sitemap.xml, /robots.txt : 200. Sitemap : 2019 URL ; 20 URL tirées au hasard : 20 × 200.
- `node tools/build.mjs` + `check_site.py` : 2059 pages, 0 lien cassé, 0 valeur vide. `git status` : seul `security.txt` (date), remis. Pas de nouveau commit ni de changement de consignes depuis hier.
- Audit SEO : titres en double 0, titres > 70 car. 361, descriptions < 70 car. 24, **descriptions en double 1**.
- comconsulting.ch : toujours la page « en construction » d'OVH.

**Correction faite (tools/build.mjs)**
- `articleDescription` : quand deux articles de même série et même année partagent le même extrait imprimé (même texte dans deux éditions régionales), l'édition régionale est nommée en tête au lieu de la série. Ex. « Union des villes suisses : Valais et Neuchâtel, 2014 : Interview mit Nationalrat Kurt Fluri… ». Descriptions en double : 1 → 0. 2 articles régénérés, seules description / og:description changent. Plus aucun titre ni description en double sur le site.

**Rotation sites d'entreprises** (654 liens ; 30 fiches de `ngl-cleaning-technology` à `polirapid-swiss`)
- En panne :
  - placor (Marin-Epagnier) : www.placor.ch → domaine inexistant. Zefix : « Placor SA », Laténa, CHE-102.281.106, **active** (Laténa = commune issue de la fusion incluant Marin-Epagnier) ; site à retrouver.
- Non vérifiables : pesa (erreur TLS du proxy), orion-protection-juridique (400), osc-organizzazione-sociopsichiatrica-cantonale (403, ti.ch), polirapid-swiss (403).
- OK (200) : les 25 autres.
- Reprise au prochain passage : première fiche après `polirapid-swiss`.

**Actions humaines requises**
- placor : société active, trouver son site actuel.
- Toujours en attente : règle pour les sociétés radiées (17 fiches) ; liens Inselspital HNO, OsiriX, EHC, IFFP, HIV Biel-Seeland, UNIL/UNIGE/vd.ch ; écoles Minerva et EFB ; My Private Care ; centre-laser-victor-hugo ; width/height des images ; `noindex` + canonical sur les redirections ; redirection comconsulting.ch.

### 2026-11-24 (suite, à la demande de l'éditeur)

**Registre du commerce (Zefix, détail des publications FOSC) pour les fiches dont le site a disparu**

| Fiche | Statut au registre | Détail |
|---|---|---|
| placor | **Active** (Placor SA, Laténa, CHE-102.281.106) | Pas de liquidation. Dernière publication 13.02.2025 : seul changement de commune (fusion La Tène → Laténa). Site à retrouver. |
| itpc | Radiée 04.02.2022 – **fusion** | Absorbée par SoftwareOne AG, Stans (CHE-107.401.257, active). |
| hestia-constructions | Radiée 29.06.2022 – **fusion** | Reprise par Swissroc Construction SA, Plan-les-Ouates (CHE-371.855.790, active). |
| hastag-zuerich | Radiée 20.06.2012 – **reprise** | Reprise par JURA Materials Kies & Beton AG (CHE-106.473.886, active) ; le site redirige d'ailleurs vers Jura Materials. |
| ecole-minerva | **Active** – **rachetée** | Parts cédées à Cita Holding SA, Lausanne (CHE-272.856.188), FOSC 26.08.2025 ; nouveau gérant. Site à retrouver. |
| darwin-airline | **En liquidation** (Lugano) | Toujours « in liquidazione », pas encore radiée. |
| gems-world-academy-etoy | **Faillite** 14.12.2023 | Dissoute par le tribunal (art. 731b CO) puis déclarée en faillite. |
| jakob-stiefel | **En liquidation** (Wetzikon) | Une société distincte, Jakob Stiefel Technik AG (CHE-103.649.203), est active à Wetzikon ; aucune reprise inscrite entre les deux. |
| eichenberger-futuretech | Radiée 19.12.2019 – liquidation | Liquidation terminée, aucune reprise. |
| guillod-gunther | Radiée 09.05.2022 – liquidation | Dissoute par l'AG du 02.12.2020. |
| imh | Radiée 13.05.2025 – liquidation | Dissoute par l'AG du 25.08.2021. |
| la-manufacture-des-franches-montagnes | Radiée 05.09.2019 – liquidation | Dissolution décidée le 23.05.2018. |
| lernpaedagogisches-zentrum | Radiée 09.04.2020 – liquidation | |
| gs-time | Radiée 30.04.2024 – liquidation | |
| nat-new-ambrosetti-technologies | Radiée 28.11.2014 – liquidation | |
| bp-conseils | Radiée 01.03.2024 – cessation d'activité | Entreprise individuelle. |
| ecole-francaise-de-berne | Association radiée 12.12.2013 | L'école peut être exploitée par une autre entité : non trouvée au registre. |
| my-private-care | **Active** (Carouge) | Site à retrouver. |
| bcp-tourbillons | **Active** (La Chaux-de-Fonds) | Site à retrouver. |
| jp-muller, le-futur-du-cadran, minnovarc, centre-laser-victor-hugo | Introuvables au registre | Aucune entité correspondante (projet, annonceur ou entité étrangère probable). |

**Images : dimensions déclarées (tools/build.mjs + docs/assets/css/style.css)**
- Constat : poids correct (1 840 WebP, 130 Mo, max 262 Ko, ≤ 1 600 px) ; en revanche aucune des 23 666 balises `<img>` ne déclarait `width`/`height`, d'où des décalages de mise en page au chargement (indicateur CLS des Core Web Vitals).
- Correction : `width`/`height` réels ajoutés à toutes les images (helper `dims()` sur les 7 gabarits), plus une règle CSS de priorité nulle `:where(img[width][height]) { height: auto; }` pour que les règles existantes gardent la main.
- Vérifications : 3 821 images contrôlées, dimensions déclarées = dimensions réelles (0 écart) ; captures avant/après de 11 pages types en bureau (1366 px) et mobile (390 px) : hauteurs de page identiques partout ; les seules zones différentes sont des images pas encore chargées au moment de la capture (dans un sens comme dans l'autre), pas des changements de mise en page.

**Placor (complément 24.11, information de l'éditeur)** : site disparu et numéro de téléphone attribué à une autre personne. La société reste inscrite comme active au registre (dernière publication 02.2025, changement de commune uniquement), mais elle n'est plus joignable par ses coordonnées publiées : activité probablement arrêtée, sans radiation. Parution unique : Sous-traitance horlogère 2016, p. 105 (article commun avec Kyburz & Cie SA). Aucune trace d'un successeur trouvée.

## 2026-11-25

**Contrôles**
- https://swissknowhow.ch/, /sitemap.xml, /robots.txt : 200. Sitemap : 2019 URL ; 20 URL tirées au hasard : 20 × 200.
- `node tools/build.mjs` + `check_site.py` : 2059 pages, 0 lien cassé, 0 valeur vide. `git status` : seul `security.txt` (date), remis. Pas de nouveau commit ni de changement de consignes depuis hier.
- En ligne : mention Placor publiée ; attributs width/height des images présents en production.
- Audit SEO : 0 titre ni description en double ; titres > 70 car. 361 ; descriptions < 70 car. 24. Aucun lien sans texte accessible.
- comconsulting.ch : toujours la page « en construction » d'OVH.

**Problème relevé**
- /recherche/ porte un meta `noindex` mais était aussi bloquée par `Disallow: /recherche/` dans robots.txt. Google ne peut alors pas lire le noindex (signalé dans la Search Console : « Bloquée par le fichier robots.txt : 1 »).

**Correction faite (tools/build.mjs)**
- Ligne `Disallow: /recherche/` retirée de robots.txt : la page reste exclue de l'index par son meta noindex, que Google pourra désormais lire. Vérifié : /recherche/ n'est pas dans le sitemap, aucun lien interne avec paramètres de recherche (pas de risque d'URL en série). Fichiers modifiés : robots.txt uniquement.

**Rotation sites d'entreprises** (653 liens ; 30 fiches de `polissages-gautier` à `reymond-freres`)
- En panne :
  - poyry-schweiz (Zürich) : www.poyry.ch → 404. Zefix : Pöyry Schweiz AG **renommée** AFRY Schweiz AG, Zürich, CHE-108.100.605, **active** (rachat de Pöyry par le groupe AFRY) ; nouveau site probable afry.com (répond 200).
  - queloz (Saignelégier) : www.quelozsa.ch → domaine inexistant. Zefix : aucune « Queloz SA » à Saignelégier (seules des entreprises individuelles Queloz, dont une menuiserie active) ; statut inconnu.
  - posalux : www.posalux.com/site/fr → 404, mais www.posalux.com répond 200 (page déplacée).
  - prefecture-biel-bienne : www.jgk.be.ch → domaine inexistant (réorganisation des domaines du canton de Berne). Administration publique.
  - prefecture-de-nyon : page vd.ch → 404 (5e lien vd.ch cassé).
- Non vérifiables : procolor (erreur TLS), promotion-bracelets (délai), pwc (403), regio-energie-solothurn (503).
- OK (200) : les 21 autres.
- Reprise au prochain passage : première fiche après `reymond-freres`.

**Actions humaines requises**
- Pöyry → AFRY Schweiz AG (renommage) : mettre à jour le lien (et éventuellement la mention « aujourd'hui AFRY Schweiz AG »).
- Posalux : remplacer par https://www.posalux.com/ ; Préfecture de Biel/Bienne et de Nyon : nouvelles pages officielles à trouver.
- Queloz SA : vérifier par téléphone.
- Toujours en attente : mentions pour les sociétés radiées, en liquidation ou rachetées (tableau du 24.11) ; liens Inselspital HNO, OsiriX, EHC, IFFP, HIV Biel-Seeland, UNIL/UNIGE/vd.ch ; `noindex` + canonical sur les redirections ; redirection comconsulting.ch.

## 2026-11-26

**Contrôles**
- https://swissknowhow.ch/, /sitemap.xml, /robots.txt : 200 (robots.txt sans Disallow, en ligne). Sitemap : 2019 URL ; 20 URL tirées au hasard : 20 × 200.
- `node tools/build.mjs` + `check_site.py` : 2059 pages, 0 lien cassé, 0 valeur vide. `git status` : seul `security.txt` (date), remis. Pas de nouveau commit ni de changement de consignes depuis hier.
- Audit SEO : inchangé (0 doublon, titres > 70 car. 361, descriptions < 70 car. 24).
- Poids des pages de liste : /articles/ 1,4 Mo de HTML (1 128 images), /entreprises/ 850 Ko, pages de thèmes ~900 Ko ; images en chargement différé, donc acceptable. À surveiller ; une pagination serait un chantier à part.
- comconsulting.ch : toujours la page « en construction » d'OVH.

**Problème relevé**
- L'image principale, visible dès l'ouverture (élément LCP des Core Web Vitals), était en `loading="lazy"` : image de tête des fiches entreprises (722), image de tête paysage des articles, couverture des pages magazine (31). Le chargement différé retarde justement l'affichage de cet élément.

**Correction faite (tools/build.mjs)**
- Paramètre `eager` du helper `img()` : l'image principale est chargée immédiatement avec `fetchpriority="high"` (fiches : `detail-img` ; articles : en-tête paysage ; magazines : grande couverture) ; `fetchpriority="high"` ajouté aussi à l'image des en-têtes portrait d'articles (déjà non différée). Toutes les autres images restent différées. Vérifié : au plus une image en priorité haute par page (1 130 articles, 722 fiches, 31 magazines, 11 thèmes). 1 883 pages régénérées, seuls les attributs de chargement changent.

**Rotation sites d'entreprises** (653 liens ; 30 fiches de `rgr-robert-grandpierre-rapp` à `seic`)
- En panne (domaine inexistant) :
  - rofin-lasag (Belp) : www.rofin-lasag.ch. Zefix : **renommée** COHERENT Switzerland AG, Belp, CHE-108.144.560, **active** (anciens noms : Lasag AG, ROFIN-LASAG AG).
  - roubaty (Rossens) : www.roubatysa.ch. Zefix : « S. Roubaty S.A. en liquidation », Gibloux, CHE-106.528.010, **en liquidation** (dissolution décidée par l'AG du 16.12.2025).
  - s-m-architectes (Le Lignon) : www.sm-ge.ch. Zefix : « S + M Architectes SA, Vernier, en liquidation », CHE-106.627.416, **radiée d'office le 25.03.2026 après faillite** (clôture de la faillite le 10.03.2026).
- Non vérifiables : rudolf-brugger, safed-suisse, schmidt-technology (erreur TLS du proxy), ryf (403), sbb-infrastruktur-region-mitte (403).
- OK (200) : les 22 autres.
- Reprise au prochain passage : première fiche après `seic`.

**Actions humaines requises**
- Rofin-Lasag → COHERENT Switzerland AG (renommage) : mettre à jour le lien.
- S. Roubaty (liquidation) et S+M Architectes (faillite, radiée) : à ajouter au tableau des mentions du 24.11.
- Toujours en attente : mentions sociétés radiées / en liquidation / rachetées ; liens AFRY, Posalux, préfectures, Inselspital HNO, OsiriX, EHC, IFFP, HIV Biel-Seeland, UNIL/UNIGE/vd.ch ; `noindex` + canonical sur les redirections ; redirection comconsulting.ch.

## 2026-11-27

**Contrôles**
- https://swissknowhow.ch/, /sitemap.xml, /robots.txt : 200. Sitemap : 2019 URL ; 20 URL tirées au hasard : 20 × 200.
- `node tools/build.mjs` + `check_site.py` : 2059 pages, 0 lien cassé, 0 valeur vide. `git status` : seul `security.txt` (date), remis. Pas de nouveau commit ni de changement de consignes depuis hier.
- Audit SEO : inchangé (0 doublon, titres > 70 car. 361, descriptions < 70 car. 24).
- comconsulting.ch : toujours la page « en construction » d'OVH.

**Problème relevé**
- 137 pages sans `og:image` (aucun aperçu visuel quand on les partage sur LinkedIn, WhatsApp, etc.) : 64 fiches entreprises et 54 articles sans photo, 11 pages de thèmes, les pages de liste, contact, mentions légales, 404.

**Correction faite (tools/build.mjs)**
- Image d'aperçu de repli, toujours une vraie image imprimée (aucune image IA) : pages de thème → photo du thème (data/theme_photos.json) ; article sans photo → couverture de son magazine ; fiche sans photo → couverture du magazine où l'entreprise est parue ; autres pages → couverture du magazine le plus récent. Vérifié : 2 021 pages sur 2 021 ont un `og:image`, chaque fichier existe. 137 pages régénérées, seules les lignes `og:image` / `twitter:card` changent.

**Rotation sites d'entreprises** (653 liens ; 30 fiches de `sennwald-architectes` à `stadt-winterthur`)
- En panne :
  - sipal-vaud : page vd.ch → 404 (6e lien vd.ch cassé ; site vd.ch en ligne). Administration, pas de recherche Zefix.
- Non vérifiables (DNS résolu ; erreur TLS du proxy ou 500) : similor, stadt-aarau, stadt-baden-standortmarketing, sicli-switzerland (utcfireandsecurity.com, marque probablement reprise : à vérifier), soleol (500).
- OK (200) : les 24 autres.
- Reprise au prochain passage : première fiche après `stadt-winterthur`.

**Actions humaines requises**
- Liens vd.ch : désormais 6 fiches concernées (DECS, DGMR, Affaires extérieures, Préfecture de Nyon, SIPAL, …) : une passe groupée sur les fiches « Canton de Vaud » reste la plus efficace.
- Toujours en attente : mentions sociétés radiées / en liquidation / rachetées (tableau du 24.11 + Roubaty, S+M Architectes) ; liens AFRY, COHERENT, Posalux, préfectures, Inselspital HNO, OsiriX, EHC, IFFP, HIV Biel-Seeland, UNIL/UNIGE ; `noindex` + canonical sur les redirections ; redirection comconsulting.ch.

## 2026-11-28

**Contrôles**
- https://swissknowhow.ch/, /sitemap.xml, /robots.txt : 200. Sitemap : 2019 URL ; 20 URL tirées au hasard : 20 × 200.
- `node tools/build.mjs` + `check_site.py` : 2059 pages, 0 lien cassé, 0 valeur vide. `git status` : seul `security.txt` (date), remis. Pas de nouveau commit ni de changement de consignes depuis hier.
- Audit SEO : inchangé (0 doublon, titres > 70 car. 361, descriptions < 70 car. 24).
- comconsulting.ch : toujours la page « en construction » d'OVH.

**Problème relevé**
- Les 11 pages de thèmes (pages carrefour, les mieux placées pour des recherches génériques du type « sous-traitance horlogère suisse ») avaient pour `<title>` le seul libellé du thème, ex. « Horlogerie & microtechnique · Swiss Knowhow ».

**Correction faite (tools/build.mjs)**
- `<title>` des pages de thèmes : « {thème} en Suisse – annuaire et articles », ou « {thème} en Suisse » si la forme longue dépasse 70 caractères (Collectivités & institutions publiques). Ex. « Horlogerie & microtechnique en Suisse – annuaire et articles ». Le titre h1 affiché sur la page et le fil d'Ariane ne changent pas. 11 pages régénérées, seules `<title>` / `og:title` changent ; aucun titre > 70 car. ajouté.

**Rotation sites d'entreprises** (653 liens ; 30 fiches de `stadt-zuerich-praesidialdepartement` à `tech-insta`)
- En panne :
  - stadtentwicklung-winterthur : stadtentwicklung.winterthur.ch → domaine inexistant ; stadt.winterthur.ch répond 200 (service intégré au site de la Ville). Administration, pas de recherche Zefix.
- Non vérifiables : swiss-stem-cell-bank (erreur TLS du proxy), tavadec (403), swisscreativelab (525, erreur du serveur).
- OK (200) : les 26 autres.
- Reprise au prochain passage : première fiche après `tech-insta`.

**Actions humaines requises**
- Stadtentwicklung Winterthur : nouvelle page à trouver sur stadt.winterthur.ch.
- Toujours en attente : mentions sociétés radiées / en liquidation / rachetées (tableau du 24.11 + Roubaty, S+M Architectes) ; liens AFRY, COHERENT, Posalux, préfectures, Inselspital HNO, OsiriX, EHC, IFFP, HIV Biel-Seeland, UNIL/UNIGE, vd.ch (6) ; `noindex` + canonical sur les redirections ; redirection comconsulting.ch.

## 2026-11-29

**Contrôles**
- https://swissknowhow.ch/, /sitemap.xml, /robots.txt : 200. Sitemap : 2019 URL ; 20 URL tirées au hasard : 20 × 200.
- `node tools/build.mjs` + `check_site.py` : 2059 pages, 0 lien cassé, 0 valeur vide. `git status` : seul `security.txt` (date), remis. Pas de nouveau commit ni de changement de consignes depuis hier.
- Audit SEO : inchangé (0 doublon, titres > 70 car. 361, descriptions < 70 car. 24).
- comconsulting.ch : toujours la page « en construction » d'OVH.

**Correction faite (tools/build.mjs)**
- `<title>` des trois pages de liste principales, jusqu'ici génériques : « Annuaire des entreprises » → « Annuaire des entreprises suisses » ; « Articles & interviews » → « Articles & interviews sur les entreprises suisses » ; « Magazines PDF » → « Magazines à télécharger en PDF ». Les h1 affichés ne changent pas. 3 pages régénérées, seules `<title>` / `og:title` changent.

**Rotation sites d'entreprises** (653 liens ; 30 fiches de `technical-watchmaker-show` à `turbomach`)
- En panne :
  - turbomach (Riazzino) : www.turbomach.com → domaine inexistant. Zefix : Turbomach SA **renommée** Solar Turbines Switzerland Sagl, Locarno, CHE-103.219.593, **active** (anciens noms : Tuma Turbomach SA, Turbomach SA).
- Non vérifiables : timcal, tornier (erreur TLS du proxy), tiefbauamt-stadt-bern (redirection 301 puis délai ; bern.ch refuse les requêtes HEAD), transn (403).
- OK (200) : les 25 autres.
- Reprise au prochain passage : première fiche après `turbomach`.

**Actions humaines requises**
- Turbomach → Solar Turbines Switzerland Sagl (renommage) : mettre à jour le lien et éventuellement la mention.
- Toujours en attente : mentions sociétés radiées / en liquidation / rachetées (tableau du 24.11 + Roubaty, S+M Architectes) ; liens AFRY, COHERENT, Posalux, Stadtentwicklung Winterthur, préfectures, Inselspital HNO, OsiriX, EHC, IFFP, HIV Biel-Seeland, UNIL/UNIGE, vd.ch (6) ; `noindex` + canonical sur les redirections ; redirection comconsulting.ch.

## 2026-11-30

**Contrôles**
- https://swissknowhow.ch/, /sitemap.xml, /robots.txt : 200. Sitemap : 2019 URL ; 20 URL tirées au hasard : 20 × 200.
- `node tools/build.mjs` + `check_site.py` : 2059 pages, 0 lien cassé, 0 valeur vide. `git status` : seul `security.txt` (date), remis. Pas de nouveau commit ni de changement de consignes depuis hier.
- Audit SEO : inchangé (0 doublon, titres > 70 car. 361, descriptions < 70 car. 24).
- Contrôles techniques supplémentaires, tous corrects : une URL inexistante renvoie un vrai 404 ; http → https, www → sans www et URL sans barre finale → avec barre finale en 301 ; `<html lang="fr">` partout, et les 237 articles en allemand ou en italien déclarent leur langue sur le bloc de texte.
- comconsulting.ch : toujours la page « en construction » d'OVH.

**Correction faite**
- Aucune. Les points restants ne sont pas améliorables en autonomie : les 361 titres longs sont de vrais titres d'articles (les couper retirerait des mots-clés sans gain) ; les 24 descriptions courtes viennent de textes imprimés très brefs (annonces) ou de noms courts, qu'il est interdit d'allonger par réécriture. Seul le journal est commité, conformément aux consignes.

**Rotation sites d'entreprises** (653 liens ; 30 fiches de `ufficio-sviluppo-economico-ticino` à `volkswirtschaftsdirektion-kanton-bern`)
- En panne :
  - veltigroup (Lausanne) : www.veltigroup.com → domaine inexistant. Zefix : Veltigroup SA (CHE-237.221.594) et Veltigroup Consulting SA, **radiées le 06.06.2016 après reprise par Swisscom (Schweiz) AG** (CHE-101.654.423, active).
  - volkswirtschaftsdirektion-kanton-bern : www.vol.be.ch → domaine inexistant (la direction est devenue la WEU, Wirtschafts-, Energie- und Umweltdirektion, fait connu non vérifié ici). Administration, pas de recherche Zefix.
- Non vérifiables : universite-de-geneve-faculte-de-medecine, vigier-beton-seeland-jura (erreur TLS du proxy), ufficio-sviluppo-economico-ticino et unitec (403), ugo-bassi (503).
- OK (200) : les 23 autres.
- Reprise au prochain passage : première fiche après `volkswirtschaftsdirektion-kanton-bern`.

**Actions humaines requises**
- Veltigroup : reprise par Swisscom en 2016, à ajouter au tableau des mentions (« aujourd'hui : Swisscom »).
- Volkswirtschaftsdirektion Bern : nouveau lien à trouver (site du canton de Berne).
- Toujours en attente : mentions sociétés radiées / en liquidation / rachetées ; liens Turbomach (Solar Turbines), AFRY, COHERENT, Posalux, Stadtentwicklung Winterthur, préfectures, Inselspital HNO, OsiriX, EHC, IFFP, HIV Biel-Seeland, UNIL/UNIGE, vd.ch (6) ; `noindex` + canonical sur les redirections ; redirection comconsulting.ch.
- Point du 3 décembre (rappel dans l'agenda) : relever le nombre de pages indexées dans la Search Console, filtré sur sitemap.xml.

## 2026-12-01

**Contrôles**
- https://swissknowhow.ch/, /sitemap.xml, /robots.txt : 200. Sitemap : 2019 URL ; 20 URL tirées au hasard : 20 × 200.
- `node tools/build.mjs` + `check_site.py` : 2059 pages, 0 lien cassé, 0 valeur vide. `git status` : seul `security.txt` (date), remis. Pas de nouveau commit ni de changement de consignes depuis hier.
- Audit SEO : inchangé (0 doublon, titres > 70 car. 361, descriptions < 70 car. 24).
- comconsulting.ch : toujours la page « en construction » d'OVH.

**Correction faite**
- Aucune (même constat qu'hier : les points restants relèvent du contenu imprimé, hors autonomie). Seul le journal est commité.

**Rotation sites d'entreprises** (653 liens ; 24 dernières fiches, de `volkswirtschaftsdirektion-kanton-zurich` à `zurich-assurances-agence-fribourg`) — **fin du premier tour complet**
- En panne :
  - wag-watches-art-gallery (Genève) : www.wag-geneva.org → domaine inexistant. Zefix : aucune entité « Watches Art Gallery » (structure probablement non inscrite ou sous un autre nom).
  - wonderware (Morges) : www.wonderware.fr/de → 404 (www.wonderware.fr aussi). Zefix : aucune « Wonderware SA » ; la marque Wonderware a été reprise par AVEVA (fait connu, non vérifié ici).
- Non vérifiables : volkswirtschaftsdirektion-kanton-zurich (vd.zh.ch, erreur TLS du proxy), wvo-oberaargau (erreur TLS).
- OK (200) : les 20 autres.
- Prochain passage : reprise au début de la liste (`2b8`), deuxième tour.

**Bilan du premier tour (13.11 → 01.12, 653 liens)**
- Environ 45 liens en panne réelle (404/410 ou domaine inexistant), dont :
  - sociétés radiées ou en liquidation/faillite : ~20 (voir tableau du 24.11, + Roubaty, S+M Architectes, Veltigroup) ;
  - sociétés renommées ou reprises, toujours actives : ITPC→SoftwareOne, Hestia→Swissroc, HASTAG→JURA Materials, Pöyry→AFRY, Rofin-Lasag→COHERENT, Turbomach→Solar Turbines, Veltigroup→Swisscom, École Minerva (rachetée) ;
  - sociétés actives au site disparu : Placor (mention posée), My Private Care, BCP Tourbillons ;
  - pages d'institutions publiques déplacées : ~15 (vd.ch ×6, UNIL, UNIGE, Inselspital, IFFP, préfectures, Bern, Winterthur…).
- Environ 15 % des liens « non vérifiables » depuis la session (TLS/403 du proxy) : à contrôler depuis un navigateur.

**Actions humaines requises**
- Valider les mentions pour les sociétés radiées, en liquidation ou reprises (une seule décision suffit pour tout traiter d'un coup).
- Mettre à jour les liens des sociétés renommées et des institutions publiques (liste ci-dessus).
- Jeudi 3 décembre : point Search Console (rappel dans l'agenda).

## 2026-12-02

**Contrôles**
- https://swissknowhow.ch/, /sitemap.xml, /robots.txt : 200. Sitemap : 2019 URL ; 20 URL tirées au hasard : 20 × 200.
- `node tools/build.mjs` + `check_site.py` : 2059 pages, 0 lien cassé, 0 valeur vide. `git status` : seul `security.txt` (date), remis. Pas de nouveau commit ni de changement de consignes depuis hier.
- Audit SEO : inchangé (0 doublon, titres > 70 car. 361, descriptions < 70 car. 24).
- comconsulting.ch : toujours la page « en construction » d'OVH.

**Correction faite**
- Aucune (points restants hors autonomie, cf. 30.11). Seul le journal est commité.

**Rotation sites d'entreprises — 2e tour** (653 liens ; 30 premières fiches, de `2b8` à `amt-fuer-staedtebau-winterthur`)
- En panne :
  - adax : page www.adax.ch/fr/adax.html → 404, mais adax.ch répond 200 (page déplacée ; non vérifiable au 1er tour).
- Constat registre sur un site non vérifiable : alpiq-intec-ticino (Rivera) — Zefix : « Alpiq InTec Ticino SA », Lugano, CHE-105.894.179, **radiée le 06.01.2017 après reprise par Equans Switzerland AG** (CHE-105.839.074, active).
- Non vérifiables (TLS/proxy, 403 ou 502) : a-a-z-emplois, agosi-allgemeine-suisse, amt-fuer-staedtebau-winterthur, 2b8 (403), adhezion (403), aee-suisse (403), altair-consulting (403), alexion-pharma-international (www.alxn.com en 502 ; alexion.com répond 200 : lien à mettre à jour, Alexion fait aujourd'hui partie d'AstraZeneca, fait connu non vérifié ici).
- OK (200) : les 18 autres (dont abarthel et agg-bern, retirés ou corrigés par l'éditeur depuis le 1er tour).
- Reprise au prochain passage : première fiche après `amt-fuer-staedtebau-winterthur`.

**Actions humaines requises**
- Liens à mettre à jour : Adax (https://adax.ch/), Alexion (https://alexion.com/), Alpiq InTec Ticino (reprise par Equans, mention à ajouter).
- Demain 3 décembre : point Search Console (rappel dans l'agenda).
- Toujours en attente : mentions sociétés radiées / en liquidation / reprises ; liens des sociétés renommées et des institutions publiques ; `noindex` + canonical sur les redirections ; redirection comconsulting.ch.

## 2026-12-03

**Contrôles**
- https://swissknowhow.ch/, /sitemap.xml, /robots.txt : 200. Sitemap : 2019 URL ; 20 URL tirées au hasard : 20 × 200.
- `node tools/build.mjs` + `check_site.py` : 2059 pages, 0 lien cassé, 0 valeur vide. `git status` : seul `security.txt` (date), remis. Pas de nouveau commit ni de changement de consignes depuis hier.
- Audit SEO : inchangé (0 doublon, titres > 70 car. 361, descriptions < 70 car. 24).
- comconsulting.ch : toujours la page « en construction » d'OVH.

**Correction faite**
- Aucune (points restants hors autonomie). Seul le journal est commité.

**Rotation sites d'entreprises — 2e tour** (30 fiches de `anastasi-ingegneria` à `ba-consulting`)
- En panne : ba-consulting (www.architectes.ch/baconsulting → 404), déjà signalé le 12.11 (B.A. Consulting SA, Crissier, active selon Zefix ; lien à remplacer).
- Non vérifiables : apex-tool-switzerland, atmos-medical (erreur TLS du proxy), annax-schweiz (403).
- OK (200) : les 26 autres (amélioration par rapport au 1er tour : apiah, aqc, arcam, archi-sa, astuto répondent désormais).
- Reprise au prochain passage : première fiche après `ba-consulting`.

**Actions humaines requises**
- Aujourd'hui : point Search Console prévu (rappel 9 h). Relever le nombre de pages indexées, filtré sur sitemap.xml, et exporter « Explorée, actuellement non indexée » si le chiffre reste bas.
- Toujours en attente : mentions sociétés radiées / en liquidation / reprises ; liens Adax, Alexion, BA Consulting et ceux des sociétés renommées et institutions publiques ; `noindex` + canonical sur les redirections ; redirection comconsulting.ch.

## 2026-12-04

**Contrôles**
- https://swissknowhow.ch/, /sitemap.xml, /robots.txt : 200. Sitemap : 2019 URL ; 20 URL tirées au hasard : 20 × 200.
- `node tools/build.mjs` + `check_site.py` : 2059 pages, 0 lien cassé, 0 valeur vide. `git status` : seul `security.txt` (date), remis. Pas de nouveau commit ni de changement de consignes depuis hier.
- Audit SEO : inchangé (0 doublon, titres > 70 car. 361, descriptions < 70 car. 24).
- comconsulting.ch : toujours la page « en construction » d'OVH.

**Correction faite**
- Aucune (points restants hors autonomie). Seul le journal est commité.

**Rotation sites d'entreprises — 2e tour** (30 fiches de `balmelli` à `bovard`)
- En panne : bcp-tourbillons (www.bcpsa.ch, domaine inexistant), déjà signalé le 12.11 ; société active au registre, site à retrouver.
- Non vérifiables : bates, bernasconi-e-forrer, bbp, bm-entreprise-du-batiment (TLS/proxy), baselworld et bergauer (403).
- OK (200) : les 23 autres.
- Reprise au prochain passage : première fiche après `bovard`.

**Actions humaines requises**
- Point Search Console du 3.12 : chiffres pas encore transmis (nombre de pages indexées filtré sur sitemap.xml).
- Toujours en attente : mentions sociétés radiées / en liquidation / reprises ; liens BCP Tourbillons, Adax, Alexion, BA Consulting et ceux des sociétés renommées et institutions publiques ; `noindex` + canonical sur les redirections ; redirection comconsulting.ch.

## 2026-12-05

**Contrôles**
- https://swissknowhow.ch/, /sitemap.xml, /robots.txt : 200. Sitemap : 2019 URL ; 20 URL tirées au hasard : 20 × 200.
- `node tools/build.mjs` + `check_site.py` : 2059 pages, 0 lien cassé, 0 valeur vide. `git status` : seul `security.txt` (date), remis. Pas de nouveau commit ni de changement de consignes depuis hier.
- Audit SEO : inchangé (0 doublon, titres > 70 car. 361, descriptions < 70 car. 24).
- comconsulting.ch : toujours la page « en construction » d'OVH.

**Correction faite**
- Aucune (points restants hors autonomie). Seul le journal est commité.

**Rotation sites d'entreprises — 2e tour** (30 fiches de `bp-conseils` à `cff-infrastructure-region-sud`)
- En panne, tous déjà signalés au 1er tour (13.11) et toujours non corrigés : bp-conseils (radiée 2024), centre-laser-victor-hugo, canton-de-vaud-affaires-exterieures, ceff-industrie, cett-heig-vd.
- Non vérifiables : bryek-horlogerie, casabat, brain-and-behaviour-laboratory, brasport (TLS/proxy), celio-costruzioni (500), cff-infrastructure-region-sud (403).
- OK (200) : les 19 autres.
- Reprise au prochain passage : première fiche après `cff-infrastructure-region-sud`.

**Actions humaines requises**
- Le 2e tour ne fait que retrouver les liens déjà signalés : aucune correction de fiche n'a été faite depuis le 24.11. Tant que la règle pour les sociétés radiées/reprises et la mise à jour des liens ne sont pas décidées, la rotation n'apporte plus d'information nouvelle. Proposition : passer la rotation à 30 sites **par semaine** au lieu de par jour, ou la suspendre jusqu'à décision.
- Point Search Console du 3.12 : chiffres toujours attendus.

## 2026-12-06

**Contrôles**
- https://swissknowhow.ch/, /sitemap.xml, /robots.txt : 200. Sitemap : 2019 URL ; 20 URL tirées au hasard : 20 × 200.
- `node tools/build.mjs` + `check_site.py` : 2059 pages, 0 lien cassé, 0 valeur vide. `git status` : seul `security.txt` (date), remis. Pas de nouveau commit ni de changement de consignes depuis hier.
- Audit SEO : inchangé (0 doublon, titres > 70 car. 361, descriptions < 70 car. 24).
- comconsulting.ch : toujours la page « en construction » d'OVH.

**Correction faite**
- Aucune (points restants hors autonomie). Seul le journal est commité.

**Rotation sites d'entreprises — 2e tour** (30 fiches de `cff-leman-2030` à `concept-cnc-design`)
- En panne : aucune.
- Non vérifiables : cifom, citroen-suisse-geneve (erreur TLS du proxy), cff-leman-2030 (403, sbb.ch).
- OK (200) : les 27 autres (dont cinelec, engie et la plupart des sites non vérifiables au 1er tour).
- Reprise au prochain passage : première fiche après `concept-cnc-design`.

**Actions humaines requises**
- Inchangées (cf. 05.12) : décision sur les mentions des sociétés radiées / reprises, mise à jour des liens signalés, chiffres Search Console du 3.12, éventuelle réduction de la rotation à 30 sites par semaine (à inscrire dans seo/AGENT.md si validée).

## 2026-12-07

**Contrôles**
- https://swissknowhow.ch/, /sitemap.xml, /robots.txt : 200. Sitemap : 2019 URL ; 20 URL tirées au hasard : 19 × 200, 1 × 503 ; contre-vérification sur 60 autres URL : 60 × 200 → 503 passager de GitHub Pages, pas de problème durable.
- `node tools/build.mjs` + `check_site.py` : 2059 pages, 0 lien cassé, 0 valeur vide. `git status` : seul `security.txt` (date), remis. Pas de nouveau commit ni de changement de consignes depuis hier.
- Audit SEO : inchangé (0 doublon, titres > 70 car. 361, descriptions < 70 car. 24).
- comconsulting.ch : toujours la page « en construction » d'OVH.

**Correction faite**
- Aucune (points restants hors autonomie). Seul le journal est commité.

**Rotation sites d'entreprises — 2e tour** (30 fiches de `concepto-watch-factory` à `departement-chemie-universitat-basel`)
- En panne : aucune nouvelle (darwin-airline : 406, société en liquidation, déjà signalée).
- Non vérifiables (erreur TLS/proxy, comme au 1er tour) : cronal, d-tec-dubois, cyberis, cornu-cie, corum, ctm-centre-de-technologies-microtechniques, demhosa. Ces 7 sites échouent depuis la session aux deux tours : à contrôler une fois depuis un navigateur.
- OK (200) : les 22 autres.
- Reprise au prochain passage : première fiche après `departement-chemie-universitat-basel`.

**Actions humaines requises**
- Inchangées (cf. 05.12).

## 2026-12-08

**Contrôles**
- https://swissknowhow.ch/, /sitemap.xml, /robots.txt : 200. Sitemap : 2019 URL ; 20 URL tirées au hasard : 20 × 200.
- `node tools/build.mjs` + `check_site.py` : 2059 pages, 0 lien cassé, 0 valeur vide. `git status` : seul `security.txt` (date), remis. Pas de nouveau commit ni de changement de consignes depuis hier.
- Audit SEO : inchangé (0 doublon, titres > 70 car. 361, descriptions < 70 car. 24).
- comconsulting.ch : toujours la page « en construction » d'OVH.

**Correction faite**
- Aucune (points restants hors autonomie). Seul le journal est commité.

**Rotation sites d'entreprises — 2e tour** (30 fiches de `departement-de-medecine-genetique-et-developpement-unige` à `eichenberger-futuretech`)
- En panne, tous déjà signalés au 1er tour (16-17.11) et non corrigés : medgen.unige.ch (domaine inexistant), ecole-francaise-de-berne (domaine inexistant, association radiée 2013), eichenberger-futuretech (radiée 2019), departement-de-physiologie-unil, departement-economie-sport-vaud, dgmr-vaud (pages déplacées).
- Non vérifiables : dhvj (403), dssa-dumont-schneider (500), dm-surfaces (503).
- OK (200) : les 21 autres.
- Reprise au prochain passage : première fiche après `eichenberger-futuretech`.

**Actions humaines requises**
- Inchangées (cf. 05.12). Aucune nouvelle panne : le 2e tour confirme les mêmes ~45 liens à traiter.

### 2026-12-08 (suite) — Point Search Console (capture de l'éditeur, données au 04.12.2026)
- **Dans l'index : 2 040 pages** (contre 50 le 09.11, toutes d'anciennes URL WordPress) ; **non indexées : 98** (9 motifs), contre 1 313. La quasi-totalité du nouveau site est indexée, environ 3 semaines après la soumission du sitemap (12.11).
- Le diagnostic « qualité perçue / pages trop pauvres » envisagé le 12.11 est écarté : c'était bien la jeunesse du site. L'enrichissement des fiches et la canonical sur les articles republiés ne sont plus prioritaires.
- Le rapport « Fils d'Ariane » apparaît dans Améliorations : le JSON-LD BreadcrumbList ajouté le 17.11 est reconnu par Google.
- Prochaine étape : rapport Performances (impressions, clics, requêtes), puis liens entrants.

### 2026-12-08 (suite) — Performances Search Console (28 jours, 09.11 → 06.12, recherche Web)
- Total : 623 clics, 87 266 impressions, CTR moyen 0,72 %, position moyenne ~13 (2e page).
- Par semaine : 105 → 150 → 185 → 183 clics ; 11,9 k → 21,4 k → 26,2 k → 27,8 k impressions (×2,3 en 4 semaines, palier la dernière semaine).
- Creux nets le week-end (audience professionnelle). Mobile 46 % des clics, position meilleure sur mobile (11,8) que sur ordinateur (14,7).
- Aucune apparence enrichie encore comptabilisée (le fil d'Ariane est reconnu mais pas encore affiché).
- Manquent les onglets Requêtes et Pages pour identifier les pages proches de la 1re page.
- Détail (onglets Requêtes, Pages, Pays) :
  - Requêtes : essentiellement des **noms d'entreprises** (dm surfaces, bdl5, seca fribourg, stila sa, cronal…). Impressions des 1 000 premières requêtes par position : 1-3 : 22 ; **4-10 : 21 446** ; 11-20 : 5 626 ; > 20 : 7 093. Les fiches sont donc déjà en 1re page sur le nom des sociétés, mais presque jamais dans le top 3.
  - Requêtes génériques (« sous-traitant horloger suisse », « sous-traitance horlogère », « prototypage horloger », « décoration horlogère »…) : quelques centaines d'impressions chacune mais en position 30 à 70, 0 clic. Les pages de thèmes ne captent que 2 525 impressions et 3 clics.
  - Pages : fiches entreprises 285 clics / 46,7 k impressions ; articles 305 clics / 31,1 k ; PDF 11 clics. /articles/ en position 19 (1 679 impressions).
  - Pays : Suisse 67 % des clics, France 19 %.

## 2026-12-09

**Contrôles**
- https://swissknowhow.ch/, /sitemap.xml, /robots.txt : 200. Sitemap : 2019 URL ; 20 URL tirées au hasard : 20 × 200.
- `node tools/build.mjs` + `check_site.py` : 2059 pages, 0 lien cassé, 0 valeur vide. `git status` : seul `security.txt` (date), remis.
- En ligne : mentions « radiée / reprise / en liquidation » sur 18 fiches (commit du 08.12), vérifié sur /entreprises/itpc/.
- Audit SEO : inchangé (0 doublon, titres > 70 car. 361, descriptions < 70 car. 24).
- Textes d'introduction des thèmes : brouillon `seo/intros-themes-brouillon.md` en attente de validation (non publié).

**Correction faite**
- Aucune (points restants hors autonomie). Seul le journal est commité.

**Rotation sites d'entreprises — 2e tour** (636 liens restants après retrait de 17 liens morts ; 30 fiches de `elex` à `fasmed`)
- En panne : ensemble-hospitalier-de-la-cote (www.ehc.vd.ch, domaine inexistant), déjà signalé le 17.11 ; nouveau site probable www.ehc-vd.ch.
- Non vérifiables : endetec-neroxis, engie-services (TLS), fart (www.centovalli.ch, TLS).
- OK (200) : les 26 autres.
- Reprise au prochain passage : première fiche après `fasmed`.

**Actions humaines requises**
- Valider (ou corriger) les textes d'introduction des thèmes.
- Liens à mettre à jour (sociétés actives) : EHC (www.ehc-vd.ch), Adax, Alexion, OsiriX, AFRY (ex-Pöyry), COHERENT (ex-Rofin-Lasag), Solar Turbines (ex-Turbomach), Posalux, BA Consulting, BCP Tourbillons, My Private Care, institutions publiques (vd.ch ×6, UNIL, UNIGE, Inselspital, IFFP, préfectures, Bern, Winterthur).

## 2026-12-10

**Contrôles**
- https://swissknowhow.ch/, /sitemap.xml, /robots.txt : 200. Sitemap : 2019 URL ; 20 URL tirées au hasard : 20 × 200.
- Commit de l'éditeur depuis hier : `b5d4daaf` (Erma Boécourt SA, nouvelle direction). Consignes inchangées.
- `node tools/build.mjs` + `check_site.py` : 2059 pages, 0 lien cassé, 0 valeur vide. `git status` : seul `security.txt` (date), remis.
- Audit SEO : inchangé (0 doublon, titres > 70 car. 361, descriptions < 70 car. 24).

**Correction faite**
- Aucune (points restants hors autonomie). Seul le journal est commité.

**Rotation sites d'entreprises — 2e tour** (30 fiches de `fehr-et-cie` à `gerald-badan`)
- En panne : fondation-osirix (sous-domaine inexistant), déjà signalé le 18.11 ; lien correct probable https://www.osirixfoundation.com/.
- Non vérifiables : fehr-et-cie, fondation-bartimee, gainerie-moderne, gastromer, gaznat, genevaccord, gerald-badan (« connection reset » du proxy de la session sur ces hôtes, même après nouvel essai ; incident côté session, pas côté sites — Gaznat, par exemple, est un grand opérateur gazier), frigaz (DNS), fratelli-censi et ferring (403).
- OK (200) : les 20 autres.
- Reprise au prochain passage : première fiche après `gerald-badan`.

**Actions humaines requises**
- Inchangées (cf. 09.12) : validation des textes d'introduction des thèmes ; liens des sociétés actives et des institutions publiques à mettre à jour.

## 2026-12-11

**Contrôles**
- https://swissknowhow.ch/, /sitemap.xml, /robots.txt : 200. Sitemap : 2019 URL ; 20 URL tirées au hasard : 20 × 200.
- Aucun commit de l'éditeur depuis hier. Consignes inchangées.
- `node tools/build.mjs` + `check_site.py` : 2059 pages, 0 lien cassé, 0 valeur vide. `git status` : seul `security.txt` (date), remis.
- Audit SEO (script recréé, l'ancien dossier temporaire ayant été effacé) : 2019 pages indexables = 2019 URL du sitemap, 40 en noindex ; 0 titre ni description en double ; 0 page orpheline ; 0 image sans alt ni dimensions ; JSON-LD valide partout. Titres > 70 car. : 361 (titres réels des articles) ; descriptions < 70 car. : 22 (le nouveau script ne compte que les pages indexables, d'où 22 au lieu de 24).

**Correction faite**
- Aucune (points restants hors autonomie). Seul le journal est commité.

**Rotation sites d'entreprises — 2e tour** (30 fiches de `getag` à `heiniger-cables`)
- En panne : aucune.
- Non vérifiables : gil-sertissage, gilbert-petit-jean, giroud, gmg-composants, gn-wuthrich, greub-machines, gymnase-francais-de-bienne (domaines résolus, « connection reset » du proxy de la session) ; griffes-consulting (certificat non valable pour www.griffes.ch, 503 en http via le proxy : à vérifier dans un navigateur) ; groupe-e (403, blocage des robots).
- OK (200) : 14. Sans lien publié : 7.
- Reprise au prochain passage : première fiche après `heiniger-cables`.

**Actions humaines requises**
- Inchangées (cf. 09.12) : validation des textes d'introduction des thèmes ; liens des sociétés actives et des institutions publiques à mettre à jour.

## 2026-12-12

**Contrôles**
- https://swissknowhow.ch/, /sitemap.xml, /robots.txt : 200. Sitemap : 2019 URL ; 20 URL tirées au hasard : 20 × 200.
- Aucun commit de l'éditeur depuis hier. Consignes inchangées.
- `node tools/build.mjs` + `check_site.py` : 2059 pages, 0 lien cassé, 0 valeur vide. `git status` : seul `security.txt` (date), remis.
- Audit SEO : inchangé (0 doublon, 0 orpheline, sitemap = pages indexables ; titres > 70 car. 361, descriptions < 70 car. 22).

**Correction faite**
- Aucune (points restants hors autonomie). Seul le journal est commité.

**Rotation sites d'entreprises — 2e tour** (30 fiches de `helsinn` à `imp-bautest`)
- En panne :
  - iffp : domaine iffp.swiss inexistant (NXDOMAIN), déjà dans la liste des institutions publiques ; l'institut s'appelle désormais HEFP, lien correct probable https://www.hefp.swiss/ (200). Institution fédérale, hors registre du commerce.
  - hiv-biel-seeland : page 404 sur bern-cci.ch ; la section s'appelle désormais « Biel-Jura », lien correct probable https://www.bern-cci.ch/biel-jura/de. Association, aucune entrée trouvée dans Zefix sous ce nom.
- Non vérifiables : hopitaux-universitaires-de-geneve (502 du proxy), henri-robert, henri-badoux, icam, il-falegname-fabrizio (« connection reset » du proxy), hygin-debons, ibaarau (certificat non valable pour www), id-imagerie-developpement (certificat auto-signé) — à vérifier dans un navigateur ; hktdc (403).
- OK (200) : 15. Sans lien publié : 4.
- Reprise au prochain passage : première fiche après `imp-bautest`.

**Actions humaines requises**
- Inchangées (cf. 09.12), plus deux liens proposés ci-dessus (HEFP, HIV Biel-Jura) : validation des textes d'introduction des thèmes ; liens des sociétés actives et des institutions publiques à mettre à jour.

## 2026-12-13

**Contrôles**
- https://swissknowhow.ch/, /sitemap.xml, /robots.txt : 200. Sitemap : 2019 URL ; 20 URL tirées au hasard : 20 × 200.
- Aucun commit de l'éditeur depuis hier. Consignes inchangées.
- `node tools/build.mjs` + `check_site.py` : 2059 pages, 0 lien cassé, 0 valeur vide. `git status` : seul `security.txt` (date), remis.
- Audit SEO : inchangé (0 doublon, 0 orpheline, sitemap = pages indexables ; titres > 70 car. 361, descriptions < 70 car. 22).

**Correction faite**
- Aucune (points restants hors autonomie). Seul le journal est commité.

**Rotation sites d'entreprises — 2e tour** (30 fiches de `implenia-suisse` à `kessler`)
- En panne (déjà connues, rien de nouveau) :
  - inselspital-universitatsklinik-hno : hno.insel.ch inexistant (NXDOMAIN) ; dans la liste des institutions publiques depuis le 1er tour.
  - jp-muller : jpmuellerag.ch inexistant (NXDOMAIN) ; introuvable au registre (cf. 08.12), non traitée faute de certitude.
- Non vérifiables : inhotec, institut-suisse-de-therapies-cellulaires, j-baertschi, jean-singer, joseph-bonvallat, juval-horlogerie (domaines résolus, « connection reset » du proxy de la session) ; international-school-of-berne, interprofession-du-gruyere (403, blocage des robots).
- OK (200) : 15. Sans lien publié : 5.
- Reprise au prochain passage : première fiche après `kessler`.

**Actions humaines requises**
- Inchangées (cf. 12.12) : validation des textes d'introduction des thèmes ; liens des sociétés actives et des institutions publiques à mettre à jour (dont HEFP et HIV Biel-Jura).

## 2026-12-14

**Contrôles**
- https://swissknowhow.ch/, /sitemap.xml, /robots.txt : 200. Sitemap : 2019 URL ; 20 URL tirées au hasard : 20 × 200.
- Aucun commit de l'éditeur depuis hier. Consignes inchangées.
- `node tools/build.mjs` + `check_site.py` : 2059 pages, 0 lien cassé, 0 valeur vide. `git status` : seul `security.txt` (date), remis.
- Audit SEO : inchangé (0 doublon, 0 orpheline, sitemap = pages indexables ; titres > 70 car. 361, descriptions < 70 car. 22).

**Correction faite**
- Aucune (points restants hors autonomie). Seul le journal est commité.

**Rotation sites d'entreprises — 2e tour** (30 fiches de `kif-parechoc` à `mairie-de-pontarlier`)
- En panne (déjà connue) : le-futur-du-cadran (domaine inexistant, NXDOMAIN) ; introuvable au registre (cf. 08.12), non traitée faute de certitude.
- Non vérifiables : laboroute (certificat non valable pour www), lhc-lausanne-hospitality-consulting (échec de la négociation TLS) — à vérifier dans un navigateur ; la-cible, ligues-de-sante-du-canton-de-fribourg, luzi (« connection reset » du proxy de la session) ; lausanne-tourisme (403).
- OK (200) : 16. Sans lien publié : 7.
- Reprise au prochain passage : première fiche après `mairie-de-pontarlier`.

**Actions humaines requises**
- Inchangées (cf. 12.12) : validation des textes d'introduction des thèmes ; liens des sociétés actives et des institutions publiques à mettre à jour (dont HEFP et HIV Biel-Jura).

## 2026-12-15

**Contrôles**
- https://swissknowhow.ch/, /sitemap.xml, /robots.txt : 200. Sitemap : 2019 URL ; 20 URL tirées au hasard : 20 × 200.
- Aucun commit de l'éditeur depuis hier. Consignes inchangées.
- `node tools/build.mjs` + `check_site.py` : 2059 pages, 0 lien cassé, 0 valeur vide. `git status` : seul `security.txt` (date), remis.
- Audit SEO : inchangé (0 doublon, 0 orpheline, sitemap = pages indexables ; titres > 70 car. 361, descriptions < 70 car. 22).

**Correction faite**
- Aucune. Seul le journal est commité.

**Rotation sites d'entreprises — 2e tour** (30 fiches de `maitre-freres` à `monnay-electricite`)
- En panne :
  - **merusa (nouveau)** : merusa.ch n'existe plus (NXDOMAIN ; le domaine résolvait encore au 1er tour). Zefix : Mérusa SA, Brügg (CHE-457.526.750), radiée après fusion avec Blösch AG, Grenchen (CHE-101.482.932, active) — FOSC du 20.06.2016. Ne pas confondre avec MERUSA AG in Liquidation, Riedholz (ex-Occafit AG, sans lien). **Proposition** (même traitement que les 18 fiches du 08.12, à valider) : `website:""` et notice « Société radiée du registre du commerce le 20.06.2016 après fusion avec Blösch AG (Grenchen). Les coordonnées ci-dessous sont celles publiées dans le magazine. » — non appliquée, la modification des données d'entreprise est hors autonomie.
  - minnovarc : minnovarc.eu inexistant (NXDOMAIN), déjà connu ; introuvable au registre (cf. 08.12).
- Non vérifiables : mecanor, meco, metafil-lagirolle (erreur TLS / certificat non valable pour www) — à vérifier dans un navigateur ; maitre-freres, matthey-decolletages, mawi-marcionelli-winkler-partners, medileg, mercier, meylan-freres, mlv (« connection reset » du proxy de la session) ; meyrincentre (406, blocage des robots).
- OK (200) : 15. Sans lien publié : 2.
- Reprise au prochain passage : première fiche après `monnay-electricite`.

**Actions humaines requises**
- Valider la notice Mérusa ci-dessus.
- Inchangées (cf. 12.12) : validation des textes d'introduction des thèmes ; liens des sociétés actives et des institutions publiques à mettre à jour (dont HEFP et HIV Biel-Jura).

## 2026-12-16

**Contrôles**
- https://swissknowhow.ch/, /sitemap.xml, /robots.txt : 200. Sitemap : 2019 URL ; 20 URL tirées au hasard : 20 × 200.
- Aucun commit de l'éditeur depuis hier. Consignes inchangées.
- `node tools/build.mjs` + `check_site.py` : 2059 pages, 0 lien cassé, 0 valeur vide. `git status` : seul `security.txt` (date), remis.
- Audit SEO : inchangé (0 doublon, 0 orpheline, sitemap = pages indexables ; titres > 70 car. 361, descriptions < 70 car. 22).

**Correction faite**
- Aucune (points restants hors autonomie). Seul le journal est commité.

**Rotation sites d'entreprises — 2e tour** (30 fiches de `monnier` à `ofrou`)
- En panne (déjà connue) : my-private-care (myprivatecare.ch inexistant, NXDOMAIN) ; société active à Carouge (cf. 01.12), site à retrouver.
- Non vérifiables : mpm-facility-services, norbert, novigenix (« connection reset » du proxy de la session).
- OK (200) : 21 (dont monod-piguet-associes et neuenschwander-composants-horlogers au 2e essai). Sans lien publié : 5.
- Reprise au prochain passage : première fiche après `ofrou`.

**Actions humaines requises**
- Inchangées (cf. 15.12) : notice Mérusa à valider ; textes d'introduction des thèmes ; liens des sociétés actives et des institutions publiques à mettre à jour.

## 2026-12-17

**Contrôles**
- https://swissknowhow.ch/, /sitemap.xml, /robots.txt : 200. Sitemap : 2019 URL ; 20 URL tirées au hasard : 20 × 200.
- Aucun commit de l'éditeur depuis hier. Consignes inchangées.
- `node tools/build.mjs` + `check_site.py` : 2059 pages, 0 lien cassé, 0 valeur vide. `git status` : seul `security.txt` (date), remis.
- Audit SEO : inchangé (0 doublon, 0 orpheline, sitemap = pages indexables ; titres > 70 car. 361, descriptions < 70 car. 22).

**Correction faite**
- Aucune (points restants hors autonomie). Seul le journal est commité.

**Rotation sites d'entreprises — 2e tour** (30 fiches de `online-automation` à `prefecture-biel-bienne`)
- En panne (toutes déjà connues, cf. 1er tour) :
  - posalux : www.posalux.com/site/fr → 404 ; la page d'accueil www.posalux.com répond (lien à remplacer).
  - poyry-schweiz : www.poyry.ch → 404 ; société renommée AFRY Schweiz AG, active (lien à remplacer).
  - prefecture-biel-bienne : www.jgk.be.ch inexistant (NXDOMAIN) ; page officielle à retrouver.
- Non vérifiables : pesa (certificat auto-signé) — à vérifier dans un navigateur ; orphanet-suisse, online-automation, pibor-iso, pierre-bercher, pillet-geotechnique, polissages-gautier, poseidon-engineering (« connection reset » du proxy de la session) ; orion-protection-juridique (400 aux robots), osc-organizzazione-sociopsichiatrica-cantonale (403, ti.ch).
- OK (200) : 10 (dont polirapid-swiss au 2e essai). Sans lien publié : 7.
- Reprise au prochain passage : première fiche après `prefecture-biel-bienne`.

**Actions humaines requises**
- Inchangées (cf. 15.12) : notice Mérusa à valider ; textes d'introduction des thèmes ; liens des sociétés actives et des institutions publiques à mettre à jour (Posalux, AFRY et préfectures compris).

## 2026-12-18

**Contrôles**
- https://swissknowhow.ch/, /sitemap.xml, /robots.txt : 200. Sitemap : 2019 URL ; 20 URL tirées au hasard : 20 × 200.
- Aucun commit de l'éditeur depuis hier. Consignes inchangées.
- `node tools/build.mjs` + `check_site.py` : 2059 pages, 0 lien cassé, 0 valeur vide. `git status` : seul `security.txt` (date), remis.
- Audit SEO : inchangé (0 doublon, 0 orpheline, sitemap = pages indexables ; titres > 70 car. 361, descriptions < 70 car. 22).

**Correction faite**
- Aucune (points restants hors autonomie). Seul le journal est commité.

**Rotation sites d'entreprises — 2e tour** (30 fiches de `prefecture-de-nyon` à `revaz`)
- En panne :
  - **queloz (éclairci)** : www.quelozsa.ch n'existe pas (NXDOMAIN), mais **quelozsa.ch sans « www » répond** (200 en http, titre « Queloz SA - Habillement horloger haut de gamme »). La société est donc active ; seul le lien publié est faux. Lien correct proposé : http://quelozsa.ch/ (à valider ; remplace le « à vérifier par téléphone » du 1er tour).
  - prefecture-de-nyon : page vd.ch → 404, déjà connue (liens vd.ch).
- Non vérifiables : promotion-bracelets (certificat non valable pour www.promovi.it) — à vérifier dans un navigateur ; procolor, prodo, pwp, quirici-freres, reactolab, ressorts-industriels (« connection reset » du proxy de la session) ; pwc (403).
- OK (200) : 12. Sans lien publié : 8.
- Reprise au prochain passage : première fiche après `revaz`.

**Actions humaines requises**
- Valider le lien Queloz (quelozsa.ch).
- Inchangées (cf. 15.12) : notice Mérusa à valider ; textes d'introduction des thèmes ; liens des sociétés actives et des institutions publiques à mettre à jour.

## 2026-12-19

**Contrôles**
- https://swissknowhow.ch/, /sitemap.xml, /robots.txt : 200. Sitemap : 2019 URL ; 20 URL tirées au hasard : 20 × 200.
- Aucun commit de l'éditeur depuis hier. Consignes inchangées.
- `node tools/build.mjs` + `check_site.py` : 2059 pages, 0 lien cassé, 0 valeur vide. `git status` : seul `security.txt` (date), remis.
- Audit SEO : inchangé (0 doublon, 0 orpheline, sitemap = pages indexables ; titres > 70 car. 361, descriptions < 70 car. 22).

**Correction faite**
- Aucune (points restants hors autonomie). Seul le journal est commité.

**Rotation sites d'entreprises — 2e tour** (30 fiches de `reve-immob` à `schuldirektion-stadt-solothurn`)
- En panne (déjà connue) : rofin-lasag (rofin-lasag.ch inexistant, NXDOMAIN) ; société renommée COHERENT Switzerland AG, active (lien à remplacer, cf. 01.12).
- Non vérifiables : rudolf-brugger, schmidt-technology (« connection reset » du proxy de la session) ; ryf, sbb-infrastruktur-region-mitte (403).
- OK (200) : 20 (dont reve-immob, sabato-group et santesuisse au 2e essai). Sans lien publié : 5.
- Reprise au prochain passage : première fiche après `schuldirektion-stadt-solothurn`.

**Actions humaines requises**
- Inchangées (cf. 18.12) : lien Queloz (quelozsa.ch) et notice Mérusa à valider ; textes d'introduction des thèmes ; liens des sociétés actives et des institutions publiques à mettre à jour.

## 2026-12-20

**Contrôles**
- https://swissknowhow.ch/, /sitemap.xml, /robots.txt : 200. Sitemap : 2019 URL ; 20 URL tirées au hasard : 20 × 200.
- Aucun commit de l'éditeur depuis hier. Consignes inchangées.
- `node tools/build.mjs` + `check_site.py` : 2059 pages, 0 lien cassé, 0 valeur vide. `git status` : seul `security.txt` (date), remis.
- Audit SEO : inchangé (0 doublon, 0 orpheline, sitemap = pages indexables ; titres > 70 car. 361, descriptions < 70 car. 22).

**Correction faite**
- Aucune (points restants hors autonomie). Seul le journal est commité.

**Rotation sites d'entreprises — 2e tour** (30 fiches de `schule-aarau` à `somtec-ch`)
- En panne (déjà connue) : sipal-vaud (page vd.ch → 404, cf. liens vd.ch).
- Non vérifiables : sicli-switzerland (erreur de certificat via le proxy ; utcfireandsecurity.com, marque probablement reprise — à vérifier dans un navigateur), soleol (500 côté serveur, déjà le cas au 1er tour) ; seic, service-batiments-neuchatel, similor (« connection reset » du proxy de la session).
- OK (200) : 17 (dont sevt, siwp-swiss-independent-watchmaking-pavilion et somtec-ch au 2e essai). Sans lien publié : 7.
- Reprise au prochain passage : première fiche après `somtec-ch`.

**Actions humaines requises**
- Inchangées (cf. 18.12) : lien Queloz (quelozsa.ch) et notice Mérusa à valider ; textes d'introduction des thèmes ; liens des sociétés actives et des institutions publiques à mettre à jour.

## 2026-12-21

**Contrôles**
- https://swissknowhow.ch/, /sitemap.xml, /robots.txt : 200. Sitemap : 2019 URL ; 20 URL tirées au hasard : 20 × 200.
- Aucun commit de l'éditeur depuis hier. Consignes inchangées.
- `node tools/build.mjs` + `check_site.py` : 2059 pages, 0 lien cassé, 0 valeur vide. `git status` : seul `security.txt` (date), remis.
- Audit SEO : inchangé (0 doublon, 0 orpheline, sitemap = pages indexables ; titres > 70 car. 361, descriptions < 70 car. 22).

**Correction faite**
- Aucune (points restants hors autonomie). Seul le journal est commité.

**Rotation sites d'entreprises — 2e tour** (30 fiches de `spalu` à `suvema`)
- En panne (déjà connue) : stadtentwicklung-winterthur (sous-domaine inexistant ; service intégré à stadt.winterthur.ch, cf. 1er tour).
- Pas une panne : suvema — www.suvema.ch redirige vers /fr ou /en, qui répondent 404, mais /de répond 200 : site actif, erreur de redirection côté société. Lien publié correct, rien à changer.
- Non vérifiables : sta-calderari, stadt-biel, stadt-zuerich-praesidialdepartement, stadtentwicklung-stadt-zuerich, stila (« connection reset » du proxy de la session).
- OK (200) : 22. Sans lien publié : 1.
- Reprise au prochain passage : première fiche après `suvema`.

**Actions humaines requises**
- Inchangées (cf. 18.12) : lien Queloz (quelozsa.ch) et notice Mérusa à valider ; textes d'introduction des thèmes ; liens des sociétés actives et des institutions publiques à mettre à jour.

## 2026-12-22

**Contrôles**
- https://swissknowhow.ch/, /sitemap.xml, /robots.txt : 200. Sitemap : 2019 URL ; 20 URL tirées au hasard : 20 × 200.
- Aucun commit de l'éditeur depuis hier. Consignes inchangées.
- `node tools/build.mjs` + `check_site.py` : 2059 pages, 0 lien cassé, 0 valeur vide. `git status` : seul `security.txt` (date), remis.
- Audit SEO : inchangé (0 doublon, 0 orpheline, sitemap = pages indexables ; titres > 70 car. 361, descriptions < 70 car. 22).

**Correction faite**
- Aucune (points restants hors autonomie). Seul le journal est commité.

**Rotation sites d'entreprises — 2e tour** (30 fiches de `swi` à `timsaph`)
- En panne :
  - **tiefbauamt-stadt-bern (précisé)** : www.bern.ch/tiefbauamt → 404 (au 1er tour, seulement « non vérifiable »). Le site bern.ch est en ligne ; nouvelle page probable : https://www.bern.ch/politik-und-verwaltung/stadtverwaltung/tvs/tiefbau (200). Administration, pas de recherche Zefix. À ajouter aux liens d'institutions publiques à mettre à jour.
- Non vérifiables : swiss-stem-cell-bank (certificat non valable pour www.stembank.ch) — à vérifier dans un navigateur ; swisscreativelab (525, erreur du serveur, comme au 1er tour) ; timcal, technoformage (« connection reset » du proxy de la session) ; technofinish (403).
- OK (200) : 21. Sans lien publié : 3.
- Reprise au prochain passage : première fiche après `timsaph`.

**Actions humaines requises**
- Inchangées (cf. 18.12) : lien Queloz (quelozsa.ch) et notice Mérusa à valider ; textes d'introduction des thèmes ; liens des sociétés actives et des institutions publiques à mettre à jour (dont Tiefbauamt Bern).

## 2026-12-23

**Contrôles**
- https://swissknowhow.ch/, /sitemap.xml, /robots.txt : 200. Sitemap : 2019 URL ; 20 URL tirées au hasard : 20 × 200.
- Aucun commit de l'éditeur depuis hier. Consignes inchangées.
- `node tools/build.mjs` + `check_site.py` : 2059 pages, 0 lien cassé, 0 valeur vide. `git status` : seul `security.txt` (date), remis.
- Audit SEO : inchangé (0 doublon, 0 orpheline, sitemap = pages indexables ; titres > 70 car. 361, descriptions < 70 car. 22).

**Correction faite**
- Aucune (points restants hors autonomie). Seul le journal est commité.

**Rotation sites d'entreprises — 2e tour** (30 fiches de `tl-transports-publics` à `universite-de-neuchatel`)
- En panne (déjà connue) : turbomach (turbomach.com inexistant, NXDOMAIN) ; société devenue Solar Turbines, active (lien à remplacer, cf. 1er tour).
- Non vérifiables : ugo-bassi (503, serveur indisponible), transn, tornier (erreur de connexion du proxy de la session) ; ufficio-sviluppo-economico-ticino (ti.ch), unitec et universite-de-geneve-faculte-de-medecine (unige.ch) : 403, blocage des robots.
- OK (200) : 19. Sans lien publié : 4.
- Reprise au prochain passage : première fiche après `universite-de-neuchatel`.

**Actions humaines requises**
- Inchangées (cf. 22.12) : lien Queloz (quelozsa.ch) et notice Mérusa à valider ; textes d'introduction des thèmes ; liens des sociétés actives et des institutions publiques à mettre à jour.

## 2026-12-24

**Contrôles**
- https://swissknowhow.ch/, /sitemap.xml, /robots.txt : 200. Sitemap : 2019 URL ; 20 URL tirées au hasard : 20 × 200.
- Aucun commit de l'éditeur depuis hier. Consignes inchangées.
- `node tools/build.mjs` + `check_site.py` : 2059 pages, 0 lien cassé, 0 valeur vide. `git status` : seul `security.txt` (date), remis.
- Audit SEO : inchangé (0 doublon, 0 orpheline, sitemap = pages indexables ; titres > 70 car. 361, descriptions < 70 car. 22).

**Correction faite**
- Aucune (points restants hors autonomie). Seul le journal est commité.

**Rotation sites d'entreprises — 2e tour** (30 fiches de `universite-ouvriere-de-geneve` à `ville-de-vevey`)
- En panne : aucune.
- Non vérifiables : vaudoise-assurances, vigier-beton-seeland-jura, ville-de-la-chaux-de-fonds, ville-de-neuchatel (« connection reset » du proxy de la session) ; valcoris (403).
- OK (200) : 13 (dont Carouge, Meyrin, Nyon et Sierre au 2e essai). Sans lien publié : 12.
- Reprise au prochain passage : première fiche après `ville-de-vevey`.

**Actions humaines requises**
- Inchangées (cf. 22.12) : lien Queloz (quelozsa.ch) et notice Mérusa à valider ; textes d'introduction des thèmes ; liens des sociétés actives et des institutions publiques à mettre à jour.

## 2026-12-25

**Contrôles**
- https://swissknowhow.ch/, /sitemap.xml, /robots.txt : 200. Sitemap : 2019 URL ; 20 URL tirées au hasard : 20 × 200.
- Aucun commit de l'éditeur depuis hier. Consignes inchangées.
- `node tools/build.mjs` + `check_site.py` : 2059 pages, 0 lien cassé, 0 valeur vide. `git status` : seul `security.txt` (date), remis.
- Audit SEO : inchangé (0 doublon, 0 orpheline, sitemap = pages indexables ; titres > 70 car. 361, descriptions < 70 car. 22).

**Correction faite**
- Aucune (points restants hors autonomie). Seul le journal est commité.

**Rotation sites d'entreprises — 2e tour, fin** (27 dernières fiches, de `vitalrh` à `zurich-assurances-agence-fribourg`)
- En panne (toutes déjà connues, cf. 1er tour) : volkswirtschaftsdirektion-kanton-bern (vol.be.ch inexistant), wag-watches-art-gallery (wag-geneva.org inexistant), wonderware (404, marque reprise par AVEVA).
- Non vérifiables : volkswirtschaftsdirektion-kanton-zurich (certificat non valable pour www.vd.zh.ch), wvo-oberaargau (certificat expiré côté site) — à vérifier dans un navigateur ; waeber-hms, witech, ynovatec, zurcher-freres, zimmerli (« connection reset » du proxy de la session).
- OK (200) : 16 (dont voh au 2e essai). Sans lien publié : 1.

**Bilan du 2e tour** (toutes les fiches, du 01.12 au 25.12)
- Nouveaux constats par rapport au 1er tour : Mérusa (radiée après fusion avec Blösch AG, notice proposée), Queloz (site actif sans « www » : quelozsa.ch), IFFP devenu HEFP (hefp.swiss), HIV Biel-Seeland devenue Biel-Jura, Tiefbauamt Bern (nouvelle page bern.ch). Les autres liens morts étaient tous déjà connus.
- Le proxy de la session coupe une part importante des connexions (souvent 20 à 30 % des sites par lot) : ces sites restent « non vérifiables », pas « en panne ».
- 3e tour : reprise au prochain passage à la première fiche (`2b8`).

**Actions humaines requises**
- Inchangées (cf. 22.12) : lien Queloz (quelozsa.ch) et notice Mérusa à valider ; textes d'introduction des thèmes ; liens des sociétés actives et des institutions publiques à mettre à jour.

## 2026-12-26

**Contrôles**
- https://swissknowhow.ch/, /sitemap.xml, /robots.txt : 200. Sitemap : 2019 URL ; 20 URL tirées au hasard : 20 × 200.
- Aucun commit de l'éditeur depuis hier. Consignes inchangées.
- `node tools/build.mjs` + `check_site.py` : 2059 pages, 0 lien cassé, 0 valeur vide. `git status` : seul `security.txt` (date), remis.
- Audit SEO : inchangé (0 doublon, 0 orpheline, sitemap = pages indexables ; titres > 70 car. 361, descriptions < 70 car. 22).

**Correction faite**
- Aucune (points restants hors autonomie). Seul le journal est commité.

**Rotation sites d'entreprises — 3e tour** (30 premières fiches, de `2b8` à `alpha-wassertechnik`)
- En panne (déjà connues) : adax (page adax.ch/fr/adax.html → 404 ; lien adax.ch proposé), alexion-pharma-international (alxn.com → 502 ; lien alexion.com proposé).
- Non vérifiables : agosi-allgemeine-suisse (erreur TLS « unrecognized name ») — à vérifier dans un navigateur ; a-a-z-emplois, acronet, agg-bern (« connection reset » du proxy de la session) ; 2b8, adhezion, aee-suisse (403).
- OK (200) : 15 (dont alpha-wassertechnik au 2e essai). Sans lien publié : 6.
- Reprise au prochain passage : première fiche après `alpha-wassertechnik`.

**Actions humaines requises**
- Inchangées (cf. 25.12) : lien Queloz (quelozsa.ch) et notice Mérusa à valider ; textes d'introduction des thèmes ; liens des sociétés actives et des institutions publiques à mettre à jour.

## 2026-12-27

**Contrôles**
- https://swissknowhow.ch/, /sitemap.xml, /robots.txt : 200. Sitemap : 2019 URL ; 20 URL tirées au hasard : 20 × 200.
- Aucun commit de l'éditeur depuis hier. Consignes inchangées.
- `node tools/build.mjs` + `check_site.py` : 2059 pages, 0 lien cassé, 0 valeur vide. `git status` : seul `security.txt` (date), remis.
- Audit SEO : inchangé (0 doublon, 0 orpheline, sitemap = pages indexables ; titres > 70 car. 361, descriptions < 70 car. 22).

**Correction faite**
- Aucune (points restants hors autonomie). Seul le journal est commité.

**Rotation sites d'entreprises — 3e tour** (30 fiches de `alpiq-intec-ticino` à `astuto`)
- En panne : aucune nouvelle (alpiq-intec-ticino est déjà marquée radiée, sans lien).
- Non vérifiables : amt-fuer-staedtebau-winterthur (502 du proxy), apex-tool-switzerland, amt-fuer-kultur-und-sport-solothurn, archi-sa (« connection reset » du proxy de la session) ; annax-schweiz (403).
- OK (200) : 19 (dont aqc, arcam, argonet et astuto au 2e essai). Sans lien publié : 6.
- Reprise au prochain passage : première fiche après `astuto`.

**Actions humaines requises**
- Inchangées (cf. 25.12) : lien Queloz (quelozsa.ch) et notice Mérusa à valider ; textes d'introduction des thèmes ; liens des sociétés actives et des institutions publiques à mettre à jour.

## 2026-12-28

**Contrôles**
- https://swissknowhow.ch/, /sitemap.xml, /robots.txt : 200. Sitemap : 2019 URL ; 20 URL tirées au hasard : 20 × 200.
- Aucun commit de l'éditeur depuis hier. Consignes inchangées.
- `node tools/build.mjs` + `check_site.py` : 2059 pages, 0 lien cassé, 0 valeur vide. `git status` : seul `security.txt` (date), remis.
- Audit SEO : inchangé (0 doublon, 0 orpheline, sitemap = pages indexables ; titres > 70 car. 361, descriptions < 70 car. 22).

**Correction faite**
- Aucune (points restants hors autonomie). Seul le journal est commité.

**Rotation sites d'entreprises — 3e tour** (30 fiches de `atelier-10-8` à `beauregard-manufacture`)
- En panne (déjà connues) : ba-consulting (page architectes.ch → 404), bcp-tourbillons (bcpsa.ch inexistant ; société active, site à retrouver).
- Non vérifiables : baselworld (certificat expiré côté site ; salon arrêté en 2020, cf. 12.11), atmos-medical (erreur TLS « unrecognized name ») — à vérifier dans un navigateur ; bbp (DNS en échec, SERVFAIL, comme au 1er tour) ; bates, basel-stadt-wsu, beauregard-manufacture (« connection reset » du proxy de la session).
- OK (200) : 19 (dont atelier-94-architecture et bawaco au 2e essai). Sans lien publié : 3.
- Reprise au prochain passage : première fiche après `beauregard-manufacture`.

**Actions humaines requises**
- Inchangées (cf. 25.12) : lien Queloz (quelozsa.ch) et notice Mérusa à valider ; textes d'introduction des thèmes ; liens des sociétés actives et des institutions publiques à mettre à jour.

## 2026-12-29

**Contrôles**
- https://swissknowhow.ch/, /sitemap.xml, /robots.txt : 200. Sitemap : 2019 URL ; 20 URL tirées au hasard : 20 × 200.
- Aucun commit de l'éditeur depuis hier. Consignes inchangées.
- `node tools/build.mjs` + `check_site.py` : 2059 pages, 0 lien cassé, 0 valeur vide. `git status` : seul `security.txt` (date), remis.
- Audit SEO : inchangé (0 doublon, 0 orpheline, sitemap = pages indexables ; titres > 70 car. 361, descriptions < 70 car. 22).

**Correction faite**
- Aucune (points restants hors autonomie). Seul le journal est commité.

**Rotation sites d'entreprises — 3e tour** (30 fiches de `beco-precision` à `caisse-avs-vaud`)
- En panne : aucune.
- Éclaircis (non vérifiables aux deux premiers tours, certificat non valable pour le « www ») :
  - brain-and-behaviour-laboratory : bbl.unige.ch sans « www » existe (403 aux robots, comme le reste d'unige.ch) ; lien proposé https://bbl.unige.ch/.
  - brasport : www.brasport.com redirige vers brasport.ch ; site actif, lien proposé https://brasport.ch/.
  - bryek-horlogerie : http://www.bryek.ch/ répond 200 (le certificat https ne couvre pas le domaine) ; site actif, lien publié utilisable en http.
- Non vérifiables : bm-entreprise-du-batiment, bugnion (« connection reset » du proxy de la session) ; bergauer (403).
- OK (200) : 16. Sans lien publié : 8.
- Reprise au prochain passage : première fiche après `caisse-avs-vaud`.

**Actions humaines requises**
- Inchangées (cf. 25.12) : lien Queloz (quelozsa.ch) et notice Mérusa à valider ; textes d'introduction des thèmes ; liens des sociétés actives et des institutions publiques à mettre à jour (plus bbl.unige.ch et brasport.ch, ci-dessus).

## 2026-12-30

**Contrôles**
- https://swissknowhow.ch/, /sitemap.xml, /robots.txt : 200. Sitemap : 2019 URL ; 20 URL tirées au hasard : 20 × 200.
- Aucun commit de l'éditeur depuis hier. Consignes inchangées.
- `node tools/build.mjs` + `check_site.py` : 2059 pages, 0 lien cassé, 0 valeur vide. `git status` : seul `security.txt` (date), remis.
- Audit SEO : inchangé (0 doublon, 0 orpheline, sitemap = pages indexables ; titres > 70 car. 361, descriptions < 70 car. 22).

**Correction faite**
- Aucune (points restants hors autonomie). Seul le journal est commité.

**Rotation sites d'entreprises — 3e tour** (30 fiches de `caisse-des-medecins` à `chabloz-partenaires`)
- En panne (toutes déjà connues, cf. 13.11) : canton-de-vaud-affaires-exterieures (vd.ch → 404), ceff-industrie (404, www.ceff.ch en ligne), cett-heig-vd (404, www.heig-vd.ch en ligne), centre-laser-victor-hugo (operation-presbytie.com inexistant ; introuvable au registre).
- Éclairci : casabat — http://www.casabat.ch/ répond 200 (le certificat https ne couvre pas le domaine) ; site actif, lien publié utilisable en http.
- Non vérifiables : celio-costruzioni (500 côté serveur, comme aux deux premiers tours) ; cff-infrastructure-region-sud, cff-leman-2030 (403).
- OK (200) : 16. Sans lien publié : 6.
- Reprise au prochain passage : première fiche après `chabloz-partenaires`.

**Actions humaines requises**
- Inchangées (cf. 29.12) : lien Queloz (quelozsa.ch) et notice Mérusa à valider ; textes d'introduction des thèmes ; liens des sociétés actives et des institutions publiques à mettre à jour.

## 2026-12-31

**Contrôles**
- https://swissknowhow.ch/, /sitemap.xml, /robots.txt : 200. Sitemap : 2019 URL ; 20 URL tirées au hasard : 20 × 200.
- Aucun commit de l'éditeur depuis hier. Consignes inchangées.
- `node tools/build.mjs` + `check_site.py` : 2059 pages, 0 lien cassé, 0 valeur vide. `git status` : seul `security.txt` (date), remis.
- Audit SEO : inchangé (0 doublon, 0 orpheline, sitemap = pages indexables ; titres > 70 car. 361, descriptions < 70 car. 22).

**Correction faite**
- Aucune (points restants hors autonomie). Seul le journal est commité.

**Rotation sites d'entreprises — 3e tour** (30 fiches de `chatelain-prototypes` à `commune-de-sainte-croix`)
- En panne : aucune.
- Non vérifiables : citroen-suisse-geneve, cifom (« connection reset » du proxy de la session) ; cippa-trasporti (403).
- OK (200) : 21. Sans lien publié : 6.
- Reprise au prochain passage : première fiche après `commune-de-sainte-croix`.

**Actions humaines requises**
- Inchangées (cf. 29.12) : lien Queloz (quelozsa.ch) et notice Mérusa à valider ; textes d'introduction des thèmes ; liens des sociétés actives et des institutions publiques à mettre à jour.

## 2027-01-01

**Contrôles**
- https://swissknowhow.ch/, /sitemap.xml, /robots.txt : 200. Sitemap : 2019 URL ; 20 URL tirées au hasard : 20 × 200.
- Aucun commit de l'éditeur depuis hier. Consignes inchangées.
- `node tools/build.mjs` + `check_site.py` : 2059 pages, 0 lien cassé, 0 valeur vide. `git status` : `security.txt` (date), remis ; **2020 pages modifiées**, toutes par la même ligne : l'année du pied de page passe de « © 2026 » à « © 2027 » (calculée par le générateur, `new Date().getFullYear()`). Vérifié : aucune autre différence.
- Audit SEO : inchangé (0 doublon, 0 orpheline, sitemap = pages indexables ; titres > 70 car. 361, descriptions < 70 car. 22).

**Correction faite**
- Publication des pages régénérées avec l'année 2027 dans le pied de page (sortie du générateur, aucune modification de contenu ni de code).

**Rotation sites d'entreprises — 3e tour** (30 fiches de `composites-busch` à `d-tec-dubois`)
- En panne : aucune.
- Non vérifiables (les mêmes sites de l'Arc jurassien qu'aux deux premiers tours) : cornu-cie, ctm-centre-de-technologies-microtechniques (certificat non valable pour www ; CTM répond 503 en http), corum (chaîne de certificat incomplète), d-tec-dubois (protocole TLS trop ancien), cyberis (502 du proxy), cronal (« connection reset »). À vérifier une fois dans un navigateur : leurs certificats semblent réellement défectueux côté serveur.
- OK (200) : 19. Sans lien publié : 5.
- Reprise au prochain passage : première fiche après `d-tec-dubois`.

**Actions humaines requises**
- Inchangées (cf. 29.12) : lien Queloz (quelozsa.ch) et notice Mérusa à valider ; textes d'introduction des thèmes ; liens des sociétés actives et des institutions publiques à mettre à jour.

## 2027-01-02

**Contrôles**
- https://swissknowhow.ch/, /sitemap.xml, /robots.txt : 200 ; le pied de page en ligne affiche bien « © 2027 ». Sitemap : 2019 URL ; 20 URL tirées au hasard : 20 × 200.
- Aucun commit de l'éditeur depuis hier. Consignes inchangées.
- `node tools/build.mjs` + `check_site.py` : 2059 pages, 0 lien cassé, 0 valeur vide. `git status` : seul `security.txt` (date), remis.
- Audit SEO : inchangé (0 doublon, 0 orpheline, sitemap = pages indexables ; titres > 70 car. 361, descriptions < 70 car. 22).

**Correction faite**
- Aucune (points restants hors autonomie). Seul le journal est commité.

**Rotation sites d'entreprises — 3e tour** (30 fiches de `dale-geneve` à `dm-surfaces`)
- En panne (toutes déjà connues) : departement-de-medecine-genetique-et-developpement-unige (medgen.unige.ch inexistant), departement-de-physiologie-unil (404), departement-economie-sport-vaud et dgmr-vaud (liens vd.ch → 404).
- Éclairci : demhosa — http://www.demhosa.ch/ redirige vers www.incabloc.ch (200). Cohérent avec la fiche (« département d'Incabloc SA ») ; les anciennes sociétés Demhosa SA sont radiées, mais l'activité continue chez Incabloc. Lien publié utilisable ; le remplacer par incabloc.ch serait plus propre (à valider).
- Non vérifiables : darwin-airline (406 ; société en faillite, déjà signalée), decors-guilloches (500) et dm-surfaces (503) côté serveur ; departement-chemie-universitat-basel (« connection reset » du proxy de la session).
- OK (200) : 12. Sans lien publié : 9.
- Reprise au prochain passage : première fiche après `dm-surfaces`.

**Actions humaines requises**
- Inchangées (cf. 29.12) : lien Queloz (quelozsa.ch) et notice Mérusa à valider ; textes d'introduction des thèmes ; liens des sociétés actives et des institutions publiques à mettre à jour.
