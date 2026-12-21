# Projet-Trafic
Simulation et analyse du trafic routier en Python 3 (tkiteasy &amp; Matplotlib): étude des congestions, des blocages et de l'impact des travaux et des pannes sur la fluidité de la circulation.

Réalisé par: Veronika Glinka, Ramon Ananos

- Travail accompli

Notre programme (MainDEF.py, exécuté avec Python 3) simule et analyse la circulation routière sur une grille afin d'étudier les phénomènes de congestion, de blocage et de fluidité du trafic. Il permet notamment d'observer comment l'apparition de travaux et de pannes ralentit ou paralyse la circulation. L'affichage en temps réel est assuré par tkiteasy et l'analyse des résultats par Matplotlib.

Les paramètres regroupés en début de fichier permettent de faire varier facilement les conditions d'expérience : l'affichage (taille_cas, R, COULEURS), la simulation (PAUSE, NB_TOURS), la densité du trafic (NBVEC, GEN), ainsi que la fréquence, la durée et le nombre maximal des travaux (PROBA_TRAVAUX, DUREE_TRAVAUX, MAX_TRAVAUX) et des pannes (PROBA_PANNE, DUREE_PANNE, MAX_PANNE). Il devient ainsi possible de tester différents scénarios (trafic fluide, saturé ou fortement perturbé) et d'en observer les effets.

Le programme accepte tout fichier texte respectant le format de l'énoncé (dimensions nb_colonnes nb_lignes sur la première ligne, puis les symboles #, <, >, ^, v et 1 à 4), et la fenêtre s'adapte automatiquement à la taille du plan.

- Structures de données employées

Pour éviter de transmettre la liste complète des véhicules à chaque déplacement, nous avons regroupé toute la simulation dans une seule classe Plan plutôt que de conserver la classe Voiture initialement créée. Nous avons aussi préféré séparer la logique de déplacement de l'affichage graphique (plutôt que de lier positions et objets graphiques dans un dictionnaire).

self.grille (liste de chaînes de caractères): Chaque chaîne représente une ligne et chaque caractère une case. Cette structure est préférée à une liste de listes car le plan est lu avec self.grille[l][c] sans jamais être modifié.

DIRECTIONS (dictionnaire): Associe chaque symbole routier à une liste de déplacements possibles (dl, dc), correspondant aux variations de ligne et de colonne.

self.voitures (ensemble set de tuples (l, c)): Stocke les positions actuelles des véhicules. L'ensemble évite les doublons et permet de vérifier rapidement si une case est déjà occupée (not in self.voitures). Lors d'un déplacement, l'ancienne position est supprimée et la nouvelle ajoutée.

self.couleurs (dictionnaire {(l, c): couleur}): Conserve la couleur attribuée à chaque véhicule pendant tout son trajet.
self.travaux et self.pannes (dictionnaires {(l, c): tours_restants}): Associent la position d'un incident à sa durée restante, décrémentée à chaque tour jusqu'à suppression à 0.

Quatre listes de suivi: Enregistrent à chaque tour le nombre de véhicules en mouvement, de véhicules bloqués, de travaux actifs et de pannes en cours. Elles servent d'indicateurs pour suivre l'évolution de la fluidité et relier directement les pics de blocage à la présence d'incidents sur le graphique Matplotlib.

- Problèmes rencontrés et solutions

Perte de la couleur des véhicules: dans une première version, la couleur était associée directement à la position plutôt qu'à la voiture, si bien qu'elle changeait à chaque déplacement. Avec self.couleurs, nous sauvegardons désormais la couleur dans une variable temporaire avant de supprimer l'ancienne position, puis nous l'associons à la nouvelle. À chaque tour, les disques graphiques sont recréés à partir de ces données.

Directions incompatibles aux intersections: une direction présente dans DIRECTIONS n'est pas toujours compatible avec la case voisine. Par exemple, sur un carrefour 2, une voiture peut théoriquement aller à droite ou en bas, mais aller à droite peut mener face à une voie en sens inverse. Dans choisir_coordonnees(), chaque déplacement est donc testé de façon hypothétique avant le mouvement réel (limites du plan, absence de murs, de voitures et de travaux, compatibilité des sens). Les choix autorisés sont placés dans directions_valides, puis choice() en sélectionne un au hasard ; si la liste est vide, la voiture reste bloquée.

Déplacements successifs et conflits de case: les voitures ne bougent pas simultanément mais tour par tour. Nous parcourons une copie temporaire list(self.voitures) afin de pouvoir modifier l'ensemble pendant la boucle sans traiter deux fois le même véhicule. Si deux voitures visent la même case libre, la première s'y déplace immédiatement et met à jour self.voitures ; la seconde voit alors la case occupée et reste sur place.

Travaux qui ne disparaissaient pas: au début, les travaux restaient bloqués à l'écran car nous avions oublié d'appeler actualiser_travaux() dans jouer().

- Idées originales

Pour dépasser la simple simulation de déplacements et donner une vraie dimension d'analyse du trafic, nous avons orienté le projet autour de l'étude des perturbations et des congestions:

Incidents aléatoires temporaires: les travaux (case orange avec un X jaune bloquant un tronçon) et les pannes (point d'exclamation immobilisant une voiture) ont été conçus pour provoquer des goulots d'étranglement et des ralentissements en chaîne.

Analyse graphique avec Matplotlib: permet de visualiser tour par tour l'évolution du nombre de voitures en mouvement face au nombre de voitures bloquées, et de mesurer visuellement l'impact des travaux et des pannes sur la fluidité globale.

Mise en pause interactive avec la barre d'espace: permet d'arrêter la simulation à un instant précis pour observer une configuration de blocage ou de congestion en détail.

- Limites et améliorations

Les voitures n'ont pas de destination précise et ne peuvent pas recalculer un itinéraire pour contourner un incident, ce qui peut accentuer les blocages. De plus, comme les déplacements sont effectués successivement, l'ordre de parcours dans list(self.voitures) crée une priorité implicite aux carrefours. Une piste d'amélioration serait d'ajouter des feux de circulation synchronisés aux intersections (afin d'étudier leur effet sur la réduction des congestions) et de comparer plus facilement plusieurs scénarios sur un même graphique.

