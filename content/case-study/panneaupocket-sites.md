---
title: "PanneauPocket - Sites auto‑générés"
lastModified: "2026-12-02"
date: "2026-12-02"

# Params
metaDescription: "PanneauPocket - Conception d'un générateur de sites web accessibles pour les collectivités"
description: "Concevoir et développer un générateur de sites web accessibles et personnalisables, permettant aux collectivités locales de créer leur présence en ligne en un clic depuis leur espace habituel."
websiteUrl: https://www.panneaupocket.com/
clients: PanneauPocket
size: 6 mois
services: ["Accompagnement", "Développement", "Accessibilité"]
terms: ["symfony", "react", "astro", "strapi", "docker", "kubernetes"]
members: ["njacquot", "pmoreau", "bleveque", "equentin", "eflahaut"]
images: ["content/images/casestudies/panneaupocket-sites/site-genere-macbook.jpg"]
---

## Le contexte du projet

Fondée en 2017 et basée à Lyon, [PanneauPocket](https://www.panneaupocket.com/) est **l'application mobile d'information
et d'alertes n°1 en France** pour les collectivités territoriales (mairies, intercommunalités, gendarmeries, syndicats).
L'outil permet aux élus de diffuser facilement des informations et alertes à leurs administrés : actualités locales,
événements et notifications push en temps réel.

Rendre la communication publique **accessible à tous les territoires**, jusqu'aux plus petites communes rurales : c'est
l'engagement fondateur de PanneauPocket. Or, de nombreuses collectivités ne disposent toujours pas de site internet,
faute de temps, de budget ou de compétences.

[Cliente d'Elao depuis plusieurs années](../case-study/panneaupocket.md), PanneauPocket nous a de nouveau sollicités
pour concevoir un outil permettant à ces collectivités de **générer leur site internet en un clic**, directement depuis
l'espace qu'elles utilisent déjà au quotidien.

<figure>
    <img src="../images/casestudies/panneaupocket-sites/site-genere.jpg" alt="Exemple d'un site de collectivité généré avec PanneauPocket">
    <figcaption>
      <span class="figure__legend">Exemple d'un site généré avec PanneauPocket</span>
    </figcaption>
</figure>

## L'expertise Elao déployée pour PanneauPocket

### Une équipe mixte dès le premier jour

Dès le lancement du projet, le client a souhaité que Baptiste, développeur au sein de PanneauPocket, **rejoigne l'équipe
Elao**. Un choix pertinent que nous avons pleinement accompagné : plutôt que de recevoir un outil clé en main à la fin du
développement, PanneauPocket a pu **le construire avec nous**. Baptiste a participé aux choix d'architecture, au
développement des fonctionnalités et aux revues de code.

> La collaboration s'est très bien passée. J'ai eu l'occasion de participer à la conception d'un nouveau projet, ce qui
> m'a beaucoup appris. Travailler avec Benjamin, Nathan et Paul-Émile m'a permis de découvrir une autre façon d'aborder
> un projet, de sa conception jusqu'à son développement.
> <cite>Baptiste, développeur PanneauPocket</cite>

Ce travail au quotidien lui a permis de comprendre non seulement le fonctionnement de l'outil, mais aussi **les raisons
derrière chaque décision technique**. À la fin de notre intervention, la reprise s'est ainsi faite naturellement :
Baptiste connaissait déjà le code, ses conventions et ses points d'attention, ce qui permet aujourd'hui à PanneauPocket
de faire évoluer le produit **en toute autonomie**.

## Le produit : un site pour une collectivité en un clic

### Le choix le plus structurant : comment servir des milliers de sites ?

La principale difficulté du projet a été de déterminer comment générer et servir les sites des collectivités. Générer
un site statique par commune ? Rendre les pages à la demande ? Avec quelle infrastructure, et quel niveau de cache ?

Deux exigences ont guidé nos choix. D'abord, **la fraîcheur des contenus** : une alerte publiée par une collectivité
doit apparaître sur son site sans délai. Ensuite, **l'isolation vis-à-vis du back-office** : un site de collectivité est
un service public, il ne doit pas tomber si l'outil de gestion rencontre un incident.

Nous avons retenu un **rendu côté serveur (SSR) avec Astro** : chaque page est générée à la demande à partir des données
de la collectivité. Une seule application sert ainsi l'ensemble des sites, et chaque publication est visible
immédiatement, sans reconstruction de site ni mécanisme de purge à orchestrer.

Pour l'isolation, nous avons placé entre le back-office et les sites une brique dédiée : **Strapi**. Toutes les données
nécessaires à l'affichage (configuration, contenus, menus, pages, météo…) y sont copiées. Les sites ne lisent que
Strapi, jamais la base du back-office : si ce dernier est indisponible, les sites continuent de fonctionner normalement,
seules les nouvelles publications attendent leur retour.

### Une architecture en trois briques

- **Le back-office**, construit sur l'application [Symfony](../term/symfony.md) existante de PanneauPocket. Les
  collectivités y gèrent la création de leur site, sa configuration graphique, leurs pages et leur nom de domaine, dans
  l'environnement qu'elles connaissent déjà. Le code suit l'architecture en couches déjà en place (domaine, application,
  infrastructure) et passe par un **bus de commandes** (un aiguilleur interne qui orchestre chaque action métier de façon
  isolée et fiable).
- **Strapi**, qui sert d'**API passerelle** : il stocke la configuration et les contenus de chaque site et les expose aux
  sites des collectivités.
- **Les sites des collectivités**, une application **Astro en SSR**, enrichie de composants [React](../term/react.md).

Côté front, un **middleware** identifie la collectivité à chaque requête à partir du nom de domaine appelé : un
sous-domaine de site.panneaupocket.fr ou un domaine personnalisé. Il charge la configuration du site correspondant, puis
les gabarits de header et de footer choisis par la collectivité sont chargés dynamiquement. **Une seule base de code
sert ainsi toutes les communes.**

### Une synchronisation à plusieurs vitesses

Toutes les données ne demandent pas la même réactivité. Nous avons donc mis en place **trois modes de synchronisation**
entre le back-office et Strapi :

- **En direct** : la création du site, l'enregistrement de chaque écran de configuration et les pages sont envoyés
  immédiatement à Strapi. La collectivité voit le résultat de ses réglages sans attendre.
- **En asynchrone, via Symfony Messenger** : la publication, la modification, l'archivage ou la suppression d'un panneau
  déclenchent automatiquement sa synchronisation. La collectivité continue de publier dans PanneauPocket comme
  d'habitude, et l'information arrive sur son site, sans double saisie.
- **Par tâches planifiées** : la météo et la fête du jour sont mises à jour chaque nuit, les contenus expirés sont
  retirés toutes les heures, et les messages envoyés par les habitants depuis le site (boîte à idées, signalements)
  remontent régulièrement vers les outils de la collectivité.

Enfin, avant chaque écriture, le back-office vérifie que le site existe bien dans Strapi : si ce n'est pas le cas, il
relance automatiquement une synchronisation complète.

### La création en un clic

Lorsqu'une collectivité clique pour lancer son site, le back-office enchaîne automatiquement **sa construction
complète** : sous-domaine (calculé à partir du nom de la commune et de son code postal), page d'accueil, menu,
configuration graphique, header, footer, communes voisines, liens vers les modules actifs et panneaux déjà publiés.

Une partie de la configuration repose sur des **valeurs par défaut cohérentes** : la police, le style des titres, ou
encore le menu (Accueil, Actualités, Agenda, complété de raccourcis vers les modules actifs de la mairie).

D'autres éléments sont **tirés au hasard** pour que chaque site ait une identité propre dès sa mise en ligne : une
palette de cinq couleurs, un motif de fond, une image de bannière et un modèle de header (parmi trois). L'ordre des
modules de la page d'accueil est également mélangé, avec quelques règles pour garder une page lisible : les actualités
restent toujours en tête. Ces tirages s'appuient sur des référentiels administrés par PanneauPocket (palettes, motifs,
images), ce qui garantit que chaque combinaison reste harmonieuse.

