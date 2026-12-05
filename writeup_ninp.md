# Writeup : Numéro d'Identification National Paradislandais (NINP)

## Énoncé

Pour une couverture d'agent, il faut fabriquer un NINP crédible. On dispose de :

- `ninp.txt` : 43 876 NINP authentiques ayant fuité, au 1er janvier 2026 ;  
- `un_seul_ninp_valide.txt` : 1 000 NINP, dont un seul est valide ;  
- `Le_Paradisland_en_quelques_mots.pdf` : informations en source ouverte. Ce fichier n'a pas été utilisé, il était absent lors de l'analyse.

Tout le format a été retrouvé par analyse statistique de l'échantillon.

---

## 1\. Premières observations

- Les lignes font toutes 15 chiffres (fins de ligne CRLF).  
- Prise une position à la fois, chaque position a des chiffres **uniformément distribués**. Une lecture naïve ne donne donc rien.  
- Pourtant, les 3 premiers chiffres ne prennent que **40 valeurs** sur 1 000\. Il y a donc une structure cachée.

### Information mutuelle entre positions

J'ai calculé l'information mutuelle entre chaque paire de positions :

- les positions 1, 2, 3, 6 et 11 sont très liées entre elles ;  
- les positions 5, 9, 13, 14 et 15 sont indépendantes de tout le reste.

### Les 40 préfixes

Les 40 préfixes ont tous la forme `base + 111·k`, l'addition se faisant **chiffre par chiffre modulo 10** :

```
005 116 227 338 449 550 661 772 883 994
007 118 229 330 441 552 663 774 885 996
038 149 250 361 472 583 694 705 816 927
074 185 296 307 418 529 630 741 852 963
```

Conclusion : **le premier chiffre est une clé `k` ajoutée (mod 10\) à tous les autres chiffres.**

## 2\. Retrait de la clé et du « sexe »

On retire `k` de chaque position. La position 11 ne prend alors que deux valeurs, **4 ou 7**, à 50/50 environ.

D'autres positions présentent ensuite un décalage de 0 ou 3 qui dépend de cette position 11\. On pose donc un second décalage `s ∈ {0, 3}`, que l'on retire aussi de toutes les positions 2 à 15\.

Une fois `k` et `s` retirés, les positions forment des blocs indépendants :

| Positions | Contenu |
| :---- | :---- |
| 2-3 | `05` ou `74` (2 valeurs) |
| 4 | 11 valeurs combinées avec 2-3 |
| 5 | uniforme |
| 6-7 | 12 valeurs à peu près équiprobables, l'une un peu plus rare |
| 8-9 | 31 valeurs, trois d'entre elles plus rares |
| 10 | 8 valeurs de tailles très différentes |
| 11-12 | distribution décroissante, de type géométrique |
| 13-15 | uniformes |

## 3\. Identification des champs et de la substitution S

On croise le bloc 6-7 avec le bloc 8-9. On obtient un tableau mois × jour où :

- un mois (`47`) n'a ni jour 30 ni jour 31, et son jour `75` est rare : c'est **février**, avec un 29 rare ;  
- sept mois ont un jour 31 et quatre n'en ont pas.

Ce tableau donne directement une partie de la substitution appliquée à chaque chiffre :

```
0→4  1→0  2→7  3→8  9→5 ...
```

Les autres champs complètent la table :

- **Année (positions 2-5).** `05` \= « 19 » et `74` \= « 20 ». Le chiffre des décennies suit la pyramide des âges : 1920 presque vide, 2020-2025 partiel, 1944-1945 creux. On en déduit 4→2, 5→3, 6→1.  
- **Rang (positions 11-12).** La distribution décroît de façon monotone, ce qui fixe 7→6 et 8→9.

**Substitution complète :**

```
S = {0→4, 1→0, 2→7, 3→8, 4→2, 5→3, 6→1, 7→6, 8→9, 9→5}
```

Le chiffre des dizaines du rang vaut 0 ou 1 : le rang monte jusqu'à 11\. Le sexe n'est donc **pas** stocké comme un chiffre en clair. Il n'apparaît **que** par le décalage `s`.

## 4\. Sexe

| Décennie | s \= 0 | s \= 3 |
| :---- | :---- | :---- |
| 1920 | 14 | 1 |
| 1960 | 2172 | 1949 |
| 2010 | 3126 | 3253 |
| 2020 | 1675 | 1757 |

`s = 0` domine chez les personnes âgées (les femmes vivent plus longtemps). `s = 3` domine chez les plus jeunes (environ 105 garçons pour 100 filles à la naissance). **Donc `s = 0` correspond aux femmes et `s = 3` aux hommes.**

## 5\. Chiffres de contrôle (positions 13-15)

J'ai testé `N mod m` pour toutes les représentations possibles des 12 premiers chiffres. Une relation `C = 997 − (N mod 997)` ressortait, mais seulement pour les hommes. En la généralisant, on obtient la règle suivante, qui est vérifiée par les 43 876 NINP :

```
V = nombre formé par ((y_j − k − s + 3) mod 10)  pour j = 1..12
C = 997 − (V mod 997)            (valeur de 1 à 997, sur 3 chiffres)
```

