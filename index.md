# Politique de Confidentialité de Causali

**Dernière mise à jour :** 30 novembre 2026  
**Date d'entrée en vigueur :** 30 novembre 2026  

**Causali** est une application de journal alimentaire et de suivi de symptômes hors ligne pour Android, développée par **Hugo EYNARD** (développeur indépendant).

---

## Résumé rapide

- **Journal hors ligne :** Causali ne possède aucun compte utilisateur et aucune base de données cloud pour votre journal. Vos repas, symptômes, aliments personnalisés, recettes, objectifs et corrélations restent exclusivement sur votre appareil.
- **Catalogues alimentaires par pays facultatifs :** L'application peut télécharger des catalogues alimentaires publics facultatifs (par exemple le catalogue complet d'un pays) depuis le serveur statique de catalogues, uniquement lorsque vous ouvrez **Paramètres → Catalogues d'aliments** ou que vous installez un catalogue. Une fois téléchargés, ces catalogues fonctionnent hors ligne.
- **Saisie par IA facultative (désactivée par défaut) :** Si vous l'activez, vous pouvez ajouter un repas à partir d'une photo de votre assiette ou d'une description que vous écrivez ou dictez. Cette photo ou ce texte est envoyé à notre serveur puis au service Gemini de Google pour lister les aliments ; ni l'application ni notre serveur ne le conservent. Votre voix est transcrite sur votre appareil et n'est jamais envoyée. Rien d'autre n'est envoyé : ni journal, ni symptômes, ni identifiant.
- **Aucune collecte de données personnelles :** Vos entrées alimentaires, vos symptômes et vos données de santé ne quittent jamais votre appareil, sauf si vous exportez vous-même une sauvegarde ou partagez une recette, un aliment personnalisé ou un repas par code QR. Le développeur ne peut ni consulter, ni accéder à, ni récupérer vos données.
- **Confidentialité et sécurité totales :** Votre journal est chiffré au repos, exclu des sauvegardes cloud non chiffrées et sous votre contrôle exclusif.

---

## 1. Architecture hors ligne et téléchargement facultatif de catalogues

- **Journal hors ligne :** Toutes les fonctionnalités principales (saisie des repas, recherche dans le catalogue intégré, scan de codes-barres, suivi des symptômes, recettes, corrélations et sauvegarde) fonctionnent hors ligne sur votre appareil sans aucun accès au réseau.
- **Accès réseau limité à deux fonctions facultatives :** le téléchargement des catalogues alimentaires par pays (ci-dessous) et la saisie par IA, si vous l'activez (section 1A).
- **Catalogues alimentaires par pays facultatifs :**
  - **Aucune requête par défaut :** Causali n'effectue aucune requête réseau au démarrage ni lors de l'utilisation normale du journal.
  - **À votre demande :** Lorsque vous ouvrez **Paramètres → Catalogues d'aliments**, l'application récupère la liste publique des catalogues disponibles (`index.json`). Lorsque vous appuyez sur **Télécharger** ou **Mettre à jour**, elle télécharge le fichier public compressé du catalogue choisi (`.db.gz`) et vérifie son empreinte SHA-256 avant de l'installer.
  - **Mises à jour hebdomadaires (uniquement si un catalogue pays est installé) :** Tant qu'au moins un catalogue pays est installé, une tâche en arrière-plan (limitée par défaut au Wi-Fi / réseau non mesuré, réglable dans **Paramètres → Catalogues d'aliments**) vérifie chaque semaine `index.json` et met à jour les catalogues installés si une version plus récente est publiée. La suppression de tous les catalogues pays arrête immédiatement ces vérifications.
  - **Requêtes minimales sans identifiant :** Les téléchargements utilisent de simples requêtes HTTPS `GET` avec un `User-Agent` statique générique (`Causali-Catalog/1`), sans cookies, sans paramètres d'URL, sans jeton ni identifiant d'appareil ou d'utilisateur, et sans aucune donnée de votre journal ou de vos symptômes.
  - **Hébergement des catalogues (`catalog.causali.fr` / Cloudflare R2) :** Les fichiers publics de catalogues sont servis depuis `catalog.causali.fr` via Cloudflare. Comme pour toute connexion HTTPS standard sur Internet, Cloudflare traite de façon transitoire les métadonnées techniques de connexion (adresse IP, horodatage et chemin du fichier public demandé) uniquement pour délivrer les fichiers statiques et protéger le service. Aucune donnée de journal ni aucun compte utilisateur n'existe sur ce serveur.
