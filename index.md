# Politique de Confidentialité de Causali

**Dernière mise à jour :** 15 novembre 2026  
**Date d'entrée en vigueur :** 15 novembre 2026  

**Causali** est une application de journal alimentaire et de suivi de symptômes hors ligne pour Android, développée par **Hugo EYNARD** (développeur indépendant).

---

## Résumé rapide

- **100 % hors ligne :** Causali ne possède aucun serveur distant, aucune base de données cloud et aucun compte utilisateur.
- **Aucune collecte de données :** Vos entrées alimentaires, vos symptômes et vos données de santé ne quittent jamais votre appareil, sauf si vous exportez vous-même une sauvegarde ou partagez une recette ou un aliment personnalisé. Le développeur ne peut ni consulter, ni accéder à, ni récupérer vos données.
- **Confidentialité et sécurité totales :** Vos données sont chiffrées au repos, exclues des sauvegardes cloud non chiffrées et sous votre contrôle exclusif.

---

## 1. Architecture 100 % hors ligne

- **Aucun serveur distant :** Causali ne communique avec aucun serveur externe ni service cloud.
- **Aucun accès à Internet :** Causali ne demande ni ne possède les autorisations réseau Android (INTERNET ou ACCESS_NETWORK_STATE). Le système d'exploitation Android empêche donc l'application d'envoyer des données sur le réseau.
- **Aucun suivi tiers :** Causali ne contient aucun SDK publicitaire, aucun traceur d'analyse (analytics) et aucun service distant de rapport de plantage. Les composants de télémétrie en arrière-plan inclus transitivement par certaines bibliothèques locales sont désactivés dans le manifeste de l'application.

---

## 2. Informations traitées sur votre appareil

Toutes les informations que vous enregistrez sont stockées localement dans l'espace privé (sandbox) de l'application sur votre appareil :

- **Repas et nutrition :** Noms des repas, horodatages, poids des portions en grammes, valeurs nutritionnelles (calories, macronutriments, micronutriments), classifications FODMAP, ainsi que les aliments personnalisés ou recettes que vous créez.
- **Symptômes et santé :** Symptômes que vous choisissez de suivre (tels que ballonnements, douleurs abdominales, crampes, nausées, diarrhée, constipation, maux de tête ou fatigue), niveaux d'intensité (Léger, Modéré, Sévère) et horodatages.
- **Objectifs et préférences :** Objectifs quotidiens en calories, macronutriments et micronutriments, horaires de repas par défaut, repas prédéfinis, langue de l'application et paramètres d'affichage.
- **Corrélations :** Calculs statistiques (risque relatif, intervalles de confiance à 95 %, coefficient Phi et valeurs p) effectués directement sur votre appareil pour vous aider à identifier les associations entre vos aliments et vos symptômes.

---

## 3. Autorisations de l'appareil

### Appareil photo (Optionnel)
- **Finalité :** Utilisé uniquement pour scanner les codes-barres de produits alimentaires (EAN-13, EAN-8, UPC-A, UPC-E) afin de les rechercher dans la base de données alimentaire hors ligne, pour scanner les codes QR Causali lorsque vous importez une recette ou un aliment personnalisé partagé par un autre utilisateur et, si vous le choisissez, pour photographier une recette imprimée afin d'en lire la liste d'ingrédients.
- **Traitement en mémoire en temps réel :** Les images de la caméra, ainsi qu'une photo de recette que vous prenez, sont analysées temporairement dans la mémoire vive (RAM) de l'appareil via Google ML Kit, sur votre appareil, et supprimées immédiatement après l'analyse.
- **Aucune photo conservée ni transmise :** Causali n'enregistre, ne stocke et ne transmet jamais de photos ou de séquences vidéo. Une photo de recette n'est jamais écrite dans le stockage ni ajoutée à votre galerie ; seul le texte qui en est extrait est conservé, dans le champ de texte de la recette, jusqu'à ce que vous enregistriez ou abandonniez la recette.
- **Accès facultatif :** Vous pouvez refuser ou révoquer l'autorisation d'accès à l'appareil photo à tout moment et rechercher ou saisir vos aliments, codes-barres et recettes manuellement.

### Photos et captures d'écran que vous choisissez
- **Finalité :** Lors de l'import d'une recette, vous pouvez choisir une photo ou une capture d'écran avec le sélecteur de photos d'Android, ou en partager une vers Causali depuis une autre application. Causali reçoit uniquement l'image que vous sélectionnez ; il ne demande pas l'accès à votre galerie.
- **Reconnaissance de texte sur l'appareil :** L'image est lue dans la mémoire de l'appareil via la reconnaissance de texte locale de Google ML Kit. Elle n'est jamais copiée, stockée ni transmise ; seul le texte reconnu est conservé, dans le champ de texte de la recette, jusqu'à ce que vous enregistriez ou abandonniez la recette.

---

## 4. Sécurité et stockage local

