# MylOS · Mises à jour

Ce dépôt distribue les versions signées de MylOS pour les ordinateurs x86-64. Les [applications du Myl Store](https://github.com/MylQuidt/mylos-packages) disposent de leur propre catalogue.

## Installer une version

Le lanceur MylOS permet de consulter les [versions disponibles](https://github.com/MylQuidt/mylos-updates/releases), de vérifier leur signature et de tester la migration sur une copie du disque. Pense à sauvegarder tes documents avant de changer de version.

Chaque version du système est identifiée par un tag comme `v0.6.0`. L’annonce `.mylinfo` indique le contenu et l’empreinte du paquet `.mylupd`. Pour une installation hors connexion, télécharge le paquet puis choisis **Mises à jour → Ouvrir un paquet local**. Les archives générées automatiquement par GitHub contiennent la documentation du dépôt.

## Éditeur

Pour configurer manuellement un client 0.5.0, indique `MylQuidt/mylos-updates` et la [clé publique de publication](keys/mylos-release.pub). Compare cette empreinte avec une copie de confiance obtenue indépendamment du dépôt.

```text
SHA256:TwfkkqANhmWZOpSza3luZ/WU41x4jIK/aVX5Ao23XGk
```

Signale les problèmes reproductibles dans les [tickets](https://github.com/MylQuidt/mylos-updates/issues). N’y joins jamais une image de ton disque, une sauvegarde, une clé privée ou des identifiants.
