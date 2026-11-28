# Politique de Confidentialité de Causali

**Dernière mise à jour :** 28 novembre 2026  
**Date d'entrée en vigueur :** 28 novembre 2026  

**Causali** est une application de journal alimentaire et de suivi de symptômes hors ligne pour Android, développée par **Hugo EYNARD** (développeur indépendant).

---

## Résumé rapide

- **Journal hors ligne :** Causali ne possède aucun compte utilisateur et aucune base de données cloud pour votre journal. Vos repas, symptômes, aliments personnalisés, recettes, objectifs et corrélations restent exclusivement sur votre appareil.
- **Catalogues alimentaires par pays facultatifs :** Le seul accès réseau de l'application sert à télécharger des catalogues alimentaires publics facultatifs (par exemple le catalogue complet d'un pays) depuis le serveur statique de catalogues, uniquement lorsque vous ouvrez **Paramètres → Catalogues d'aliments** ou que vous installez un catalogue. Une fois téléchargés, ces catalogues fonctionnent hors ligne.
- **Aucune collecte de données personnelles :** Vos entrées alimentaires, vos symptômes et vos données de santé ne quittent jamais votre appareil, sauf si vous exportez vous-même une sauvegarde ou partagez une recette, un aliment personnalisé ou un repas par code QR. Le développeur ne peut ni consulter, ni accéder à, ni récupérer vos données.
- **Confidentialité et sécurité totales :** Votre journal est chiffré au repos, exclu des sauvegardes cloud non chiffrées et sous votre contrôle exclusif.

---

## 1. Architecture hors ligne et téléchargement facultatif de catalogues

- **Journal hors ligne :** Toutes les fonctionnalités principales (saisie des repas, recherche dans le catalogue intégré, scan de codes-barres, suivi des symptômes, recettes, corrélations et sauvegarde) fonctionnent hors ligne sur votre appareil sans aucun accès au réseau.
- **Catalogues alimentaires par pays facultatifs (seul accès réseau) :**
  - **Aucune requête par défaut :** Causali n'effectue aucune requête réseau au démarrage ni lors de l'utilisation normale du journal.
  - **À votre demande :** Lorsque vous ouvrez **Paramètres → Catalogues d'aliments**, l'application récupère la liste publique des catalogues disponibles (`index.json`). Lorsque vous appuyez sur **Télécharger** ou **Mettre à jour**, elle télécharge le fichier public compressé du catalogue choisi (`.db.gz`) et vérifie son empreinte SHA-256 avant de l'installer.
  - **Mises à jour hebdomadaires (uniquement si un catalogue pays est installé) :** Tant qu'au moins un catalogue pays est installé, une tâche en arrière-plan (limitée par défaut au Wi-Fi / réseau non mesuré, réglable dans **Paramètres → Catalogues d'aliments**) vérifie chaque semaine `index.json` et met à jour les catalogues installés si une version plus récente est publiée. La suppression de tous les catalogues pays arrête immédiatement ces vérifications.
  - **Requêtes minimales sans identifiant :** Les téléchargements utilisent de simples requêtes HTTPS `GET` avec un `User-Agent` statique générique (`Causali-Catalog/1`), sans cookies, sans paramètres d'URL, sans jeton ni identifiant d'appareil ou d'utilisateur, et sans aucune donnée de votre journal ou de vos symptômes.
  - **Hébergement des catalogues (`catalog.causali.fr` / Cloudflare R2) :** Les fichiers publics de catalogues sont servis depuis `catalog.causali.fr` via Cloudflare. Comme pour toute connexion HTTPS standard sur Internet, Cloudflare traite de façon transitoire les métadonnées techniques de connexion (adresse IP, horodatage et chemin du fichier public demandé) uniquement pour délivrer les fichiers statiques et protéger le service. Aucune donnée de journal ni aucun compte utilisateur n'existe sur ce serveur.
- **Aucun suivi tiers et cloisonnement réseau strict :**
  - Causali ne contient aucun SDK publicitaire, aucun traceur d'analyse (analytics) et aucun service distant de rapport de plantage.
  - Les composants de télémétrie en arrière-plan de Google DataTransport inclus transitivement par Google ML Kit sont supprimés dans le manifeste de l'application afin qu'ils ne puissent ni se planifier ni émettre de données.
  - La configuration de sécurité réseau Android (`network_security_config.xml`) bloque tout trafic HTTP en texte clair et ne fait confiance par défaut à **aucune** autorité de certification (`<trust-anchors />` vide), en n'autorisant les connexions HTTPS **que** vers `catalog.causali.fr`. Aucune bibliothèque tierce intégrée à l'application ne peut donc établir de connexion externe.
  - **Précision concernant Google Play Services (ML Kit) :** Le scan de codes-barres et la reconnaissance de texte de recettes reposent sur des modèles embarqués de Google ML Kit exécutés localement sur l'appareil (aucune image, aucun code-barres et aucun texte ne quitte votre téléphone). Sur les appareils équipés de Google Play Services, le SDK Google ML Kit effectue un appel IPC local Android (`TelemetryLogging`) vers Google Play Services pour signaler des statistiques techniques basiques d'exécution de l'API (statut et durée d'appel, sans images, ni codes-barres, ni texte reconnu, ni données du journal), indépendamment des autorisations réseau de Causali.

