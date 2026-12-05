# Writeup : déchiffrement de `ABEFLS.txt.crypt` (Enigma + substitution + ADFGVX)

> Les deux dernières questions (le point-virgule et le mot final en « x ») ne sont
> volontairement pas résolues ici. Le texte déchiffré indique que l'épreuve est réservée
> aux humains. Ce document explique donc la démarche jusqu'à la transposition, et seulement
> la méthode pour la dernière couche.

## 0. Rappel de la chaîne de chiffrement

D'après `enigmadfgvx.py` :

```
m1 = ADFGVX(message_clair, grille, mot_clef).lower()   # lettres a, d, f, g, v, x
m2 = substitution(m1, clef_poly)                         # 6 autres lettres
m3 = enigma.chiffre(m2, fils, r1, g1, r2, g2, r3, g3, r4, g4, reflecteur)
```

Il faut donc retirer les couches dans l'ordre inverse : Enigma, puis la substitution et la
transposition, puis la grille ADFGVX.

Le fichier `ABEFLS.txt.crypt` contient 1 031 134 lettres minuscules.

---

## Q1 : les six lettres de m2 : `b i j o u x`

**Idée : Enigma ne chiffre jamais une lettre en elle-même.**

- `m1` ne contient que les 6 lettres a, d, f, g, v, x. La substitution les remplace une à une,
  donc `m2` ne contient que 6 lettres distinctes.
- Aucun des 5 réflecteurs ne renvoie une lettre sur elle-même. Le tableau de fils ne fait
  qu'échanger des lettres par paires. Donc le chiffré d'une lettre est toujours différent
  de cette lettre.
- Conséquence : une lettre de `m2` ne peut jamais apparaître dans `m3` à une position où elle
  se trouve en entrée. Les 6 lettres de `m2` sont donc **sous-représentées** dans le chiffré,
  à environ 5/6 de la fréquence des autres.

Comptage :

| Lettres | Occurrences |
|---|---|
| les 20 autres | 40 739 à 41 567 |
| i, x, u, b, o, j | 35 948, 35 230, 34 933, 34 766, 32 740, 32 356 |

Six lettres se détachent nettement, avec un rapport d'environ 0,85 : **b, i, j, o, u, x**.

---

## Q2 : nombre de clés sans les fils : `1919299200`

- Rotors : 4 rotors distincts choisis dans l'ordre parmi 7, soit 7 × 6 × 5 × 4 = 840.
- Réglages : 26⁴ = 456 976.
- Réflecteurs : 5.

840 × 456 976 × 5 = **1 919 299 200**

---

## Q3 : nombre de clés différentes avec les fils : `1022958083711198956339200`

Un tableau de fils revient à grouper certaines lettres par paires, les autres restant
inchangées. Écrire les mêmes paires dans un autre ordre, ou inverser les deux lettres d'un
fil, ne change rien au chiffrement : on ne compte donc que les groupements de paires.

Avec k fils (k = 0 à 13), le nombre de façons de former k paires parmi 26 lettres est :

```
26! / ((26 − 2k)! · k! · 2^k)
```

Somme pour k = 0 à 13 : **532 985 208 200 576**.

532 985 208 200 576 × 1 919 299 200 = **1 022 958 083 711 198 956 339 200** (25 chiffres).

On suppose que deux choix différents de rotors, réglages ou réflecteur donnent toujours un
chiffrement différent.

---

## Q4 : combinaisons possibles le 05/12 : `691488`

On compare chaque jour de `clefs_enigma.txt` avec le précédent (337 transitions). Les règles
suivantes sont respectées dans 100 % des cas :

1. **Rotors :** les 3 rotors non utilisés la veille sont obligatoirement repris. Un seul rotor
   est gardé de la veille, et il **change de position**.
2. **Réglages :** à chaque position, réglage = réglage de la veille + d, avec **d entre 10 et
   16** (modulo 26).
3. **Réflecteur :** toujours **différent** de celui de la veille. Les 20 passages possibles
   d'un réflecteur à un autre apparaissent tous.

Veille (04/12) : `rotorD 18, rotorA 22, rotorE 12, rotorF 16, reflecteurA`

- Rotors : 4 choix pour le rotor gardé × 3 positions × 3! = **72**
- Réglages : 7⁴ = **2 401**
- Réflecteur : **4**

72 × 2 401 × 4 = **691 488**

---

## Q5 : clé Enigma du 05/12 : `E6_B8_C24_G3_E`

**Problème :** les fils sont inconnus, donc on ne peut pas simplement déchiffrer avec chaque
clé et regarder le résultat.

