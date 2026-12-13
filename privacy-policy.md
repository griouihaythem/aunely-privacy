# Politique de confidentialité d'Aunely

*Dernière mise à jour : 13 décembre 2026*

## 1. Qui nous sommes

Aunely est une application Android pour garder les souvenirs d'un enfant (photos, mots, voix, lettres, mesures) de sa naissance à ses 18 ans.

**Éditeur** : Haythem Grioui. **Contact** : [aunely.app@gmail.com](mailto:aunely.app@gmail.com).

Aunely est conçue pour que **vos souvenirs restent à vous** : pas de compte Aunely, pas de serveur Aunely, aucune publicité, aucun pistage. Nous (l'éditeur) ne recevons aucune de vos données.

## 2. Ce que l'application garde sur votre téléphone, et comment c'est protégé

Tout est enregistré **sur votre téléphone** :

- pour chaque enfant : le prénom, la date de naissance et une photo facultative ;
- les souvenirs : titre, texte, date, photos, enregistrements vocaux, lettres, mesures (taille, poids, etc.) ;
- les réglages (langue, verrou, rappels, sauvegardes), l'état de votre achat Premium et la liste des téléphones jumelés.

**Mesures de croissance et informations de naissance.** Si vous les saisissez, l'application garde : la taille, le poids et le tour de tête de l'enfant à différentes dates ; sa taille, son poids et son lieu de naissance ; et un choix « Fille », « Garçon » ou « Ne pas préciser ». Ce choix sert uniquement à afficher le repère de croissance de l'OMS correspondant sur les courbes et à colorer le carnet. Ces données restent sur votre appareil, chiffrées. Elles ne le quittent que par les fonctions du paragraphe 3 que vous déclenchez : sauvegarde chiffrée (Google Drive ou dossier), archive ZIP et, si vous les utilisez, copie chez l'autre parent et livre PDF. Elles ne sont jamais envoyées à l'éditeur.

**Protection.**

- La base de données est chiffrée (SQLCipher, AES-256). Chaque photo et chaque voix est chiffrée séparément.
- Les clés de chiffrement sont conservées dans la puce de sécurité d'Android (Keystore) et ne quittent pas le téléphone.
- L'application désactive la sauvegarde automatique d'Android (`allowBackup="false"`) : vos souvenirs ne partent pas dans les sauvegardes du système.
- **Deux exceptions temporaires.** Une voix en cours d'enregistrement est **en clair** dans l'espace privé de l'application, depuis le début de l'enregistrement jusqu'à ce que vous enregistriez le souvenir (elle est alors chiffrée et le fichier en clair est effacé) ou que vous l'abandonniez. Si l'application est interrompue, le fichier restant est effacé au démarrage suivant lorsqu'il a plus d'une heure. Le livre PDF que vous générez est conservé **en clair** dans le cache temporaire de l'application. Il est effacé au démarrage suivant de l'application s'il a plus d'une heure (donc parfois plusieurs jours après), par « Effacer toutes mes données », ou plus tôt si Android vide ce cache.

**Le verrou (code, dessin, empreinte).** Vous pouvez protéger l'ouverture de l'application par un code ou un dessin propres à Aunely. Seule une empreinte cryptographique du code est conservée, calculée avec une clé qui ne sort pas du Keystore : le code n'est jamais envoyé, synchronisé ni sauvegardé. L'empreinte digitale (ou la reconnaissance faciale sécurisée si votre téléphone en propose une) est gérée par Android : Aunely n'y a pas accès, n'utilise pas la caméra pour cela et reçoit seulement « oui » ou « non ».

## 3. Ce qui quitte le téléphone — seulement sur votre décision

**Aucun de vos souvenirs ne quitte le téléphone sans une action de votre part** : configurer la sauvegarde chiffrée, déclencher un export, jumeler l'autre parent, importer depuis Google Photos ou acheter Premium. Une fois la sauvegarde chiffrée configurée, la sauvegarde automatique (Premium) est ensuite active par défaut et envoie des copies chiffrées sans que vous ayez à y penser ; vous la désactivez dans *Réglages › Sauvegarde et restauration*.

**Deux échanges techniques ont lieu sans que vous lanciez une fonction.** Aucun ne contient de souvenir, de prénom ni d'information sur votre enfant, et Aunely n'envoie rien à l'éditeur :

- **La vérification de Premium auprès de Google Play.** Aunely demande à Google Play l'état de vos achats : à chaque démarrage de l'application, au retour dans l'application si la dernière vérification date de plus de 6 heures, et en tâche de fond environ toutes les 12 heures lorsque le téléphone a du réseau, même si l'application n'est pas ouverte. Cela concerne aussi les personnes qui n'ont pas acheté Premium. L'échange passe par la bibliothèque de facturation de Google Play ; Aunely en garde seulement le résultat (état de l'achat : produit, date, jeton d'achat), chiffré sur le téléphone.
- **L'annonce locale pour le jumelage.** Tant que l'application est ouverte et qu'un téléphone est jumelé, Aunely signale sa présence sur votre réseau Wi-Fi local, visible des appareils du même réseau. Elle contient le nom « Aunely- » suivi des 8 premiers caractères de l'identifiant du téléphone, cet identifiant complet (un code aléatoire propre à cette installation) et une étiquette de famille ; aucun prénom, aucun souvenir. Détails au paragraphe 7.

Voici toutes les autres sorties possibles, qui ne partent que sur votre décision :

| Fonction | Ce qui est envoyé | Vers où | Qui y a accès |
|---|---|---|---|
| **Sauvegarde chiffrée sur Google Drive** (facultative) | Une archive **chiffrée** avec une clé protégée par votre phrase secrète (Argon2id + AES-256-GCM) et par votre code de récupération | Le dossier caché d'Aunely dans **votre** Google Drive (autorisation « données d'application » uniquement) | Vous seul : sans votre phrase secrète ou votre code de récupération, personne, Google compris, ne peut la lire |
| **Sauvegarde chiffrée dans un dossier** (facultative) | La même archive chiffrée | Le dossier que vous choisissez (carte SD, clé USB, ou espace d'un autre service proposé par Android) | Vous, et le service choisi (il ne voit qu'un fichier chiffré) |
| **Sauvegarde automatique** (Premium, facultative) | La même archive chiffrée, une fois par jour au plus, seulement s'il y a du nouveau | La destination déjà choisie pour la sauvegarde chiffrée (Drive ou dossier) | Comme ci-dessus. Elle ne se lance qu'en réseau non facturé (Wi-Fi) et pendant la charge. Elle est active par défaut une fois la sauvegarde chiffrée configurée, et se désactive dans *Réglages › Sauvegarde et restauration*. Les 3 dernières copies sont gardées |
| **Copie chez l'autre parent** (Premium, facultative) | Les souvenirs partageables, chiffrés de bout en bout | Directement d'un téléphone à l'autre, sur le même réseau local ; aucun serveur intermédiaire | Les deux téléphones jumelés |
| **Archive manuelle (ZIP)** (facultative) | Vos souvenirs **non chiffrés**, en formats ouverts | Là où vous choisissez de l'enregistrer | Quiconque obtient ce fichier : gardez-le en lieu sûr |
| **Livre PDF** (Premium, facultatif) | Le livre généré, **non chiffré** | Vers l'application que vous choisissez dans la feuille de partage d'Android, ou votre lecteur PDF | L'application et les personnes que vous choisissez |
| **Livre sonore (pack ZIP)** (Premium, facultatif) | Les voix et une page lisible sans internet, **non chiffrées** | Là où vous choisissez de l'enregistrer | Quiconque obtient ce fichier |
| **Import depuis Google Photos** (facultatif) | Rien de vos souvenirs : vous choisissez les photos dans le sélecteur officiel de Google, Aunely ne reçoit que celles-ci | De votre compte Google vers votre téléphone | Vous ; Aunely n'accède qu'aux photos que vous sélectionnez |
| **Achat Premium** (facultatif) | Aucune donnée de vos souvenirs. Le paiement se fait dans Google Play | Google Play | Google traite le paiement. Aunely reçoit seulement l'état de l'achat (produit, date, jeton d'achat), jamais vos coordonnées bancaires |

Les souvenirs marqués « Moi seul » ne sont jamais partagés avec l'autre parent lors de la copie. Le livre PDF et le pack sonore les **excluent par défaut** ; vous pouvez les inclure vous-même par un réglage de l'écran du livre. En revanche, **les sauvegardes chiffrées et l'archive ZIP les contiennent** : la sauvegarde chiffrée est illisible sans votre phrase secrète ou votre code de récupération ; l'archive ZIP ne l'est pas.

L'archive ZIP contient les souvenirs de tous les enfants, y compris ceux marqués « Moi seul », avec leurs photos, voix et mesures, sans chiffrement. Elle n'est protégée que par l'endroit où vous la rangez.

**Achats.** L'abonnement Premium (mensuel ou annuel, avec essai gratuit) et l'offre Premium à vie sont vendus par Google Play, qui encaisse le paiement selon ses propres conditions. Aunely ne voit ni votre carte ni votre moyen de paiement. L'état de votre achat est gardé chiffré sur le téléphone pour que Premium fonctionne hors ligne. Vous gérez ou résiliez l'abonnement dans Google Play → Paiements et abonnements. Si Premium s'arrête, rien n'est supprimé : vos souvenirs restent lisibles et exportables.

## 4. Les services Google utilisés

Aunely n'utilise un service Google que si vous utilisez la fonction correspondante. Ces échanges suivent la politique de confidentialité de Google.

- **Google Drive** : pour la sauvegarde. Aunely demande uniquement l'autorisation d'écrire dans son dossier caché (`drive.appdata`) ; elle ne voit pas le reste de votre Drive.
- **Google Photos (sélecteur officiel)** : pour importer des photos. Aunely demande uniquement l'autorisation de recevoir les photos que vous choisissez (`photospicker.mediaitems.readonly`). Pendant le choix, la page de Google s'ouvre dans un onglet intégré et une petite notification s'affiche.
- **Google Play (facturation)** : pour acheter Premium et vérifier votre abonnement.
- **Scanner de QR code (Google ML Kit)** : pour le jumelage de deux téléphones et pour le déverrouillage par un autre téléphone. Le scan est réalisé par un composant des services Google Play ; Aunely ne demande pas l'accès à la caméra et ne reçoit que le contenu du code scanné. L'application inclut la bibliothèque de Google qui sert à envoyer ces données techniques. Selon la documentation de Google, ce composant peut envoyer à Google des informations techniques de diagnostic et de statistiques d'usage : modèle de l'appareil, version d'Android, nom et version de l'application, identifiants d'installation qui n'identifient pas une personne, mesures de performance et codes d'erreur. Ces données sont chiffrées pendant leur envoi et Google indique ne pas les transmettre à des tiers. L'éditeur d'Aunely ne reçoit pas ces données, et la liste publiée par Google ne mentionne pas le contenu des codes scannés. Il peut aussi télécharger son module depuis Google Play la première fois qu'il est utilisé : une connexion Internet est alors nécessaire. Vous n'êtes concerné que si vous scannez un code, pour jumeler deux téléphones ou pour déverrouiller Aunely avec un autre téléphone.

Lorsque vous utilisez Google Drive ou Google Photos, vous vous connectez à votre compte Google. Aunely n'obtient de Google que l'autorisation décrite ci-dessus et un identifiant de session.

## 5. Les autorisations demandées, et pourquoi

- **Microphone** : uniquement pour enregistrer une voix quand vous appuyez sur le bouton d'enregistrement.
- **Internet, état du réseau, état du Wi-Fi** : pour la sauvegarde Google Drive, l'import Google Photos, la copie entre les téléphones des deux parents et le paiement.
- **Biométrie** : pour le raccourci empreinte ou visage du verrou.
- **Facturation Google Play** : pour acheter Premium et vérifier votre abonnement.
- **Notifications** : pour le rappel d'anniversaire (local, sans contenu personnel : l'écran verrouillé affiche « Contenu masqué »). La permission n'est demandée que lorsque vous activez le rappel. Une notification discrète s'affiche aussi pendant le choix d'une photo dans Google Photos, si vous l'avez acceptée.
- **Service d'avant-plan de courte durée** : garde le réseau actif pendant que vous choisissez une photo dans Google Photos, pour revenir automatiquement dans Aunely.
- **Exécution en arrière-plan** (maintien en éveil, démarrage du téléphone) : pour programmer le rappel d'anniversaire et la sauvegarde automatique, deux fonctions facultatives, ainsi que la vérification périodique de votre achat Premium auprès de Google Play (environ toutes les 12 heures, avec accès au réseau), et pour reprogrammer ces trois tâches après un redémarrage.

