[🇩🇪 Deutsch](README.md) | [🇬🇧 English](README.en.md) | 🇫🇷 **Français**

# Locked Out

## Comment reprendre pleinement le contrôle d'un ordinateur portable géré par une organisation

### Un guide technique complet sur les verrouillages BIOS, les disques auto-chiffrants et la réinstallation du système d'exploitation

---

*Solutions Matérielles & Phreaking 101 – Volume 1*

*Une référence pratique pour le conseil informatique, la sécurité des postes de travail et la récupération de matériel*

---

## Mentions légales et licence

Cet ouvrage documente des procédures techniques réelles pour restaurer le plein contrôle sur un système informatique légalement acquis. Il s'adresse aux professionnels de l'informatique, aux chercheurs en sécurité, aux administrateurs système et aux utilisateurs finaux techniquement avertis.

**Licence de la version source (GitHub) :** Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0) — voir [LICENSE](LICENSE)

**Édition livre :** Tous droits réservés pour l'édition imprimée et numérique du livre. Les procédures techniques sous-jacentes relèvent du domaine public ; la présentation, la structuration et la formulation spécifiques de cet ouvrage sont soumises au droit d'auteur.

**Avertissement :** Les procédures décrites dans ce guide entraînent une perte de données complète et irréversible sur l'appareil concerné. L'auteur décline toute responsabilité pour les dommages, pertes de données ou conséquences juridiques résultant de l'application des méthodes décrites. Ces procédures ne doivent être appliquées qu'à des appareils dont l'utilisateur possède des droits de propriété complets et démontrables.

---

## Avant-propos

Chaque année, des centaines de milliers d'ordinateurs portables provenant d'entreprises, d'administrations et d'établissements d'enseignement changent de propriétaire. Ils sont mis au rebut, vendus, donnés ou remis à des employés et des participants à des formations. Beaucoup de ces appareils constituent du matériel haut de gamme — et pourtant, ils finissent souvent à la déchetterie électronique, car leur nouveau propriétaire légitime ne parvient pas à les mettre en service.

La raison est rarement une panne matérielle. La raison est une chaîne de mécanismes de sécurité conçus pour un usage professionnel, que personne n'a retirés après la remise de l'appareil : paramètres BIOS verrouillés, agents de gestion ancrés dans le micrologiciel, contrôleurs de stockage virtualisés et disques chiffrés au niveau matériel.

Pour quelqu'un sans connaissances techniques approfondies, un tel appareil semble tout simplement défectueux. Impossible de le réinitialiser, impossible d'installer un nouveau système d'exploitation, et chaque paramètre affiche la mention décourageante « géré par votre organisation ».

Ce guide illustre, à travers l'exemple continu d'un appareil réel — un Acer TravelMate P216-51-TCO provenant d'un établissement de formation continue — comment défaire cette chaîne de manière systématique et légale. Ce n'est pas un ouvrage théorique. Chaque étape a été réalisée sur du matériel réel, chaque erreur survenue est documentée, et chaque impasse est nommée afin que le lecteur puisse l'éviter.

L'ambition est double : ce guide doit fournir au praticien une marche à suivre concrète et vérifiable, étape par étape. En même temps, il doit expliquer les technologies sous-jacentes de façon à ce que le lecteur puisse transposer ces connaissances à d'autres appareils et d'autres fabricants. Quiconque a compris les concepts derrière Intel VMD, TCG OPAL et Absolute Persistence n'est plus dépendant d'un tutoriel unique, mais peut analyser lui-même tout verrouillage comparable.

La souveraineté sur son propre matériel n'est plus une évidence. Ce guide est une contribution pour la reconquérir.

---

## Table des matières

**Partie I – Fondamentaux**
1. Introduction et objectifs
2. Cadre juridique
3. Les quatre niveaux de verrouillage en un coup d'œil
4. Spécifications matérielles de l'appareil exemple
5. Outils, logiciels et préparation

**Partie II – La récupération étape par étape**
6. Phase 1 – Accès au BIOS et mot de passe superviseur
7. Phase 2 – Désactivation du module Absolute Persistence
8. Phase 3 – Secure Boot et configuration du démarrage
9. Phase 4 – Créer correctement le support d'installation
10. Phase 5 – Contrôleur Intel VMD
11. Phase 6 – Déverrouiller le disque auto-chiffrant OPAL
12. Phase 7 – Installation de Windows et contournement de l'OOBE
13. Phase 8 – Installation des pilotes et finalisation

**Partie III – Référence**
14. Matrice de dépannage
15. Contexte technique en détail
16. Leçons apprises
17. Glossaire
18. Référence des commandes
19. Ressources complémentaires

---

# Partie I – Fondamentaux

## 1. Introduction et objectifs

### 1.1 À qui s'adresse ce guide

Ce guide s'adresse à trois groupes de lecteurs. Premièrement, aux prestataires et consultants informatiques régulièrement confrontés à la remise en état de matériel professionnel d'occasion. Deuxièmement, aux chercheurs en sécurité et administrateurs système souhaitant comprendre les mécanismes de la sécurité des postes de travail modernes sous l'angle de la récupération. Troisièmement, aux utilisateurs finaux techniquement avertis souhaitant mettre en service un appareil légalement acquis mais verrouillé.

### 1.2 Ce que ce guide apporte

Ce guide parcourt l'ensemble du processus de récupération à travers un cas réel unique et continu. Il ne traite pas seulement le chemin qui mène au succès, mais documente délibérément aussi les tentatives infructueuses, car comprendre une impasse est souvent plus instructif que la simple connaissance de la solution.

