#Importation des bibliothèques utilisées
from tkiteasy import *
from random import *
import matplotlib.pyplot as plt

#Lecture du fichier Plan.txt
fichier = open("Plan.txt", "r")
dimensions = fichier.readline().strip().split()
nb_colonnes = int(dimensions[0])
nb_lignes = int(dimensions[1])

#Construction de la grille (liste de chaînes de caractères représentant le plan)
grille = []
for i in range(nb_lignes):
    grille.append(fichier.readline().strip())
fichier.close()

#Paramètres de la simulation

#Paramètres graphiques
taille_cas = 20
HRES = nb_colonnes * taille_cas
VRES = nb_lignes * taille_cas
R = 7
COULEURS = ["pink", "blue", "yellow", "orange", "purple", "cyan", "white", "maroon", "violet"]

#Paramètres de la simulation
PAUSE = 0.2
NB_TOURS = 50

#Paramètres du trafic
NBVEC = 10
GEN = 10

#Paramètres des travaux
DUREE_TRAVAUX = 20
PROBA_TRAVAUX = 50
MAX_TRAVAUX = 2

#Paramètres des pannes
DUREE_PANNE = 20
PROBA_PANNE = 5
MAX_PANNE = 1

#Dictionnaire de directions (dl, dc)
DIRECTIONS = {
    "<": [(0, -1)],
    ">": [(0, 1)],
    "^": [(-1, 0)],
    "v": [(1, 0)],
    "1": [(0, -1), (1, 0)],
    "2": [(0, 1), (1, 0)],
    "3": [(-1, 0), (0, 1)],
    "4": [(0, -1), (-1, 0)]
}

class Plan:

#Constructeur de la classe plan: On initialise la fenÊtre graphique et les attributs de la simulation.
#Paramètres: Grille (liste de chaînes de caractères représentant le plan)

    def __init__(self, grille):
        #Plan et fenêtre graphique
        self.g = ouvrirFenetre(HRES, VRES)
        self.grille = grille
        self.entrees = []

        #Gestion des véhicules
        self.voitures = set()
        self.couleurs = {}

        #Gestion des incidents routiers
        self.travaux = {}
        self.pannes = {}

        #Compteurs de trafic
        self.mouvements = 0
        self.bloquees = 0
        self.nb_sorties = 0

        #Historique des statistiques
        self.histo_mouvements = []
        self.histo_bloquees = []
        self.histo_travaux = []
        self.histo_pannes = []

#Gestion du plan

    #Methode qui vérifie qu'une case se trouve dans le plan (Vrai ou Faux)
    #Paramètres: Ligne l et colonne c de la case
    def dans_plan(self, l, c):
        return 0 <= l < nb_lignes and 0 <= c < nb_colonnes

    #Methode qui cherche les entrees dans le plan et les stock dans la liste "entrees"
    def trouver_entrees(self):
        for i in range(nb_colonnes):
            if self.grille[0][i] == "v":
                self.entrees.append((0, i))

            if self.grille[nb_lignes - 1][i] == "^":
                self.entrees.append((nb_lignes - 1, i))

        for j in range(nb_lignes):
            if self.grille[j][0] == ">":
                self.entrees.append((j, 0))

            if self.grille[j][nb_colonnes - 1] == "<":
                self.entrees.append((j, nb_colonnes - 1))