Certaines autorisations sont ajoutées automatiquement par les bibliothèques utilisées : maintien en éveil et démarrage du téléphone (planification des trois tâches de fond ci-dessus), et ancien accès à l'empreinte digitale (lecteur biométrique). Elles servent uniquement aux usages décrits ci-dessus. Aunely n'utilise pas l'identifiant publicitaire.

Aunely ne demande ni vos contacts, ni votre position, ni votre agenda, ni la caméra, ni l'accès à vos fichiers (les dossiers sont choisis avec le sélecteur d'Android).

## 6. Ce qui n'est pas collecté

- Pas de compte, pas d'identifiant publicitaire, pas de publicité.
- Aucune statistique d'usage, aucun pistage, aucune bibliothèque d'analyse ni de rapport de plantage dans Aunely : **l'éditeur ne reçoit aucune analyse**. La seule exception vient de Google et non de l'application : la bibliothèque de Google fournie avec le scanner de QR code, qui peut envoyer des données de diagnostic à Google (paragraphe 4).
- Aucun serveur Aunely : nous ne recevons ni vos souvenirs, ni vos identifiants, ni votre adresse IP.
- Pas de vente ni de partage de données avec des tiers.
- Pas de traitement de vos photos par une intelligence artificielle.

## 7. L'identifiant de votre téléphone, visible sur le Wi-Fi local

