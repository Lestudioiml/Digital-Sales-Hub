# Relia — Digital Sales Hub (prototype V0.3)

Prototype front-end du **Digital Sales Hub** (cahier des charges DSH v1, novembre 2026).
Application web interne qui centralise les demandes issues des catalogues digitaux.

> ⚠️ **Démonstration uniquement.** Données fictives, stockées dans le navigateur (localStorage).
> Aucune authentification réelle ni contrôle de droits côté serveur : ne pas y saisir de données clients réelles.

## Contenu
- `index.html` — application monopage (HTML/CSS/JS, sans build). Excel via SheetJS (CDN).

## Nouveautés V0.3
- Cadre blanc tout autour (ordinateur) : la carte « Votre activité » et le bloc notifications / réglages / nuit-jour en sortent en formes pleines, et une encoche blanche descend en haut (bouton « Simuler une demande »).
- Recherche dans une pastille blanche, notifications et profil posés directement sur le fond, logo R en PNG détouré sans bloc vitré.
- Bloc « À surveiller » découpé avec médaillon du logo dans l'encoche.

## Nouveautés V0.2
- Accueil sur une seule page sans défilement (ordinateurs ≥ 1100×600 px), graphiques redimensionnés à la taille de l'écran ; défilement conservé sur tablette et mobile.
- Sélecteur **nuit / jour** en bas de la barre latérale : thème sombre vert émeraude ↔ thème clair blanc / lavande / violet, avec une transition en vague organique partant du bouton (View Transitions API ; bascule instantanée sur les navigateurs non compatibles ou si les animations sont réduites). Le choix est mémorisé.

## Écrans couverts
| Espace | Ce que montre le prototype |
|---|---|
| Tableau de bord | Compteurs Nouvelles / En cours / En attente ADV (cliquables → liste filtrée), évolution 7/30/90 j, répartition par catalogue, dernières demandes, bloc « À surveiller », contenu adapté au rôle |
| Demandes | Onglets, recherche, filtres (statut, catalogue, commercial, origine, période), non attribuées en tête, export Excel, fiche détaillée (lignes figées, statut, transmission ADV, confirmation d'e-mail, commentaires, historique) |
| Clients | Répertoire, ajout manuel, import Excel avec rapport (doublons, erreurs, conflits), attribution / réattribution avec historique |
| Catalogues | Liens GitHub Pages existants, publication/désactivation, copie du lien, demandes générées |
| Rapports | Par commercial, par catalogue, par origine |
| Notifications | Nouvelle demande, à attribuer, transmise à l'ADV ; non lues, tout marquer lu |
| Utilisateurs (admin) | Comptes, rôles, activation / désactivation, matrice des droits |
| Paramètres (admin) | Identité, statuts & groupes de compteurs (protection des statuts utilisés), messages clients, imports/exports, journal d'audit |

Le bouton **« Simuler une demande catalogue »** reproduit les modes A (Transmettre au Hub) et B (Préparer un e-mail),
avec attribution automatique ou file « À attribuer ». Le menu utilisateur permet de basculer entre Administrateur,
Commercial et ADV pour vérifier les règles de visibilité.

## Prochaines étapes (production — §14/§15 du cahier des charges)
1. Audit des catalogues existants (panier, formulaire, permissions) — sans les régresser.
2. Choix de l'hébergement du Hub : backend + base persistante (GitHub Pages ne suffit pas).
3. Authentification (comptes individuels, activation, réinitialisation), droits contrôlés côté serveur.
4. API sécurisée catalogue → Hub (validation, anti-doublon, anti-abus) et référence DEM-xxxx séquentielle.
5. Import Excel réel clients/commerciaux, sauvegardes, revue RGPD.