- **Chiffrement de la base de données :** La base de données de votre journal (repas, aliments, recettes et symptômes) est chiffrée au repos à l'aide de SQLCipher (AES-256).
- **Chiffrement des paramètres :** Les repas par défaut et les objectifs nutritionnels enregistrés dans les paramètres de l'application sont chiffrés au repos à l'aide d'AES-256-GCM. Les simples préférences d'affichage (noms des périodes de repas, options activées ou non, langue de l'application) sont stockées sans chiffrement dans l'espace privé de l'application.
- **Clés protégées par le matériel :** Les clés de chiffrement sont générées et protégées par l'Android KeyStore avec isolation matérielle (TEE ou StrongBox) lorsque votre appareil le permet.
- **Exclusion des sauvegardes cloud :** Les règles de sauvegarde automatique Android (Auto Backup) et de transfert d'appareil à appareil sont configurées pour exclure la base de données de votre journal, vos paramètres et vos clés de chiffrement de tout envoi vers Google Drive ou transfert non chiffré.

---

## 5. Contrôle et suppression de vos données

- **Exportation des données :** Vous pouvez exporter à tout moment l'intégralité de votre journal, vos aliments personnalisés, vos recettes et vos paramètres sous forme de fichier JSON non chiffré ou d'archive ZIP chiffrée (AES-256) protégée par mot de passe via le sélecteur de fichiers système d'Android. Une fois le fichier exporté, vous êtes responsable de sa protection à l'emplacement choisi.
- **Importation des données :** Vous pouvez restaurer ou fusionner des sauvegardes précédentes à partir de fichiers stockés sur votre appareil.
- **Partage par code QR :** Vous pouvez choisir d'afficher un code QR pour l'une de vos recettes ou l'un de vos aliments personnalisés afin qu'un autre utilisateur de Causali le scanne. Le code contient uniquement cette recette ou cet aliment (nom, ingrédients, quantités, valeurs nutritionnelles et FODMAP). Il ne contient jamais votre journal, vos symptômes, vos objectifs ni aucun élément permettant de vous identifier. Rien n'est envoyé sur un réseau ; le code n'existe qu'à l'écran, et toute personne qui le voit ou le photographie peut en lire le contenu.
- **Suppression d'entrées :** Vous pouvez modifier ou supprimer des entrées individuelles directement dans le journal à tout moment.
- **Effacement de toutes les données :** Vous pouvez supprimer définitivement toutes les données locales et les clés cryptographiques en effaçant le stockage de l'application dans les paramètres Android ou en désinstallant Causali. Aucune donnée n'existant sur des serveurs externes, la suppression locale est complète et irréversible.

---

## 6. Droits internationaux en matière de confidentialité

### Espace économique européen et Royaume-Uni (RGPD / UK GDPR)
- **Aucun traitement par le développeur :** Hugo EYNARD est le développeur de Causali. L'application fonctionnant entièrement hors ligne et ne transmettant aucune donnée, le développeur ne collecte, ne reçoit, ne conserve et ne traite d'aucune autre manière vos données personnelles, et ne peut pas donner suite à des demandes portant sur des données qui n'existent que sur votre appareil.
- **Données de santé :** Les entrées relatives à la santé et à l'alimentation sont des données concernant la santé. Vous décidez de ce que vous saisissez ; elles sont traitées uniquement sur votre appareil, sous votre seul contrôle, pour votre usage personnel.
- **Accès, rectification, effacement et portabilité :** Vous pouvez consulter, corriger, supprimer et exporter l'ensemble de vos données directement et à tout moment grâce aux fonctionnalités de consultation, de modification, de suppression et d'exportation intégrées à l'application.

### Californie (CCPA / CPRA)
- Le développeur ne collecte, ne vend, ne loue ni ne partage aucune information personnelle ou sensible, et Causali ne pratique aucun suivi comportemental inter-contexte.

---

## 7. Confidentialité des mineurs

Causali ne s'adresse pas aux personnes de moins de 13 ans (ou de moins de 16 ans dans l'EEE et au Royaume-Uni) et ne collecte d'informations personnelles auprès de personne.

---

## 8. Avertissement médical et de santé

**Causali n'est pas un dispositif médical et ne fournit aucun diagnostic médical, avis clinique ou plan de traitement.**  
Les données nutritionnelles, classifications FODMAP et corrélations statistiques sont fournies uniquement à des fins d'information et de suivi personnel. Consultez toujours un médecin qualifié, un gastro-entérologue ou un diététicien-nutritionniste diplômé avant de prendre toute décision médicale ou d'entamer un régime d'éviction.

---

## 9. Modifications de cette politique de confidentialité

Toute révision de cette Politique de Confidentialité sera publiée à l'adresse https://hugogo22.github.io/causali-privacy-policy/ et résumée dans les notes de version de l'application.

---

## 10. Contact

Pour toute question ou remarque concernant cette Politique de Confidentialité, vous pouvez contacter :

- **Développeur :** Hugo EYNARD  
- **E-mail :** hugo.eynard.dev@gmail.com  