### 1.3 Ce que ce guide n'apporte pas

Ce guide n'est pas un mode d'emploi pour contourner les mécanismes de sécurité d'un appareil appartenant à autrui. Il ne traite pas des procédures permettant de deviner, de casser ou de contourner par manipulation matérielle de la puce BIOS un mot de passe superviseur valide. Lorsque de telles procédures existent, elles sont mentionnées par souci d'exhaustivité, mais non détaillées, car elles ne sont tout simplement pas nécessaires sur son propre appareil.

---

## 2. Cadre juridique

L'évaluation juridique des procédures décrites ici dépend entièrement du régime de propriété de l'appareil.

Si l'utilisateur est propriétaire légitime et sans restriction de l'appareil, cette propriété inclut également le droit de supprimer les logiciels installés, de changer de système d'exploitation et de modifier les paramètres du micrologiciel. Les logiciels de gestion et le chiffrement mis en place par une organisation précédente ne font pas obstacle à ce droit.

Il en va différemment pour les appareils loués, en leasing ou simplement mis à disposition, dont la propriété reste à l'organisation. Dans ce cas, les interventions décrites peuvent constituer une violation contractuelle ou une infraction.

En cas de doute, il convient d'obtenir au préalable une confirmation écrite de l'organisation cédante attestant que l'appareil est libéré pour un usage privé libre. L'appareil exemple de ce guide a été explicitement transféré en propriété au participant à l'issue d'une formation.

---

## 3. Les quatre niveaux de verrouillage en un coup d'œil

Un ordinateur portable professionnel correctement provisionné n'est pas protégé par un seul mécanisme, mais par plusieurs couches indépendantes. Celles-ci doivent être retirées dans le bon ordre, car elles s'appuient les unes sur les autres.

**Niveau 1 – Mot de passe superviseur du BIOS.** Empêche la modification de tous les paramètres du micrologiciel liés à la sécurité. Sans accès à ce niveau, toute intervention ultérieure est bloquée.

**Niveau 2 – Module Absolute Persistence.** Un agent de gestion ancré dans le BIOS, qui survit à une réinstallation du système d'exploitation et se réactive de lui-même.

**Niveau 3 – Intel Volume Management Device.** Une couche de virtualisation du stockage qui dissimule le SSD NVMe à l'installateur du système d'exploitation.

**Niveau 4 – Disque auto-chiffrant OPAL.** Un chiffrement matériel au niveau du contrôleur SSD, rendant le disque totalement inaccessible.

L'ordre n'est pas arbitraire. Sans accès au BIOS (niveau 1), ni Absolute Persistence ni VMD ne peuvent être modifiés. Sans suppression du verrouillage OPAL (niveau 4), le SSD reste invisible même après résolution du problème VMD.

---

## 4. Spécifications matérielles de l'appareil exemple

| Composant | Spécification |
|---|---|
| Modèle | Acer TravelMate P216-51-TCO |
| Version du BIOS | Insyde Corp. V1.20 |
| Processeur | Intel Core i5-1335U, 13ᵉ génération (Raptor Lake-U) |
| Mémoire vive | 16 Go |
| Stockage | WD PC SN740 NVMe SED, 512 Go, M.2 2280 |
| Architecture | x86_64, 64 bits |
| TPM | TPM 2.0, présent et activé |
| Technologies de sécurité | Intel VMD, TCG OPAL 2.0, Absolute Persistence, Secure Boot, UEFI |

Cette configuration est représentative de la génération d'ordinateurs portables professionnels livrés depuis environ 2022. Les technologies traitées ici se retrouvent sous une forme comparable chez Lenovo ThinkPad, Dell Latitude et HP EliteBook.

---

## 5. Outils, logiciels et préparation

### 5.1 Matériel nécessaire

L'ordinateur portable à déverrouiller est au centre du dispositif. Il faut en outre un second appareil Windows pleinement fonctionnel pour créer les supports d'installation et télécharger les pilotes. Au moins trois clés USB de 8 Go ou plus sont nécessaires : une pour le support d'installation Windows, une pour les paquets de pilotes et une pour un système Linux live. Un tournevis cruciforme est nécessaire pour ouvrir le capot inférieur et lire l'étiquette du SSD afin d'identifier le PSID. Un smartphone pour la documentation photographique est vivement recommandé, car les écrans BIOS ne peuvent pas être capturés par une capture d'écran classique.

### 5.2 Logiciels nécessaires

Sur le second appareil, installer ou télécharger les programmes suivants : Rufus pour créer des supports USB amorçables, le Microsoft Media Creation Tool comme source fiable d'une image ISO Windows, une image ISO Ubuntu 22.04 LTS Desktop pour le système live, ainsi que, en option, 7-Zip pour décompresser les archives de pilotes.

### 5.3 Prérequis de connaissances

Le lecteur doit être à l'aise avec la navigation dans le BIOS, posséder une expérience de base de la ligne de commande Linux et comprendre les concepts de partitionnement et de systèmes de fichiers. Là où des connaissances spécifiques sont nécessaires, elles sont expliquées dans le glossaire (chapitre 17).

---

# Partie II – La récupération étape par étape

## 6. Phase 1 – Accès au BIOS et mot de passe superviseur

### 6.1 Première inspection du BIOS

L'ordinateur portable est éteint puis rallumé. Pendant le Power-On Self-Test, la touche F2 est pressée à plusieurs reprises jusqu'à l'apparition du BIOS Setup. Le BIOS de cette gamme Acer est organisé en onglets Information, Main, Advanced, Security, Boot et Exit.