- **Aucun suivi tiers et cloisonnement réseau strict :**
  - Causali ne contient aucun SDK publicitaire, aucun traceur d'analyse (analytics) et aucun service distant de rapport de plantage.
  - Les composants de télémétrie en arrière-plan de Google DataTransport inclus transitivement par Google ML Kit sont supprimés dans le manifeste de l'application afin qu'ils ne puissent ni se planifier ni émettre de données.
  - La configuration de sécurité réseau Android (`network_security_config.xml`) bloque tout trafic HTTP en texte clair et ne fait confiance par défaut à **aucune** autorité de certification (`<trust-anchors />` vide), en n'autorisant les connexions HTTPS **que** vers `catalog.causali.fr` et vers le serveur de saisie par IA (section 1A). Aucune bibliothèque tierce intégrée à l'application ne peut donc établir de connexion externe.
  - **Précision concernant Google Play Services (ML Kit) :** Le scan de codes-barres et la reconnaissance de texte de recettes reposent sur des modèles embarqués de Google ML Kit exécutés localement sur l'appareil (aucune image, aucun code-barres et aucun texte ne quitte votre téléphone). Sur les appareils équipés de Google Play Services, le SDK Google ML Kit effectue un appel IPC local Android (`TelemetryLogging`) vers Google Play Services pour signaler des statistiques techniques basiques d'exécution de l'API (statut et durée d'appel, sans images, ni codes-barres, ni texte reconnu, ni données du journal), indépendamment des autorisations réseau de Causali.

---

## 1A. Saisie par IA facultative (photo d'assiette ou description de repas)

La saisie par IA est **désactivée par défaut**. Elle ne fonctionne qu'après avoir accepté un écran de consentement qui explique ce qui est envoyé, et vous pouvez la désactiver à tout moment dans **Paramètres → Saisie par IA**.

- **Fonctionnement :** Vous prenez ou choisissez une photo de votre assiette, ou vous écrivez ou dictez une courte description de votre repas (par exemple « deux tranches de pain complet et un yaourt nature »). Un service en ligne liste les aliments qu'il voit ou lit, avec des quantités estimées. Causali les associe ensuite à son propre catalogue d'aliments, sur votre appareil, et vous montre chaque aliment et chaque quantité à vérifier. Rien n'est ajouté à votre journal avant votre confirmation.
- **Ce qui est envoyé, à chaque demande :** uniquement la photo ou la description que vous avez choisi d'envoyer, la langue de l'application, celle du catalogue et un jeton Google Play Integrity (voir ci-dessous).
  - **Les photos** sont réduites (1024 pixels) et réencodées avant l'envoi, ce qui supprime leur localisation, leur date et les informations de l'appareil. Cette fonction ne les écrit jamais dans le stockage ni dans la galerie de votre appareil.
  - **Les descriptions** sont envoyées telles que le texte affiché dans le champ, 1 000 caractères au maximum. Évitez d'y mettre autre chose que votre repas, comme des noms de personnes.
  - **Jamais envoyés :** votre journal, vos symptômes, vos résultats, vos objectifs, vos autres repas, ni aucun identifiant de compte, d'appareil ou publicitaire.