---

## 2. Informations traitées sur votre appareil

Toutes les informations que vous enregistrez sont stockées localement dans l'espace privé (sandbox) de l'application sur votre appareil :

- **Repas et nutrition :** Noms des repas, horodatages, poids des portions en grammes, valeurs nutritionnelles (calories, macronutriments, micronutriments), classifications FODMAP, ainsi que les aliments personnalisés (y compris le groupe d'aliments que vous leur attribuez) ou recettes que vous créez.
- **Symptômes et santé :** Symptômes que vous choisissez de suivre (tels que ballonnements, douleurs abdominales, crampes, nausées, diarrhée, constipation, maux de tête ou fatigue), niveaux d'intensité (Léger, Modéré, Sévère) et horodatages.
- **Objectifs et préférences :** Objectifs quotidiens en calories, macronutriments et micronutriments, horaires de repas par défaut, repas prédéfinis, langue de l'application, réglages d'affichage et préférences de téléchargement des catalogues (Wi-Fi uniquement, liste en cache des catalogues disponibles).
- **Corrélations :** Comparaisons statistiques des aliments, des groupes d'aliments, des familles de FODMAP et des nutriments (risque relatif avec intervalles de confiance exacts à 95 %, test exact de Fisher, coefficient Phi et valeurs p ajustées pour les comparaisons multiples) effectuées directement sur votre appareil pour vous aider à identifier les associations entre vos aliments et vos symptômes.

---

## 3. Autorisations de l'appareil

### Appareil photo (Optionnel)
- **Finalité :** Utilisé uniquement pour scanner les codes-barres de produits alimentaires (EAN-13, EAN-8, UPC-A, UPC-E) afin de les rechercher dans les catalogues alimentaires hors ligne sur votre appareil, pour scanner les codes QR Causali lorsque vous importez une recette, un aliment personnalisé ou un repas partagé par un autre utilisateur et, si vous le choisissez, pour photographier une recette imprimée afin d'en lire la liste d'ingrédients.
- **Traitement en mémoire en temps réel :** Les images de la caméra, ainsi qu'une photo de recette que vous prenez, sont analysées temporairement dans la mémoire vive (RAM) de l'appareil via Google ML Kit, sur votre appareil, et supprimées immédiatement après l'analyse.
- **Aucune photo conservée ni transmise :** Causali n'enregistre, ne stocke et ne transmet jamais de photos ou de séquences vidéo. Une photo de recette n'est jamais écrite dans le stockage ni ajoutée à votre galerie ; seul le texte qui en est extrait est conservé, dans le champ de texte de la recette, jusqu'à ce que vous enregistriez ou abandonniez la recette.
- **Accès facultatif :** Vous pouvez refuser ou révoquer l'autorisation d'accès à l'appareil photo à tout moment et rechercher ou saisir vos aliments, codes-barres et recettes manuellement.

### Photos et captures d'écran que vous choisissez
- **Finalité :** Lors de l'import d'une recette, vous pouvez choisir une photo ou une capture d'écran avec le sélecteur de photos d'Android, ou en partager une vers Causali depuis une autre application. Causali reçoit uniquement l'image que vous sélectionnez ; il ne demande pas l'accès à votre galerie.
- **Reconnaissance de texte sur l'appareil :** L'image est lue dans la mémoire de l'appareil via la reconnaissance de texte locale de Google ML Kit. Elle n'est jamais copiée, stockée ni transmise ; seul le texte reconnu est conservé, dans le champ de texte de la recette, jusqu'à ce que vous enregistriez ou abandonniez la recette.

### Réseau et téléchargement en arrière-plan des catalogues
- **Autorisations déclarées :** `INTERNET`, `ACCESS_NETWORK_STATE`, `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_DATA_SYNC`, ainsi que `WAKE_LOCK` et `RECEIVE_BOOT_COMPLETED` (ajoutées par AndroidX WorkManager).
- **Finalité stricte :** Utilisées exclusivement pour récupérer la liste des catalogues alimentaires publics et télécharger ou mettre à jour un catalogue pays choisi par vos soins via un service de synchronisation au premier plan (`dataSync`), vérifier le réglage Wi-Fi uniquement et replanifier la vérification hebdomadaire après redémarrage tant qu'un catalogue pays est installé. Elles ne servent jamais à transmettre des données personnelles ni à contacter d'autres serveurs.

---

## 4. Sécurité et stockage local

- **Chiffrement de la base de données du journal (`food_database.db`) :** La base de données contenant votre journal (repas, entrées alimentaires, symptômes, aliments personnalisés, recettes et copies de secours des aliments de catalogue utilisés dans votre journal ou vos recettes) est chiffrée au repos à l'aide de SQLCipher (AES-256).
- **Catalogues alimentaires publics (non chiffrés, en lecture seule) :** Le catalogue intégré (`core.db`) et les éventuels catalogues pays téléchargés (`<id>.db`) ne contiennent que des données alimentaires publiques issues de sources ouvertes (zéro donnée personnelle) et sont stockés séparément sous forme de fichiers SQLite non chiffrés en lecture seule dans le répertoire `noBackupFilesDir/catalogs/` de l'application (exclu par Android des sauvegardes système).
- **Chiffrement des paramètres :** Les repas par défaut et les objectifs nutritionnels enregistrés dans les paramètres de l'application sont chiffrés au repos à l'aide d'AES-256-GCM. Les simples préférences d'affichage (noms des périodes de repas, options activées ou non, langue de l'application) ainsi que l'état technique de synchronisation et de téléchargement des catalogues (réglage Wi-Fi uniquement, liste en cache des catalogues disponibles) sont stockés sans chiffrement dans l'espace privé de l'application.
- **Clés protégées par le matériel :** Les clés de chiffrement sont générées et protégées par l'Android KeyStore avec isolation matérielle (TEE ou StrongBox) lorsque votre appareil le permet.
- **Exclusion des sauvegardes cloud :** Les règles de sauvegarde automatique Android (Auto Backup) et de transfert d'appareil à appareil sont configurées pour exclure la base de données de votre journal, vos paramètres, vos préférences de catalogue et vos clés de chiffrement de tout envoi vers Google Drive ou transfert non chiffré. Le répertoire `noBackupFilesDir/catalogs/` est également exclu des sauvegardes par le système Android.

---

## 5. Contrôle et suppression de vos données

- **Exportation des données :** Vous pouvez exporter à tout moment l'intégralité de votre journal, vos aliments personnalisés, vos recettes et vos paramètres (accompagnés d'une copie des aliments de catalogue qu'ils utilisent, pour que la sauvegarde se restaure sur n'importe quel appareil) sous forme de fichier JSON non chiffré ou d'archive ZIP chiffrée (AES-256) protégée par mot de passe via le sélecteur de fichiers système d'Android. Une fois le fichier exporté, vous êtes responsable de sa protection à l'emplacement choisi.
- **Importation des données :** Vous pouvez restaurer ou fusionner des sauvegardes précédentes à partir de fichiers stockés sur votre appareil.
- **Partage par code QR :** Vous pouvez choisir d'afficher un code QR pour l'une de vos recettes, l'un de vos aliments personnalisés ou l'un de vos repas afin qu'un autre utilisateur de Causali le scanne. Le code contient uniquement cet élément (noms, ingrédients ou aliments, quantités, valeurs nutritionnelles et FODMAP). Il ne contient jamais votre historique de symptômes, vos objectifs ni aucun élément permettant de vous identifier. Rien n'est envoyé sur un réseau ; le code n'existe qu'à l'écran, et toute personne qui le voit ou le photographie peut en lire le contenu.
- **Suppression d'un catalogue pays :** Vous pouvez supprimer à tout moment un catalogue pays téléchargé dans **Paramètres → Catalogues d'aliments**. Son fichier est supprimé immédiatement et les vérifications automatiques s'arrêtent s'il ne reste aucun catalogue pays, tandis que les aliments déjà enregistrés dans votre journal ou vos recettes sont conservés localement.
- **Suppression d'entrées :** Vous pouvez modifier ou supprimer des entrées individuelles directement dans le journal à tout moment.
- **Effacement de toutes les données :** Vous pouvez supprimer définitivement toutes les données locales, les catalogues téléchargés et les clés cryptographiques en effaçant le stockage de l'application dans les paramètres Android ou en désinstallant Causali. Aucune donnée personnelle n'existant sur des serveurs externes, la suppression locale est complète et irréversible.

---

## 6. Droits internationaux en matière de confidentialité

### Espace économique européen et Royaume-Uni (RGPD / UK GDPR)
- **Données du journal et de santé (aucun traitement par le développeur) :** Hugo EYNARD est le développeur de Causali. Votre journal alimentaire, vos symptômes, vos recettes et vos objectifs restent exclusivement sur votre appareil : le développeur ne collecte, ne reçoit, ne conserve et ne traite aucune de vos données de journal ou de santé, et ne peut pas donner suite à des demandes portant sur des données qui n'existent que sur votre appareil.
- **Téléchargement facultatif de catalogues :** Si vous choisissez d'ouvrir **Paramètres → Catalogues d'aliments** ou de télécharger un catalogue pays depuis `catalog.causali.fr`, les requêtes servent uniquement des fichiers publics statiques sans identifiant ni donnée de journal ; l'hébergeur (Cloudflare) traite de façon transitoire l'adresse IP et les métadonnées techniques de connexion nécessaires au transport HTTPS et à la protection du service.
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