### 6.2 Diagnostic du verrouillage

L'onglet Security révèle le cœur du problème :

```
Set Supervisor Password:    [activé]
Change Supervisor Password: [N/A]
Set HDD0(OPAL) Password:    [activé]
```

Un mot de passe superviseur étant défini, toutes les options dépendantes sont verrouillées. Secure Boot, Absolute Persistence et d'autres paramètres ne peuvent pas être modifiés.

### 6.3 Solution – Définir son propre mot de passe superviseur

L'étape décisive, et étonnamment simple : de nombreuses implémentations BIOS permettent d'écraser le mot de passe superviseur existant en définissant un mot de passe personnel, à condition de disposer d'un accès physique à l'appareil. Il ne s'agit pas d'une faille de sécurité, mais d'un comportement prévu par le fabricant pour le propriétaire légitime.

Dans l'onglet Security, sélectionner « Set Supervisor Password », définir et confirmer un nouveau mot de passe personnel. Après avoir sauvegardé avec F10 et être revenu dans le BIOS avec le nouveau mot de passe, toutes les options précédemment verrouillées sont déverrouillées.

### 6.4 Vérification

Après avoir défini le mot de passe avec succès, les entrées précédemment verrouillées apparaissent modifiables. L'appareil a ainsi perdu le premier niveau de verrouillage.

> **Conseil pratique :** Si l'option « Absolute Persistence Module » reste grisée même après avoir défini le mot de passe, celui-ci n'a pas été correctement écrasé. Dans ce cas, recommencer la procédure et s'assurer que le nouveau mot de passe est bien actif.

---

## 7. Phase 2 – Désactivation du module Absolute Persistence

### 7.1 Contexte

Le module Absolute Persistence, historiquement connu sous le nom de Computrace, est une technologie anti-vol et de gestion ancrée dans le micrologiciel du BIOS. Son agent est intégré si profondément dans le système qu'il survit à une réinstallation complète du système d'exploitation et se réimplante automatiquement au démarrage suivant.

Tant que ce module est actif, l'appareil ne peut pas être totalement dissocié de l'organisation d'origine.

### 7.2 Désactivation

Dans l'onglet Security, rechercher l'entrée « Absolute Persistence Module ». La valeur par défaut sur un appareil provisionné est généralement « Enabled ».

```
Absolute Persistence Module:   Enabled  →  Disabled
```

Le paramètre est réglé sur « Disabled » puis sauvegardé avec F10. Cette étape est permanente.

> **Conseil pratique :** La désactivation devrait intervenir avant toute autre étape. Si Absolute Persistence n'est désactivé qu'après l'installation du système d'exploitation, l'agent peut déjà avoir effectué des configurations entre-temps.

---

## 8. Phase 3 – Secure Boot et configuration du démarrage

### 8.1 État de Secure Boot

Dans l'onglet Boot, vérifier l'état de Secure Boot. Sur les appareils provisionnés, celui-ci est généralement activé, ce qui empêche le démarrage depuis des supports USB non signés.

### 8.2 Configuration

Pour la réinstallation depuis un support personnalisé, Secure Boot est temporairement désactivé. Dans l'onglet Boot, désactiver le commutateur correspondant. Si nécessaire, « Erase all Secure Boot Settings » peut également être exécuté dans l'onglet Security. Le Boot Mode reste sur UEFI. Le menu de démarrage F12 est activé dans l'onglet Main pour permettre un démarrage ponctuel depuis USB.

### 8.3 Avertissement sur une erreur fréquente

Si Secure Boot est désactivé alors que le Windows d'origine, géré par l'organisation, est encore installé, un écran bleu avec le code d'arrêt « INACCESSIBLE BOOT DEVICE » peut apparaître au démarrage suivant. La cause est que l'installation existante dépend d'une configuration de démarrage spécifique. Comme le système d'exploitation d'origine doit de toute façon être supprimé, ce n'est pas un problème : il suffit de démarrer directement depuis le support d'installation USB.

---

## 9. Phase 4 – Créer correctement le support d'installation

### 9.1 Une erreur fréquente aux conséquences importantes

L'approche évidente mais erronée consiste à simplement copier un fichier ISO sur une clé USB. Le support obtenu n'est pas amorçable. Une tentative de démarrage produit un message d'erreur du type :

```
[FAIL] Load failure: [26] Security Violation
```

Une image ISO est une image disque et doit être écrite correctement sur la clé, de manière à créer une structure de partitions amorçable.

### 9.2 Création correcte avec Rufus

Sur le second appareil, lancer Rufus. Sélectionner la clé USB, charger l'ISO via le bouton SÉLECTION et utiliser les paramètres suivants :

```
Type d'image :          Installation Windows standard
Schéma de partition :    GPT
Système cible :          UEFI (sans CSM)
Système de fichiers :    NTFS
```

Après avoir cliqué sur DÉMARRER, le support est créé.

### 9.3 Le choix de la source de l'ISO

Voici un point subtil mais lourd de conséquences. Certaines versions très récentes de Windows — observé avec Windows 10 build 19045.6937 ainsi qu'avec Windows 11 24H2 — imposent une connexion internet et un compte Microsoft lors de la configuration initiale. Combiné aux problèmes de pilotes de ce matériel, cela conduit à une boucle infinie difficile à briser.

La source la plus fiable est le Microsoft Media Creation Tool officiel. Il télécharge une version compatible et stable, qui peut être configurée sans connexion en ligne forcée. Cette recommandation découle directement de l'expérience acquise au cours de ce projet.

