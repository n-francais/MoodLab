# MOODLAB --- Cahier des spécifications fonctionnelles et techniques

**Version :** 1.0\
**Type :** Application web créative assistée par IA\
**Statut :** Spécification initiale\
**Objectif :** Portfolio développeuse --- démonstrateur de produit
numérique

------------------------------------------------------------------------

## 1. Vision du produit

MOODLAB est un laboratoire créatif numérique qui transforme une
intention --- une idée, une émotion, quelques mots ou une référence
visuelle --- en une direction artistique exploitable.

L'utilisateur décrit ce qu'il souhaite exprimer (par exemple « une
soirée d'été méditerranéenne, chaleureuse et nostalgique »). MOODLAB lui
propose un univers visuel cohérent : palette chromatique, associations
typographiques, mots-clés d'ambiance, images d'inspiration et moodboard
éditable.

L'application ne doit pas se limiter à générer une image. Sa valeur
réside dans la construction d'un **système visuel cohérent**, que
l'utilisateur peut ajuster, sauvegarder et exporter.

### Proposition de valeur

-   Passer rapidement d'une idée abstraite à une direction artistique
    concrète.
-   Obtenir des propositions visuelles cohérentes et personnalisables.
-   Centraliser les éléments d'une recherche créative dans un même
    espace.
-   Produire une planche de présentation partageable.

### Public cible

-   Étudiants et professionnels du design.
-   Créateurs de contenu et indépendants.
-   Petites équipes marketing ou communication.
-   Toute personne qui prépare une identité visuelle, une campagne, un
    événement ou un projet créatif.

### Principes d'expérience

1.  **Inspirant :** l'interface doit donner envie d'explorer.
2.  **Contrôlable :** l'IA propose, l'utilisateur décide.
3.  **Cohérent :** les couleurs, typographies et visuels doivent
    raconter la même histoire.
4.  **Traçable :** les choix et modifications restent éditables.
5.  **Accessible :** les informations ne reposent jamais uniquement sur
    la couleur ou des effets visuels.

------------------------------------------------------------------------

## 2. Périmètre fonctionnel

### 2.1 Fonctionnalités du MVP

  -----------------------------------------------------------------------
  ID                Fonctionnalité    Description       Priorité
  ----------------- ----------------- ----------------- -----------------
  F01               Création d'un     Créer un espace   Must
                    projet            créatif avec un   
                                      nom et une        
                                      description       

  F02               Brief créatif     Saisir une idée,  Must
                                      une émotion, des  
                                      mots-clés et une  
                                      intention         

  F03               Génération        Générer une       Must
                    d'univers         direction         
                                      artistique        
                                      structurée à      
                                      partir du brief   

  F04               Palette de        Proposer 4 à 6    Must
                    couleurs          couleurs avec     
                                      noms, codes HEX   
                                      et rôles          

  F05               Suggestions       Proposer des      Must
                    typographiques    combinaisons de   
                                      polices et des    
                                      exemples de       
                                      hiérarchie        

  F06               Moodboard         Composer une      Must
                                      planche avec      
                                      couleurs, textes  
                                      et images         

  F07               Édition           Modifier,         Must
                                      déplacer,         
                                      supprimer et      
                                      réorganiser les   
                                      éléments          

  F08               Sauvegarde        Enregistrer un    Must
                                      projet et         
                                      retrouver son     
                                      état              

  F09               Export            Exporter le       Must
                                      moodboard en PNG  
                                      ou PDF            

  F10               Génération        Générer des       Should
                    d'images IA       visuels           
                                      d'inspiration à   
                                      partir du brief   

  F11               Historique        Retrouver les     Should
                                      versions générées 
                                      et les            
                                      modifications     

  F12               Partage           Créer un lien de  Could
                                      consultation en   
                                      lecture seule     
  -----------------------------------------------------------------------

**Périmètre recommandé pour la première version :** F01 à F09. La
génération d'images par IA doit être ajoutée derrière une interface de
service indépendante afin de pouvoir changer de fournisseur sans
réécrire l'application.

### 2.2 Hors périmètre initial

-   Éditeur graphique professionnel comparable à Photoshop ou Figma.
-   Création automatique d'une identité de marque complète avec logo
    final.
-   Collaboration multi-utilisateur en temps réel.
-   Application mobile native.
-   Entraînement ou hébergement d'un modèle d'IA propriétaire.

------------------------------------------------------------------------

## 3. Parcours utilisateur principal

### Parcours A --- Créer un univers

1.  L'utilisateur ouvre MOODLAB.
2.  Il crée un nouveau projet.
3.  Il saisit un brief : sujet, ambiance, mots-clés et éventuelles
    contraintes.
4.  Il lance la génération.
5.  L'application affiche une direction artistique comprenant :
    -   un titre d'univers ;
    -   une courte description ;
    -   des mots-clés ;
    -   une palette de couleurs ;
    -   deux ou trois associations typographiques ;
    -   des suggestions visuelles.
6.  L'utilisateur conserve ou régénère certains éléments.
7.  Il ajoute les éléments choisis à son moodboard.
8.  Il personnalise la composition.
9.  Il sauvegarde puis exporte sa planche.

### Parcours B --- Modifier une proposition

1.  L'utilisateur ouvre un projet existant.
2.  Il sélectionne une couleur, une police ou une image.
3.  Il peut modifier, remplacer, supprimer ou verrouiller l'élément.
4.  Il peut demander une alternative à l'IA pour un élément précis.
5.  La modification est sauvegardée sans écraser les autres choix.

### Parcours C --- Exporter

1.  L'utilisateur ouvre l'aperçu du moodboard.
2.  Il choisit le format et le ratio.
3.  Il vérifie le rendu.
4.  Il exporte la planche.
5.  Le fichier contient le titre du projet, les éléments visuels et, si
    souhaité, les références typographiques et les codes couleurs.

------------------------------------------------------------------------

## 4. Spécifications fonctionnelles détaillées

### 4.1 Brief créatif

Champs proposés :

  -----------------------------------------------------------------------
  Champ                   Type                    Règle
  ----------------------- ----------------------- -----------------------
  Nom du projet           Texte                   Obligatoire, 3 à 80
                                                  caractères

  Description             Texte long              Obligatoire, 20 à 1 000
                                                  caractères

  Ambiance                Mots-clés               1 à 8 mots-clés

  Domaine                 Liste                   Libre, mode, événement,
                                                  éditorial, marque,
                                                  décoration, autre

  Couleurs à privilégier  Couleurs                Facultatif

  Couleurs à éviter       Couleurs                Facultatif

  Style                   Liste/mots-clés         Minimaliste, rétro,
                                                  éditorial, futuriste,
                                                  organique, etc.

  Public cible            Texte                   Facultatif
  -----------------------------------------------------------------------

Le formulaire doit accepter une demande simple. Les champs avancés
restent facultatifs afin de ne pas ralentir la création.

### 4.2 Génération de direction artistique

La génération retourne un objet structuré, pas un simple paragraphe.

Structure conceptuelle :

``` json
{
  "title": "Été analogique",
  "description": "Une atmosphère solaire, nostalgique et spontanée.",
  "keywords": ["solaire", "grain argentique", "méditerranéen"],
  "palette": [
    {
      "name": "Sable chaud",
      "hex": "#D9B88F",
      "role": "background"
    }
  ],
  "typography": [
    {
      "role": "heading",
      "fontFamily": "Exemple Serif",
      "reason": "Apporte une sensation éditoriale."
    }
  ],
  "imagePrompts": [
    "Photographie argentique d'une terrasse méditerranéenne..."
  ]
}
```

Les valeurs ci-dessus sont des exemples de structure et non des
résultats garantis.

**Règles métier :** - Une génération doit produire une palette
suffisamment contrastée pour être utilisable. - Les rôles de couleurs
doivent être explicites : fond, surface, texte, accent, secondaire. -
Les polices proposées doivent provenir d'un catalogue autorisé et
réellement disponible. - Les réponses de l'IA doivent être validées côté
serveur avant affichage. - En cas de réponse invalide ou
d'indisponibilité du fournisseur, afficher un message compréhensible et
permettre de réessayer. - L'utilisateur doit pouvoir modifier chaque
proposition indépendamment.

### 4.3 Palette de couleurs

Chaque couleur possède : - un nom ; - une valeur HEX ; - un rôle ; - une
action de copie ; - une action de remplacement ; - un indicateur de
contraste avec les couleurs de texte principales.

Prévoir une génération alternative de palette et une modification
manuelle via sélecteur de couleur.

### 4.4 Typographies

Pour chaque combinaison : - nom de la famille ; - rôle (titre,
sous-titre, corps, accent) ; - aperçu typographique ; - justification de
l'association ; - lien ou référence vers la source de la police ; -
bouton pour appliquer la combinaison au moodboard.

Ne proposer que des polices dont la licence et les conditions
d'utilisation sont compatibles avec l'usage prévu. Google Fonts peut
constituer le catalogue initial.

### 4.5 Éditeur de moodboard

Le moodboard est une surface de composition libre, avec une grille
d'alignement facultative.

Types d'éléments : - image ; - bloc de couleur ; - texte ; - titre ; -
échantillon typographique ; - forme simple.

Actions : - ajouter ; - sélectionner ; - déplacer ; - redimensionner ; -
modifier ; - dupliquer ; - supprimer ; - verrouiller ; - réordonner les
calques.

Exigences : - affichage d'un état vide guidant l'utilisateur ; -
sauvegarde explicite ou automatique avec indicateur de statut ; -
raccourcis clavier essentiels si l'éditeur le permet ; - comportement
utilisable sur écran tactile, au minimum en mode consultation et édition
simplifiée.

### 4.6 Génération d'images IA

L'utilisateur peut demander une image à partir : - du brief initial ; -
d'un élément du moodboard ; - d'un prompt personnalisé.

Chaque génération doit afficher son état : en attente, en cours,
terminée ou en erreur.

Prévoir : - limitation de taille et de nombre de générations ; -
validation des prompts ; - stockage des images et de leurs métadonnées
; - suppression d'une image ; - indication claire des contenus générés
par IA ; - gestion des coûts et quotas du fournisseur.

### 4.7 Export

Formats MVP : - PNG haute résolution ; - PDF au format A4 paysage ou
portrait.

Options : - nom de la planche ; - format ; - fond clair ou sombre ; -
inclusion ou non des codes HEX et références typographiques.

Le rendu exporté doit être fidèle à l'aperçu et ne doit pas dépendre de
captures d'écran de mauvaise qualité.

------------------------------------------------------------------------

## 5. Règles métier et cas limites

-   Un projet appartient à un seul utilisateur dans le MVP.
-   Un projet ne peut être exporté que s'il contient au moins un
    élément.
-   Une génération IA ne doit jamais écraser une version existante sans
    action explicite.
-   Une erreur de génération ne doit pas supprimer le brief.
-   Les images importées doivent être contrôlées (type MIME, taille et
    dimensions).
-   Les couleurs doivent être stockées sous une forme normalisée.
-   Les exports doivent être déclenchés côté client ou via un service
    dédié, sans exposer de clé secrète.
-   Les éléments supprimés doivent être retirés de la composition et
    leurs fichiers associés traités selon une politique de conservation
    définie.

------------------------------------------------------------------------

## 6. Architecture technique proposée

### 6.1 Stack indicative

  Couche             Proposition
  ------------------ -----------------------------------------------------------
  Front-end          Next.js, React, TypeScript
  UI                 Tailwind CSS et composants accessibles
  Éditeur            Konva.js ou Fabric.js
  Back-end           API Next.js ou service Java Spring Boot
  Base de données    PostgreSQL
  ORM                Prisma si back-end TypeScript
  Authentification   Auth.js ou fournisseur équivalent
  IA texte           API de modèle de langage via adaptateur serveur
  IA image           Fournisseur de génération d'images via adaptateur serveur
  Stockage           Stockage objet compatible S3
  Export             Génération PNG/PDF côté client ou serveur
  Tests              Vitest, Playwright
  Déploiement        Vercel + PostgreSQL et stockage externe

Cette stack est une proposition. Il faut retenir une seule architecture
cohérente au démarrage. Pour valoriser Java, le back-end peut être
réalisé avec Spring Boot et exposer une API REST au front-end Next.js.

### 6.2 Architecture logique

``` text
Navigateur
   |
   v
Application Next.js
   |-- Interface et éditeur de moodboard
   |-- Gestion de session
   |-- Appels API
   |
   v
API applicative
   |-- Authentification et autorisations
   |-- Projets et moodboards
   |-- Génération de direction artistique
   |-- Gestion des médias
   |-- Export
   |
   +---- PostgreSQL
   |
   +---- Stockage objet
   |
   +---- Adaptateur IA texte
   |
   +---- Adaptateur IA image
```

### 6.3 Modules applicatifs

-   `auth` : inscription, connexion, session et autorisations.
-   `projects` : création, lecture, modification et suppression des
    projets.
-   `briefs` : validation et versionnement des briefs.
-   `creative-generation` : orchestration des appels IA et validation
    des sorties.
-   `palettes` : couleurs et règles de contraste.
-   `typography` : catalogue et associations de polices.
-   `moodboards` : composition, calques et sauvegarde.
-   `media` : import, stockage et suppression des médias.
-   `exports` : génération des fichiers.
-   `sharing` : liens publics en lecture seule, si retenus.

------------------------------------------------------------------------

## 7. Modèle de données initial

### User

-   `id` : UUID, clé primaire
-   `email` : unique
-   `password_hash` ou identifiant fournisseur
-   `created_at`
-   `updated_at`

### Project

-   `id` : UUID
-   `user_id` : FK User
-   `name`
-   `description`
-   `domain`
-   `created_at`
-   `updated_at`

### CreativeBrief

-   `id` : UUID
-   `project_id` : FK Project
-   `content`
-   `keywords` : JSON
-   `constraints` : JSON
-   `version`
-   `created_at`

### ArtDirection

-   `id` : UUID
-   `project_id` : FK Project
-   `brief_id` : FK CreativeBrief
-   `title`
-   `description`
-   `keywords` : JSON
-   `generation_status`
-   `created_at`

### PaletteColor

-   `id` : UUID
-   `art_direction_id` : FK ArtDirection
-   `name`
-   `hex`
-   `role`
-   `position`

### TypographyPairing

-   `id` : UUID
-   `art_direction_id` : FK ArtDirection
-   `heading_font`
-   `body_font`
-   `rationale`

### Moodboard

-   `id` : UUID
-   `project_id` : FK Project
-   `name`
-   `canvas_settings` : JSON
-   `created_at`
-   `updated_at`

### MoodboardElement

-   `id` : UUID
-   `moodboard_id` : FK Moodboard
-   `type`
-   `content` : JSON
-   `position_x`
-   `position_y`
-   `width`
-   `height`
-   `z_index`
-   `locked`

### MediaAsset

-   `id` : UUID
-   `project_id` : FK Project
-   `storage_key`
-   `mime_type`
-   `size_bytes`
-   `source` : upload ou IA
-   `prompt` : nullable
-   `created_at`

Les relations exactes et les champs JSON devront être affinés lors de la
conception UML et du choix de l'éditeur.

------------------------------------------------------------------------

## 8. API REST indicative

  -----------------------------------------------------------------------------------------
  Méthode                 Route                                     Rôle
  ----------------------- ----------------------------------------- -----------------------
  POST                    `/api/projects`                           Créer un projet

  GET                     `/api/projects`                           Lister les projets de
                                                                    l'utilisateur

  GET                     `/api/projects/{id}`                      Consulter un projet

  PATCH                   `/api/projects/{id}`                      Modifier un projet

  DELETE                  `/api/projects/{id}`                      Supprimer un projet

  POST                    `/api/projects/{id}/briefs`               Enregistrer un brief

  POST                    `/api/projects/{id}/generate-direction`   Générer une direction
                                                                    artistique

  POST                    `/api/projects/{id}/generate-image`       Demander une image IA

  GET                     `/api/projects/{id}/moodboard`            Charger le moodboard

  PUT                     `/api/moodboards/{id}`                    Sauvegarder la
                                                                    composition

  POST                    `/api/moodboards/{id}/export`             Générer un export

  POST                    `/api/projects/{id}/share`                Créer un lien de
                                                                    partage, si activé
  -----------------------------------------------------------------------------------------

Les routes doivent vérifier l'identité et la propriété de la ressource à
chaque requête.

------------------------------------------------------------------------

## 9. Sécurité, confidentialité et conformité

-   Ne jamais exposer les clés API IA dans le navigateur.
-   Vérifier les droits d'accès à chaque projet, média et export.
-   Valider les fichiers envoyés et limiter leur taille.
-   Limiter les appels IA par utilisateur et par période.
-   Prévoir des délais d'expiration et une gestion des erreurs.
-   Éviter de transmettre des données personnelles inutiles aux
    fournisseurs IA.
-   Documenter les données envoyées aux services externes.
-   Permettre la suppression du compte et des contenus associés.
-   Prévoir une politique de conservation des fichiers et exports.
-   Protéger les liens de partage par des jetons non prédictibles et
    révocables.

------------------------------------------------------------------------

## 10. Exigences non fonctionnelles

  -----------------------------------------------------------------------
  Domaine                             Exigence
  ----------------------------------- -----------------------------------
  Performance                         Afficher rapidement les projets et
                                      charger les images progressivement

  Fiabilité                           Une erreur IA ne doit pas corrompre
                                      le projet

  Accessibilité                       Navigation clavier, contrastes
                                      suffisants, libellés explicites

  Responsive                          Expérience complète sur ordinateur,
                                      consultation confortable sur mobile

  Maintenabilité                      Modules séparés, typage strict,
                                      conventions documentées

  Observabilité                       Logs d'erreurs sans données
                                      sensibles

  Sécurité                            Contrôle d'accès serveur et
                                      validation des entrées

  UX                                  États de chargement, erreurs,
                                      succès et confirmation des actions
                                      destructives
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 11. Tests et critères d'acceptation

### Tests fonctionnels essentiels

-   Un utilisateur peut créer, modifier et supprimer son projet.
-   Un utilisateur ne peut pas consulter le projet d'un autre
    utilisateur.
-   Un brief valide déclenche une génération et affiche un résultat
    structuré.
-   Une réponse IA invalide est gérée sans plantage.
-   Les couleurs peuvent être copiées et modifiées.
-   Les éléments du moodboard peuvent être déplacés et sauvegardés.
-   Après rechargement, la composition est restaurée.
-   Un export PNG et PDF est lisible et fidèle à l'aperçu.
-   Une image trop volumineuse ou d'un type interdit est refusée.
-   Les erreurs réseau affichent une possibilité de reprise.

### Tests techniques

-   Tests unitaires des validations et règles métier.
-   Tests d'intégration des routes API et de l'accès aux données.
-   Tests des adaptateurs IA avec réponses simulées.
-   Tests end-to-end du parcours « brief → génération → moodboard →
    export ».
-   Tests de sécurité sur l'accès aux ressources d'un autre utilisateur.

### Définition de terminé

Une fonctionnalité est terminée lorsque son comportement nominal, ses
erreurs principales, ses tests et sa documentation sont présents.

------------------------------------------------------------------------

## 12. Découpage de réalisation

  -----------------------------------------------------------------------
  Lot                     Contenu                 Livrable
  ----------------------- ----------------------- -----------------------
  1\. Cadrage             Personas, user stories, Cahier des charges
                          parcours et règles      
                          métier                  

  2\. Conception          Wireframes, design      Dossier de conception
                          system, UML, modèle     
                          relationnel             

  3\. Socle               Projet,                 Application initialisée
                          authentification, base  
                          de données, CI          

  4\. Brief               Formulaire et           Brief fonctionnel
                          validation              

  5\. Génération          Direction artistique    Premier résultat IA
                          structurée, palettes et 
                          typographies            

  6\. Moodboard           Canvas, éléments,       Éditeur utilisable
                          édition et sauvegarde   

  7\. Médias              Import et génération    Bibliothèque visuelle
                          d'images                

  8\. Export              PNG et PDF              Fichiers
                                                  téléchargeables

  9\. Qualité             Tests, accessibilité,   Version stabilisée
                          sécurité, corrections   

  10\. Livraison          Déploiement,            Produit public
                          documentation,          
                          démonstration           
  -----------------------------------------------------------------------

### Ordre conseillé pour un MVP solo

Commencer par un brief, une génération simulée ou déterministe et un
moodboard éditable. Brancher ensuite un fournisseur IA réel. Cette
approche permet de développer et tester l'application sans dépendre dès
le premier jour du coût ou de la disponibilité d'une API externe.

------------------------------------------------------------------------

## 13. Livrables attendus pour le portfolio

-   Dépôt Git avec historique de commits lisible.
-   README avec présentation, installation, architecture et captures.
-   Cahier des charges et user stories.
-   Diagramme de cas d'utilisation.
-   Diagramme de classes ou modèle de domaine.
-   Modèle conceptuel/logique de données.
-   Maquettes Figma.
-   Documentation des endpoints.
-   Tests automatisés.
-   Application déployée avec compte de démonstration ou données de
    démonstration.
-   Courte vidéo de démonstration.
-   Retour d'expérience : choix techniques, difficultés, limites et
    évolutions possibles.

### Indicateurs de réussite

-   Un nouvel utilisateur comprend le principe sans explication
    extérieure.
-   Il peut produire un premier moodboard en quelques minutes.
-   Il peut modifier les propositions sans perdre son travail.
-   L'export est présentable dans un contexte professionnel.
-   Le projet démontre une vraie maîtrise du front-end, de la
    persistance, des API et de l'intégration IA.

------------------------------------------------------------------------

## 14. Évolutions possibles

-   Collaboration en temps réel sur un moodboard.
-   Commentaires et annotations.
-   Bibliothèque de styles partagée.
-   Import d'une image de référence pour en extraire une palette.
-   Génération de variantes cohérentes d'un même univers.
-   Historique visuel avec comparaison de versions.
-   Présentation publique de moodboards.
-   Accessibilité renforcée avec simulation de daltonisme et
    vérification de contraste.

------------------------------------------------------------------------

## 15. Risques et décisions à prendre

  -----------------------------------------------------------------------
  Risque                              Réponse proposée
  ----------------------------------- -----------------------------------
  Résultats IA incohérents            Sortie structurée, validation et
                                      possibilité d'édition

  Coût des images IA                  Quotas, génération à la demande et
                                      mode démo

  Éditeur trop complexe               Limiter les types d'éléments du MVP

  Export dégradé                      Tester le rendu sur plusieurs
                                      navigateurs et formats

  Polices indisponibles               Utiliser un catalogue contrôlé

  Dépendance à un fournisseur         Passer par des
                                      interfaces/adaptateurs
  -----------------------------------------------------------------------

**Décisions à valider avant développement :** 1. Next.js seul ou
Next.js + Spring Boot. 2. Fournisseur IA texte et fournisseur IA image.
3. Éditeur basé sur Konva.js ou Fabric.js. 4. Authentification dès le
MVP ou mode local de démonstration d'abord. 5. Partage public inclus ou
reporté.

------------------------------------------------------------------------

## 16. Résumé du produit

MOODLAB doit être présenté comme un **studio de direction artistique
assisté par IA**, et non comme un simple générateur de palettes.

Son intérêt technique repose sur l'orchestration de services IA, la
validation de données générées, un éditeur visuel interactif, la gestion
de médias, la persistance et l'export. Son intérêt produit repose sur
une expérience claire : transformer une intention créative en une
planche visuelle cohérente et modifiable.