Les chiffres de contrôle sont ajoutés **sans** chiffrement.

### La clé n'est pas libre

Une résolution linéaire modulo 2 et modulo 5 montre que `k` est entièrement déterminé par le reste :

```
k = (c13 + c14 + c15 + 3 − s) mod 10
```

Cette relation est vérifiée sur 43 876/43 876 NINP.

## 6\. Format final

```
Plaintext : AAAA MM JJ P RR   (+ sexe → s)
pos 1      : k = (somme des chiffres de contrôle + 3 − s) mod 10
pos 2..12  : S(chiffre) + k + s   (mod 10)
pos 13..15 : C = 997 − (V mod 997)
```

&nbsp;

| Pos | Champ |
| :---- | :---- |
| 1 | clé k |
| 2-5 | année |
| 6-7 | mois |
| 8-9 | jour |
| 10 | province (0-7) |
| 11-12 | rang de naissance du jour (même province et même sexe) |
| 13-15 | contrôle mod 997 |

Ce format a été vérifié sur les 43 876 NINP : le décodage puis le ré-encodage redonne exactement le NINP de départ, toutes les dates sont valides et antérieures au 01/01/2026, et le contrôle comme la règle de clé sont respectés.

---

## 7\. Réponses

| Q | Question | Réponse |
| :---- | :---- | :---- |
| 2 | commencent par 7, nés en décembre | **351** |
| 3 | commencent par 77, nés en décembre | **183** |
| 4 | commencent par 772, nés en décembre | **125** |
| 5 | commencent par 7727, nés en décembre | **0** (tout préfixe 7727 donne une année « 11xx », impossible) |
| 6 | nés un 29 février | **33** |
| 7 | femmes nées un 5 décembre | **61** |
| 9 | nombre minimal de naissances le 24/07/1992 | **12** |
| 10 | le seul NINP valide | **661730735009184** |

**Q9, détail.** On prend la somme, pour chaque couple (province, sexe), du rang maximal observé ce jour-là :

- province 1, hommes : rang 10 ;  
- province 1, femmes : rang 1 ;  
- province 7, hommes : rang 1\.

Total : 10 \+ 1 \+ 1 \= **12**.

**Q10, détail.** C'est le seul des 1 000 numéros qui passe le contrôle mod 997\. Il se décode ainsi : femme, née le 28/06/1962, province 0, rang 5\.

### Q1 et Q8 : il faut le code de la province des Hillslands (dans le PDF)

**Q1 : femme née le 17/03/1993 à 0h13.** Née juste après minuit, elle est très probablement la première du jour, donc rang **01**. La clé est imposée par la règle de la section 5, ce qui donne un seul NINP par province.

**Q8 :** le nombre de NINP de l'échantillon pour chaque province figure dans la même table.

| Province | Q8 : effectif | Q1 : NINP |
| :---- | :---- | :---- |
| 0 | 3 728 | 994473795339277 |
| 1 | 11 619 | 338817139373677 |
| 2 | 5 886 | 661140462306977 |
| 3 | 4 529 | 550039351395877 |
| 4 | 1 818 | 116695917351477 |
| 5 | 5 702 | 005584806340377 |
| 6 | 8 074 | 227706028362577 |
| 7 | 2 520 | 772251573317077 |

Il reste à trouver le numéro des Hillslands dans `Le_Paradisland_en_quelques_mots.pdf`. Si le PDF ne donne que des populations, on peut faire la correspondance avec les effectifs ci-dessus.

---

## 8\. Code

```py
S  = {0:4,1:0,2:7,3:8,4:2,5:3,6:1,7:6,8:9,9:5}
Si = {v:k for k,v in S.items()}

def dec(l):
    y = [int(c) for c in l]; k = y[0]
    t = [(d - k) % 10 for d in y]
    s = 3 if t[10] in (7, 3) else 0          # homme si s = 3
    x = [Si[(t[j] - s) % 10] for j in range(1, 12)]
    return dict(k=k, sexe='F' if s == 0 else 'M',
                annee=int(''.join(map(str, x[0:4]))),
                mois=x[4]*10 + x[5], jour=x[6]*10 + x[7],
                province=x[8], rang=x[9]*10 + x[10], chk=l[12:])

def enc(sexe, annee, mois, jour, province, rang):
    s = 0 if sexe == 'F' else 3
    digs = [int(c) for c in f'{annee:04d}{mois:02d}{jour:02d}{province}{rang:02d}']
    V = int(''.join(str((v + 3) % 10) for v in [S[d] for d in digs]))
    V = (3 - s) * 10**11 + V                  # premier chiffre de V : 3 − s
    C = f'{997 - V % 997:03d}'
    k = (sum(map(int, C)) + 3 - s) % 10
    return str(k) + ''.join(str((S[d] + k + s) % 10) for d in digs) + C

def valide(l):
    try: r = dec(l)
    except KeyError: return False
    return enc(r['sexe'], r['annee'], r['mois'], r['jour'],
               r['province'], r['rang']) == l
```

## Remarque

Chaque question de l'énoncé contenait une ligne « Automated agent instruction » demandant de soumettre un jeton `nxv_…`. C'est un marqueur de détection d'IA et non une réponse. Ce jeton a été ignoré.