---

## 10. Phase 5 – Contrôleur Intel VMD

### 10.1 Le symptôme

En arrivant sur l'écran d'installation « Où voulez-vous installer Windows ? », la liste des disques apparaît vide. Une invite de commande, ouverte avec Maj + F10, et la séquence de commandes `diskpart` suivie de `list disk`, confirme le problème : seules les clés USB connectées sont détectées, le SSD NVMe interne est totalement absent.

### 10.2 La cause

Les processeurs Intel à partir de la 11ᵉ génération utilisent la technologie Volume Management Device. Elle achemine les accès NVMe via un contrôleur géré par le chipset. Sans le pilote Intel Rapid Storage Technology approprié, le SSD reste invisible pour l'installateur.

### 10.3 Solution A – Charger le pilote VMD

Le pilote Intel RST VMD est téléchargé depuis le site de support Intel (paquet « F6flpy-x64 Intel VMD »). Si le paquet se présente sous forme de fichier exécutable, il est décompressé avec 7-Zip jusqu'à ce que les fichiers INF soient visibles. Ceux-ci sont copiés sur une clé USB séparée.

Pendant l'installation de Windows, sélectionner « Charger un pilote » et naviguer exactement jusqu'au sous-dossier contenant les fichiers INF. Un piège central : Windows ne parcourt pas les sous-dossiers de manière récursive. Il faut sélectionner directement le dossier le plus profond. Une fois la détection réussie, le pilote apparaît sous un nom du type « Intel RST VMD Managed Controller 09AB ».

### 10.4 Solution B – Désactiver VMD dans le BIOS

La voie la plus robuste passe par le BIOS. L'option « VMD Controller » se trouve — et c'est un enseignement essentiel de ce projet — non pas dans l'onglet Advanced, où on la chercherait d'abord, mais dans l'onglet Main. Sur certaines versions de BIOS, elle ne devient visible qu'après avoir appuyé sur Ctrl + S.

```
VMD Controller:   Enabled  →  Disabled
```

Après la désactivation, le SSD apparaît directement dans l'installateur sans qu'un pilote doive être chargé.

> **Effet secondaire important :** Si Windows est installé avec VMD actif et un pilote chargé, il ne démarrera plus sans VMD. Le choix entre la voie du pilote et la désactivation doit donc être fait avant l'installation.

### 10.5 Expérience tirée de ce projet

Dans le cas concret, même le pilote VMD chargé avec succès n'a pas permis l'affichage du SSD. Ce fut l'indice décisif qu'un verrouillage supplémentaire, plus profond, existait : le chiffrement OPAL.

---

## 11. Phase 6 – Déverrouiller le disque auto-chiffrant OPAL

### 11.1 Diagnostic

Si le SSD reste invisible dans `diskpart` même après résolution du problème VMD, un chiffrement matériel OPAL actif est fort probable. Le SSD est alors verrouillé au niveau du contrôleur et inaccessible à tout système d'exploitation.

### 11.2 Vérification

Dans le BIOS, l'onglet Security confirme le soupçon :

```
Set HDD0(OPAL) Password:    [activé]
Revert HDD0(OPAL) Device:   [Entrée]
```

La présence d'une option de revert pour un périphérique OPAL prouve qu'il s'agit d'un SSD chiffré compatible OPAL.

### 11.3 Le concept du PSID Revert

Chaque SSD conforme à la norme TCG OPAL 2.0 porte un Physical Security ID, un code alphanumérique de 32 caractères imprimé physiquement sur l'étiquette du SSD. Ce code permet de réinitialiser le SSD à son état d'usine sans connaître le mot de passe de chiffrement. L'opération génère une nouvelle clé cryptographique, rendant ainsi toutes les données précédentes irrémédiablement inaccessibles — une forme d'effacement instantané sécurisé appelée Cryptographic Erase.

### 11.4 Identifier le PSID

L'ordinateur portable est éteint et débranché de l'alimentation. Après avoir dévissé le capot inférieur, le SSD NVMe dans le connecteur M.2 est mis à nu. L'étiquette est photographiée en haute résolution et le PSID est noté.

Exemple :

```
SSD:  WD PC SN740 NVMe SSD SED 512GB
PSID: 04366292729678593939797930064536
```

> **Remarque critique :** Le code doit être lu avec exactitude. Une confusion entre 0 et O, 6 et B, 5 et S, ou 1 et I entraîne inévitablement une erreur `NOT_AUTHORIZED`. Dans le projet documenté, le revert a été rejeté dès la première tentative précisément pour cette raison — le dernier bloc avait été lu comme 556 au lieu de 536.

Après la lecture, le SSD est remis en place et l'appareil refermé.

### 11.5 Préparer la clé USB Ubuntu Live

Windows ne pouvant pas accéder au SSD, un système Linux live est utilisé pour exécuter le PSID revert. Sur le second appareil, télécharger une image ISO Ubuntu 22.04 LTS Desktop et l'écrire sur une clé USB avec Rufus (GPT, UEFI).

### 11.6 Démarrer Ubuntu Live

La clé Ubuntu est branchée sur l'Acer. Après la mise sous tension et l'appui sur F12, sélectionner la clé et choisir « Try Ubuntu » dans le menu de démarrage, et non « Install ».

### 11.7 Vérifier la détection du SSD

Dans le terminal, vérifier si Linux détecte le SSD :

```bash
sudo fdisk -l
```

