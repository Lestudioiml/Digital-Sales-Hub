# Relia — Digital Sales Hub (prototype V0.14)

Prototype front-end du **Digital Sales Hub** (cahier des charges DSH v1, novembre 2026).
Application web interne qui centralise les demandes issues des catalogues digitaux.

> ⚠️ **Démonstration uniquement.** Données fictives, stockées dans le navigateur (localStorage).
> Aucune authentification réelle ni contrôle de droits côté serveur : ne pas y saisir de données clients réelles.

## Contenu
- `index.html` — application monopage (HTML/CSS/JS, sans build). Excel via SheetJS (CDN).
- `inventaire.js` — inventaire produits généré depuis les catalogues (script de génération hors dépôt).

## Nouveautés V0.14 — finitions du mouvement
- Courbes personnalisées (`--ease-out`, `--ease-drawer`), propriétés animées explicites (fin de `transition: all`), retour de pression `scale(.97)` sur boutons, onglets et icônes.
- Tiroir et voile en un seul geste (ouverture 380 ms, fermeture 240 ms), modale 220 / 150 ms, menu profil qui part de son déclencheur, toasts façon Sonner (pause si l'onglet est masqué), infobulles du menu instantanées après la première.
- Survols qui déplacent réservés à la souris ; `prefers-reduced-motion` respecté (fondus seulement) ; plus de fondu de couleur parasite pendant la vague jour/nuit (1 s).
- Pas d'animation d'entrée sur l'accueil, les listes, la grille Stock ni le contenu des tiroirs : écrans ouverts des dizaines de fois par jour.

## Nouveautés V0.13 — traceur des catalogues (étape 2)
- `relia-tracker.js` (dépôt Catalogue) ajouté aux 5 catalogues : ouverture, fiche produit, ajout panier, envoi par e-mail, export (copie / Excel / photos), sortie (durée). Aucune modification du code des catalogues : le traceur s'accroche à leurs fonctions existantes.
- **Inerte par défaut** : rien sans lien personnalisé `?c=` ; tant que le serveur de réception (étape 3) n'est pas configuré, rien n'est envoyé. Mode test interne `&relia_test=1` (bouton « Tester » d'une fiche client) : événements gardés dans le navigateur du testeur et visibles dans Paramètres › Suivi catalogues.
- Réinjection après régénération d'un catalogue : `OFFRE PUBLIQUE/_Generateur catalogue/TRACKER/add_tracker.py`.

## Nouveautés V0.12 — liens catalogue personnalisés (étape 1 du suivi d'audience)
- Fiche client : un lien par catalogue autorisé, avec un code unique et non devinable (`?c=XXXXXXXX`), boutons Copier, Préparer un e-mail (lien pré-rempli) et Régénérer (l'ancien lien n'est plus attribué au client). Nombre d'envois tracé et journal d'audit.
- Les catalogues en ligne ignorent encore ce paramètre : le lien fonctionne normalement. Étapes suivantes : traceur dans les catalogues, serveur de réception, branchement des Statistiques.

## Nouveautés V0.11 — accueil adapté à chaque profil
- **Administrateur** (direction artistique, suivi des commandes et de la production) : plus de graphiques statistiques ; accueil = suivi des commandes par étape (nouvelles, en cours, ADV, saisies) avec montants, état des catalogues (publication, date de mise à jour, produits, ruptures), alertes stock, dernières demandes et points à surveiller.
- **Commercial** : accueil = audience de ses catalogues auprès de ses clients — visites, taux de clic, taux de sortie, transformation, courbe visites / clics, parcours (visite → fiche produit → panier → demande), clients à relancer, produits les plus consultés. L'entrée « Rapports » devient « Statistiques » (par catalogue et par client).
- **ADV** : accueil inchangé.
- Audience **simulée** : en production, un traceur léger dans chaque catalogue (ouverture, fiche produit, panier, envoi) alimentera ces chiffres.

## Nouveautés V0.9
- Nouvel onglet **Stock / Inventaire** : 688 produits réels extraits des 5 catalogues publiés (bagagerie, maroquinerie, jouet, PEM, parfum) avec références, EAN, coloris, PCB, prix tarif HT et PVC.
- V0.10 : écran simplifié pour l'usage en rendez-vous — une recherche (nom, réf, EAN), des onglets par catalogue (ceux du commercial en premier), un sélecteur Tout / Disponible / Stock bas / Rupture, des cartes épurées (photo, stock, prix HT) ; fiche produit avec stock par coloris et export Excel.
- Données dans `inventaire.js` (chargé à l'ouverture de l'onglet). **Niveaux de stock simulés** — à brancher sur Cegid / Odoo en production.

## Nouveautés V0.7
- Administrateur : Mikael Perrier ; ADV : Karen Tordjman.
- Logo R détouré (PNG transparent) dans les deux thèmes, y compris l'icône d'onglet.

## Nouveautés V0.6
- Données de démonstration réalistes : commerciaux Amine Benalia (Stockomani + centrale Leclerc, bagagerie / sacs à main), Michael Soultan (Auchan, toutes catégories), Romaissa Hassani (PEM export DOM-TOM, Carrefour / Leclerc), Yvan Taïeb (centrale Leclerc + PEM export DOM-TOM, toutes catégories).
- Clients répartis selon ces portefeuilles (Stockomani, centrales E.Leclerc, Auchan, Carrefour, export DOM-TOM) avec segment, ville et catalogues autorisés ; les demandes respectent ces catégories. Contacts, codes et chiffres restent fictifs.

## Nouveautés V0.5
- Mode jour repensé : fond gris très clair, cartes blanches, accents vert foncé (plus de violet), premier compteur en vert plein, logo R détouré.

## Nouveautés V0.4
- Retour au design V0.2 (la variante « cadre blanc » V0.3 a été abandonnée).
- Toutes les pages tiennent sur un écran d'ordinateur (≥ 1100×600 px) : les listes longues défilent à l'intérieur de leur panneau, en-têtes de tableau fixes.
- Les infobulles du menu de gauche s'affichent au-dessus des blocs.

## Nouveautés V0.2
- Accueil sur une seule page sans défilement (ordinateurs ≥ 1100×600 px), graphiques redimensionnés à la taille de l'écran ; défilement conservé sur tablette et mobile.
- Sélecteur **nuit / jour** en bas de la barre latérale : thème sombre vert émeraude ↔ thème clair blanc / vert foncé, avec une transition en vague organique partant du bouton (View Transitions API ; bascule instantanée sur les navigateurs non compatibles ou si les animations sont réduites). Le choix est mémorisé.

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