Enfin, tout ce que la mairie a déjà renseigné dans PanneauPocket est **repris automatiquement** : logo (également
utilisé comme favicon), réseaux sociaux, adresse e-mail de contact, coordonnées, collectivités rattachées et contenus
publiés. La mairie dispose ainsi immédiatement d'un site complet et présentable, qu'elle peut ensuite modifier à sa
guise.

<figure>
    <img src="../images/casestudies/panneaupocket-sites/creation-site.jpg" alt="Écrans de création d'un site depuis le back-office PanneauPocket : accueil, création en cours et confirmation de mise en ligne">
    <figcaption>
      <span class="figure__legend">Écrans de création d'un site depuis le back-office PanneauPocket</span>
    </figcaption>
</figure>

### Une personnalisation fine, sans compétence technique

Chaque commune peut adapter son site à son identité : polices du menu, des titres et du texte (parmi quatre familles),
couleurs, style des titres, ombres, arrondis, motif de fond, modèle de header et bannière avec son recadrage.

Côté front, ces choix sont traduits en **variables CSS** injectées dans la page, organisées en **couches de styles
(`@layer`)** pour que la personnalisation de la collectivité s'applique proprement par-dessus le thème de base. Seule la
police choisie est chargée, pour garder des pages légères. Le motif de fond est converti côté serveur en masque, ce qui
permet de le recolorer aux couleurs de la collectivité.

