Guide méthodologique sur la migration d'un parc de postes de travail de Windows vers Linux, abordée comme un projet d'entreprise complet : du cadrage stratégique à l'exploitation quotidienne, en passant par l'intégration à l'annuaire, la sécurité, la conformité et l'analyse financière.


Le document complet est disponible au format PDF : [migration d'os](https://github.com/user-attachments/files/28913051/Migration.w11.-.linux.pdf)

Le parti pris

Une migration OS échoue rarement à cause de la technique. Installer Linux est la partie la plus simple du projet. Les vrais blocages viennent d'ailleurs : un périmètre mal défini, un logiciel métier oublié, un lecteur de badge sans pilote, des utilisateurs accompagnés trop tard, un argumentaire financier qui ne tient pas en comité de direction.

Ce document part donc de l'organisation avant la technique, et assume une ligne directrice : une migration partielle bien maîtrisée vaut mieux qu'une migration totale ratée.

Ce que couvre le document


Cadrage et gouvernance : objectif réel, personas, acteurs clés, et les cas où il ne faut pas migrer.
Préparation : inventaire outillé, classification des logiciels en 4 catégories, analyse de risques, plan de migration.
Sauvegarde et retour arrière : règle 3-2-1-1-0, vérification, tests de restauration, procédure de rollback.
Mise en œuvre technique : choix de distribution, installation industrialisée (autoinstall / Kickstart), chiffrement LUKS, intégration à l'annuaire (AD / Entra ID / FreeIPA), gestion de flotte as code (Ansible).
Sécurité : durcissement par couches, authentification matérielle (FIDO2 / PIV), journalisation.
Compatibilité logicielle : alternatives natives, encapsulation (Wine, VM, RDP) et le cas Microsoft Office.
Facteur humain : conduite du changement, formation par persona, rôle des ambassadeurs.
Conformité : RGPD, recommandations ANSSI, obligations sectorielles.
Décision : analyse TCO / ROI réaliste sur 3 à 5 ans.


Périmètre et avertissement

Ce document est un cadre méthodologique, pas le retour d'expérience d'un déploiement en production à grande échelle. Les mises en œuvre concrètes ont été validées sur un environnement de lab mono-poste (Ubuntu 24.04 LTS), et les sections « Remarque sur mon cas » distinguent explicitement ce qui a été réellement réalisé de ce qui relève de la pratique entreprise recommandée.

Il ne constitue pas un avis juridique. Les références réglementaires (RGPD, ANSSI, obligations sectorielles) sont fournies à titre de cadre de compréhension.

Sommaire


Chapitre 0 — Cadrage, gouvernance et périmètre
Chapitre 1 — Préparation du projet
Chapitre 2 — Sauvegarde et plan de retour arrière
Chapitre 3 — Choix de la distribution Linux
Chapitre 4 — Installation du système
Chapitre 5 — Configuration post-installation
Chapitre 6 — Identité et accès : l'intégration à l'annuaire
Chapitre 7 — Compatibilité logicielle
Chapitre 8 — Gestion de flotte as code
Chapitre 9 — Sécurité du poste de travail et durcissement
Chapitre 10 — Couche d'authentification matérielle
Chapitre 11 — Périphériques et impression
Chapitre 12 — Maintenance et exploitation
Chapitre 13 — Accompagnement des utilisateurs et conduite du changement
Chapitre 14 — Conformité et cadre réglementaire
Chapitre 15 — Analyse financière et stratégique (TCO / ROI)


Lire le document

Le document complet est disponible au format PDF : [migration d'os](https://github.com/user-attachments/files/28913051/Migration.w11.-.linux.pdf)



Adapte le nom du fichier à celui que tu déposes dans le dépôt.



Projet lié

Architecture de sécurité multicouche (VPN chiffré, filtrage DNS, pare-feu, surveillance), évoquée au chapitre 9 :
👉 [Multicouche de sécurité réseaux](https://github.com/lemassonloic/Infrastructuresecurity/blob/main/README.md)

Licence

Ce document est publié sous licence Creative Commons Attribution – Pas d'utilisation commerciale – Partage dans les mêmes conditions 4.0 (CC BY-NC-SA 4.0).

Tu es libre de le partager et de l'adapter, à condition de :


citer l'auteur (Loïc Lemasson) ;
ne pas en faire un usage commercial ;
conserver la même licence pour tout dérivé.


Auteur

Loïc Lemasson — 2026
📧 lemasson.loic50@gmail.com

Retours, corrections et suggestions bienvenus via les issues du dépôt.
