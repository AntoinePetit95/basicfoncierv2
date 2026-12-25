# Vocabulaire métier

> **Rédigé depuis le code de `basicfoncier` v1, non encore validé par un humain.**
> Corriger avant de s'appuyer dessus. Un agent qui se trompe sur « commune absorbée »
> produira du code plausible et faux.

- **Parcelle** : unité foncière élémentaire du cadastre.

- **idu** : identifiant unique de parcelle, exactement 14 caractères.
  `insee (5) + commune absorbée (3) + section (2) + numéro (4)`, chaque champ complété par des zéros à gauche.
  Exemple : `780480000H0011`.

- **id court** : la même référence sans les zéros de remplissage, 7 à 14 caractères. Forme usuelle en saisie humaine. L'Alsace-Moselle n'en a pas.

- **Code insee commune** : 5 caractères identifiant la commune ou l'arrondissement.

- **Commune absorbée** : 3 caractères, `000` si aucune. Commune fusionnée dans une commune nouvelle dont le cadastre conserve une numérotation propre.

- **Section** : 2 caractères, division cadastrale de la commune. Elle se termine par une lettre, `0A` ou `AB`. En Alsace-Moselle, elle porte plus souvent deux chiffres.

- **Numéro** : 4 caractères numériques, identifiant la parcelle dans sa section.

- **Alsace-Moselle** : départements 57, 67, 68. Une section y prend l'une de ces trois formes, comptées dans les fichiers du cadastre publiés par Etalab (édition du 1er septembre 2026, 27 474 sections, 1 605 communes) :

  | Forme | Exemple | Sections |
  |---|---|---|
  | deux chiffres | `01` | 24 582 |
  | deux lettres | `AB` | 1 992 |
  | une lettre derrière un zéro | `0A` | 900 |

  Les 2 892 sections à lettre sont dans 351 communes, dont Strasbourg, Metz, Mulhouse et Colmar, et 318 de ces communes mêlent les deux sortes. Aucune autre forme n'y existe, ni `A1`, ni `1A`, et aucune section ne s'appelle `00`.

  Derrière une section en chiffres, rien ne la sépare du numéro : « 112 » peut être 1 et 12, ou 11 et 2. Ces trois départements n'ont donc pas de forme courte, y compris pour une section à lettre : seule la forme idu, 14 caractères, y est acceptée et rendue.

- **Arrondissement municipal** : Paris, Lyon et Marseille sont découpées en arrondissements municipaux, qui portent chacun leur propre code Insee — Paris `75101` à `75120`, Lyon `69381` à `69389`, Marseille `13201` à `13216`.

  **C'est ce code, et non celui de la commune, que porte une référence cadastrale.** La parcelle du pilier Ouest de la tour Eiffel est `75107000CR0002` : son champ insee vaut `75107`, le 7ᵉ arrondissement. Aucune parcelle parisienne ne porte `75056`, code Insee de la commune de Paris.

  La lecture d'un code d'arrondissement rend donc le couple (commune réelle, arrondissement) : `75107` → (`75056`, `107`). Le sens inverse ne peut pas deviner l'arrondissement à partir du seul code commune ; il concatène ce qu'on lui donne.

  | Ville | Commune | Arrondissements |
  |---|---|---|
  | Paris | `75056` | `75101` – `75120` |
  | Lyon | `69123` | `69381` – `69389` |
  | Marseille | `13055` | `13201` – `13216` |

- **ha / a / ca** : hectare (10 000 m²), are (100 m²), centiare (1 m²). Format d'affichage foncier usuel : `12 ha 34 a 56 ca`. Les composantes `a` et `ca` sont affichées sur deux chiffres dès qu'une composante supérieure est présente.
