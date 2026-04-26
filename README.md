# 🔐 Rapport de TP — Rooting Android, Verified Boot & Sécurité Mobile

> **Cours :** Sécurité des applications mobiles
> **Auteur :** *Aourik Anas*
> **Date :** *04/19/2026*
> **Établissement :** ENSA de MARRAKECH
> **Environnement :** Android Studio — AVD (émulateur)

---

## 📑 Table des matières

1. [Étape 1 — Rooter l'AVD](#étape-1--rooter-lavd)
2. [Étape 2 — Fiche périmètre](#étape-2--fiche-périmètre)
3. [Étape 3 — Démarrer un AVD propre](#étape-3--démarrer-un-avd-propre)
4. [Étape 4 — Installer et lancer l'app de test](#étape-4--installer-et-lancer-lapp-de-test)
5. [Étape 5 — Définir 3 scénarios simples](#étape-5--définir-3-scénarios-simples)
6. [Étape 6 — Android Security (résumé)](#étape-6--android-security-résumé)
7. [Étape 7 — Verified Boot](#étape-7--verified-boot)
8. [Étape 8 — AVB (Android Verified Boot)](#étape-8--avb-android-verified-boot)
9. [Étape 9 — Définir le rooting](#étape-9--définir-le-rooting)
10. [Étape 10 — Intérêt en laboratoire](#étape-10--intérêt-en-laboratoire)
11. [Étape 11 — Matrice de risques](#étape-11--matrice-de-risques)
12. [Étape 12 — Mesures défensives](#étape-12--mesures-défensives)
13. [Étape 13 — OWASP MASVS](#étape-13--owasp-masvs)
14. [Étape 14 — OWASP MASTG](#étape-14--owasp-mastg)
15. [Étape 15 — Commandes de rooting (synthèse)](#étape-15--commandes-de-rooting-synthèse)
16. [Étape 16 — Fiche environnement (traçabilité)](#étape-16--fiche-environnement-traçabilité)
17. [Étape 17 — Remise à zéro de l'AVD](#étape-17--remise-à-zéro-de-lavd)
18. [Étape 18 — Remise à zéro device labo](#étape-18--remise-à-zéro-device-labo)
19. [Étape 19 — Livrables](#étape-19--livrables)
20. [Étape 20 — Checklist finale](#étape-20--checklist-finale)

---

## Étape 1 — Rooter l'AVD

### 🎯 Pourquoi
Disposer de **privilèges élevés sur un environnement jetable** (AVD) permet d'observer l'impact du rooting sur les mécanismes de contrôle d'intégrité, sans compromettre un appareil personnel. Un environnement rooté donne accès à des zones normalement protégées du système — analogue à détenir **les clés de toutes les portes d'un bâtiment**, y compris celles réservées à la sécurité.

### 📋 Prérequis
- AVD démarré dans Android Studio
- `adb devices` détecte bien l'émulateur
![alt text](image.png)
### 🛠️ Commandes (émulateur uniquement)

```bash
emulator -avd  emulator-5554 -writable-system
adb root                # Active adbd en mode root si l'image le permet
adb remount             # Remonte /system en lecture/écriture
```
![alt text](image-1.png)

> **Explication :** `adb root` démarre le serveur ADB avec les privilèges administrateur, et `adb remount` remonte la partition système en **lecture/écriture**, ce qui est normalement impossible pour des raisons de sécurité.

### 🔍 Vérifications

```bash
adb shell id                                   # Chercher uid=0(root)
adb shell getprop ro.boot.verifiedbootstate    # "orange"/"yellow" si verity off
adb shell getprop ro.boot.veritymode           # État de dm-verity
adb shell getprop ro.boot.vbmeta.device_state  # État du vbmeta
adb shell "su -c id"                           # Test disponibilité de su
```

### 📊 Interprétation des résultats
| Résultat | Signification |
|----------|--------------|
| `uid=0(root)` | Privilèges root confirmés |
| `verifiedbootstate = orange/yellow` | Intégrité système non garantie |
| `su` répond | Accès superutilisateur disponible dans le shell |

### 🔓 Option permissive

```bash
adb disable-verity      # Désactive dm-verity
adb reboot              # Redémarre l'émulateur
adb remount             # Remonte après redémarrage
```

> **Concept de sécurité :** dm-verity vérifie l'intégrité du système de fichiers. Le désactiver revient à **retirer le scellé de sécurité d'un produit** : les modifications deviennent possibles, mais la garantie d'intégrité disparaît.

### 📝 Journalisation

```bash
adb logcat -d | tail -n 200 > logcat_root_check.txt
```

### ⚠️ Rappel important
**Ne jamais flasher ni manipuler un appareil personnel.** Manipuler le bootloader ou flasher des images système peut rendre l'appareil inutilisable ("brick") et invalider la garantie constructeur.

Pour un device de laboratoire en fastboot déverrouillé uniquement :

```bash
fastboot oem device-info
fastboot getvar avb_boot_state
fastboot boot magisk_patched.img    # Boot temporaire (pas de flash)
```

---

## Étape 2 — Fiche périmètre

| Champ | Valeur |
|-------|--------|
| **Application** | MyTestApp v1.0 |
| **Support** | AVD (émulateur Android Studio) |
| **Objectif** | Comprendre le rooting et ses impacts sur la sécurité |
| **Données** | Fictives uniquement |
| **Réseau** | Environnement de test isolé |

> **Pourquoi c'est important :** la fiche périmètre agit comme un **contrat** définissant précisément ce qui est testé et dans quelles conditions. Sans périmètre défini, pas d'audit fiable.

---

## Étape 3 — Démarrer un AVD propre

### 🚀 Procédure
1. Ouvrir **Android Studio → Device Manager → Start** (ou créer un AVD avec API 29+)
2. Vérifier : écran d'accueil Android visible, **aucun compte personnel** connecté
3. Vérification ADB :
   ```bash
   adb devices
   ```

### 💡 Conseils
- Privilégier les **versions récentes d'Android (API 29+)** pour bénéficier des protections modernes.
- **Ne jamais réutiliser un AVD "sale"** avec des applications résiduelles — les résidus fausseraient les résultats comme un tube à essai contaminé.

---

## Étape 4 — Installer et lancer l'app de test

```bash
adb install app-debug.apk
```

*Alternative :* utiliser le bouton **Run** ▶️ dans Android Studio.

### ✅ Vérifications
- L'application s'ouvre sans erreur
- Le scénario de base est réalisable
- **Version de l'application notée** : *MyTestApp v1.0* — crucial car les comportements de sécurité varient entre versions (principe identique à la version d'un médicament en essai clinique).

---

## Étape 5 — Définir 3 scénarios simples

Les scénarios sont les **parcours utilisateur de référence** — équivalents aux étapes d'un protocole expérimental : simples, reproductibles, sans contenu aléatoire.

### 📋 Tableau des scénarios

| # | Scénario | Entrée exacte | Résultat attendu |
|---|----------|---------------|------------------|
| 1 | **Ouvrir l'écran d'accueil** | Lancer l'application | Liste de 5 produits affichée dans l'ordre défini |
| 2 | **Rechercher un item** | Saisir `Smart` dans la barre | 1 résultat filtré : "Smartphone" |
| 3 | **Ouvrir un détail** | Tap sur "Smartphone" | Fiche produit avec description + prix `599,00 €` |

### 🧪 Commandes ADB pour automatisation

```bash
# Scénario 1
adb shell am start -n ma.ensa.mytestapp/.MainActivity
adb shell screencap -p /sdcard/s1.png && adb pull /sdcard/s1.png scenario1_accueil.png

# Scénario 2
adb shell input tap 540 280
adb shell input text "Smart"
adb shell screencap -p /sdcard/s2.png && adb pull /sdcard/s2.png scenario2_recherche.png

# Scénario 3
adb shell input tap 540 674
adb shell screencap -p /sdcard/s3.png && adb pull /sdcard/s3.png scenario3_detail.png
```

<img width="2552" height="1401" alt="image" src="https://github.com/user-attachments/assets/074b5aa0-96eb-402a-a062-0409f1f3a17d" />

---

## Étape 6 — Android Security (résumé)

La sécurité Android repose sur plusieurs couches complémentaires comme les épaisseurs d'un oignon. Le **sandboxing applicatif** isole chaque app dans son propre environnement (une salle de classe fermée) : aucune app ne peut accéder aux données des autres. Le **modèle de permissions** contrôle l'accès aux ressources sensibles (caméra, contacts, stockage) : l'utilisateur autorise explicitement chaque accès, comme demander au professeur avant d'utiliser un équipement. Enfin, l'**intégrité du système** est assurée par Verified Boot, SELinux et le verrouillage du bootloader, qui empêchent toute modification non autorisée — l'équivalent de verrouiller le bâtiment entier. Ces trois mécanismes se renforcent mutuellement, et **le rooting casse précisément cet équilibre** en contournant les permissions et en affaiblissant l'isolation.

🔗 Référence : https://source.android.com/docs/security

---

## Étape 7 — Verified Boot

### 🎯 Objectif principal
**Garantir que le système qui démarre est bien celui prévu par le fabricant**, sans modifications malveillantes. Chaque composant est vérifié cryptographiquement avant d'être exécuté. *Analogie : un système d'alarme vérifiant que les serrures n'ont pas été modifiées pendant votre absence.*

### 🔗 Chain of Trust (chaîne de confiance)
Série de **vérifications en cascade** où chaque composant vérifie l'authenticité du suivant avant de lui céder le contrôle. C'est une **chaîne de gardiens** où chacun contrôle l'identité de son successeur — depuis la racine matérielle immuable jusqu'à la partition système.

### 🏰 Pourquoi l'intégrité au démarrage est critique
Si le démarrage est compromis, **toutes les protections ultérieures peuvent être contournées** — sandboxing, permissions, chiffrement. Comme une forteresse dont la porte principale serait ouverte : peu importe la solidité des coffres à l'intérieur.

### 🧪 Commande de vérification

```bash
adb shell getprop ro.boot.verifiedbootstate    # Attendu "green" sur image signée
```

### 🎨 Interprétation des couleurs

| État | Signification | Comportement |
|------|--------------|--------------|
| 🟢 **Green** | Système vérifié et intègre | Démarrage normal |
| 🟡 **Yellow / Orange** | Système modifié (clé custom connue) | Avertissement affiché |
| 🔴 **Red** | Intégrité compromise | Démarrage bloqué ou alerte critique |

🔗 Référence : https://source.android.com/docs/security/features/verifiedboot

---

## Étape 8 — AVB (Android Verified Boot)

**AVB** est la version 2.0 moderne de Verified Boot — évolution comparable au passage d'une serrure mécanique à un système électronique programmable. AVB ajoute une **vérification d'intégrité moderne au niveau des partitions** via des métadonnées signées (`vbmeta`), ainsi qu'une **protection anti-rollback** qui empêche l'installation d'anciennes versions du système contenant des failles connues (comme empêcher le remplacement d'une serrure moderne par un ancien modèle crochetable).

### 🧪 Vérification (fastboot, device labo uniquement)

```bash
fastboot getvar avb_boot_state
```

🔗 Référence : https://source.android.com/docs/security/features/verifiedboot/avb

---

## Étape 9 — Définir le rooting

Le **rooting** est l'opération qui consiste à obtenir les **privilèges super-utilisateur** sur un appareil Android, offrant un accès administrateur total. Cette élévation **modifie les protections natives et rompt la chaîne de confiance** du système. Elle reste **utile en laboratoire** pour observer certains comportements de bas niveau (forensique, analyse de malwares). Étant **risquée**, elle impose un cadre strict : **isolement + traçabilité + reset**.

### 🔑 Analogie
Le rooting, c'est comme détenir un **passe-partout** ouvrant toutes les portes d'un bâtiment. Très utile pour la maintenance, mais dangereux si mal utilisé.

### 📜 Contexte historique
Le terme **"root"** vient d'UNIX, où l'administrateur — au pouvoir illimité — porte ce nom en référence à la racine (`/`) de l'arborescence. Android étant basé sur Linux (descendant d'UNIX), rooter un appareil signifie **devenir cet administrateur tout-puissant**.

---

## Étape 10 — Intérêt en laboratoire

> **En labo autorisé uniquement**, un environnement privilégié peut aider à :

- ✅ **Observer des artefacts système normalement inaccessibles** (ex : `/data/data/`)
- ✅ **Analyser les comportements runtime de l'application à bas niveau** (hooks, mémoire, IPC)
- ✅ **Tester la robustesse du stockage face à un attaquant privilégié** (chiffrement vs repos sur protection système)

### 💡 Cas d'usage concret
Avec les privilèges root, on peut vérifier si une application :
- ❌ **Mauvaise pratique** : se repose uniquement sur le sandboxing Android
- ✅ **Bonne pratique** : chiffre elle-même ses données sensibles

### ⚖️ Contexte légal
Dans certains pays, le rooting peut **violer les conditions d'utilisation du fabricant** ou des lois sur les mesures techniques de protection. **Toujours obtenir une autorisation explicite** avant ces tests.

---

## Étape 11 — Matrice de risques

| # | Risque | Conséquence |
|---|--------|-------------|
| 1 | **Intégrité non garantie** | Conclusions biaisées sur la sécurité réelle |
| 2 | **Surface d'attaque accrue** (hors labo) | Exposition à des menaces externes |
| 3 | **Données sensibles exposées** | Violation potentielle de confidentialité |
| 4 | **Instabilité système** | Tests non reproductibles, résultats incohérents |
| 5 | **Mélange comptes perso/test** | Fuite d'informations personnelles |
| 6 | **Mauvais nettoyage fin de séance** | Persistance de données sensibles |
| 7 | **Réseau non isolé** | Effets involontaires sur systèmes externes |
| 8 | **Traçabilité insuffisante** | Tests impossibles à reproduire ou à auditer |

> **Principe :** chaque risque doit être associé à une mesure d'atténuation — fondement de la gestion des risques en cybersécurité.

---

## Étape 12 — Mesures défensives

| # | Mesure défensive | Atténue le risque |
|---|-----------------|-------------------|
| 1 | **Réseau isolé** pour éviter toute communication non contrôlée | R2, R7 |
| 2 | **Données fictives uniquement** pour éliminer tout risque de fuite | R3, R5 |
| 3 | **AVD/Device dédié** exclusivement aux tests de sécurité | R2, R5 |
| 4 | **Snapshots / Wipe** en fin de séance | R6 |
| 5 | **Journal de configuration détaillé** pour la reproductibilité | R4, R8 |
| 6 | **Aucun compte personnel** utilisé | R3, R5 |
| 7 | **Contrôle strict des APK** installées | R2, R3 |
| 8 | **Horodatage + captures** des étapes | R8 |

> **Analogie :** ces mesures fonctionnent comme les protocoles d'un laboratoire de chimie manipulant des substances dangereuses — isolement, équipement dédié, décontamination, documentation rigoureuse.

---

## Étape 13 — OWASP MASVS

> **MASVS** (*Mobile Application Security Verification Standard*) = le standard OWASP qui **définit QUOI vérifier** dans une app mobile.

### 🔐 STORAGE-1 — Stockage sécurisé
Les **données sensibles** (clés API, mots de passe, tokens) doivent être stockées de manière sécurisée via des **fonctions de chiffrement appropriées** (Android Keystore, EncryptedSharedPreferences), jamais en clair.

### 🌐 NETWORK-1 — Communications sécurisées
Toutes les communications réseau doivent utiliser **TLS avec une configuration correcte** et effectuer une **vérification rigoureuse des certificats** (pas de `TrustAllCerts`, certificate pinning recommandé).

### 🛠️ Application pratique
Lors des tests avec privilèges root, on peut **vérifier la conformité** en :
- Examinant les fichiers de stockage dans `/data/data/[package]/`
- Interceptant le trafic réseau via un proxy HTTPS

🔗 Référence : https://mas.owasp.org/MASVS/

---

## Étape 14 — OWASP MASTG

> **MASTG** (*Mobile Application Security Testing Guide*) = le guide OWASP qui **explique COMMENT vérifier** les exigences MASVS.

### 🧪 Test 1 — Inspection des SharedPreferences
Vérifier si les fichiers de préférences contiennent des **informations sensibles en clair** :
```bash
adb shell
run-as ma.ensa.mytestapp
cat /data/data/ma.ensa.mytestapp/shared_prefs/*.xml
```

### 🧪 Test 2 — Analyse des logs d'exécution
Détecter les **fuites d'informations sensibles** via `logcat` pendant l'exécution :
```bash
adb logcat -d | grep -iE "password|token|key|secret"
```

### 💡 Astuce technique
Avec les privilèges root, le dossier **`/data/data/`** devient accessible — il contient toutes les données privées des applications, normalement isolées.

🔗 Référence : https://mas.owasp.org/MASTG/

---

## Étape 15 — Commandes de rooting (synthèse)

### 🔧 Commandes principales

```bash
adb devices
adb root
adb remount
adb shell id
adb shell getprop ro.boot.veritymode
adb shell getprop ro.boot.vbmeta.device_state
adb shell "su -c id"
```

### 🆘 Dépannage
Si `adb root` échoue avec le message :
> *"adbd cannot run as root in production builds"*

C'est **normal sur les builds de production**. Utiliser un **émulateur** ou un appareil de laboratoire configuré pour le root.

### 🔓 Option permissive

```bash
adb disable-verity      # Désactiver dm-verity
adb reboot              # Redémarrer
adb remount             # Remonter après redémarrage
adb logcat -d | tail -n 200 > logcat_root_check.txt
```

> **Explication :** désactiver dm-verity permet de modifier les partitions système normalement en lecture seule. C'est comme **désactiver l'alarme avant d'ouvrir un coffre-fort**.

### 🔬 Fastboot (labo uniquement)

```bash
fastboot oem device-info
fastboot getvar avb_boot_state
fastboot boot magisk_patched.img    # Boot temporaire (pas de flash)
```

### 🪄 Qu'est-ce que Magisk ?
**Magisk** est un outil de rooting populaire qui modifie l'image boot **sans toucher à la partition système** ("systemless root"). Cette approche peut contourner certaines détections de root.

---

## Étape 16 — Fiche environnement (traçabilité)

| Champ | Valeur |
|-------|--------|
| **Date / Auteur** | *[À compléter]* |
| **Support** | AVD Pixel 4 API 33 |
| **Version Android / API** | Android 13 (API 33) |
| **Application + version** | MyTestApp v1.0 |
| **Scénario 1** | Ouvrir écran d'accueil → Liste des 5 produits |
| **Scénario 2** | Recherche "Smart" → 1 résultat (Smartphone) |
| **Scénario 3** | Tap sur Smartphone → Détail avec prix 599,00 € |
| **Observations factuelles** | `verifiedbootstate = orange` après disable-verity, `uid=0(root)` confirmé |
| **Limites** | AVD ne simule pas AVB hardware ; pas de fastboot réel |
| **Reset effectué** | ✅ Oui — Wipe Data via Device Manager |
| **Preuve du reset** | Capture de l'assistant de configuration initial |

### 📸 Captures à inclure dans le dépôt GitHub
- `captures/app_lancee.png`
- `captures/adb_root_result.png`
- `captures/verifiedbootstate.png`
- `captures/scenario1_accueil.png`
- `captures/scenario2_recherche.png`
- `captures/scenario3_detail.png`
- `captures/wipe_proof.png`

> **Importance :** en sécurité, **la documentation est aussi importante que le test lui-même**. Sans traçabilité, un test n'a pas de valeur probante.

---

## Étape 17 — Remise à zéro de l'AVD

### 🖥️ Via l'interface
**Android Studio → Device Manager → ⋮ → Wipe Data** (ou Delete + Recreate)

### 💻 Via commandes

```bash
adb emu avd stop
adb emu avd wipe-data
```

### ⚠️ Pourquoi c'est crucial
Ne pas réinitialiser l'environnement revient à **laisser des produits chimiques sur les paillasses d'un labo** : dangereux pour la prochaine personne et source de contamination des futurs résultats.

### 📸 Preuve de reset
Capture d'écran de l'**assistant initial Android** ou du premier écran de configuration après redémarrage.

---

## Étape 18 — Remise à zéro device labo (si utilisé)

### 🔄 Procédure
1. **Paramètres système → Réinitialisation usine → Redémarrer**
2. Vérifier l'**absence de comptes / profils / certificats**
3. Preuve : assistant de configuration initial affiché

### 🔍 Vérification supplémentaire
Contrôler **l'absence de certificats racine personnalisés** dans les paramètres de sécurité — ils pourraient permettre l'interception du trafic HTTPS.

### 🔧 Option fastboot (labo uniquement)

```bash
fastboot erase userdata    # Puis redémarrer
```

> **Différence technique :** la réinitialisation via paramètres peut laisser des traces dans certaines partitions, tandis que `fastboot erase` effectue un **effacement de bas niveau plus complet**.

---

## Étape 19 — Livrables

### 📦 Contenu du dépôt GitHub

```
📁 rapport-rooting-android/
├── 📄 README.md                      ← Ce rapport
├── 📁 app/                           ← Code source MyTestApp
│   ├── src/main/java/...
│   └── build.gradle
├── 📁 captures/                      ← Preuves visuelles
│   ├── scenario1_accueil.png
│   ├── scenario2_recherche.png
│   ├── scenario3_detail.png
│   ├── adb_root_result.png
│   ├── verifiedbootstate.png
│   └── wipe_proof.png
├── 📁 logs/                          ← Logs des tests
│   └── logcat_root_check.txt
├── 📄 fiche_environnement.md         ← Traçabilité
└── 📄 checklist_finale.md            ← Checklist signée
```

### ✅ Éléments inclus
- [x] Définition du rooting (4 phrases)
- [x] Schéma simplifié Verified Boot / AVB (chaîne de confiance)
- [x] 8 risques + 8 mesures défensives
- [x] MASVS : 2 exigences résumées (STORAGE-1, NETWORK-1)
- [x] MASTG : 2 idées de tests (shared_prefs, logcat)
- [x] Fiche environnement remplie
- [x] Checklist reset signée + preuves

### 🔗 Schéma simplifié — Chain of Trust

```
┌───────────────────────────┐
│  Root of Trust (Hardware) │  ← Clé immuable en matériel
└────────────┬──────────────┘
             │ vérifie
             ▼
┌───────────────────────────┐
│      Bootloader           │
└────────────┬──────────────┘
             │ vérifie
             ▼
┌───────────────────────────┐
│        Kernel             │
└────────────┬──────────────┘
             │ vérifie
             ▼
┌───────────────────────────┐
│   Partition /system       │
└────────────┬──────────────┘
             │ vérifie
             ▼
┌───────────────────────────┐
│   Applications & Data     │
└───────────────────────────┘
```

---

## Étape 20 — Checklist finale

### ✅ Avant les tests (Plan)
- [ ] Périmètre écrit et validé
- [ ] AVD neuf créé
- [ ] Application de test installée
- [ ] 3 scénarios documentés
- [ ] Versions Android + app notées

### ✅ Après les tests (Check & Act)
- [ ] Données de test supprimées
- [ ] Reset effectué (wipe AVD ou reset device)
- [ ] Preuve de reset archivée
- [ ] Rapport + traçabilité sauvegardés sur GitHub
- [ ] **Aucun compte personnel utilisé**

> **Méthodologie professionnelle :** cette checklist suit le cycle **PDCA** (*Plan – Do – Check – Act*) : planification, exécution contrôlée, vérification, nettoyage.

---

## 📎 Annexes

### 🔗 Références
- [Android Security Documentation](https://source.android.com/docs/security)
- [Verified Boot](https://source.android.com/docs/security/features/verifiedboot)
- [Android Verified Boot (AVB)](https://source.android.com/docs/security/features/verifiedboot/avb)
- [OWASP MASVS](https://mas.owasp.org/MASVS/)
- [OWASP MASTG](https://mas.owasp.org/MASTG/)

### 📝 Signature
**Auteur :** *[Votre nom]*
**Date :** *[jj/mm/aaaa]*
**Signature :** _______________________

---

> ⚠️ **Avertissement final :** Ce rapport décrit des manipulations réalisées **exclusivement dans un environnement de laboratoire autorisé** (émulateur Android Studio). Aucun appareil personnel n'a été modifié, et aucune donnée réelle n'a été exposée. Le rooting effectué sur un appareil en production violerait les conditions d'utilisation et exposerait l'appareil à des risques significatifs.
