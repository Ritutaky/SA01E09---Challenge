# SA01E09-Challenge
---
# Exercice 01

## 🔹 Données
192.168.13.67/24



## 🧠 Analyse
* **Adresse IP** : `192.168.13.67`
* **Masque CIDR** : `/24`
* **Masque décimal** : `255.255.255.0`
* Une adresse IPv4 = **32 bits**
* `/24` → **24 bits réseau + 8 bits hôtes**
* Donc :
  * Bits hôtes = **8**
  * Nombre total d’adresses = **2⁸ = 256**



## ⚠️ Adresses réservées

Dans chaque réseau, 2 adresses ne sont pas attribuables :

* **Adresse réseau** → première adresse
* **Adresse broadcast** → dernière adresse

👉 Donc :

* **256 - 2 = 254 adresses utilisables**



## 🌐 Résultats

### 📍 Adresse réseau

```
192.168.13.0
```

### 📡 Adresse broadcast

```
192.168.13.255
```

### 💻 Plage d’adresses utilisables

```
192.168.13.1 → 192.168.13.254
```

### 🔢 Nombre de machines possibles

```
254 hôtes
```


---
# Exercice 02

## 🔹 Données
172.16.0.1 – 255.255.255.0



## 🧠 Analyse
* **Adresse IP** : `192.16.0.1`
* * **Masque décimal** : `255.255.255.0`
* **Masque CIDR** : `/24`
* Une adresse IPv4 = **32 bits**
* `/24` → **24 bits réseau + 8 bits hôtes**
* Donc :
  * Bits hôtes = **8**
  * Nombre total d’adresses = **2⁸ = 256**



## ⚠️ Adresses réservées

Dans chaque réseau, 2 adresses ne sont pas attribuables :

* **Adresse réseau** → première adresse
* **Adresse broadcast** → dernière adresse

👉 Donc :

* **256 - 2 = 254 adresses utilisables**



## 🌐 Résultats

### 📍 Adresse réseau

```
172.16.0.0
```

### 📡 Adresse broadcast

```
172.16.0.255
```

### 💻 Plage d’adresses utilisables

```
172.16.0.1 → 172.16.0.254
```

### 🔢 Nombre de machines possibles

```
254 hôtes
```

---
# Exercice 03

## 🔹 Données

* **Adresse IP** : `172.16.27.32`
* **Masque CIDR** : `/23`
* **Masque décimal** : `255.255.254.0`



## 🧠 Étape 1 — Compréhension du masque

Un masque `/23` signifie :
* **23 bits pour la partie réseau**
* **9 bits pour la partie hôtes**

👉 Nombre total d’adresses :

```text id="a1"
2^9 = 512 adresses
```

👉 Adresses utilisables :

```text id="a2"
512 - 2 = 510 hôtes
```

(1 adresse réseau + 1 adresse broadcast)


## 🔍 Étape 2 — Analyse du masque

Masque :

```text id="m1"
255.255.254.0
```

👉 Le 3e octet est l’octet significatif :

* 254 = bloc de taille **2**
* Nombre magique :

```text id="m2"
256 - 254 = 2
```

👉 Les multiples du nombres magique :

* 0, 2, 4, 6, 8, 10, 12, 14, 16, 18, 20, 22, 24, 26, 28, etc.

## 🧩 Étape 3 — Détermination du réseau

IP :

```text id="ip"
172.16.27.32
```

👉 On identifie le bloc contenant **27** :

* multiple de 2 inférieur ou égal à 27 → **26**

### 📍 Adresse réseau

```text id="n1"
172.16.26.0
```

## 📡 Étape 4 — Adresse de broadcast

On prend le multiple suivant de 2 moins 1 :

```text id="m2"
28 - 1 = 27
```
* 27

👉 Donc le broadcast est la dernière adresse du bloc précédent :

```text id="b1"
172.16.27.255
```


## 💻 Étape 5 — Plage d’adresses utilisables

### 📍 Première IP utilisable