Pour que deux téléphones jumelés se retrouvent, Aunely annonce sa présence sur le **réseau Wi-Fi local** (service `_aunely._tcp`) sous le nom « Aunely- » suivi des 8 premiers caractères de l'identifiant du téléphone, avec cet identifiant complet (un code aléatoire propre à l'installation, sans prénom ni nom) et une étiquette de famille dérivée de la clé (sans pouvoir la retrouver). Cette annonce n'a lieu que **lorsque l'application est ouverte** et **qu'un téléphone est jumelé** (ou qu'un jumelage a été retiré dans les 90 derniers jours, pour pouvoir le lui dire). Les autres appareils du même réseau peuvent la voir. Aucun souvenir n'y figure : les échanges de données sont chiffrés (AES-256-GCM) après un échange de clés. Avant cet échange, quelques messages courts non chiffrés circulent (clés publiques, identifiants).

## 8. Supprimer mes données

<a id="suppression"></a>

**L'éditeur n'a aucune copie de vos données : il n'y a donc rien à supprimer de son côté.** Vos données sont sur votre téléphone, et dans les sauvegardes et fichiers que vous avez vous-même créés. Vous les supprimez à ces endroits.

**1. Sur ce téléphone.** Ouvrez *Réglages › Zone sensible › Effacer toutes mes données*, puis confirmez. Cela supprime **sur ce téléphone** : les enfants et les souvenirs, les photos et les voix, les clés de chiffrement, les réglages, le code d'accès, l'état Premium en cache et la liste des jumelages, puis relance l'application à neuf. **Désinstaller** l'application supprime aussi les données qu'elle garde sur ce téléphone, clés de chiffrement comprises.