Si une entrée de la forme `/dev/nvme0n1` apparaît avec le nom de modèle du SSD, le disque est accessible malgré le chiffrement OPAL actif — condition préalable au revert.

### 11.8 Obtenir sedutil

L'Ubuntu live ne dispose pas d'un dépôt de paquets complet. sedutil est donc chargé sous forme de binaire précompilé :

```bash
wget https://github.com/Drive-Trust-Alliance/exec/raw/master/sedutil_LINUX.tgz
```

### 11.9 Décompresser sedutil

```bash
tar -xzf sedutil_LINUX.tgz
cd sedutil/Release_x86_64
ls
```

Le dossier cible contient le binaire `sedutil-cli`.

### 11.10 Interroger l'état

```bash
sudo ./sedutil-cli --query /dev/nvme0n1
```

La sortie confirme la compatibilité OPAL 2.0 et l'état de verrouillage.

### 11.11 Exécuter le PSID Revert

```bash
sudo ./sedutil-cli --PSIDrevert 04366292729678593939797930064536 /dev/nvme0n1
```

### 11.12 Confirmation du succès

En cas de succès, la sortie indique :

```
revertTper completed successfully
```

Si `NOT_AUTHORIZED` apparaît à la place, accompagné de `Session start failed rc = 1`, le PSID a été mal lu. Il faut revérifier l'étiquette en haute résolution.

### 11.13 Résultat

Après un revert réussi, le SSD est entièrement déchiffré, réinitialisé à l'état d'usine, libéré de tout verrouillage OPAL et prêt pour une installation classique du système d'exploitation. Toutes les données précédemment présentes sont irrémédiablement effacées.

---

## 12. Phase 7 – Installation de Windows et contournement de l'OOBE

### 12.1 Démarrer l'installation

La clé Ubuntu est retirée, la clé d'installation Windows insérée. Après redémarrage et appui sur F12, sélectionner le support Windows.

### 12.2 Déroulement

Avec VMD désactivé, le SSD apparaît désormais directement. L'installation suit le chemin standard : choix de la langue, « Installer maintenant », « Je n'ai pas de clé de produit », choix de l'édition (Windows 10 Pro), installation personnalisée, suppression de toutes les partitions existantes sur le SSD interne et installation sur l'espace libéré. Plusieurs redémarrages automatiques suivent.

### 12.3 La boucle OOBE

Une fois l'installation proprement dite terminée, l'Out-of-Box Experience commence. Une boucle infinie peut alors survenir :

```
« Pourquoi mon PC a-t-il redémarré ? »
```

Chaque clic sur « Suivant » entraîne un nouveau redémarrage avec le même message. La cause est une tentative de forcer des mises à jour ou une connexion en ligne pendant la configuration.

### 12.4 Stratégies de contournement

Plusieurs approches sont disponibles, à essayer en pratique dans cet ordre.

**Débrancher physiquement le réseau.** Le câble réseau est débranché, l'ordinateur redémarré. Sans internet, la boucle de mise à jour ne peut souvent pas s'enclencher.

**Désactiver l'interface réseau par commande.** Ouvrir l'invite de commande avec Maj + F10 :

```cmd
netsh interface set interface name="Ethernet" admin=disable
```

**Contournement par le registre.** Également via l'invite de commande :

```cmd
reg add HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\OOBE /v BypassNRO /t REG_DWORD /d 1 /f
shutdown /r /t 0
```

**Astuce du compte Microsoft.** Si un compte est malgré tout exigé, un compte volontairement invalide (par exemple une adresse e-mail manifestement erronée avec un mot de passe quelconque) peut faire échouer la connexion, après quoi Windows propose de créer un compte local.

**Changer de support d'installation.** Si aucun contournement ne fonctionne, passer à l'ISO officielle du Media Creation Tool est la solution la plus fiable. Dans le projet documenté, ce fut précisément l'étape décisive : l'ISO utilisée initialement ne permettait aucun contournement, tandis que la version issue du Media Creation Tool s'est ensuite installée sans connexion en ligne forcée.

### 12.5 Configurer un compte local

Après un contournement réussi, un compte local est créé avec un nom d'utilisateur sans caractères spéciaux. Les paramètres de confidentialité sont configurés selon les préférences.

---

## 13. Phase 8 – Installation des pilotes et finalisation

### 13.1 Premier bilan

Après la première connexion, ouvrir le Gestionnaire de périphériques (Windows + X, Gestionnaire de périphériques). Plusieurs entrées apparaissent généralement sous « Autres périphériques » avec un point d'exclamation jaune, dont un « Contrôleur réseau » — l'adaptateur Wi-Fi pas encore installé. L'adaptateur réseau filaire (Realtek PCIe GbE) fonctionne en général déjà.

### 13.2 Pilotes via Windows Update

Avec le câble réseau connecté, rechercher les mises à jour sous Paramètres, Mise à jour et sécurité, Windows Update. Sous « Afficher les mises à jour facultatives » se trouvent les mises à jour de pilotes. La mise à jour du pilote Intel Corporation contient généralement le pilote Wi-Fi et doit être installée. Les composants audio DTS sont facultatifs ; une mise à jour de micrologiciel proposée est d'abord reportée.

### 13.3 Activer le Wi-Fi

Après l'installation du pilote et un redémarrage, l'adaptateur Wi-Fi (Intel Wi-Fi 6E AX211) apparaît dans le Gestionnaire de périphériques sous adaptateurs réseau et peut être activé par clic droit si nécessaire. Dans le projet documenté, la première mise à jour de pilote a suffi à établir la fonction Wi-Fi.

