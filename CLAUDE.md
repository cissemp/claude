# Routines cloud — contexte et décisions

Ce dépôt sert de support aux tâches planifiées cloud Claude Code (« routines ») du propriétaire. Il est **public** : n'y ajoutez jamais d'adresse email, de numéro de téléphone ou de donnée personnelle non nécessaire (les CV générés dans `candidatures/` sont publics par choix, pour que leur lien de téléchargement fonctionne).

Ce fichier documente les décisions prises sur les routines, pour qu'une session — depuis le PC, le web (claude.ai/code) ou l'appli mobile — puisse les modifier sans défaire une règle validée. **Le prompt d'une routine est stocké dans la routine elle-même, pas dans ce dépôt** : on le lit et on le modifie avec l'outil `RemoteTrigger` (`get` puis `update`), ou à la main sur https://claude.ai/code/routines. Après toute modification de règle, mettez ce fichier à jour.

## Routines

| Routine | ID | Rôle |
|---|---|---|
| Job Scanner IT | `trig_01P8xx49DrEck9VUA4Vx4pUv` | Recherche quotidienne d'offres DSI / CDO / IA, brouillons de candidature Gmail, synthèse par email Brevo |
| Revue de Presse | `trig_018rUcBKWChu9JX79gtwF8ek` | Revue de presse quotidienne envoyée par email via Brevo (historique : `revue_de_presse_history.json`) |

Toutes deux : environnement cloud « Default » (`env_0126uyhFzMfoEZ7JREybwfSp`), dépôt `cissemp/claude`, modèle `claude-sonnet-5`.

## Fichiers du dépôt

| Fichier | Usage |
|---|---|
| `CV_MCissé.pdf` | CV de référence, relu à CHAQUE exécution de Job Scanner. Pour le mettre à jour : remplacer le fichier (même nom exact, avec accent) via GitHub « Add file → Upload files ». Si le nom change, mettre à jour le prompt. |
| `job_history.json` | Anti-doublons de Job Scanner : `{url, titre, entreprise, date_envoi, candidature_preparee, contact_email}` (les 2 derniers champs absents des anciennes entrées = `false`/`null`). |
| `revue_de_presse_history.json` | Anti-doublons de la Revue de Presse. |
| `candidatures/AAAA-MM-JJ/` | CV adaptés en PDF, servis par leur URL raw GitHub dans les brouillons de candidature. |

## Contraintes de l'environnement cloud (constatées)