#Gestion des véhicules

    #Methode qui ajoute une voiture dans une case (l,c) qui respete les 3 conditions: Plan, direction et case vide
    #Paramètres: Ligne l et colonne c de la case
    def ajouter_voiture(self, l, c):
        if self.dans_plan(l, c):
            if self.grille[l][c] in DIRECTIONS:
                if (l, c) not in self.voitures:
                    self.voitures.add((l, c))
                    self.couleurs[(l, c)] = choice(COULEURS)

    #Methode qui place aléatoirement un nombre donné de voitures sur les routes libres du plan
    #Paramètres: Nombre de voitures au début de la simulation
    def generer_voiture_aleatoire(self, nb_voitures):
        essais = 0
        while len(self.voitures) < nb_voitures and essais < (nb_lignes * nb_colonnes): #On continue tant que le nombre de voitures générées soit inférieur au nbre désiré et tant qu'il reste des espaces vides dans le plan
            l = randint(0, nb_lignes - 1) #On choisit une ligne random
            c = randint(0, nb_colonnes - 1) #On choisit une colonne random
            essais += 1

            self.ajouter_voiture(l, c)

    #Methode qui place une voiture dans une des entrées du plan (parmis les "entrees") selon une probabilité

    def ajouter_voiture_entree(self):
        for l, c in self.entrees:
            if randint(1, 100) <= GEN: #Génère une voiture avec une probabilité de GEN%
                self.ajouter_voiture(l, c)

    #Methode qui réalise le déplacement d'une voiture avec un déplacement donné (lignes dl et colonnes dc)
    #Parametres: ligne l, colonne c (les coordonnees actuelles) et deplacement ligne dl, deplacement colonne dc (le deplacement de la voiture)

    def deplacer(self, l, c, dl, dc):
        new_l = l + dl
        new_c = c + dc

        #Sauvegarde la couleur avant de supprimer l'ancienne position
        couleur = self.couleurs[(l, c)]
        self.voitures.remove((l, c))
        del self.couleurs[(l, c)]

        #Replace la voiture si elle reste dans le plan sinon la fait sortir
        if self.dans_plan(new_l, new_c):
            self.voitures.add((new_l, new_c))
            self.couleurs[(new_l, new_c)] = couleur
        else:
            self.nb_sorties += 1

    #Mehode qui chosit une direction valide pour se déplacer
    #Parametres: Ligne l et colonne c actuelles (avant le deplacement)
    def choisir_coordonnees(self, l, c):
        symbole = self.grille[l][c]
        directions = DIRECTIONS[symbole]
        directions_valides = []

        for dl, dc in directions: #On prend les deplacements correspondant à la position de la voiture
            new_l = l + dl
            new_c = c + dc

            if self.dans_plan(new_l, new_c):

                new_symbole = self.grille[new_l][new_c]

                #On vérifie si la destination est libre (ni voiture, ni travaux)
                if (new_l, new_c) not in self.voitures and (new_l, new_c) not in self.travaux:

                    #On vérifie si la destination est une route
                    if new_symbole in DIRECTIONS:

                        if symbole in "1234":
                            if new_symbole in "1234" or (dl, dc) in DIRECTIONS[new_symbole]:
                                directions_valides.append((dl, dc))

                        else: #On vérifie que le déplacement actuel n'est pas opposé au déplacement de la case vers laquelle on veut avancer
                            if (-dl, -dc) not in DIRECTIONS[new_symbole]:
                                directions_valides.append((dl, dc))

            else: #Autorise la voiture à sortir du plan
                directions_valides.append((dl, dc))

        #Choisit une direction valide au hasard
        if directions_valides:
            dl, dc = choice(directions_valides)
            self.deplacer(l, c, dl, dc)
            self.mouvements += 1
        else:
            self.bloquees += 1

#Gestion des travaux

    #Methode qui genere un travail dans une case aléatoire (selon le nombre de travaux maximale)
    #Parametres: Probabilité de generer un travail et durée d'un travail (en nbre de tours)
    def generer_travaux_aleatoire(self, proba_travaux, duree_travaux):
        if len(self.travaux) < MAX_TRAVAUX and randint(1, 100) <= proba_travaux:
            l = randint(0, nb_lignes - 1)
            c = randint(0, nb_colonnes - 1)

            if self.dans_plan(l, c):
                if (l, c) not in self.voitures:
                    if self.grille[l][c] in DIRECTIONS:
                        if (l, c) not in self.travaux:
                            if (l, c) not in self.entrees:
                                self.travaux[(l, c)] = duree_travaux

    #Methode qui s'occupe de la gestion des travaux: les tours qui manquent et sa disparition quand la duree passe
    def actualiser_travaux(self):
        positions = list(self.travaux)

        for l, c in positions: #On fait un "cooldown"
            self.travaux[(l, c)] -= 1

            if self.travaux[(l, c)] == 0:
                del self.travaux[(l, c)]

#Gestion des pannes

    #Methode qui genere des pannes dans des voitures aléatoires (selon le nombre de pannes maximale)
    #Parametres: Probabilité de generer une panne et durée d'une panne (en nbre de tours)
    def generer_pannes_aleatoire(self, proba_panne, duree_panne):
        if len(self.pannes) < MAX_PANNE and len(self.voitures) > 0:
            if randint(1, 100) <= proba_panne:
                l, c = choice(list(self.voitures))

                if (l, c) not in self.pannes:
                    self.pannes[(l, c)] = duree_panne

    #Methode qui s'occupe de la gestion des pannes: les tours qui manquent et sa disparition quand la duree passe
    def actualiser_pannes(self):
        positions = list(self.pannes)

        for l, c in positions:
            self.pannes[(l, c)] -= 1

            if self.pannes[(l, c)] == 0:
                del self.pannes[(l, c)]