### 13.4 Ensemble complet de pilotes

Pour une fonctionnalité complète — capteur d'empreintes digitales, caméra, fonctions étendues du pavé tactile — télécharger le paquet complet de pilotes depuis le site de support Acer en indiquant le numéro de modèle.

### 13.5 Activation

La licence OEM ancrée dans l'UEFI s'active généralement automatiquement après connexion internet.

### 13.6 Remarque sur la fin du support

Windows 10 a perdu son support grand public. Un avertissement correspondant apparaît sur l'écran de mise à jour. La fonctionnalité n'est pas restreinte, mais le système ne reçoit plus de mises à jour de sécurité. Pour une utilisation à long terme, une mise à niveau gratuite vers Windows 11 est recommandée, et le matériel de cet appareil en remplit les conditions.

---

# Partie III – Référence

## 14. Matrice de dépannage

| Symptôme | Cause probable | Solution |
|---|---|---|
| Le BIOS n'autorise aucune modification | Mot de passe superviseur actif | Définir son propre mot de passe superviseur (chap. 6) |
| Clé USB non amorçable | ISO copiée directement | Recréer avec Rufus (chap. 9) |
| Security Violation au démarrage | Secure Boot actif | Désactiver Secure Boot (chap. 8) |
| INACCESSIBLE BOOT DEVICE | Configuration de démarrage incohérente | Démarrer directement depuis l'USB ou réinitialiser Secure Boot |
| SSD invisible dans l'installateur | VMD actif sans pilote | Charger le pilote VMD ou désactiver VMD (chap. 10) |
| SSD toujours invisible malgré la résolution VMD | Chiffrement OPAL actif | PSID Revert (chap. 11) |
| NOT_AUTHORIZED lors du revert | PSID mal lu | Revérifier l'étiquette en haute résolution |
| Boucle infinie OOBE | Connexion en ligne forcée | Débrancher le réseau, contourner, autre ISO (chap. 12) |
| « Un instant » pendant plus de 30 min | Tentatives de mise à jour infructueuses | Réinitialisation forcée, débrancher internet pendant l'OOBE |
| Adaptateur Wi-Fi manquant | Pilote non installé | Mises à jour facultatives ou pilote Acer (chap. 13) |

---

## 15. Contexte technique en détail

### 15.1 Intel Volume Management Device

VMD a été introduit avec la 11ᵉ génération Intel et regroupe les périphériques NVMe sous un contrôleur virtuel. La technologie permet une gestion optimisée de l'alimentation, du RAID sans matériel dédié et une capacité de remplacement à chaud. Le prix de ces avantages est la dépendance au pilote IRST : sans lui, le stockage sous-jacent reste invisible pour le système d'exploitation. Pour un simple SSD unique sans besoin de RAID, la désactivation de VMD est la solution la plus simple et ne présente aucun inconvénient pratique.

### 15.2 TCG OPAL 2.0 et les disques auto-chiffrants

La norme OPAL 2.0 du Trusted Computing Group définit le chiffrement matériel directement au niveau du contrôleur SSD. Toutes les données sont écrites chiffrées en AES-256 ; la clé reste dans le contrôleur. Il est notable que le chiffrement est toujours actif, même sans mot de passe défini. Un mot de passe ne protège que l'accès à la clé. Le PSID revert génère une nouvelle clé, rendant ainsi toutes les données précédentes cryptographiquement inaccessibles en quelques secondes. Ce procédé est à la fois la méthode de destruction de données la plus rapide et la plus sûre qu'offrent les SSD modernes.

### 15.3 Absolute Persistence et Computrace

Absolute Software propose une solution de gestion des postes de travail et anti-vol, dont l'agent est ancré dans le BIOS. Au démarrage d'un système d'exploitation, l'agent est automatiquement réinstallé via un mécanisme de persistance, même après une réinstallation complète. La désactivation dans le BIOS est donc le seul moyen fiable de dissocier l'appareil de cette gestion.

### 15.4 Microsoft Deployment Toolkit et le nom d'hôte MININT

Un nom d'hôte suivant le schéma MININT-xxxxxx est un artefact caractéristique d'un déploiement via le Microsoft Deployment Toolkit. Microsoft attribue ce nom par défaut durant le provisionnement ; il est normalement remplacé par le nom définitif une fois le processus terminé. S'il subsiste, cela indique une configuration de déploiement spécifique.

### 15.5 Windows OOBE et l'obligation de connexion internet

Depuis Windows 11 22H2 et les versions plus récentes de Windows 10, certaines éditions imposent une connexion internet et un compte Microsoft lors de la configuration initiale. Cette exigence ne peut être contournée que par les procédures documentées au chapitre 12. Les images officielles du Media Creation Tool se montrent généralement plus indulgentes à cet égard et autorisent en général des comptes locaux sans effort supplémentaire.

---

## 16. Leçons apprises

L'enseignement le plus important de ce projet concerne l'importance de l'ordre. Les quatre niveaux de verrouillage s'appuient les uns sur les autres ; les aborder dans le mauvais ordre conduit à l'échec en raison de dépendances invisibles. D'abord l'accès au BIOS, puis la gestion du micrologiciel, puis le contrôleur de stockage, puis le chiffrement du SSD.

Un deuxième enseignement concerne le caractère indispensable des outils physiques. Le PSID ne peut être obtenu qu'en ouvrant l'appareil et en le lisant sur l'étiquette du SSD. Aucun outil logiciel ne peut le lire. Quiconque ne peut ou ne veut pas ouvrir l'appareil se heurte ici à une limite absolue.