- `WebFetch` est bloqué (`EGRESS_BLOCKED`) vers presque tous les sites : Google Drive, Indeed, LinkedIn, APEC, HelloWork, Welcome to the Jungle, Glassdoor, google.com… Seul `WebSearch` fonctionne pour le web. Tout fichier nécessaire doit être dans le dépôt (d'où le CV ici, et non sur Google Drive).
- L'app GitHub « Claude » (claude.ai → Connecteurs → Intégration GitHub) doit avoir accès à `cissemp/claude`, sinon push en `403` et runs refusés (`github_repo_access_denied`).
- `git push` peut être rejeté (sandbox en HEAD détaché) : `git fetch origin main` puis `git push origin HEAD:main`.
- Nom de fichier accentué (`CV_MCissé.pdf`) : `Read` peut échouer (normalisation Unicode) → copier vers un nom ASCII puis relire. Tous les fichiers générés sont nommés en ASCII.
- PDF en Python : `pip install` global casse (`cryptography`/`_cffi_backend`) → venv isolé `python3 -m venv /tmp/cv_venv && /tmp/cv_venv/bin/pip install -q fpdf2`. Police `Helvetica` core : pas de `€` (→ `EUR`) ni de puces Unicode (→ `-`) ; `pdf.set_x(pdf.l_margin)` après un `multi_cell` pleine largeur.
- Brevo (compte gratuit) : pas d'envoi transactionnel simple → `templates_create_smtp_template` puis `templates_send_test_template`. `attachmentUrl` échoue toujours (`500 Invalid Request`) → pas de pièce jointe Brevo. Toujours relire le template (`templates_get_smtp_template`) : le HTML ne doit pas être échappé (`&lt;div`).

## Job Scanner IT — règles validées

**Horaire** : cron `30 6 * * *` en UTC = 7h30 Paris l'hiver, 8h30 l'été. L'API accepte maintenant le préfixe `CRON_TZ=Europe/Paris` : passer à `CRON_TZ=Europe/Paris 30 7 * * *` éviterait le changement manuel aux changements d'heure (pas encore fait).

**Brief de recherche** : postes DSI, CDO, Directeur/Responsable IA, VP Technology / IT Director, Directeur Transformation Digitale ; niveau Codir / N-1 DG ; priorité Énergie / Utilities / Industrie, ouvert aux grands groupes et ETI ; Île-de-France uniquement ; CDI uniquement ; 5 offres max, classées par % d'adéquation.

**Étapes du prompt** : 1 lecture du CV (obligatoire, sinon aucun envoi) → 2 lecture de l'historique → 3 recherche → 3bis contact + candidature pour chaque offre → 4 rapport HTML → 5 email de synthèse Brevo (même si 0 offre) → 6 mise à jour de l'historique + commit/push.

**Sélection des offres (étape 3)** — réglage final du 17/08/2026, après plusieurs runs à 0 offre :
- Anti-doublon : exclure les URL envoyées il y a moins de 15 jours.
- Fraîcheur ≤ 14 jours, avec **présomption favorable** : signal de date propre à l'offre > 14 j → exclue ; ≤ 14 j → retenue (« confirmée ») ; aucun signal → retenue mais marquée « fraîcheur non confirmée » et classée après. Ne JAMAIS utiliser la date d'une page catégorie/agrégateur (c'est la date d'indexation du listing).
- Garde-fou absolu : tout indice, même incident, d'une publication > 1 mois → exclusion immédiate, y compris si une candidature était déjà préparée.
- Validité des liens (absolue) : recherche de vérification dédiée par offre ; exclure les offres pourvues/closes/expirées ou non confirmées en ligne ; lien direct vers la fiche de poste uniquement (pas de page de résultats, d'accueil ou d'agrégateur secondaire) ; ne jamais inventer ni modifier une URL.
- Moins de 5 offres plutôt qu'une offre douteuse ; à 0 offre, envoyer quand même un email court.

**Adresse de contact (3bis.1)** — trois conditions cumulatives : (1) l'adresse apparaît littéralement dans un résultat `WebSearch` de l'exécution en cours ; (2) elle est liée à l'offre ou au recrutement de l'entreprise ; (3) la source (URL + extrait) est citée. Sources interdites : historique, autres fichiers du dépôt, git, CV, sessions précédentes, mémoire, toute déduction de type prénom.nom@. Au moins 2 requêtes avant de conclure. Sans adresse valide : **repli**, le brouillon est adressé au candidat lui-même (`contact_email: null` dans l'historique).

**Candidature (3bis.2 à 3bis.5)** — un brouillon pour CHAQUE offre retenue :
- Lettre formelle de cadre dirigeant, fondée uniquement sur des éléments réels du CV (jamais d'invention).
- CV adapté en PDF (reformulation et mise en avant, jamais de fabrication), nommé `CV_Mohamed_Cisse_[Entreprise-slug].pdf`, dans `candidatures/AAAA-MM-JJ/`, poussé AVANT la création du brouillon. Méthode actuelle : script `fpdf2` (repli `reportlab`, puis CV original). *Évolution demandée : générer ce CV avec le skill `mon-cv` — en attente du contenu du skill.*
- Lien CV = URL `https://raw.githubusercontent.com/cissemp/claude/main/candidatures/...` uniquement (200, sans redirection, `application/octet-stream` → téléchargement direct). Interdits : `github.com/.../blob` ou `/raw` (302), jsDelivr (ouvre le PDF), raccourcisseurs, Drive. Vérifier avec `curl -sSI`. Pas de pièce jointe.
- **Brouillon Gmail uniquement** (`create_draft`), jamais d'envoi (`send_message`/`reply`/`forward` interdits), un seul destinataire, pas de cc/bcc, objet sans préfixe, aucun encart « brouillon » dans le corps.
- Design : couleurs et ton de l'entreprise trouvés par `WebSearch` (sinon palette cohérente avec le secteur, jamais présentée comme officielle), wordmark texte, pictogramme sectoriel emoji, accroche personnalisée, cartes de points forts (chiffres réels du CV). Pas de logo ni d'image, pas d'imitation de communication officielle. HTML email : tables, styles inline, 640 px max, couleur de repli avant chaque dégradé.
- Bouton : pastille rouge `#d32f2f` « PDF » en HTML/CSS (pas d'emoji 📄), puis le texte exact « Télécharger le CV ».
- Note finale obligatoire, texte exact : « Cette candidature tout comme ce mail sont déclenchés par l'agent IA de Mohamed Cissé. »
- Vérification par `get_draft` (HTML non échappé, bon destinataire, pastille présente) ; sinon `delete_draft` puis recréation. La réécriture des liens par Gmail (`google.com/url?q=<URL raw>`) n'est pas une erreur.

**Rapport de synthèse (étapes 4-5)** : HTML soigné, « 🎯 Top N Offres d'Emploi – DSI / CDO / IA », par offre : tableau (poste, entreprise, lieu, salaire, source, lien), compétences, résumé en 5 lignes, analyse d'adéquation (avec statut de fraîcheur), ligne « 📧 Candidature » (recruteur + source / repli / échec), puis section « 📊 Synthèse ». Expéditeur « Offres d'emploi », template « Job Scanner - AAAA-MM-JJ ».

## Tester une routine

`RemoteTrigger action=run` ignore tout prompt passé en paramètre : il relance toujours le prompt stocké. Pour un test qui dévie du comportement normal : `update` vers un prompt « MODE TEST » (sujets et templates préfixés `[TEST]`, pas de mise à jour de l'historique) → `run` → `update` de retour vers le prompt de production. Vérifier `next_run_at` avant, pour qu'un run automatique ne tombe pas pendant le test. Diagnostiquer avec `list_runs` puis `get_run_log`.