<figure>
    <img src="../images/casestudies/panneaupocket-sites/personnalisation.jpg" alt="Écrans de personnalisation du site dans le back-office et rendu sur le site public">
    <figcaption>
      <span class="figure__legend">Personnalisation du site dans le back-office et rendu sur le site public</span>
    </figcaption>
</figure>

### Des sites légers et interactifs

Astro permet de servir des pages majoritairement en HTML, en n'hydratant que les composants React qui en ont besoin
(**architecture en îlots**). Les modules de la page d'accueil se chargent lorsqu'ils deviennent visibles, les éléments
du header lorsque le navigateur est disponible. Cela permet de proposer de vraies fonctionnalités, sans alourdir les
pages : recherche dans les contenus du site, cartes interactives, visionneuse de documents PDF, ou formulaires de
contact, de boîte à idées et de signalement.

## L'accessibilité au cœur de la démarche

En amont du développement, PanneauPocket a fait appel à un prestataire spécialisé pour **auditer ses maquettes**. Cet
audit a permis d'adapter certains éléments générés afin de garantir la **conformité au RGAA**, quels que soient les
choix de présentation des collectivités.

La gestion des couleurs a été l'un des sujets majeurs. Les utilisateurs pouvant personnaliser l'ensemble des couleurs
de leur site, le résultat pouvait vite devenir illisible. Des palettes leur ont donc été proposées, ainsi qu'un
**mécanisme empêchant de sélectionner une couleur insuffisamment contrastée** avec celle déjà choisie. La couleur de
l'indicateur de focus est même calculée automatiquement à partir de ces choix, pour rester visible quelle que soit la
palette.

<figure>
    <img src="../images/casestudies/panneaupocket-sites/contraste-couleur.png" alt="Sélecteur de couleur affichant un message d'erreur : cette couleur n'est pas assez contrastée par rapport au blanc (contraste minimum requis : 4.5:1)">
    <figcaption>
      <span class="figure__legend">Message d'erreur si la couleur choisie n'est pas assez contrastée</span>
    </figcaption>
</figure>

Après le développement, Eva et Emmanuelle, formées à l'[accessibilité](../term/accessibilite.md), ont mené une **recette
dédiée** pour faire remonter les points de friction : lien d'évitement vers le contenu principal, annonce des contenus
dynamiques aux lecteurs d'écran, masquage des éléments décoratifs pour les technologies d'assistance, respect de la
préférence « réduire les animations » pour l'effet de parallaxe, etc.

Une partie de ces points reste à traiter et fait partie des prochains chantiers prévus.

## Une infrastructure industrialisée

Les applications sont conteneurisées avec [Docker](../term/docker.md) et déployées sur **Kubernetes** chez Scaleway, via
des charts Helm et ArgoCD. Le front tourne sur plusieurs réplicas pour assurer la continuité de service. La CI (GitHub
Actions) exécute le lint et les tests de chaque brique, et les mises en production sont déclenchées par la création
d'une version taguée.

## Où en est le projet aujourd'hui ?

Après une dernière phase de bêta-test, PanneauPocket accueille désormais ses premiers clients au compte-gouttes. **Une
file d'attente de 70 à 80 collectivités** s'est constituée afin de pouvoir créer leur site. Les premiers retours sont
positifs, et l'équipe PanneauPocket continue d'itérer sur le produit, en autonomie.

### En résumé

Ce projet illustre la façon dont nous aimons travailler avec nos clients : **construire ensemble plutôt que livrer**. En
intégrant Baptiste dès le premier jour, PanneauPocket s'est assuré une reprise en main naturelle de l'outil.

> Le code était clair et bien structuré, ce qui nous a permis de nous l'approprier rapidement et de poursuivre le
> développement sur des bases solides. Le fait d'avoir travaillé à vos côtés pendant la conception nous a aussi beaucoup
> aidés à comprendre les choix techniques et à être opérationnels plus vite.
> <cite>Baptiste, développeur PanneauPocket</cite>

Côté technique, le choix d'un rendu à la demande avec Astro, d'une API passerelle Strapi et d'une synchronisation
adaptée à chaque type de donnée permet de **servir toutes les communes avec une seule application**, des contenus
toujours à jour, et des sites indépendants du back-office. Une approche qui offre aux collectivités, même sans
compétence technique, un site complet, personnalisable et **pensé nativement pour l'accessibilité**.

Ce fut un réel plaisir de travailler sur ce projet main dans la main avec PanneauPocket, fidèle client depuis 8 ans.

> Ce projet que nous avons confié à Elao a été très bien géré : un code propre, une gestion rigoureuse, une
> communication claire et apaisée et très peu de retard (ce qui est rare dans ce type de projets !).
> <cite>Dimitri, chef de projet PanneauPocket</cite>