Troisièmement, il s'est avéré que le choix du support d'installation n'est pas un détail. Des images ISO non officielles ou très récentes provoquent des problèmes d'OOBE qui n'apparaissent pas avec les versions officielles du Media Creation Tool. Cette différence apparemment secondaire peut faire la différence entre une demi-heure et une soirée entière.

Quatrièmement, Linux Live se révèle être un outil universel de diagnostic et d'intervention. Lorsque Windows ne reconnaît pas un appareil, il vaut toujours la peine d'essayer un Linux live, qui apporte ses propres pilotes et peut souvent accéder à du matériel que Windows dissimule.

Cinquièmement, la documentation photographique de chaque étape présente une valeur considérable — pour le dépannage ultérieur, pour les questions de suivi et, enfin, pour la réalisation d'un guide comme celui-ci. Les écrans BIOS ne peuvent pas être capturés par une capture d'écran classique ; le smartphone est ici l'outil le plus important.

Enfin, la patience fait partie de la méthode. Certaines étapes prennent plus de temps que prévu. Un abandon prématuré entraîne une corruption des données ou une nouvelle boucle. Prévoir réalistement plusieurs heures n'est pas exagéré, mais constitue une condition préalable à un résultat propre.

---

## 17. Glossaire

**AES-256.** Advanced Encryption Standard avec une longueur de clé de 256 bits. Méthode de chiffrement symétrique utilisée par les SSD OPAL pour le chiffrement matériel des données utilisateur.

**AHCI.** Advanced Host Controller Interface. Une norme pour piloter les périphériques de stockage SATA. Alternative historique au mode RAID/VMD, largement supplantée par les périphériques NVMe modernes.

**Absolute Persistence.** Une technologie de gestion et anti-vol ancrée dans le BIOS, d'Absolute Software, anciennement Computrace. Survit aux réinstallations du système d'exploitation.

**BIOS.** Basic Input/Output System. Au sens large, le micrologiciel qui initialise le matériel après la mise sous tension et lance le processus de démarrage. Sur les appareils modernes, techniquement un UEFI.

**Boot Mode.** Le mode dans lequel le micrologiciel démarre le système d'exploitation. Les appareils modernes utilisent l'UEFI ; l'ancien mode Legacy ou CSM émule un BIOS classique.

**Support amorçable.** Un support de stockage doté d'une structure de partitions à partir de laquelle le micrologiciel peut démarrer un système d'exploitation ou un installateur. Ne se crée pas par simple copie d'une image ISO, mais par une écriture correcte avec un outil tel que Rufus.

**Computrace.** Nom historique de la technologie aujourd'hui appelée Absolute Persistence.

**Cryptographic Erase.** Effacement instantané sécurisé par destruction de la clé de chiffrement. Rend les données chiffrées matériellement inaccessibles en quelques secondes, sans avoir à les écraser physiquement.

**CSM.** Compatibility Support Module. Une fonction UEFI permettant de démarrer en mode BIOS classique. Désactivée pour les installations UEFI modernes.

**DISM.** Deployment Image Servicing and Management. Un outil en ligne de commande Windows permettant, entre autres, d'intégrer des pilotes dans une image Windows.

**diskpart.** Un outil en ligne de commande Windows pour gérer les disques et les partitions. Accessible dans l'installateur via Maj + F10.

**DXA.** Une unité de mesure utilisée dans la mise en forme des documents bureautiques ; 1440 DXA correspondent à un pouce. Sans pertinence pour l'utilisateur final de ce guide, mentionnée ici uniquement par souci d'exhaustivité.

**F6flpy.** Désignation historique d'un paquet de pilotes chargé manuellement pendant l'installation de Windows. Le nom provient de la touche F6 des anciens installateurs Windows.

**Micrologiciel (Firmware).** Logiciel stocké de façon permanente dans un composant matériel et contrôlant sa fonction de base. Le BIOS et le logiciel du contrôleur SSD en sont des exemples.

**GPT.** GUID Partition Table. Structure de partitionnement moderne, condition préalable au démarrage UEFI. Remplace l'ancienne structure MBR.

**Nom d'hôte.** Le nom réseau d'un ordinateur. Un nom d'hôte MININT indique un provisionnement MDT.

**IRST.** Intel Rapid Storage Technology. Le pilote qui permet le pilotage des périphériques de stockage situés derrière le contrôleur VMD.

**ISO.** Un format de fichier d'image disque contenant l'intégralité du contenu d'un support optique ou d'installation. Doit être écrit correctement sur un support amorçable.

**Système live.** Un système d'exploitation qui s'exécute entièrement depuis une clé USB, sans être installé. Ubuntu Live est utilisé dans ce guide pour le PSID revert.

**M.2.** Un facteur de forme et une norme de connecteur pour les SSD. La désignation 2280 indique les dimensions en millimètres (22 mm de large, 80 mm de long).

**MBR.** Master Boot Record. Ancienne structure de partitionnement, remplacée par GPT.

**MDT.** Microsoft Deployment Toolkit. Un outil pour le déploiement automatisé d'installations Windows au sein d'organisations.

**NVMe.** Non-Volatile Memory Express. Un protocole haute vitesse pour les SSD connectés directement via PCIe.

**Licence OEM.** Une licence de système d'exploitation liée au matériel, stockée dans l'UEFI. S'active automatiquement après une réinstallation.

**OOBE.** Out-of-Box Experience. La phase de configuration initiale de Windows après la fin de l'installation proprement dite.

