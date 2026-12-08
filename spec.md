# Spec : Planning des chambres (Resébloc simplifié), V1

Stack commune de l'atelier : Next.js (front et API), Supabase, Vercel, dépôt GitHub public. Serveur MCP sur `/api/mcp` avec `mcp-handler`. Données 100 % fictives, téléphones en 01 99 00 xx xx.

## 1. Vocabulaire

- **Séjour** : la venue d'un patient dans un service, du début à la fin. Un séjour a un état et une ou plusieurs occupations.
- **Occupation** : une portion du séjour passée dans un lit, avec un début et une fin. Un séjour non coupé a une seule occupation.
- **Vrai lit** : un lit physique d'une chambre. En V1, chaque chambre a un seul lit.
- **Ligne d'attente** : un lit virtuel du service (« Salle d'attente ambu »), sans limite de places, qui ne bloque rien.
- **Collision** : deux occupations de séjours différents, dans le même vrai lit, dont les plages se chevauchent.
- **Plage** : intervalle `[début, fin)`. Le début est inclus, la fin est exclue : une occupation qui finit à 14 h et une qui commence à 14 h ne se chevauchent pas.

## 2. Modèle de données

| Table | Colonnes | Remarques |
| --- | --- | --- |
| `services` | `id`, `nom`, `type` (`urgences`, `ambulatoire`, `hospitalisation`) | |
| `chambres` | `id`, `service_id`, `numero` | |
| `lits` | `id`, `chambre_id` (null pour une ligne d'attente), `service_id`, `libelle`, `type` (`reel`, `attente`), `ordre` | Un lit par chambre en V1. Les deux tables sont gardées pour ajouter les chambres doubles sans migration. |
| `patients` | `id`, `nom`, `prenom`, `sexe` (`H`, `F`, `I`), `date_naissance` | |
| `sejours` | `id`, `numero`, `patient_id`, `service_id`, `etat` (`pre_admission`, `present`, `sorti`, `decede`), `heure_arrivee_reelle`, `heure_sortie_reelle` | Début et fin du séjour : début de la première occupation, fin de la dernière. |
| `occupations` | `id`, `sejour_id`, `lit_id`, `debut`, `fin` (timestamptz, non nuls) | Contiguës et sans chevauchement pour un même séjour. |
| `utilisateurs` | `id`, `identifiant`, `nom`, `profil` (`consultation`, `secretaire`, `admissions`, `cadre`, `admin`) | Connexion par Supabase Auth, identifiant et mot de passe. |
| `historique` | `id`, `utilisateur_id`, `quand`, `sejour_id`, `action`, `avant` (jsonb), `apres` (jsonb) | Toute modification d'état ou d'heure y est tracée. |

La collision se vérifie côté serveur, dans une seule fonction appelée par l'écran comme par les outils MCP. Une contrainte d'exclusion Postgres (`EXCLUDE USING gist (lit_id WITH =, tstzrange(debut, fin, '[)') WITH &&)`), limitée aux vrais lits, sert de filet de sécurité.

## 3. Règles métier

### Plages et collisions

**R1. Un séjour a toujours une plage complète.**
- Étant donné la création d'un séjour pour M. Petit, quand on ne renseigne pas la date et l'heure de fin, alors la création est refusée : « date et heure de fin obligatoires ».
- Étant donné un début le 10 décembre à 14 h et une fin le même jour à 9 h, alors la création est refusée : « la fin doit être après le début ».

**R2. La salle d'attente n'a pas de limite.**
Étant donné la ligne « Salle d'attente ambu » qui compte 6 séjours le 10 décembre au matin, quand on y place un 7e séjour, alors c'est accepté. Une ligne d'attente ne déclenche jamais de collision.

**R3. Deux séjours ne se chevauchent jamais dans un vrai lit, quel que soit leur état.**
- Étant donné Mme Leroy en pré-admission dans A2 le 12 décembre de 8 h à 18 h, quand on y place M. Petit du 11 décembre 14 h au 12 décembre 10 h, alors c'est refusé : « collision avec le séjour de Mme Leroy (pré-admission, 12 décembre 8 h à 18 h) ».
- Étant donné Mme Leroy dans A2 de 14 h à 18 h, quand on y place M. Petit de 9 h 10 à 14 h, alors c'est accepté (fin exclue).

**R4. Une action refusée ne modifie rien.**
Étant donné une collision détectée au glisser-déposer, alors une boîte de dialogue nomme le séjour en conflit, l'action est annulée, et le séjour déplacé revient à sa place d'origine (salle d'attente ou lit), sans aucune modification.

**R5. Le logiciel n'arbitre jamais.**
Quand une collision est détectée, l'outil ne déplace aucun séjour, ne propose pas de vainqueur et ne supprime rien. L'utilisateur déplace le séjour qu'il choisit. Les outils MCP suivent la même règle.

**R6. Aucun ordre n'est imposé.**
Étant donné deux patients en salle d'attente, arrivés à 7 h 30 et à 7 h 45, quand on place d'abord celui de 7 h 45, alors c'est accepté. L'ordre d'arrivée est une information affichée.

**R7. Aucun nettoyage automatique.**
Étant donné Mme Leroy en pré-admission dans A2, dont le début est dépassé de 3 heures, alors l'outil ne change ni son état ni son lit. Le séjour continue de bloquer A2 jusqu'à ce qu'un utilisateur le déplace ou change son état.

### Modifier les heures

**R8. Prolonger, c'est revérifier.**
Étant donné M. Petit dans A2 jusqu'à 13 h 30 et Mme Leroy dans A2 à partir de 14 h, quand on prolonge M. Petit jusqu'à 16 h, alors c'est refusé : « collision avec le séjour de Mme Leroy, déplacez l'un des deux séjours avant de prolonger ».

**R9. La sortie ou le décès libèrent le lit à la minute.**
Étant donné M. Martin dans A2, prévu jusqu'à 13 h, quand il est déclaré sorti à 12 h 05, alors la fin de sa dernière occupation devient 12 h 05, et on peut placer Mme Durand dans A2 à partir de 12 h 05.

**R10. Les heures réelles restent modifiables, avec revérification.**
Étant donné M. Martin sorti de A2 à 12 h 05 et Mme Durand placée dans A2 à 12 h 30, quand on corrige la sortie de M. Martin à 13 h (saisie tardive), alors c'est refusé : « collision avec le séjour de Mme Durand (à partir de 12 h 30) ». La sortie reste à 12 h 05. Il en va de même pour l'heure réelle d'arrivée.

### États

**R11. Passages autorisés.**

| De | Vers | Autorisé |
| --- | --- | --- |
| Pré-admission | Présent | Oui, heure d'arrivée réelle enregistrée (modifiable) |
| Pré-admission | Sorti, décédé | Oui |
| Présent | Sorti, décédé | Oui, heure réelle enregistrée (modifiable), qui devient la fin du séjour (R9) |
| Présent | Pré-admission | Oui (correction d'erreur) |
| Sorti | Présent | Oui (correction d'erreur, R12) |
| Décédé | Tout autre état | Cadre ou admin uniquement (R13) |

**R12. Rouvrir un séjour sorti.**
Étant donné M. Martin sorti de A2 à 12 h 05 par erreur, et A2 libre depuis, quand on le repasse en « présent », alors son séjour reprend dans A2 avec une nouvelle fin prévue, obligatoire (R1). Si A2 a été attribué entre-temps, alors c'est refusé, avec le nom du séjour en conflit.

**R13. Un décès ne se corrige que par un cadre.**
Étant donné M. Roux décédé, quand une secrétaire médicale change son état, alors c'est refusé : « seul un cadre peut corriger un décès ». Quand un cadre le fait, alors c'est accepté et tracé dans `historique` : qui, quand, ancien et nouvel état.

**R14. Placer ne change pas l'état.**
Étant donné Mme Leroy en pré-admission, quand on la glisse de la salle d'attente vers A2, alors elle est placée dans A2 et reste en pré-admission. Son passage à « présent » se fait à part.

### Changer de lit et découper

**R15. Glisser, c'est changer tout le séjour de lit.**
Étant donné Mme Leroy dans A2 de 8 h à 18 h, quand on glisse son séjour dans A3, alors tout le séjour passe dans A3, et la collision est vérifiée sur A3 pour toute la plage.

**R16. Ctrl + clic découpe au quart d'heure.**
Étant donné le séjour de Mme Leroy dans A2 de 8 h à 18 h, quand on fait Ctrl + clic sur la barre au niveau de 11 h 08, alors la coupe tombe à 11 h 15 (quart d'heure le plus proche) : deux occupations dans A2, de 8 h à 11 h 15 et de 11 h 15 à 18 h. On peut recouper chacune.

**R17. Une coupe tombe à l'intérieur d'une occupation.**
Étant donné une occupation de 8 h à 8 h 15, quand on la coupe, alors c'est refusé : une coupe arrondie sur une borne existante créerait une occupation vide.

**R18. Une partie coupée se déplace seule.**
Étant donné le séjour de Mme Leroy coupé à 11 h 15, quand on glisse la seconde partie dans A3, alors seule cette occupation change de lit, et la collision n'est vérifiée que sur sa plage, de 11 h 15 à 18 h.

**R19. Un séjour, une occupation à la fois.**
Les occupations d'un même séjour se suivent sans trou et sans chevauchement. Le séjour reste unique : même numéro, même patient, même état. Changer l'état agit sur le séjour entier.

**R20. Les coupes intermédiaires sont figées.**
Étant donné un séjour coupé à 11 h 15, quand on tente de déplacer cette coupe, alors c'est refusé. Seuls le début de la première occupation et la fin de la dernière se modifient (R8, R9, R10). Une coupe inutile reste en place en V1.

### Droits et affichage

**R21. Les droits suivent l'utilisateur.**
- Étant donné un utilisateur au profil « consultation », quand il glisse un séjour ou change un état, alors c'est refusé : « vos droits ne permettent pas de modifier le planning ». Le séjour revient à sa place.
- Les droits ne sont pas affichés sur le planning, seulement dans le module de paramétrage.
- Les outils MCP agissent avec un compte « admin » fictif. Ce compte a tous les droits, mais il reste soumis aux règles R1 à R20.

**R22. La couleur est une information.**
La couleur d'un séjour se calcule à partir du sexe et de l'âge à la date et à l'heure de début du séjour :

| Patient | Couleur |
| --- | --- |
| Moins de 18 ans | Jaune |
| Homme, 18 ans ou plus | Bleu |
| Femme, 18 ans ou plus | Rose |
| Sexe indéterminé, 18 ans ou plus | Vert |

Exemple : Lucas, né le 20 décembre 2008, prévu le 22 décembre 2026, s'affiche en bleu. Prévu le 15 décembre, il s'affiche en jaune. Aucune règle ne bloque sur la couleur. Une légende reste en haut de l'écran.

## 4. Écrans

- **Connexion** : identifiant et mot de passe.
- **Planning d'un service** : un sélecteur de service ; une échelle de temps (jour ou semaine) ; en haut, la légende des couleurs ; une ligne par vrai lit, puis les lignes d'attente ; les occupations en barres, avec le nom du patient et l'état. Glisser-déposer pour changer de lit, Ctrl + clic pour découper, clic pour ouvrir le séjour.
- **Fiche séjour** (panneau latéral) : patient, état, heures prévues et réelles, occupations. Les boutons de changement d'état respectent R11.
- **Paramétrage** : services, chambres, lits, lignes d'attente, utilisateurs et profils.

## 5. Outils MCP

Les trois outils appellent les mêmes fonctions serveur que l'écran. Un refus renvoie `{ ok: false, regle: "R3", message, conflit: { sejour, patient, lit, debut, fin } }` et ne modifie rien.

| Outil | Entrées | Réponse | Refus |
| --- | --- | --- | --- |
| `lits_libres` | `service`, `debut`, `fin` | Les vrais lits du service sans occupation qui chevauche la plage | R1 |
| `creer_sejour` | `patient` (nom, prénom, sexe, date de naissance ; créé s'il n'existe pas), `service`, `debut`, `fin`, `lit` (facultatif, sinon salle d'attente) | Le séjour créé en pré-admission | R1, R3 |
| `placer_sejour` | `sejour`, `lit` | Le séjour placé. Sur un séjour coupé, seule la dernière occupation est déplacée | R3, R5 (ne déplace jamais le séjour en conflit) |

Le découpage reste à l'écran seulement.

## 6. Démo

Données de départ : la chirurgie ambulatoire (lits A1 à A8, une salle d'attente), les urgences (lits U1 à U6), une douzaine de patients fictifs, un utilisateur par profil.

1. « Quels lits sont libres en chirurgie ambulatoire demain de 7 h à 13 h ? »
2. « Crée le séjour de Mme Durand demain de 7 h 30 à 12 h, en salle d'attente. »
3. « Place-la dans le lit A2. » → accepté, l'écran se met à jour.
4. « Place aussi M. Petit dans A2 de 9 h à 11 h. » → **refusé**, R3 : collision avec Mme Durand. Claude explique qu'il faut arbitrer.

## 7. Tests à écrire avant le code

Un test par règle, dans `tests/regles/`, nommé d'après la règle (`r03-collision.test.ts`). La fonction de collision est testée en priorité : plages qui se touchent, se chevauchent d'une minute, s'englobent ; ligne d'attente ; séjour coupé ; correction d'une heure réelle.

## 8. Répartition proposée (équipe de 3)

| Personne | Fichiers |
| --- | --- |
| A : données et règles | `supabase/migrations/`, `lib/regles/` (collision, états, découpe), `tests/regles/` |
| B : planning | `app/planning/`, `components/Planning/` (barres, glisser-déposer, Ctrl + clic, légende), `components/FicheSejour/` |
| C : API, MCP et démo | `app/api/sejours/`, `app/api/mcp/route.ts`, `app/connexion/`, `app/parametrage/`, `supabase/seed.sql` |

A livre la fonction de collision en premier : B et C l'appellent tous les deux.

## 9. Évolutions notées, hors V1

- Chambres à plusieurs lits, avec la mixité en avertissement ou en règle.
- Second facteur : carte RFID, ou code par SMS en cas d'oubli.
- Fusion de deux occupations dans le même lit, pour annuler une coupe.
- Délai de bionettoyage entre deux occupations.
- Repère visuel « en retard » sur une pré-admission dont le début est passé.

## 10. Points à faire valider

- Le compte « admin » utilisé par Claude en démo : à désactiver hors démo.