```text id="p1"
172.16.26.1
```

### 📍 Dernière IP utilisable

```text id="p2"
172.16.27.254
```

---

## 📊 Résumé

* Réseau : `172.16.26.0`
* Broadcast : `172.16.27.255`
* Plage utilisable : `172.16.26.1 → 172.16.27.254`
* Hôtes utilisables : `510`

---
# Exercice 04

## 🔹 Données

* **Adresse IP** : `10.7.5.1`
* **Masque de sous-réseau** : `255.255.128.0`


## 🧠 Étape 1 — Conversion du masque en CIDR

Le masque `255.255.128.0` est converti en binaire :

```text id="m1"
255   = 11111111
255   = 11111111
128   = 10000000
0     = 00000000
```

👉 Nombre de bits à 1 :

* 8 + 8 + 1 = **17 bits réseau**

➡️ Donc :

```text id="cidr"
/17
```



## 🔢 Étape 2 — Bits hôtes

Une adresse IPv4 contient 32 bits :

```text id="h1"
32 - 17 = 15 bits hôtes
```

👉 Nombre total d’adresses :

```text id="h2"
2^15 = 32768 adresses
```

👉 Adresses utilisables :

```text id="h3"
32768 - 2 = 32766 hôtes
```



## 🔍 Étape 3 — Méthode du nombre magique

On identifie l’octet significatif :

👉 3e octet = `128`

Calcul du nombre magique :

```text id="m2"
256 - 128 = 128
```

👉 Les sous-réseaux avancent donc par blocs de 128 dans le 3e octet :

* 0 → 127
* 128 → 255



## 🧩 Étape 4 — Identification du réseau

IP :

```text id="ip"
10.7.5.1
```

👉 On observe le 3e octet : **5**

👉 On cherche le bloc contenant 5 :

* 0 → 127 ✔️
* 128 → 255 ❌

➡️ Donc l’adresse appartient au bloc **0 → 127**



## 📍 Résultat final

### 🌐 Adresse réseau

```text id="r1"
10.7.0.0
```

### 📡 Adresse broadcast

```text id="r2"
10.7.127.255
```

### 💻 Plage d’adresses utilisables

```text id="r3"
10.7.0.1 → 10.7.127.254
```

---

# Excercice 5

## 🔹 Données

* **Adresse IP** : `10.42.0.82`
* **Masque CIDR** : `/12`

## 🧠 Étape 1 — Conversion du CIDR en masque

Un `/12` signifie :

* 12 bits à 1 (réseau)
* 20 bits à 0 (hôtes)

Représentation binaire :

```text id="m1"
11111111.11110000.00000000.00000000
```

Conversion en décimal :

```text id="m2"
255.240.0.0
```

## 🔢 Étape 2 — Bits hôtes et capacité

* Bits hôtes = 32 − 12 = **20 bits**
* Nombre total d’adresses :

```text id="h1"
2^20 = 1 048 576
```

* Adresses utilisables :

```text id="h2"
1 048 576 - 2 = 1 048 574
```

---

## 🔍 Étape 3 — Identification de l’octet significatif

Masque :

```text id="m3"
255.240.0.0
```

👉 Le découpage se fait dans le **2e octet** (240)

---

## 🧩 Étape 4 — Nombre magique

```text id="mg"
256 - 240 = 16
```

👉 Les blocs du 2e octet sont donc :

* 0 – 15
* 16 – 31
* 32 – 47
* 48 – 63
* etc.


## 📍 Étape 5 — Localisation de l’adresse IP

IP :

```text id="ip"
10.42.0.82
```

On analyse le **2e octet = 42**

👉 Le bloc correspondant est :

```text id="b1"
32 – 47
```


## 🌐 Résultats

### 📍 Adresse réseau

```text id="r1"
10.32.0.0
```

### 📡 Adresse de broadcast

```text id="r2"
10.47.255.255
```

### 💻 Plage d’adresses utilisables

```text id="r3"
10.32.0.1 → 10.47.255.254
```

---