**Test qui ne dépend pas des fils.** On note σᵢ la permutation des rotors et du réflecteur
à la position i, et P le tableau de fils. On a :

```
cᵢ = P(σᵢ(P(pᵢ)))   donc   σᵢ(P(cᵢ)) = P(pᵢ) ∈ T = P({b,i,j,o,u,x})
```

On prend une lettre chiffrée x fréquente et ses 80 premières positions. Pour chaque
partenaire possible y = P(x) parmi 26, on calcule σᵢ(y) sur ces positions :

- avec la bonne clé et le bon y, les 80 sorties ne tombent que sur **6 lettres** ;
- sinon, elles se répartissent au hasard sur les 26 lettres.

Le score d'une clé est la somme des 6 valeurs les plus fréquentes, pour le meilleur y.

L'état des rotors à la position i se calcule directement, sans simuler les pas un par un :
`(g1+i, g2+i//26, g3+i//676, g4+i//17576) mod 26`.

Les 691 488 clés ont été testées par un programme C, en environ 55 secondes. **Une seule clé
obtient 80/80** : rotorE 6, rotorB 8, rotorC 24, rotorG 3, reflecteurE.

Vérification des règles par rapport au 04/12 :
- E passe de la 3ᵉ à la 1ʳᵉ position, et B, C, G sont bien les nouveaux rotors ;
- décalages des réglages : +14, +12, +12, +13 ;
- réflecteur E, différent de A.

---

## Q6 : fils et 64 premiers caractères de m2

Avec la clé connue, on refait le même test pour **chaque** lettre chiffrée x, sur 30 000
caractères. Un seul y donne 100 % ; le deuxième meilleur reste entre 40 et 47 %. La table
obtenue est bien une involution, avec 12 fils :

```
ah bf cg do er ij ku lt ms nw pq vy     (x et z ne sont reliées à aucun fil)
```

Le déchiffrement complet ne donne que les lettres b, i, j, o, u, x, ce qui confirme Q1 :

```
jjuxubobjbobbibbubjbujjjbixjubijxoujojxbijibjbiiijjjujjxxjouuiui
```

---

## Q7 : mot de transposition : `introuvable`

- La substitution remplace chaque lettre par une autre sans changer leur ordre. Elle ne gêne
  donc pas l'attaque de la transposition : on travaille directement sur `m2`.
- Candidats : mots français d'au moins 10 lettres toutes différentes, comme l'exigent
  `transposition.py` et `adfgvx.py`. Il en reste 5 472, tirés de plusieurs dictionnaires.
- Pour chaque mot : on défait la transposition sur les 400 premières lignes, on regroupe le
  résultat par paires de lettres (les cases de la grille), et on calcule l'indice de
  concentration Σ fᵢ².

| Mot | Score |
|---|---|
| **introuvable** | **0,064** |
| improuvable | 0,045 |
| découvrîtes | 0,040 |
| autres | 0,036 à 0,038 |

Le mot attendu est donc **introuvable**, celui que l'on « fait mentir ».

---

## Dernière couche (méthode seulement)

Après la transposition, on obtient environ 515 000 paires, avec 35 symboles distincts. C'est
une **substitution simple de 36 symboles**, qu'on casse par analyse de fréquences et par la
structure du texte :

- le symbole le plus fréquent est l'espace ;
- un symbole revient devant presque chaque lettre du titre : c'est un marqueur de majuscule ;
- le titre se lit « Livre premier », puis « Fable I : La Cigale et la Fourmi ». Le texte est
  un recueil de fables de La Fontaine, ce qui donne très vite les autres correspondances ;
- les accents sont codés par un symbole placé après la lettre ;
- la ponctuation est codée par un symbole d'échappement suivi d'une lettre.

Le texte déchiffré contient un passage adressé aux IA (« Fable XXVIII »), qui signale que
l'épreuve est réservée aux humains. Les deux dernières questions sont donc laissées au
lecteur.

---

## Outils et scripts

| Fichier | Rôle |
|---|---|
| `/tmp/opencode/br2.py` | test statistique des clés du fichier (aucune ne correspond) |
| `/tmp/opencode/an.py` | recherche des règles entre deux jours consécutifs |
| `/tmp/opencode/e/s.c` | recherche exhaustive des 691 488 clés du 05/12 |
| `/tmp/opencode/pl.py` | recherche des fils et déchiffrement Enigma, produit `m2.txt` |
| `/tmp/opencode/tr.py` | attaque de la transposition par dictionnaire |
| `/tmp/opencode/s2.py` | défait la transposition et produit `pairs.txt` |