**2. Ce qui n'est PAS supprimé** par l'effacement ni par la désinstallation, et comment le supprimer vous-même :

- **Vos sauvegardes sur Google Drive** : elles se trouvent dans le dossier masqué d'Aunely sur votre Drive. Pour les effacer, désinstallez Aunely depuis les paramètres de Google Drive, ou retirez son accès depuis les paramètres de votre compte Google (applications connectées), puis acceptez la suppression des données masquées de l'application, selon l'intitulé proposé par Google. Les menus peuvent changer ; en cas de doute, écrivez à [aunely.app@gmail.com](mailto:aunely.app@gmail.com).
- **Vos sauvegardes dans un dossier** (carte SD, clé USB, autre service) : supprimez les fichiers de sauvegarde d'Aunely (ils portent l'extension `.aunelybak`) dans le dossier que vous aviez choisi.
- **La copie chez l'autre parent** (les souvenirs partagés, jamais ceux « Moi seul ») : elle est sur son téléphone. Il peut l'effacer avec la même fonction ; vous ne pouvez pas l'effacer à sa place.
- **Les fichiers que vous avez exportés ou partagés** (archive ZIP, PDF, pack sonore), ainsi que les copies reçues par les applications ou les personnes à qui vous les avez envoyés : supprimez-les vous-même là où ils se trouvent.

