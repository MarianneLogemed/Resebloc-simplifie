# Intent : Planning des chambres (Resébloc simplifié)

## Pourquoi

Les services d'une clinique doivent savoir, pour chaque lit, qui l'occupe, qui y est attendu et à quelle heure il se libère. Aujourd'hui, Resébloc planifie les chambres et le bloc. Cette V1 ne garde que les chambres et les lits, et s'occupe d'une seule chose : placer les patients sans jamais mettre deux séjours dans le même lit au même moment.

## Pour qui

- **Le bureau des admissions** : crée les séjours, les place à l'arrivée du patient.
- **Les cadres de service** : arbitrent les conflits, corrigent les erreurs, y compris un décès saisi sur la mauvaise personne.
- **Les urgences** : cherchent un lit libre, là, maintenant.

Le besoin dépend du service :

- **Urgences** : une photo de l'instant, « quel lit est libre maintenant ».
- **Chirurgie ambulatoire** : de la prévision en demi-journées, puis le placement des patients le jour J, dans l'ordre où ils arrivent.

## Ce que l'outil fait

- Un planning par service : une ligne par lit, une ou plusieurs lignes de salle d'attente, les séjours en barres sur le temps, à la minute près.
- Un séjour se crée avec une date et une heure de début et de fin, en salle d'attente ou directement dans un lit.
- On place un patient en glissant-déposant son séjour dans un lit. Ctrl + clic coupe un séjour en deux, pour faire changer le patient de lit en cours de séjour.
- L'outil détecte toute collision entre deux séjours dans un même lit, refuse l'action et nomme le séjour en conflit.

## Principe directeur

**Le logiciel détecte, l'équipe arbitre.** L'outil ne déplace jamais un patient de lui-même, ne choisit pas qui garde le lit, ne supprime ni n'annule rien automatiquement. Il refuse ce qui est impossible et explique pourquoi.

## Ce que la démo doit montrer (3 minutes)

1. L'app en production, le planning de la chirurgie ambulatoire.
2. Depuis Claude : trouver un lit libre demain matin, créer le séjour de Mme Durand en salle d'attente, la placer dans A2.
3. Depuis Claude : placer M. Petit dans A2 sur une plage qui chevauche. L'app refuse, nomme le séjour de Mme Durand, et Claude explique qu'il faut arbitrer.

## Hors périmètre de la V1

Le bloc opératoire, la tarification, les changements de service en cours de séjour, les unités médicales, les chambres à plusieurs lits (et donc la mixité), le second facteur d'authentification (carte RFID, SMS), la connexion aux bases existantes. Toutes les données sont fictives.
