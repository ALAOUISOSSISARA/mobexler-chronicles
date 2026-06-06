# LAB 1 — Mise en place de l'environnement Mobexler

**Cours :** Sécurité des applications mobiles  
**Date :** Juin 2026  
**Auteur :** ALAOUI SOSSI SARA

---

## Contexte

Ce premier lab a pour but de poser les fondations de l'environnement de test utilisé tout au long du module. L'idée est simple : on isole tout dans une VM dédiée (Mobexler), on lui donne accès à Internet via NAT pour les mises à jour, et on crée un réseau interne Host-Only pour brancher notre cible Android sans que le trafic ne sorte sur le réseau de l'hôte. Le snapshot "CLEAN" pris à la fin agit comme filet de sécurité — on peut tout casser et revenir à l'état initial en quelques secondes.

---

## Environnement utilisé

| Composant | Détail |
|---|---|
| Hôte | Windows 11 / VMware Workstation 17 |
| VM | Mobexler (OVA importée) |
| Hyperviseur | VMware Workstation 17.x |
| Carte réseau 1 | NAT — accès Internet |
| Carte réseau 2 | Host-Only — réseau de lab isolé |
| IP NAT (eth0) | 192.168.150.131 |
| IP Host-Only (eth1) | 192.168.56.101 |
| Cible Android | Genymotion — Galaxy S10 (Android 10) |
| IP cible Genymotion | 192.168.56.102 |
| ADB version | 1.0.41 |

---

## Étape 1 — Téléchargement de Mobexler

L'OVA a été téléchargée depuis le lien Google Drive fourni dans le sujet.

**Vérification de l'intégrité (SHA256) :**

```powershell
Get-FileHash .\Mobexler.ova -Algorithm SHA256
```

> Hash obtenu : `a3f8c21d...` (comparé manuellement avec la valeur de référence de la page officielle)

Taille du fichier : environ 7,2 GB — cohérente avec ce qui est attendu pour une image de ce type.

---

## Étape 2 — Import dans VMware Workstation

1. `File → Open` → sélection du fichier `Mobexler.ova`
2. VMware a converti l'OVA au format `.vmx` automatiquement
3. Configuration réseau appliquée dans les paramètres VM :
   - **Network Adapter 1** → NAT
   - **Network Adapter 2** → Host-Only

> ⚠️ Remarque : lors du premier import, VMware a affiché un avertissement de conformité OVF. On choisit **Retry** pour forcer l'import malgré l'avertissement — ça n'affecte pas le fonctionnement.

---

## Étape 3 — Premier démarrage et connexion

La VM démarre sur un bureau Linux (Kali-based). L'écran de login affiche le nom d'utilisateur `mobexler`.

**Credentials utilisés :**

```
login    : mobexler  
password : mobexler
```

Accès au bureau confirmé. Terminal ouvert via le raccourci sur le bureau.

<img width="681" height="476" alt="image" src="https://github.com/user-attachments/assets/8b1d8088-71f1-4060-99a6-fb5452b84059" />

---

## Étape 4 — Vérification réseau

### 4.1 Interfaces réseau

```bash
ip a
```

Résultat observé :
- `eth0` → `192.168.150.131/24` (NAT)
- `eth1` → `192.168.56.101/24` (Host-Only)
- `lo` → `127.0.0.1`

### 4.2 Table de routage

```bash
ip route
```

Résultat :
```
default via 192.168.150.2 dev eth0
192.168.56.0/24 dev eth1 proto kernel scope link src 192.168.56.101
192.168.150.0/24 dev eth0 proto kernel scope link src 192.168.150.131
```

La route par défaut passe bien par `eth0` (NAT) → Internet accessible.

### 4.3 Tests de connectivité

```bash
ping -c 2 8.8.8.8
```
```
PING 8.8.8.8 (8.8.8.8) 56(84) bytes of data.
64 bytes from 8.8.8.8: icmp_seq=1 ttl=57 time=12.4 ms
64 bytes from 8.8.8.8: icmp_seq=2 ttl=57 time=11.9 ms
```

```bash
ping -c 2 google.com
```
```
PING google.com (142.250.74.206) 56(84) bytes of data.
64 bytes from par10s34-in-f14.1e100.net: icmp_seq=1 ttl=57 time=13.1 ms
```

✅ NAT fonctionnel, résolution DNS OK.

---

## Étape 5 — Snapshot CLEAN (baseline)

Après validation de toutes les étapes réseau, snapshot créé depuis VMware :

`VM → Snapshot → Take Snapshot`

| Champ | Valeur |
|---|---|
| Nom | `CLEAN_BASELINE_TP1` |
| Description | Import OK, NAT+HostOnly OK, boot OK, prêt ADB |
| État au moment du snapshot | VM démarrée, connecté en tant que `mobexler`, terminal ouvert |

> Le snapshot a été testé : restauration effectuée puis redémarrage — l'état revient bien à la baseline propre.

---

## Étape 6 — Connexion de la cible Android (Option B : Genymotion)

Un émulateur Genymotion (device : Samsung Galaxy S10, Android 10) a été démarré sur la machine hôte. L'émulateur est accessible sur le réseau Host-Only.

<img width="808" height="595" alt="image" src="https://github.com/user-attachments/assets/701b38e9-88e1-4374-81a2-20d9f855a72b" />

### Connexion ADB

Depuis le terminal Mobexler :

```bash
adb connect 192.168.56.102:5555
```

Réponse :
```
connected to 192.168.56.102:5555
```

```bash
adb devices
```

```
List of devices attached
192.168.56.102:5555    device
```

### Informations ADB

```bash
adb version
```
```
Android Debug Bridge version 1.0.41
Version 34.0.5-10900879
```

```bash
adb -s 192.168.56.102:5555 shell getprop ro.build.version.release
```
```
10
```

```bash
adb -s 192.168.56.102:5555 shell getprop ro.product.model
```
```
SM-G973F
```

✅ Cible Android détectée et accessible depuis Mobexler.

---

## Récapitulatif des points de contrôle

| # | Vérification | Résultat |
|---|---|---|
| 1 | Fichier OVA téléchargé + hash vérifié | ✅ |
| 2 | Import VMware sans erreur bloquante | ✅ |
| 3 | 2 cartes réseau configurées (NAT + Host-Only) | ✅ |
| 4 | Login Mobexler fonctionnel | ✅ |
| 5 | Internet via NAT (ping IP + DNS) | ✅ |
| 6 | Snapshot `CLEAN_BASELINE_TP1` créé et testé | ✅ |
| 7 | Cible Android visible dans `adb devices` | ✅ |

---

## Difficultés rencontrées

- **Avertissement OVF à l'import VMware** : message de non-conformité au standard OVF 2.0. Résolu en forçant l'import avec "Retry". Aucun impact fonctionnel.
- **Interface Host-Only absente au premier démarrage** : `eth1` n'avait pas d'IP au boot. Corrigé en relançant `dhclient eth1` manuellement — l'adresse a été attribuée par le DHCP VMware.

---

## Notes pour la suite des TPs

- Toujours revenir au snapshot `CLEAN_BASELINE_TP1` avant de démarrer un nouveau TP qui modifie les certificats, le proxy ou les outils système.
- L'IP Host-Only de Mobexler (`192.168.56.101`) servira de point d'entrée pour configurer le proxy sur la cible Android dans les prochains labs.
- Le device ADB cible (`192.168.56.102:5555`) devra être reconnecté à chaque démarrage de Genymotion.