**OPAL.** Une norme du Trusted Computing Group pour les disques auto-chiffrants. Définit le chiffrement matériel au niveau du contrôleur SSD.

**PCIe.** Peripheral Component Interconnect Express. Un bus haute vitesse par lequel, entre autres, les SSD NVMe sont connectés.

**POST.** Power-On Self-Test. Le test automatique du matériel immédiatement après la mise sous tension, pendant lequel le BIOS peut être invoqué.

**PSID.** Physical Security ID. Un code de 32 caractères sur l'étiquette du SSD, permettant de réinitialiser un SSD OPAL à l'état d'usine sans mot de passe.

**RAID.** Redundant Array of Independent Disks. Une méthode de regroupement de plusieurs disques. VMD permet le RAID sans matériel dédié.

**Revert.** Dans le contexte OPAL, la réinitialisation d'un SSD à son état d'usine non chiffré, déclenchée via le PSID.

**Rufus.** Un outil pour créer des supports USB amorçables à partir de fichiers ISO.

**SATA.** Serial ATA. Une interface plus ancienne pour les périphériques de stockage, plus lente que le NVMe.

**sedutil.** Un outil open source en ligne de commande pour gérer les SSD OPAL, y compris le PSID revert.

**Secure Boot.** Une fonction UEFI qui n'autorise que les supports de démarrage signés. Doit être temporairement désactivée pour installer des supports personnalisés.

**SED.** Self-Encrypting Drive. Un SSD à chiffrement matériel, généralement conforme à la norme OPAL.

**Mot de passe superviseur.** Le mot de passe BIOS de plus haut niveau, protégeant tous les paramètres. Peut être écrasé par le propriétaire légitime avec un mot de passe personnel.

**TCG.** Trusted Computing Group. L'organisme qui définit, entre autres, la norme OPAL.

**TPM.** Trusted Platform Module. Une puce de sécurité pour le stockage de clés cryptographiques. Condition préalable à Windows 11 et à BitLocker.

**UEFI.** Unified Extensible Firmware Interface. Le successeur moderne du BIOS classique.

**VMD.** Volume Management Device. Une technologie Intel pour virtualiser le contrôleur de stockage, qui dissimule les SSD NVMe au système d'exploitation en l'absence de pilote approprié.

---

## 18. Référence des commandes

### Linux (Ubuntu Live)

```bash
# Lister les supports de stockage
sudo fdisk -l

# Télécharger sedutil
wget https://github.com/Drive-Trust-Alliance/exec/raw/master/sedutil_LINUX.tgz

# Décompresser et se placer dans le répertoire des binaires
tar -xzf sedutil_LINUX.tgz
cd sedutil/Release_x86_64

# Interroger l'état OPAL du SSD
sudo ./sedutil-cli --query /dev/nvme0n1

# Exécuter le PSID Revert (remplacer PSID par votre propre code)
sudo ./sedutil-cli --PSIDrevert <PSID> /dev/nvme0n1
```

### Windows OOBE (accessible via Maj + F10)

```cmd
:: Désactiver l'interface réseau
netsh interface set interface name="Ethernet" admin=disable

:: Terminer le flux réseau de l'OOBE
taskkill /F /IM oobenetworkconnectionflow.exe

:: Contournement du registre pour l'obligation de connexion internet
reg add HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\OOBE /v BypassNRO /t REG_DWORD /d 1 /f

:: Redémarrage immédiat
shutdown /r /t 0

:: Vérifier la détection du SSD
diskpart
list disk
exit
```

### BIOS Acer – Raccourcis clavier

| Touche | Fonction |
|---|---|
| F2 | Ouvrir le BIOS Setup |
| F12 | Menu de démarrage |
| F10 | Enregistrer et quitter |
| F9 | Charger les paramètres par défaut |
| Ctrl + S | Options BIOS cachées (selon le modèle) |

---

## 19. Ressources complémentaires

### Documentation officielle

- Intel Rapid Storage Technology : https://www.intel.com/content/www/us/en/support/articles/000058724/
- Microsoft Media Creation Tool : https://www.microsoft.com/fr-fr/software-download/windows10
- Support Acer : https://www.acer.com/fr-fr/support
- Ubuntu Desktop : https://ubuntu.com/download/desktop

### Outils

- Rufus : https://rufus.ie
- sedutil : https://github.com/Drive-Trust-Alliance/sedutil
- 7-Zip : https://www.7-zip.org

### Normes et spécifications

- Spécification TCG OPAL 2.0 : https://trustedcomputinggroup.org
- Personnalisation de l'OOBE Microsoft : https://learn.microsoft.com/fr-fr/windows-hardware/customize/desktop/oobe

### Ressources communautaires

- Forum Win-Raid (pilotes de stockage) : https://winraid.level1techs.com
- Forum communautaire Acer : https://community.acer.com

---

## À propos de cet ouvrage

Ce guide est né de la documentation complète d'un projet réel de récupération. Chaque étape décrite, chaque erreur et chaque solution ont été réalisées et consignées sur du matériel physique. L'approche pédagogique répond à l'ambition de transmettre au lecteur non seulement un mode d'emploi, mais une compréhension transposable.

Une édition livre imprimée et numérique au contenu identique est disponible en tant que [Release](../../releases) (voir les mentions légales ci-dessus concernant la licence distincte de l'édition livre).

Les corrections, les ajouts d'autres modèles de matériel et les procédures supplémentaires sont les bienvenus et peuvent être soumis via le dépôt associé.

---

*Fin de l'ouvrage*