- **La dictée reste sur votre appareil :** Quand vous touchez le micro, votre parole est reconnue par la reconnaissance vocale **sur l'appareil** d'Android. Le son est traité sur votre téléphone et n'est jamais envoyé, ni à nous, ni à Google, ni à personne ; seul le texte obtenu, que vous pouvez relire et corriger, est envoyé quand vous touchez **Trouver les aliments**. Sur les téléphones sans reconnaissance vocale sur l'appareil, le bouton micro n'apparaît pas.
- **Qui traite ces données :**
  - **Notre serveur** (un Cloudflare Worker exploité par le développeur) vérifie le jeton Play Integrity, applique des limites quotidiennes, ajoute des instructions, transmet la photo ou le texte au service Gemini de Google, vérifie la réponse et vous la renvoie. Il ne conserve ni la photo, ni le texte, ni la réponse, et ses journaux techniques ne contiennent que des compteurs, des durées et des résultats (jamais la photo, le texte, les noms d'aliments ni votre adresse IP). Pour appliquer des limites quotidiennes par réseau, il garde une empreinte salée de votre adresse IP pour la journée en cours seulement ; le sel change et les compteurs sont supprimés chaque jour, si bien que cette empreinte ne peut plus être reliée à vous ensuite.
  - **Cloudflare** exécute ce serveur et, comme pour toute connexion HTTPS, traite de façon transitoire votre adresse IP et les métadonnées de connexion.
  - **Google (API Gemini)** reçoit la photo ou le texte avec nos instructions et renvoie la liste des aliments. Le développeur utilise Gemini en tant que service payant, dans des conditions où Google n'utilise pas votre photo ni votre texte pour entraîner ses modèles. Google peut conserver les requêtes pendant une durée limitée, uniquement pour détecter les abus, comme le prévoient les conditions de l'API Gemini.
  - **Google Play Integrity :** Avant chaque demande, l'application demande à Google Play un jeton prouvant que la demande vient de l'application Causali authentique sur un appareil authentique. Ce jeton est lié à cette seule photo ou à ce seul texte (par son empreinte SHA-256, pas par son contenu). Notre serveur envoie le jeton à Google pour le vérifier. Google Play traite des informations d'intégrité de l'appareil pour l'émettre.
- **Transferts internationaux :** Google peut traiter les requêtes hors de l'Espace économique européen, avec les garanties prévues par ses conditions de traitement des données (comme le cadre de protection des données UE-États-Unis et les clauses contractuelles types).
- **Aucune conservation par l'application :** L'application ne garde aucune copie de ce qu'elle a envoyé. Les aliments que vous confirmez sont enregistrés dans votre journal chiffré, comme toute autre entrée.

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
- **Les photos restent sur votre appareil, sauf pour la saisie par IA :** Causali n'enregistre et ne stocke jamais de photos ou de séquences vidéo. Une photo de recette n'est jamais écrite dans le stockage ni ajoutée à votre galerie ; seul le texte qui en est extrait est conservé, dans le champ de texte de la recette, jusqu'à ce que vous enregistriez ou abandonniez la recette. La seule photo qui quitte votre appareil est une photo d'assiette que vous choisissez d'envoyer avec la saisie par IA, si vous l'avez activée (section 1A).
- **Accès facultatif :** Vous pouvez refuser ou révoquer l'autorisation d'accès à l'appareil photo à tout moment et rechercher ou saisir vos aliments, codes-barres et recettes manuellement.

### Photos et captures d'écran que vous choisissez
- **Finalité :** Lors de l'import d'une recette, vous pouvez choisir une photo ou une capture d'écran avec le sélecteur de photos d'Android, ou en partager une vers Causali depuis une autre application. Causali reçoit uniquement l'image que vous sélectionnez ; il ne demande pas l'accès à votre galerie.
- **Reconnaissance de texte sur l'appareil :** L'image est lue dans la mémoire de l'appareil via la reconnaissance de texte locale de Google ML Kit. Elle n'est jamais copiée, stockée ni transmise ; seul le texte reconnu est conservé, dans le champ de texte de la recette, jusqu'à ce que vous enregistriez ou abandonniez la recette.

### Micro (Optionnel, saisie par IA uniquement)
- **Finalité :** Utilisé uniquement pendant que vous dictez la description d'un repas dans la saisie par IA, après avoir touché le bouton micro.
- **Sur l'appareil uniquement :** La parole est reconnue par la reconnaissance vocale sur l'appareil d'Android. Causali n'enregistre, ne stocke et ne transmet jamais de son, et n'utilise pas de reconnaissance vocale qui enverrait le son à un serveur.
- **Accès facultatif :** Vous pouvez refuser ou révoquer l'autorisation du micro à tout moment et écrire votre description à la place.

### Réseau et téléchargement en arrière-plan des catalogues
- **Autorisations déclarées :** `INTERNET`, `ACCESS_NETWORK_STATE`, `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_DATA_SYNC`, ainsi que `WAKE_LOCK` et `RECEIVE_BOOT_COMPLETED` (ajoutées par AndroidX WorkManager).
- **Finalité stricte :** Utilisées exclusivement pour récupérer la liste des catalogues alimentaires publics et télécharger ou mettre à jour un catalogue pays choisi par vos soins via un service de synchronisation au premier plan (`dataSync`), vérifier le réglage Wi-Fi uniquement et replanifier la vérification hebdomadaire après redémarrage tant qu'un catalogue pays est installé, et, si vous avez activé la saisie par IA, pour envoyer la photo ou la description que vous choisissez (section 1A). Elles ne servent jamais à transmettre votre journal ni à contacter d'autres serveurs.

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
- **Saisie par IA facultative :** Si vous activez la saisie par IA, le développeur traite la photo ou la description que vous envoyez, uniquement pour vous renvoyer la liste des aliments, sur la base de votre consentement (article 6, paragraphe 1, point a) du RGPD, et article 9, paragraphe 2, point a) dans la mesure où elle pourrait révéler des informations sur votre santé). Cloudflare et Google agissent en tant que sous-traitants. Le développeur ne conserve rien une fois la réponse renvoyée. Vous pouvez retirer votre consentement à tout moment dans **Paramètres → Saisie par IA** ; cela ne remet pas en cause les demandes déjà faites.
- **Données de santé :** Les entrées relatives à la santé et à l'alimentation sont des données concernant la santé. Vous décidez de ce que vous saisissez ; elles sont traitées uniquement sur votre appareil, sous votre seul contrôle, pour votre usage personnel.
- **Accès, rectification, effacement et portabilité :** Vous pouvez consulter, corriger, supprimer et exporter l'ensemble de vos données directement et à tout moment grâce aux fonctionnalités de consultation, de modification, de suppression et d'exportation intégrées à l'application.

### Californie (CCPA / CPRA)
- Le développeur ne vend, ne loue ni ne partage aucune information personnelle ou sensible, et Causali ne pratique aucun suivi comportemental inter-contexte. La seule information traitée par le développeur est la photo ou la description que vous choisissez d'envoyer avec la saisie par IA, utilisée une fois pour lister les aliments et non conservée.

---

## 7. Confidentialité des mineurs

Causali ne s'adresse pas aux personnes de moins de 13 ans (ou de moins de 16 ans dans l'EEE et au Royaume-Uni) et ne collecte d'informations personnelles auprès de personne. La saisie par IA, si elle est activée, traite uniquement la photo ou la description envoyée, sans la conserver.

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
