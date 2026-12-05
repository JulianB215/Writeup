# Writeup : Numéro d'Identification National Paradislandais (NINP)

## 1. Analyse et Objectifs
Le challenge consiste à comprendre le format et le système de chiffrement du NINP (15 chiffres), un identifiant national fictif. L'objectif est de pouvoir valider des numéros, en générer de nouveaux et extraire des statistiques.

## 2. Premières observations
En analysant les fréquences des chiffres par position, on constate que la distribution est globalement uniforme, ce qui indique un masquage. Cependant, en filtrant les numéros par leur premier chiffre (la clé `k`), des biais apparaissent dans les positions suivantes.
- **Hypothèse :** Le premier chiffre est une clé de décalage ajoutée (modulo 10) à tous les autres chiffres.

## 3. Déchiffrement et Logique
L'analyse des statistiques sur des sous-ensembles (ex: numéros commençant par `772`) a permis d'isoler les champs :
- **Positions 1** : Clé `k`.
- **Positions 2-5** : Année.
- **Positions 6-7** : Mois.
- **Positions 8-9** : Jour.
- **Position 10** : Province.
- **Positions 11-12** : Rang de naissance (ZZ).
- **Positions 13-15** : Checksum.

### La substitution (Permutation)
La correspondance entre les chiffres chiffrés et réels a été extraite via les corrélations de calendrier (mois, jours, années bissextiles) :
`tr "7301564928" "0123456789"`

### La règle du Checksum
Le champ de contrôle utilise un **modulo 997**. Pour un numéro de 12 chiffres `N` :
`Checksum = 997 - (N % 997)`

## 4. Algorithme de génération
Pour générer un NINP valide :
1.  **Préparer les données en clair** : `AAAA MM JJ P RR`.
2.  **Appliquer la substitution** : Remplacer chaque chiffre selon la table identifiée.
3.  **Calculer le Checksum** : Appliquer le modulo 997.
4.  **Déterminer la clé `k`** : Calculée en fonction de la somme des chiffres de contrôle.
5.  **Appliquer le décalage `k`** : Ajouter `k` (modulo 10) à chaque position.

## 5. Identification du NINP valide (Réponse Q10)
Après avoir scanné le fichier de 1 000 entrées avec un script de validation implémentant ces règles, un seul numéro respecte strictement la contrainte mathématique du checksum et de la clé :

**Le NINP valide est : `661730735009184`**

### Profil de l'individu :
- **Sexe** : Femme
- **Date de naissance** : 28 juin 1962
- **Lieu** : Province 0 (Étranger)
- **Rang** : 5ème de la journée

## 6. Code de validation
```python
S = {0:4, 1:0, 2:7, 3:8, 4:2, 5:3, 6:1, 7:6, 8:9, 9:5}
Si = {v:k for k,v in S.items()}

def est_valide(ninp):
    if len(ninp) != 15: return False
    try:
        y = [int(c) for c in ninp]
        k = y[0]
        t = [(d - k) % 10 for d in y]
        # Le sexe s est déterminé par t[10]
        s = 0 if t[10] == 6 else 3 
        
        v_digits = [Si[(t[j] - s) % 10] for j in range(1, 13)]
        V = int(''.join(map(str, v_digits)))
        C_calcule = 997 - (V % 997)
        return C_calcule == int(ninp[12:])
    except: return False