#Affichage graphique

    #Methode qui affiche les routes et les murs
    def afficher(self):
        for i in range(len(self.grille)):
            for j in range(len(self.grille[i])):

                x = j * taille_cas
                y = i * taille_cas

                if self.grille[i][j] == "#":
                    self.g.dessinerRectangle(x, y, taille_cas, taille_cas, "grey")
                elif self.grille[i][j] in "1234":
                    self.g.afficherTexte(self.grille[i][j], x + taille_cas // 2, y + taille_cas // 2, "white", 12)
                elif (i,j) in self.entrees:
                    self.g.afficherTexte(self.grille[i][j], x + taille_cas // 2, y + taille_cas // 2, "white", 12)
                else:
                    self.g.dessinerRectangle(x, y, taille_cas, taille_cas, "black")

    #Methode qui affiche les voitures avec la couleur correspondante(en créant des disques adaptés à la taille de la grille)
    def afficher_voitures(self):
        for l, c in self.voitures:

            x = c * taille_cas + taille_cas // 2
            y = l * taille_cas + taille_cas // 2

            couleur = self.couleurs[(l, c)]

            self.g.dessinerDisque(x, y, R, couleur)

    #Methode qui affiche les travaux
    def afficher_travaux(self):
        for l, c in self.travaux:
            x = c * taille_cas
            y = l * taille_cas

            self.g.dessinerRectangle(x, y, taille_cas, taille_cas, "orange")
            self.g.afficherTexte("X", x + taille_cas // 2, y + taille_cas // 2, "yellow", 16)

    #Methode qui affiche les pannes
    def afficher_pannes(self):
        for l, c in self.pannes:
            x = c * taille_cas
            y = l * taille_cas

            self.g.afficherTexte("!", x + taille_cas // 2, y + taille_cas // 2, "black", 16)

#Simulation et statistiques

    #Méthode qui exécute un tour complet de simulation : déplacements, incidents, affichage et statistiques).
    def jouer(self):

        #Réinitialisation des compteurs
        self.mouvements = 0
        self.bloquees = 0

        #Déplacement des véhicules
        positions = list(self.voitures)

        for l, c in positions:
            if (l, c) in self.pannes:
                self.bloquees += 1
            else:
                self.choisir_coordonnees(l, c)

        #Actualisation du trafic et des incidents
        self.actualiser_travaux()
        self.actualiser_pannes()
        self.ajouter_voiture_entree()
        self.generer_travaux_aleatoire(PROBA_TRAVAUX, DUREE_TRAVAUX)
        self.generer_pannes_aleatoire(PROBA_PANNE, DUREE_PANNE)

        #Actualisation de l'affichage graphique
        self.g.supprimerTout()
        self.afficher()
        self.afficher_travaux()
        self.afficher_voitures()
        self.afficher_pannes()
        self.g.actualiser()

        #Enregistrement des statistiques
        self.histo_mouvements.append(self.mouvements)
        self.histo_bloquees.append(self.bloquees)
        self.histo_travaux.append(len(self.travaux))
        self.histo_pannes.append(len(self.pannes))

        print(f"Voitures en mouvement: {self.mouvements}, Bloquages en direct: {self.bloquees}, Sorties Accumulées: {self.nb_sorties}")

#Programme principal

plan = Plan(grille)

#Ajout des voitures
plan.trouver_entrees()
plan.generer_voiture_aleatoire(NBVEC)

#Affichage initial
plan.afficher()
plan.afficher_voitures()

plan.g.actualiser()
plan.g.attendreClic()

#Simulation

en_pause = False
tour = 0

while tour < NB_TOURS:
    touche = plan.g.recupererTouche()
    if touche == "space":
        en_pause = not en_pause

    if en_pause == False:
        plan.jouer()
        tour += 1

    if PAUSE > 0:
        plan.g.pause(PAUSE)

#Fin de la simulation
plan.g.attendreClic()
plan.g.fermerFenetre()

plt.plot(plan.histo_mouvements, label="En mouvement", color="green")
plt.plot(plan.histo_bloquees, label="Bloquées", color="red")
plt.plot(plan.histo_travaux, label="Travaux", color="orange")
plt.plot(plan.histo_pannes, label="Pannes", color="black")
plt.title("Évolution du trafic")
plt.xlabel("Tours")
plt.ylabel("Nombre")
plt.legend()
plt.show()
