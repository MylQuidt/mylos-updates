# MylOS · Mises à jour

Ce dépôt distribue les versions signées de MylOS pour les ordinateurs x86-64. Il contient les mises à jour du système invité et sa clé de vérification. Les applications installables disposent de leur propre [catalogue](https://github.com/MylQuidt/mylos-packages).

## Depuis le lanceur du PC

1. Sauvegarde tes documents et éteins MylOS depuis le bureau.
2. Ouvre **Mises à jour** puis **Vérifier sur GitHub**. La source officielle est proposée sur une installation neuve de MylOS 0.6.0. Pour les anciennes installations, consulte la section ci-dessous.
3. Vérifie le numéro de version, les notes et les éventuels fichiers personnalisés. Lance l’essai sur une copie.
4. Installe la nouvelle version. Après le premier démarrage, vérifie tes fichiers et les applications installées. Garde l’ancien disque tant que tu en as besoin.

L’historique permet de revenir à un disque antérieur. Chaque disque évolue ensuite séparément. Pense à recopier les documents modifiés depuis la mise à jour si tu reprends une ancienne session.

## Depuis MylOS 0.6.0

Dans le Myl Store, choisis **Mises à jour → Système MylOS**. Dans le terminal, `mypkg os` consulte la dernière annonce signée du canal stable. `mypkg os --local` relit la dernière annonce enregistrée. L’installation du système se fait hors ligne sur un disque arrêté, depuis le poste qui gère l’image.

La commande `mypkg update` actualise le catalogue d’applications. Utilise `mypkg upgrade` pour appliquer leurs mises à jour.

## Choisir le bon fichier

| Fichier dans les [publications](https://github.com/MylQuidt/mylos-updates/releases) | Rôle |
| --- | --- |
| `.mylinfo` | Annonce signée avec numéro de version, prérequis, taille, empreinte SHA-256 et notes. |
| `.mylupd` | Mise à jour du disque, avec le noyau, les composants du bureau, les programmes intégrés, Python et ses bibliothèques. Pour une installation sans réseau, choisis **Ouvrir un paquet local**. |
| Archives ZIP et TAR générées par GitHub | Documentation et clé publique de ce dépôt à la date du tag. |

Les versions portent un tag de la forme `v0.6.0`. L’annonce du canal stable est publiée sous `channels/stable.mylinfo` après relecture de la version distribuée. Les outils du poste de gestion suivent un circuit distinct dans le dépôt privé du projet.

## Configurer un lanceur 0.5.0

Renseigne `MylQuidt/mylos-updates` dans le champ du dépôt GitHub et la [clé publique de publication](keys/mylos-release.pub) dans le champ de la clé. Cette source publique ne nécessite aucun jeton GitHub. Compare son empreinte avec une copie de confiance obtenue indépendamment du dépôt.

```text
SHA256:TwfkkqANhmWZOpSza3luZ/WU41x4jIK/aVX5Ao23XGk
```

Signale les problèmes reproductibles dans les [tickets](https://github.com/MylQuidt/mylos-updates/issues). N’y joins jamais une image de ton disque, une sauvegarde, une clé privée ou des identifiants.