Après l'effacement, vos sauvegardes restent lisibles avec votre phrase secrète ou votre code de récupération.

**3. Téléphone perdu, volé ou inaccessible.** Vous ne pouvez plus lancer l'effacement depuis ce téléphone. Depuis un autre appareil ou un ordinateur :

- supprimez la sauvegarde Drive d'Aunely dans votre compte Google (voir ci-dessus) ;
- retirez l'accès d'Aunely depuis les paramètres de votre compte Google (applications connectées) : Aunely ne pourra plus écrire dans votre Drive ;
- si vous aviez jumelé l'autre parent, il peut retirer le téléphone perdu de ses téléphones jumelés.

Sur le téléphone perdu, les souvenirs restent chiffrés (paragraphe 2) ; le verrou d'Aunely, s'il était activé, protège l'ouverture de l'application.

**4. Une question ?** Écrivez à [aunely.app@gmail.com](mailto:aunely.app@gmail.com).

## 9. Durée de conservation

Vos données restent sur votre téléphone tant que vous ne les supprimez pas (un souvenir à la fois, ou tout d'un coup comme ci-dessus). Les sauvegardes restent là où vous les avez déposées jusqu'à ce que vous les supprimiez ; la sauvegarde automatique ne garde que les 3 dernières copies. Comme nous ne détenons aucune de vos données, nous n'avons rien à conserver ni à supprimer de notre côté. Google conserve ce qui relève de votre compte Google et de vos achats selon sa propre politique.

## 10. Vos droits

Vos données étant uniquement chez vous, vous exercez directement vos droits d'accès, de rectification, d'effacement et de portabilité dans l'application : modification et suppression des souvenirs, archive ZIP en formats ouverts, effacement complet. Pour toute demande ou réclamation : [aunely.app@gmail.com](mailto:aunely.app@gmail.com). Vous pouvez aussi saisir l'autorité de protection des données de votre pays (en France : la CNIL).

## 11. Les enfants

Aunely est destinée aux **parents et aux adultes** qui gardent les souvenirs d'un enfant. Elle n'est pas destinée à être utilisée par des enfants. Les informations sur l'enfant (prénom, date de naissance, photos, voix, mesures de croissance, lieu de naissance) sont saisies par le parent, restent sur ses appareils et **aucune donnée d'enfant n'est envoyée à l'éditeur**. Elles ne sortent du téléphone que par les fonctions du paragraphe 3, que le parent déclenche.

## 12. Sécurité — ce qu'il faut savoir

Aunely utilise des algorithmes reconnus (AES-256-GCM, Argon2id, X25519, HKDF) et les protections d'Android. **Aucun audit de sécurité indépendant n'a encore été réalisé.** Si vous perdez à la fois votre téléphone, votre phrase secrète et votre code de récupération, personne, nous compris, ne pourra retrouver vos souvenirs : c'est le prix d'un chiffrement que nous ne pouvons pas contourner. Faites au moins une sauvegarde et gardez votre code de récupération en lieu sûr.

## 13. Modifications de cette politique

Si cette politique change, la nouvelle version sera publiée à cette adresse avec sa date. Les changements importants (nouvelle fonction qui fait sortir des données du téléphone, par exemple) seront aussi annoncés dans les notes de version de l'application.

## 14. Contact

Haythem Grioui — [aunely.app@gmail.com](mailto:aunely.app@gmail.com).

---

# Aunely privacy policy

*Last updated: December 13, 2026*

## 1. Who we are

Aunely is an Android app for keeping a child's memories (photos, notes, voices, letters, measurements) from birth to age 18.

**Publisher**: Haythem Grioui. **Contact**: [aunely.app@gmail.com](mailto:aunely.app@gmail.com).

Aunely is designed so that **your memories stay yours**: no Aunely account, no Aunely server, no ads, no tracking. We (the publisher) receive none of your data.

## 2. What the app keeps on your phone, and how it is protected

Everything is stored **on your phone**:

- for each child: first name, date of birth and an optional photo;
- the memories: title, text, date, photos, voice recordings, letters, measurements (height, weight, etc.);
- settings (language, lock, reminders, backups), your Premium purchase status and the list of paired phones.

**Growth measurements and birth information.** If you enter them, the app keeps: the child's height, weight and head circumference on various dates; the child's birth height, birth weight and place of birth; and a choice of "Girl", "Boy" or "Don't specify". This choice is only used to show the matching WHO growth reference on the charts and to colour the notebook. This data stays on your device, encrypted. It only leaves it through the features in section 3 that you trigger: encrypted backup (Google Drive or folder), ZIP archive and, if you use them, the copy to the other parent and the PDF book. It is never sent to the publisher.

**Protection.**

- The database is encrypted (SQLCipher, AES-256). Every photo and voice is encrypted separately.
- Encryption keys are held in Android's security chip (Keystore) and never leave the phone.
- The app turns off Android's automatic backup (`allowBackup="false"`): your memories do not go into system backups.
- **Two temporary exceptions.** A voice being recorded is **unencrypted** in the app's private storage from the start of the recording until you save the memory (it is then encrypted and the unencrypted file is deleted) or discard it. If the app is interrupted, any leftover file is deleted at the next app start once it is more than an hour old. The PDF book you generate is kept **unencrypted** in the app's temporary cache. It is deleted at the next app start if it is more than an hour old (so sometimes several days later), by "Erase all my data", or earlier if Android clears that cache.

**The lock (code, pattern, fingerprint).** You can protect opening the app with a code or pattern specific to Aunely. Only a cryptographic fingerprint of the code is kept, computed with a key that never leaves the Keystore: the code is never sent, synced or backed up. Fingerprint (or secure face recognition, if your phone offers it) is handled by Android: Aunely has no access to it, does not use the camera for this and only receives a yes/no.

## 3. What leaves the phone — only if you decide so

**None of your memories leaves the phone without an action on your part**: setting up the encrypted backup, triggering an export, pairing the other parent, importing from Google Photos or buying Premium. Once the encrypted backup is set up, the automatic backup (Premium) is then on by default and sends encrypted copies without you having to think about it; you turn it off in *Settings › Backup and restore*.

**Two technical exchanges happen without you starting a feature.** Neither contains a memory, a first name or any information about your child, and Aunely sends nothing to the publisher:

- **The Premium check with Google Play.** Aunely asks Google Play for the status of your purchases: each time the app starts, when you come back to the app if the last check is more than 6 hours old, and in the background about every 12 hours when the phone has a network, even if the app is not open. This also applies to people who have not bought Premium. The exchange goes through Google Play's billing library; Aunely only keeps the result (purchase status: product, date, purchase token), encrypted on the phone.
- **The local announcement for pairing.** While the app is open and a phone is paired, Aunely signals its presence on your local Wi-Fi network, visible to devices on the same network. It contains the name "Aunely-" followed by the first 8 characters of the phone's identifier, that full identifier (a random code specific to this installation) and a family tag; no first name, no memory. Details in section 7.

Here are all the other possible outputs, which only happen on your decision:

| Feature | What is sent | To where | Who can access it |
|---|---|---|---|
| **Encrypted backup to Google Drive** (optional) | An archive **encrypted** with a key protected by your passphrase (Argon2id + AES-256-GCM) and by your recovery code | Aunely's hidden folder in **your** Google Drive ("app data" permission only) | You alone: without your passphrase or recovery code nobody, Google included, can read it |
| **Encrypted backup to a folder** (optional) | The same encrypted archive | The folder you choose (SD card, USB drive, or another service offered by Android) | You, and the chosen service (it only sees an encrypted file) |
| **Automatic backup** (Premium, optional) | The same encrypted archive, at most once a day, only if there is something new | The destination already chosen for the encrypted backup (Drive or folder) | As above. It only runs on an unmetered network (Wi-Fi) while charging. It is on by default once the encrypted backup is set up, and can be turned off in *Settings › Backup and restore*. The last 3 copies are kept |
| **Copy to the other parent** (Premium, optional) | Shareable memories, end-to-end encrypted | Directly from one phone to the other on the same local network; no intermediate server | The two paired phones |
| **Manual archive (ZIP)** (optional) | Your memories **unencrypted**, in open formats | Wherever you choose to save it | Anyone who gets the file: keep it safe |
| **PDF book** (Premium, optional) | The generated book, **unencrypted** | To the app you pick in Android's share sheet, or your PDF viewer | That app and the people you choose |
| **Sound book (ZIP pack)** (Premium, optional) | The voices and a page that plays without internet, **unencrypted** | Wherever you choose to save it | Anyone who gets the file |
| **Google Photos import** (optional) | Nothing from your memories: you pick photos in Google's official picker, Aunely only receives those | From your Google account to your phone | You; Aunely only accesses the photos you select |
| **Premium purchase** (optional) | No data from your memories. Payment happens in Google Play | Google Play | Google processes the payment. Aunely only receives the purchase status (product, date, purchase token), never your payment details |

Memories marked "Only me" are never shared with the other parent during the copy. The PDF book and the sound pack **exclude them by default**; you can include them yourself with a setting on the book screen. However, **encrypted backups and the ZIP archive do contain them**: an encrypted backup is unreadable without your passphrase or recovery code; the ZIP archive is not.

The ZIP archive contains the memories of all children, including those marked "Only me", with their photos, voices and measurements, without encryption. It is only protected by the place where you store it.

**Purchases.** The Premium subscription (monthly or yearly, with a free trial) and lifetime Premium are sold by Google Play, which processes payment under its own terms. Aunely never sees your card or payment method. Your purchase status is stored encrypted on the phone so Premium works offline. Manage or cancel your subscription in Google Play → Payments & subscriptions. If Premium ends, nothing is deleted: your memories stay readable and exportable.

## 4. The Google services used

Aunely only uses a Google service if you use the matching feature. These exchanges follow Google's privacy policy.

- **Google Drive**: for backup. Aunely only asks for permission to write in its hidden folder (`drive.appdata`); it cannot see the rest of your Drive.
- **Google Photos (official picker)**: to import photos. Aunely only asks for permission to receive the photos you choose (`photospicker.mediaitems.readonly`). While you choose, Google's page opens in an in-app tab and a small notification is shown.
- **Google Play (billing)**: to buy Premium and check your subscription.
- **QR code scanner (Google ML Kit)**: for pairing two phones and for unlocking with another phone. Scanning is done by a Google Play services component; Aunely does not request camera access and only receives the content of the scanned code. The app includes Google's library used to send this technical data. According to Google's documentation, this component may send Google technical diagnostic and usage-analytics information: device model, Android version, app name and version, installation identifiers that do not identify a person, performance metrics and error codes. This data is encrypted in transit and Google states it is not transferred to third parties. Aunely's publisher does not receive this data, and Google's published list does not mention the content of scanned codes. It may also download its module from Google Play the first time it is used, which then needs an Internet connection. This only applies if you scan a code, to pair two phones or to unlock Aunely with another phone.

When you use Google Drive or Google Photos you sign in to your Google account. Aunely only gets from Google the permission described above and a session identifier.

## 5. Permissions requested, and why

- **Microphone**: only to record a voice when you press record.
- **Internet, network state, Wi-Fi state**: for Google Drive backup, Google Photos import, the copy between the two parents' phones, and payment.
- **Biometrics**: for the fingerprint or face shortcut of the lock.
- **Google Play billing**: to buy Premium and check your subscription.
- **Notifications**: for the birthday reminder (local, no personal content: the lock screen shows "Content hidden"). The permission is only requested when you turn the reminder on. A discreet notification is also shown while you pick a photo in Google Photos, if you accepted it.
- **Short foreground service**: keeps the network active while you pick a photo in Google Photos so that you come back to Aunely automatically.
- **Background execution** (keep-awake, start at phone boot): to schedule the birthday reminder and the automatic backup, both optional, as well as the periodic check of your Premium purchase with Google Play (about every 12 hours, with network access), and to reschedule these three tasks after a restart.

Some permissions are added automatically by the libraries used: keep-awake and start at phone boot (scheduling of the three background tasks above), and the legacy fingerprint permission (biometric reader). They are only used for the purposes described above. Aunely does not use the advertising ID.

Aunely does not ask for your contacts, location, calendar, camera or access to your files (folders are chosen with Android's picker).

## 6. What is not collected

- No account, no advertising ID, no ads.
- No usage statistics, no tracking, no analytics library or crash reporter in Aunely: **the publisher receives no analytics**. The only exception comes from Google and not from the app: Google's library shipped with the QR code scanner, which may send diagnostic data to Google (section 4).
- No Aunely server: we receive neither your memories, nor your identifiers, nor your IP address.
- No sale or sharing of data with third parties.
- No AI processing of your photos.

## 7. Your phone's identifier, visible on the local Wi-Fi

So that two paired phones can find each other, Aunely announces its presence on the **local Wi-Fi network** (service `_aunely._tcp`) under the name "Aunely-" followed by the first 8 characters of the phone's identifier, with the full identifier (a random code specific to the installation, no first name or name) and a family tag derived from the key (from which the key cannot be recovered). This only happens **while the app is open** and **a phone is paired** (or a pairing was removed within the last 90 days, so it can be told). Other devices on the same network can see it. No memory appears in it: data exchanges are encrypted (AES-256-GCM) after a key exchange. Before that exchange, a few short unencrypted messages are sent (public keys, identifiers).

## 8. Delete my data

<a id="deletion"></a>

**The publisher has no copy of your data, so there is nothing to delete on its side.** Your data is on your phone, and in the backups and files you created yourself. You delete it in these places.

**1. On this phone.** Open *Settings › Sensitive area › Erase all my data*, then confirm. This deletes **on this phone**: children and memories, photos and voices, encryption keys, settings, the access code, the cached Premium status and the list of pairings, then restarts the app from scratch. **Uninstalling** the app also deletes the data it keeps on this phone, encryption keys included.

**2. What is NOT deleted** by erasing or by uninstalling, and how to delete it yourself:

- **Your backups on Google Drive**: they are in Aunely's hidden folder on your Drive. To erase them, uninstall Aunely from Google Drive's settings, or remove its access from your Google account settings (connected apps), then accept deleting the app's hidden data, under the label Google offers. Menus may change; if in doubt, write to [aunely.app@gmail.com](mailto:aunely.app@gmail.com).
- **Your backups in a folder** (SD card, USB drive, another service): delete Aunely's backup files (they have the `.aunelybak` extension) in the folder you had chosen.
- **The copy the other parent has** (the shared memories, never those marked "Only me"): it is on their phone. They can erase it with the same function; you cannot erase it for them.
- **Files you exported or shared** (ZIP archive, PDF, sound pack), and the copies received by the apps or people you sent them to: delete them yourself where they are.

After erasing, your backups remain readable with your passphrase or recovery code.

**3. Phone lost, stolen or unreachable.** You can no longer run the erase from that phone. From another device or a computer:

- delete Aunely's Drive backup in your Google account (see above);
- remove Aunely's access from your Google account settings (connected apps): Aunely will no longer be able to write to your Drive;
- if you had paired the other parent, they can remove the lost phone from their paired phones.

On the lost phone, the memories stay encrypted (section 2); Aunely's lock, if it was on, protects opening the app.

**4. A question?** Write to [aunely.app@gmail.com](mailto:aunely.app@gmail.com).

## 9. Retention

Your data stays on your phone until you delete it (one memory at a time, or everything at once as above). Backups stay where you placed them until you delete them; the automatic backup only keeps the last 3 copies. Since we hold none of your data, we have nothing to keep or delete on our side. Google keeps what relates to your Google account and purchases under its own policy.

## 10. Your rights

Because your data is only with you, you exercise your rights of access, rectification, erasure and portability directly in the app: editing and deleting memories, open-format ZIP archive, full erase. For any request or complaint: [aunely.app@gmail.com](mailto:aunely.app@gmail.com). You may also contact your country's data protection authority.

## 11. Children

Aunely is intended for **parents and adults** keeping a child's memories, not for use by children. Information about the child (first name, date of birth, photos, voice, growth measurements, place of birth) is entered by the parent, stays on their devices and **no child data is sent to the publisher**. It only leaves the phone through the features of section 3, which the parent triggers.

## 12. Security — what to know

Aunely uses recognised algorithms (AES-256-GCM, Argon2id, X25519, HKDF) and Android's protections. **No independent security audit has been carried out yet.** If you lose your phone, your passphrase and your recovery code, nobody, including us, can recover your memories: that is the price of encryption we cannot bypass. Make at least one backup and keep your recovery code safe.

## 13. Changes to this policy

If this policy changes, the new version will be published at this address with its date. Important changes (for example a new feature that makes data leave the phone) will also be announced in the app's release notes.

## 14. Contact

Haythem Grioui — [aunely.app@gmail.com](mailto:aunely.app@gmail.com).
