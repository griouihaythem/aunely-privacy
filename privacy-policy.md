# Politique de confidentialité d'Aunely

*Dernière mise à jour : 31 décembre 2026*

## 1. Qui nous sommes

Aunely est une application Android pour garder les souvenirs d'un enfant (photos, mots, voix, lettres, mesures) de sa naissance à ses 18 ans.

**Éditeur** : Haythem Grioui. **Contact** : [aunely.app@gmail.com](mailto:aunely.app@gmail.com).

Aunely est conçue pour que **vos souvenirs restent à vous** : pas de compte Aunely, pas de serveur Aunely, aucune publicité, aucun pistage. Nous (l'éditeur) ne recevons aucun de vos souvenirs.

## 2. Ce que l'application garde sur votre téléphone, et comment c'est protégé

Tout est enregistré **sur votre téléphone** :

- pour chaque enfant : le prénom, la date de naissance et une photo facultative ;
- les souvenirs : titre, texte, date, photos, enregistrements vocaux, lettres, mesures (taille, poids, etc.) ;
- les réglages (langue, verrou, rappels, sauvegardes), l'état de votre achat Premium et la liste des téléphones jumelés.

**Mesures de croissance et informations de naissance.** Si vous les saisissez, l'application garde : la taille, le poids et le tour de tête de l'enfant à différentes dates ; sa taille, son poids et son lieu de naissance ; et un choix « Fille », « Garçon » ou « Ne pas préciser ». Ce choix sert uniquement à afficher le repère de croissance de l'OMS correspondant sur les courbes et à colorer le carnet. Ces données restent sur votre appareil, chiffrées. Elles ne le quittent que par les fonctions du paragraphe 3 que vous déclenchez : sauvegarde chiffrée (Google Drive ou dossier), fichier ZIP et, si vous les utilisez, copie chez l'autre parent et livre PDF. Elles ne sont jamais envoyées à l'éditeur.

**Protection.**

- La base de données est chiffrée (SQLCipher, AES-256). Chaque photo et chaque voix est chiffrée séparément.
- Les clés de chiffrement sont conservées dans la puce de sécurité d'Android (Keystore). La clé de famille n'en sort que dans deux cas : vers le téléphone de l'autre parent au jumelage, et dans le fichier de clé de votre sauvegarde, chiffrée, que seuls votre phrase secrète ou votre code de récupération peuvent ouvrir.
- L'application désactive la sauvegarde automatique d'Android (`allowBackup="false"`) : vos souvenirs ne partent pas dans les sauvegardes du système.
- **Trois exceptions temporaires, en clair, dans l'espace privé de l'application.**
  - *La voix.* Une voix est **en clair** dans un fichier temporaire depuis le début de l'enregistrement jusqu'à ce que vous enregistriez le souvenir (elle est alors chiffrée et le fichier en clair est effacé) ou que vous l'abandonniez ; le fichier est effacé aussi si vous supprimez ou refaites l'enregistrement. Si l'application s'arrête brutalement, le fichier restant est effacé au démarrage suivant s'il a plus d'**1 heure**.
  - *Le livre PDF.* Il est fabriqué **en clair** dans le cache de l'application. L'application ne l'efface pas juste après usage : il est supprimé au démarrage suivant de l'application dès qu'il a plus d'**1 heure** (donc parfois plusieurs jours après), ou immédiatement par « Effacer toutes mes données ». Android peut aussi vider ce cache plus tôt. Une copie que vous avez ouverte ou partagée appartient ensuite à l'application que vous avez choisie.
  - *Le fichier ZIP, pendant son export.* Il est d'abord écrit **en clair** dans le cache de l'application, relu pour vérifier qu'il est complet, copié vers l'emplacement que vous avez choisi, puis supprimé aussitôt (et au démarrage suivant de l'application si l'export a été interrompu).

**Le verrou (code, dessin, empreinte).** Vous pouvez protéger l'ouverture de l'application par un code ou un dessin propres à Aunely. Seule une empreinte cryptographique du code est conservée, calculée avec une clé qui ne sort pas du Keystore : le code n'est jamais envoyé, synchronisé ni sauvegardé. L'empreinte digitale (ou la reconnaissance faciale sécurisée si votre téléphone en propose une) est gérée par Android : Aunely n'y a pas accès, n'utilise pas la caméra pour cela et reçoit seulement « oui » ou « non ».

## 3. Ce qui quitte le téléphone — seulement sur votre décision

**Aucun de vos souvenirs ne quitte le téléphone sans une action de votre part** : configurer la sauvegarde chiffrée, déclencher un export, jumeler l'autre parent, importer depuis Google Photos ou acheter Premium. Une fois la sauvegarde chiffrée configurée, la sauvegarde automatique (Premium) est ensuite active par défaut et envoie des copies chiffrées sans que vous ayez à y penser ; vous la désactivez dans *Réglages › Sauvegarde et restauration*.

**Deux échanges techniques ont lieu sans que vous lanciez une fonction.** Aucun ne contient de souvenir, de prénom ni d'information sur votre enfant, et Aunely n'envoie rien à l'éditeur :

- **La vérification de Premium auprès de Google Play.** Aunely demande à Google Play l'état de vos achats : à chaque démarrage de l'application, au retour dans l'application si la dernière vérification date de plus de 6 heures, et en tâche de fond environ toutes les 12 heures lorsque le téléphone a du réseau, même si l'application n'est pas ouverte. Cela concerne aussi les personnes qui n'ont pas acheté Premium. L'échange passe par la bibliothèque de facturation de Google Play ; Aunely en garde seulement le résultat (état de l'achat : produit, date, jeton d'achat), chiffré sur le téléphone.
- **L'annonce locale pour le jumelage.** Tant que l'application est ouverte et qu'un téléphone est jumelé, Aunely signale sa présence sur votre réseau Wi-Fi local, visible des appareils du même réseau. Ce qu'Aunely annonce ne contient ni prénom, ni souvenir, ni identifiant fixe : un nom tiré au hasard et un code qui change à chaque fois, que seul le téléphone de l'autre parent sait reconnaître. Le nom d'hôte attribué par Android (du type `Android_XXXX.local`) reste cependant visible sur le réseau local : il ne vient pas d'Aunely et peut rester le même. Détails au paragraphe 7.

Voici toutes les autres sorties possibles, qui ne partent que sur votre décision :

| Fonction | Ce qui est envoyé | Vers où | Qui y a accès |
|---|---|---|---|
| **Sauvegarde chiffrée sur Google Drive** (Premium, facultative) | Une archive **chiffrée** avec une clé protégée par votre phrase secrète (Argon2id + AES-256-GCM) et par votre code de récupération | Le dossier caché d'Aunely dans **votre** Google Drive (autorisation « données d'application » uniquement) | Vous seul : sans votre phrase secrète ou votre code de récupération, personne, Google compris, ne peut la lire |
| **Sauvegarde chiffrée dans un dossier** (Premium, facultative) | La même archive chiffrée | Le dossier que vous choisissez (carte SD, clé USB, ou espace d'un autre service proposé par Android) | Vous, et le service choisi (il ne voit qu'un fichier chiffré) |
| **Sauvegarde automatique** (Premium, facultative) | La même archive chiffrée, une fois par jour au plus, seulement s'il y a du nouveau | La destination déjà choisie pour la sauvegarde chiffrée (Drive ou dossier) | Comme ci-dessus. Elle ne se lance qu'en réseau non facturé (Wi-Fi) et pendant la charge. Elle est active par défaut une fois la sauvegarde chiffrée configurée, et se désactive dans *Réglages › Sauvegarde et restauration*. Parmi les copies qu'elle a faites depuis l'activation, les 3 dernières sont gardées, ainsi que les copies protégées (à partir de la version 0.7.23) et les copies mises à part après un changement de phrase ou de clé (voir paragraphe 9) |
| **Copie chez l'autre parent** (Premium, facultative) | Les souvenirs partageables, chiffrés de bout en bout | Directement d'un téléphone à l'autre, sur le même réseau local ; aucun serveur intermédiaire | Les deux téléphones jumelés |
| **Fichier ZIP exporté à la main** (facultative) | Vos souvenirs **non chiffrés**, en formats ouverts | Là où vous choisissez de l'enregistrer | Quiconque obtient ce fichier : gardez-le en lieu sûr |
| **Livre PDF** (Premium, facultatif) | Le livre généré, **non chiffré**, sans vos souvenirs « Moi seul » sauf si vous les incluez | Vers l'application que vous choisissez dans la feuille de partage d'Android, ou votre lecteur PDF | L'application et les personnes que vous choisissez |
| **Livre sonore (pack ZIP)** (Premium, facultatif) | Les voix et une page lisible sans internet, **non chiffrées**, sans vos souvenirs « Moi seul » sauf si vous les incluez | Là où vous choisissez de l'enregistrer | Quiconque obtient ce fichier |
| **Import depuis Google Photos** (facultatif) | Rien de vos souvenirs : vous choisissez les photos dans le sélecteur officiel de Google, Aunely ne reçoit que celles-ci | De votre compte Google vers votre téléphone | Vous ; Aunely n'accède qu'aux photos que vous sélectionnez |
| **Achat Premium** (facultatif) | Aucune donnée de vos souvenirs. Le paiement se fait dans Google Play | Google Play | Google traite le paiement. Aunely reçoit seulement l'état de l'achat (produit, date, jeton d'achat), jamais vos coordonnées bancaires |

Les souvenirs marqués « Moi seul » ne sont jamais partagés avec l'autre parent lors de la copie. En revanche, **les sauvegardes chiffrées (sur Drive ou dans un dossier) et le fichier ZIP les contiennent** : la sauvegarde chiffrée est illisible sans votre phrase secrète ou votre code de récupération ; le fichier ZIP ne l'est pas, **y compris pour ces souvenirs**. **Le livre PDF et le pack sonore, qui ne sont pas chiffrés, les excluent par défaut** : l'écran du livre propose le réglage « Inclure mes souvenirs « Moi seul » (N) », désactivé au départ, où N est leur nombre dans la période choisie. Vérifiez ce que vous partagez avant de l'envoyer. **L'écran d'accueil et l'écran « Sauvegarde et restauration » disent où sont vos souvenirs** (ce téléphone, l'autre parent, la sauvegarde chiffrée) avec les dates de la dernière synchro et de la dernière sauvegarde : l'archive ZIP n'y est jamais comptée comme une protection, car l'application ne sait pas où vous rangez le fichier. L'autre parent ne reçoit jamais les souvenirs « Moi seul » : seules la sauvegarde chiffrée et l'archive ZIP les gardent en plus de ce téléphone.

Le fichier ZIP contient les souvenirs de tous les enfants, y compris ceux marqués « Moi seul », avec leurs photos, voix et mesures, sans chiffrement. Il n'est protégé que par l'endroit où vous le rangez.

**Si vous quittez l'application.** Pour terminer une sauvegarde ou une vérification Google Drive que vous avez lancée, Aunely peut continuer quand vous la quittez ; une notification discrète s'affiche, si vous l'avez acceptée. Si un envoi vers Google Drive est interrompu, la copie chiffrée reste sur le téléphone six jours au plus, pour le reprendre, puis elle est effacée au prochain lancement.

**Achats.** L'abonnement Premium (mensuel ou annuel, avec essai gratuit) et l'offre Premium à vie sont vendus par Google Play, qui encaisse le paiement selon ses propres conditions. Aunely ne voit ni votre carte ni votre moyen de paiement. L'état de votre achat est gardé chiffré sur le téléphone pour que Premium fonctionne hors ligne. Vous gérez ou résiliez l'abonnement dans Google Play → Paiements et abonnements. Si Premium s'arrête, rien n'est supprimé : vos souvenirs restent lisibles et exportables. La sauvegarde automatique ne fait alors plus de nouvelle copie ; les copies déjà déposées restent restaurables.

**Ce que Google Play nous transmet.** Google Play met à la disposition de l'éditeur des informations de **vente** (numéro de commande, date, montant, pays et, dans certains cas, ville ou code postal) et, pour les utilisateurs qui l'ont accepté dans les réglages d'Android, des **rapports de plantage** (modèle de l'appareil, version d'Android, trace technique de l'erreur). Ces informations viennent de Google, jamais de l'application : Aunely n'envoie rien à l'éditeur.

**Donner mon avis.** Si vous utilisez « Donner mon avis », un e-mail est préparé dans votre application de messagerie, à l'adresse aunely.app@gmail.com. Il contient trois questions, les versions d'Aunely et d'Android et le modèle du téléphone. Rien n'est envoyé tant que vous ne l'envoyez pas vous-même ; si vous l'envoyez, l'éditeur reçoit votre adresse e-mail et ce que contient le message.

## 4. Les services Google utilisés

Aunely n'utilise un service Google que si vous utilisez la fonction correspondante. Ces échanges suivent la politique de confidentialité de Google.

- **Google Drive** : pour la sauvegarde. Aunely demande uniquement l'autorisation d'écrire dans son dossier caché (`drive.appdata`) ; elle ne voit pas le reste de votre Drive.
- **Google Photos (sélecteur officiel)** : pour importer des photos. Aunely demande uniquement l'autorisation de recevoir les photos que vous choisissez (`photospicker.mediaitems.readonly`). Pendant le choix, la page de Google s'ouvre dans un onglet intégré et une petite notification s'affiche.
- **Google Play (facturation)** : pour acheter Premium et vérifier votre abonnement.
- **Scanner de QR code des services Google Play (ML Kit)** : pour le jumelage de deux téléphones et pour le déverrouillage par un autre téléphone (par QR code). Le scan est réalisé par un composant des services Google Play : c'est lui qui utilise la caméra ; Aunely ne demande pas l'accès à la caméra et ne reçoit que le contenu du code scanné. L'analyse de l'image se fait sur le téléphone. L'application inclut la bibliothèque de Google qui sert à envoyer ces données techniques. Ce composant appartient à Google, pas à Aunely : selon la documentation de Google, il peut envoyer à Google des informations techniques de diagnostic et de statistiques d'usage : modèle de l'appareil, version d'Android, nom et version de l'application, identifiants d'installation qui n'identifient pas une personne, type d'événement, mesures de performance et codes d'erreur. Ces données sont chiffrées pendant leur envoi et Google indique ne pas les transmettre à des tiers. L'éditeur d'Aunely ne reçoit pas ces données, et la liste publiée par Google ne mentionne pas le contenu des codes scannés. Il peut aussi télécharger son module depuis Google Play la première fois qu'il est utilisé : une connexion Internet est alors nécessaire. Ces envois sont faits par Google, sous sa propre politique. Vous n'êtes concerné que si vous scannez un code, pour jumeler deux téléphones ou pour déverrouiller Aunely avec un autre téléphone.

Lorsque vous utilisez Google Drive ou Google Photos, vous vous connectez à votre compte Google. Aunely n'obtient de Google que l'autorisation décrite ci-dessus, un identifiant de session et, pour Google Drive, à partir de la version 0.7.22, l'adresse du compte que vous utilisez pour la sauvegarde. Cette adresse est gardée chiffrée sur votre téléphone et affichée dans Aunely, pour que la sauvegarde aille toujours dans le même compte. Elle n'est jamais envoyée à l'éditeur, ni écrite dans les journaux, la sauvegarde, le fichier ZIP ou la copie vers l'autre parent. Elle est effacée quand vous désactivez la sauvegarde ou changez de destination. À partir de la version 0.7.23, vous pouvez changer le compte Google de la sauvegarde. Une copie chiffrée complète est alors envoyée dans le nouveau compte ; rien n'est supprimé dans l'ancien. Aunely garde aussi, chiffrée sur votre téléphone, l'adresse de l'ancien compte pour vous dire où sont vos anciennes sauvegardes. « Oublier cette adresse » l'efface, comme la désactivation de la sauvegarde. Si des copies protégées sont restées dans l'ancien compte, une empreinte de son adresse (et non l'adresse elle-même) reste chiffrée sur le téléphone, avec leur liste, jusqu'à la désactivation de la sauvegarde.

**Usage limité des données reçues de Google.** L'utilisation par Aunely des informations reçues des API Google, et leur transfert vers toute autre application, respectent la [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), y compris ses exigences d'usage limité (*Limited Use*), ainsi que la [politique des API Google Photos](https://developers.google.com/photos/support/api-policy). Ces données servent uniquement à la fonction que vous avez demandée. Elles ne sont ni vendues, ni utilisées pour de la publicité ou pour entraîner une intelligence artificielle, et l'éditeur n'y a pas accès.

## 5. Les autorisations demandées, et pourquoi

- **Microphone** : uniquement pour enregistrer une voix quand vous appuyez sur le bouton d'enregistrement.
- **Internet, état du réseau, état du Wi-Fi** : pour la sauvegarde Google Drive, l'import Google Photos, la copie entre les téléphones des deux parents, le paiement et la vérification de Premium.
- **Biométrie** : pour le raccourci empreinte ou visage du verrou.
- **Facturation Google Play** : pour acheter Premium et vérifier votre abonnement.
- **Notifications** : pour le rappel d'anniversaire et pour signaler l'échec de la sauvegarde automatique, après deux échecs de suite, ou, à partir de la version 0.7.22, dès le premier quand l'accès à Google Drive est à rétablir, et, à partir de la version 0.7.23, pour rappeler un changement de compte Google qui n'est pas terminé après 48 heures (messages créés sur le téléphone, sans prénom ni contenu de souvenir ; pour le rappel, l'écran verrouillé affiche « Contenu masqué »). La permission n'est demandée que pour ces deux fonctions, quand vous activez le rappel ou la sauvegarde automatique, ou avec le bouton proposé dans *Sauvegarde et restauration* ; si vous la refusez, la sauvegarde fonctionne quand même. Une notification discrète s'affiche aussi pendant le choix d'une photo dans Google Photos, si vous l'avez acceptée.
- **Service de premier plan** : garde le réseau actif pendant que vous choisissez une photo dans Google Photos, pour revenir automatiquement dans Aunely. Sur Android 10 à 13, il sert aussi à terminer une sauvegarde ou une vérification Google Drive que vous avez lancée (paragraphe 3).
- **Transfert lancé par l'utilisateur** : sur Android 14 et plus, pour terminer une sauvegarde ou une vérification Google Drive que vous avez lancée (paragraphe 3).
- **Exécution en arrière-plan** (maintien en éveil, démarrage du téléphone) : pour programmer le rappel d'anniversaire et la sauvegarde automatique, deux fonctions facultatives, ainsi que la vérification de Premium auprès de Google Play (environ toutes les 12 heures), et les reprogrammer après un redémarrage.

Certaines autorisations sont ajoutées automatiquement par les bibliothèques utilisées : maintien en éveil et démarrage du téléphone (planification des trois tâches de fond ci-dessus), et ancien accès à l'empreinte digitale (lecteur biométrique). Elles servent uniquement aux usages décrits ci-dessus. Aunely n'utilise pas l'identifiant publicitaire.

Aunely ne demande ni vos contacts, ni votre position, ni votre agenda, ni la caméra, ni l'accès à vos fichiers (les dossiers sont choisis avec le sélecteur d'Android).

## 6. Ce qui n'est pas collecté

- Pas de compte, pas d'identifiant publicitaire, pas de publicité.
- L'application n'envoie à l'éditeur aucune statistique d'usage ni aucun pistage, et ne contient aucune bibliothèque d'analyse, de publicité ni de rapport de plantage tiers. **L'éditeur ne reçoit aucune analyse.**
- Aucun serveur Aunely : nous ne recevons ni vos souvenirs, ni vos identifiants, ni votre adresse IP.
- **Deux exceptions, gérées par Google et non par l'éditeur d'Aunely** : (1) le scanner de QR code des services Google Play (ML Kit) peut envoyer des données de diagnostic et d'usage à Google (paragraphe 4) ; (2) Google Play transmet à l'éditeur des informations de vente (numéro de commande, date, montant, pays et parfois ville ou code postal) et, pour les utilisateurs qui l'ont accepté dans Android, des rapports de plantage (modèle d'appareil, version d'Android, trace technique).
- Pas de vente ni de partage de données avec des tiers.
- Pas de traitement de vos photos par une intelligence artificielle.

## 7. Ce qui est visible de votre téléphone sur le Wi-Fi local

Pour que deux téléphones jumelés se retrouvent, Aunely annonce sa présence sur le **réseau Wi-Fi local** (service `_aunely._tcp`) sous un nom tiré au hasard, avec des codes calculés à partir de la clé de famille. Le nom et les codes qu'Aunely annonce changent à chaque nouvelle annonce : ils ne contiennent aucun identifiant fixe et ne permettent pas, à eux seuls, de reconnaître votre téléphone d'une fois sur l'autre. Seul le téléphone de l'autre parent sait les reconnaître (et, pendant 90 jours, un téléphone retiré, pour pouvoir le lui dire). Cette annonce n'a lieu que **lorsque l'application est ouverte** et **qu'un téléphone est jumelé** (ou qu'un jumelage a été retiré dans les 90 derniers jours).

**Restent visibles des autres appareils du même réseau** : l'adresse IP du téléphone, le numéro de port, le type de service `_aunely._tcp` (qui indique qu'Aunely est utilisé), ainsi que l'heure et le volume des échanges. Reste aussi visible le **nom d'hôte attribué par Android** à votre téléphone (du type `Android_XXXX.local`) : il ne vient pas d'Aunely, qui ne le choisit pas, et il peut rester le même d'une fois sur l'autre. Aunely n'envoie en clair aucun identifiant de votre téléphone ni aucun souvenir : les identifiants et les données ne passent que dans le canal chiffré (AES-256-GCM). Avant qu'il soit établi, quelques messages courts non chiffrés circulent (aléas, codes et, au premier jumelage, clés publiques neuves à chaque connexion). Au jumelage, chaque téléphone transmet aussi son nom d'appareil à l'autre, par le canal chiffré.

Si l'autre téléphone a encore une version d'Aunely antérieure à la 0.7.18, la copie attend sa mise à jour. Tant qu'il n'est pas à jour, c'est son ancienne annonce, avec un identifiant fixe, qui reste visible.

## 8. Supprimer mes données

<a id="suppression"></a>

**L'éditeur n'a aucune copie de vos données : il n'y a donc rien à supprimer de son côté.** Vos données sont sur votre téléphone, et dans les sauvegardes et fichiers que vous avez vous-même créés. Vous les supprimez à ces endroits.

**1. Sur ce téléphone.** Ouvrez *Réglages › Zone sensible › Effacer toutes mes données*, puis confirmez. Cela supprime **sur ce téléphone** : les enfants et les souvenirs, les photos et les voix, les clés de chiffrement, les réglages, le code d'accès, l'état Premium en cache et la liste des jumelages, puis relance l'application à neuf. Cela efface aussi les réglages de la sauvegarde automatique et annule ses tâches planifiées. **Désinstaller** l'application supprime aussi les données qu'elle garde sur ce téléphone, clés de chiffrement comprises.

**2. Ce qui n'est PAS supprimé** par l'effacement ni par la désinstallation, et comment le supprimer vous-même :

- **Vos sauvegardes sur Google Drive** : elles se trouvent dans le dossier masqué d'Aunely sur votre Drive. Pour les effacer, désinstallez Aunely depuis les paramètres de Google Drive, ou retirez son accès depuis les paramètres de votre compte Google (applications connectées), puis acceptez la suppression des données masquées de l'application, selon l'intitulé proposé par Google. Les menus peuvent changer ; en cas de doute, écrivez à [aunely.app@gmail.com](mailto:aunely.app@gmail.com).
- **Vos sauvegardes dans un dossier** (carte SD, clé USB, autre service) : supprimez les fichiers de sauvegarde d'Aunely (ils portent l'extension `.aunelybak`) ainsi que les fichiers `aunely-key*.json`, dans le dossier que vous aviez choisi.
- **La copie chez l'autre parent** (les souvenirs partagés, jamais ceux « Moi seul ») : elle est sur son téléphone. « Effacer toutes mes données » n'y touche pas ; il peut l'effacer avec la même fonction, vous ne pouvez pas l'effacer à sa place. Supprimer un souvenir partagé un par un efface en revanche aussi ses photos et sa voix de son téléphone, à la copie suivante (paragraphe 9, avec une exception pour « Moi seul ») : faites-le, et attendez la copie, avant d'effacer votre téléphone.
- **Les fichiers que vous avez exportés ou partagés** (fichier ZIP, PDF, pack sonore), ainsi que les copies reçues par les applications ou les personnes à qui vous les avez envoyés : supprimez-les vous-même là où ils se trouvent.

Après l'effacement, vos sauvegardes restent lisibles avec votre phrase secrète ou votre code de récupération ; elles contiennent aussi vos souvenirs « Moi seul », chiffrés.

**3. Téléphone perdu, volé ou inaccessible.** Vous ne pouvez plus lancer l'effacement depuis ce téléphone. Depuis un autre appareil ou un ordinateur :

- supprimez la sauvegarde Drive d'Aunely dans votre compte Google (voir ci-dessus) ; si vous avez changé de compte, faites-le dans chacun des comptes Google utilisés ;
- retirez l'accès d'Aunely depuis les paramètres de votre compte Google (applications connectées) : Aunely ne pourra plus écrire dans votre Drive ;
- si vous aviez jumelé l'autre parent, il peut retirer le téléphone perdu de ses téléphones jumelés.

Sur le téléphone perdu, les souvenirs restent chiffrés (paragraphe 2) ; le verrou d'Aunely, s'il était activé, protège l'ouverture de l'application.

**4. Une question ?** Écrivez à [aunely.app@gmail.com](mailto:aunely.app@gmail.com).

## 9. Durée de conservation

Vos données restent sur votre téléphone tant que vous ne les effacez pas. Supprimer un souvenir le retire de l'affichage et efface ses photos et sa voix de ce téléphone. Si l'autre parent est jumelé et que le souvenir est partagé, elles sont aussi effacées de son téléphone quand la suppression y arrive, à la copie suivante. **La fiche du souvenir reste** dans la base de l'application, sur les deux téléphones (titre, texte, date, mesures et autres informations saisies), ainsi que dans toute nouvelle archive ZIP (non chiffrée) et dans les sauvegardes. Les archives et sauvegardes faites avant la suppression contiennent encore les photos et la voix.

Un fichier qui sert encore à un autre souvenir ou à la photo d'un enfant est gardé. Si l'autre parent modifie ce souvenir après votre suppression, la version la plus récente l'emporte : le souvenir revient sur les deux téléphones. S'il l'a ouvert en modification au moment où la suppression arrive, les fichiers sont gardés ; s'il abandonne la modification, ils sont effacés à un démarrage suivant de l'application, au moins 24 heures après leur arrivée. Un souvenir « Moi seul » n'est jamais envoyé, et sa suppression non plus : s'il avait été copié avant de passer en « Moi seul », l'autre téléphone garde sa copie, photos et voix comprises.

Seul « Effacer toutes mes données » (ci-dessus) efface tout sur ce téléphone ; il ne supprime ni l'autre téléphone, ni les archives, ni les sauvegardes déjà déposées : supprimez-les vous-même. Les sauvegardes restent là où vous les avez déposées jusqu'à ce que vous les supprimiez ; parmi les copies faites par cette installation depuis que vous avez activé la sauvegarde, la sauvegarde automatique ne garde que les 3 dernières et supprime les autres dans la destination (fichiers d'Aunely uniquement, nom `aunely-AAAAMMJJ-HHMMSS.aunelybak`, complété d'un suffixe après un jumelage ou le retrait d'un appareil ; les anciennes copies sont alors conservées). À partir de la version 0.7.23, trois cas font exception. Si une photo ou une voix ne peut plus être lue sur le téléphone, la dernière copie qui la contenait est protégée : elle est conservée en plus des 3, jusqu'à ce que vous la supprimiez dans l'application. Après un changement de compte Google, les copies restées dans l'ancien compte, comme celles déjà présentes dans le nouveau, ne sont pas supprimées automatiquement, même si vous revenez à l'ancien. Enfin, si des photos ou des voix manquent sur le téléphone lors du passage à cette version, les copies faites avant sont conservées, jusqu'à ce que vous les supprimiez dans l'application ; elles peuvent contenir des souvenirs supprimés depuis. Après un changement de phrase secrète, de code ou de clé, les copies précédentes sont mises à part et conservées (trois au plus parmi celles qui s'ouvrent avec la même clé) ; vous pouvez les supprimer dans l'application une fois qu'une nouvelle sauvegarde a été vérifiée. Les copies déjà présentes à l'activation, ou faites avant la version 0.7.17, ne sont jamais supprimées par l'application. Comme nous ne détenons aucun de vos souvenirs, nous n'avons rien à conserver ni à supprimer de notre côté. Google conserve ce qui relève de votre compte Google et de vos achats selon sa propre politique.

## 10. Vos droits

Vos données étant uniquement chez vous, vous exercez directement vos droits d'accès, de rectification, d'effacement et de portabilité dans l'application : modification et suppression des souvenirs, fichier ZIP en formats ouverts, effacement complet (« Effacer toutes mes données »). Supprimer un seul souvenir ne l'efface pas entièrement : voir le paragraphe 9. Pour toute demande ou réclamation : [aunely.app@gmail.com](mailto:aunely.app@gmail.com). Vous pouvez aussi saisir l'autorité de protection des données de votre pays (en France : la CNIL).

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

*Last updated: December 31, 2026*

## 1. Who we are

Aunely is an Android app for keeping a child's memories (photos, notes, voices, letters, measurements) from birth to age 18.

**Publisher**: Haythem Grioui. **Contact**: [aunely.app@gmail.com](mailto:aunely.app@gmail.com).

Aunely is designed so that **your memories stay yours**: no Aunely account, no Aunely server, no ads, no tracking. We (the publisher) receive none of your memories.

## 2. What the app keeps on your phone, and how it is protected

Everything is stored **on your phone**:

- for each child: first name, date of birth and an optional photo;
- the memories: title, text, date, photos, voice recordings, letters, measurements (height, weight, etc.);
- settings (language, lock, reminders, backups), your Premium purchase status and the list of paired phones.

**Growth measurements and birth information.** If you enter them, the app keeps: the child's height, weight and head circumference on various dates; the child's birth height, birth weight and place of birth; and a choice of "Girl", "Boy" or "Prefer not to say". This choice is only used to show the matching WHO growth reference on the charts and to colour the notebook. This data stays on your device, encrypted. It only leaves it through the features in section 3 that you trigger: encrypted backup (Google Drive or folder), ZIP file and, if you use them, the copy to the other parent and the PDF book. It is never sent to the publisher.

**Protection.**

- The database is encrypted (SQLCipher, AES-256). Every photo and voice is encrypted separately.
- Encryption keys are held in Android's security chip (Keystore). The family key leaves it in two cases only: to the other parent's phone when pairing, and in your backup's key file, encrypted, which only your passphrase or your recovery code can open.
- The app turns off Android's automatic backup (`allowBackup="false"`): your memories do not go into system backups.
- **Three temporary exceptions, unencrypted, in the app's private space.**
  - *The voice.* A voice is **unencrypted** in a temporary file from the start of the recording until you save the memory (it is then encrypted and the unencrypted file is deleted) or discard it; the file is also erased if you delete or redo the recording. If the app stops abruptly, the leftover file is erased at the next start if it is more than **1 hour** old.
  - *The PDF book.* It is built **unencrypted** in the app's cache. The app does not erase it right after use: it is deleted at the next app start once it is more than **1 hour** old (so sometimes several days later), or immediately by "Erase all my data". Android may also empty this cache sooner. A copy you opened or shared then belongs to the app you chose.
  - *The ZIP file, while exporting.* It is first written **unencrypted** to the app's cache, read back to check it is complete, copied to the file you chose, then deleted right away (and at the next app start if the export was interrupted).

**The lock (code, pattern, fingerprint).** You can protect opening the app with a code or pattern specific to Aunely. Only a cryptographic fingerprint of the code is kept, computed with a key that never leaves the Keystore: the code is never sent, synced or backed up. Fingerprint (or secure face recognition, if your phone offers it) is handled by Android: Aunely has no access to it, does not use the camera for this and only receives a yes/no.

## 3. What leaves the phone — only if you decide so

**None of your memories leaves the phone without an action on your part**: setting up the encrypted backup, triggering an export, pairing the other parent, importing from Google Photos or buying Premium. Once the encrypted backup is set up, the automatic backup (Premium) is then on by default and sends encrypted copies without you having to think about it; you turn it off in *Settings › Backup and restore*.

**Two technical exchanges happen without you starting a feature.** Neither contains a memory, a first name or any information about your child, and Aunely sends nothing to the publisher:

- **The Premium check with Google Play.** Aunely asks Google Play for the status of your purchases: each time the app starts, when you come back to the app if the last check is more than 6 hours old, and in the background about every 12 hours when the phone has a network, even if the app is not open. This also applies to people who have not bought Premium. The exchange goes through Google Play's billing library; Aunely only keeps the result (purchase status: product, date, purchase token), encrypted on the phone.
- **The local announcement for pairing.** While the app is open and a phone is paired, Aunely signals its presence on your local Wi-Fi network, visible to devices on the same network. What Aunely announces contains no first name, no memory and no fixed identifier: a random name and a code that changes every time, which only the other parent's phone can recognise. However, the host name assigned by Android (like `Android_XXXX.local`) remains visible on the local network: it does not come from Aunely and may stay the same. Details in section 7.

Here are all the other possible outputs, which only happen on your decision:

| Feature | What is sent | To where | Who can access it |
|---|---|---|---|
| **Encrypted backup to Google Drive** (Premium, optional) | An archive **encrypted** with a key protected by your passphrase (Argon2id + AES-256-GCM) and by your recovery code | Aunely's hidden folder in **your** Google Drive ("app data" permission only) | You alone: without your passphrase or recovery code nobody, Google included, can read it |
| **Encrypted backup to a folder** (Premium, optional) | The same encrypted archive | The folder you choose (SD card, USB drive, or another service offered by Android) | You, and the chosen service (it only sees an encrypted file) |
| **Automatic backup** (Premium, optional) | The same encrypted archive, at most once a day, only if there is something new | The destination already chosen for the encrypted backup (Drive or folder) | As above. It only runs on an unmetered network (Wi-Fi) while charging. It is on by default once the encrypted backup is set up, and can be turned off in *Settings › Backup and restore*. Of the copies it made since you turned it on, the last 3 are kept, as well as the protected copies (from version 0.7.23) and the copies set aside after a passphrase or key change (see section 9) |
| **Copy to the other parent** (Premium, optional) | Shareable memories, end-to-end encrypted | Directly from one phone to the other on the same local network; no intermediate server | The two paired phones |
| **ZIP file exported by hand** (optional) | Your memories **unencrypted**, in open formats | Wherever you choose to save it | Anyone who gets the file: keep it safe |
| **PDF book** (Premium, optional) | The generated book, **unencrypted**, without your "Only me" memories unless you include them | To the app you pick in Android's share sheet, or your PDF viewer | That app and the people you choose |
| **Sound book (ZIP pack)** (Premium, optional) | The voices and a page that plays without internet, **unencrypted**, without your "Only me" memories unless you include them | Wherever you choose to save it | Anyone who gets the file |
| **Google Photos import** (optional) | Nothing from your memories: you pick photos in Google's official picker, Aunely only receives those | From your Google account to your phone | You; Aunely only accesses the photos you select |
| **Premium purchase** (optional) | No data from your memories. Payment happens in Google Play | Google Play | Google processes the payment. Aunely only receives the purchase status (product, date, purchase token), never your payment details |

Memories marked "Only me" are never shared with the other parent during the copy. However, **encrypted backups (on Drive or in a folder) and the ZIP file do contain them**: an encrypted backup is unreadable without your passphrase or recovery code; the ZIP file is not, **including for these memories**. **The PDF book and the sound pack, which are not encrypted, leave them out by default**: the book screen offers the setting "Include my "Only me" memories (N)", off at the start, where N is their number in the chosen period. Check what you share before sending it. **The home screen and the "Backup and restore" screen say where your memories are** (this phone, the other parent, the encrypted backup) with the dates of the last sync and the last backup: the ZIP archive is never counted there as protection, because the application does not know where you keep the file. The other parent never receives "Only me" memories: only the encrypted backup and the ZIP archive keep them besides this phone.

The ZIP file contains the memories of all children, including those marked "Only me", with their photos, voices and measurements, without encryption. It is only protected by the place where you store it.

**If you leave the app.** To finish a Google Drive backup or check that you started, Aunely can keep going after you leave it; a discreet notification is shown if you allowed it. If an upload to Google Drive is interrupted, the encrypted copy stays on the phone for at most six days, so that it can be resumed, then it is deleted the next time the app is opened.

**Purchases.** The Premium subscription (monthly or yearly, with a free trial) and lifetime Premium are sold by Google Play, which processes payment under its own terms. Aunely never sees your card or payment method. Your purchase status is stored encrypted on the phone so Premium works offline. Manage or cancel your subscription in Google Play → Payments & subscriptions. If Premium ends, nothing is deleted: your memories stay readable and exportable. The automatic backup then stops making new copies; the copies already placed remain restorable.

**What Google Play sends us.** Google Play makes available to the publisher **sales** information (order number, date, amount, country and, in some cases, city or postal code) and, for users who accepted it in Android settings, **crash reports** (device model, Android version, technical error trace). This information comes from Google, never from the app: Aunely sends nothing to the publisher.

**Give feedback.** If you use "Give feedback", an email is prepared in your mail app, addressed to aunely.app@gmail.com. It contains three questions, the Aunely and Android versions and the phone model. Nothing is sent until you send it yourself; if you do, the publisher receives your email address and what the message contains.

## 4. The Google services used

Aunely only uses a Google service if you use the matching feature. These exchanges follow Google's privacy policy.

- **Google Drive**: for backup. Aunely only asks for permission to write in its hidden folder (`drive.appdata`); it cannot see the rest of your Drive.
- **Google Photos (official picker)**: to import photos. Aunely only asks for permission to receive the photos you choose (`photospicker.mediaitems.readonly`). While you choose, Google's page opens in an in-app tab and a small notification is shown.
- **Google Play (billing)**: to buy Premium and check your subscription.
- **QR code scanner from Google Play services (ML Kit)**: for pairing two phones and for unlocking with another phone (by QR code). Scanning is done by a Google Play services component, which is what uses the camera; Aunely does not request camera access and only receives the content of the scanned code. Image analysis happens on the phone. The app includes Google's library used to send this technical data. This component belongs to Google, not to Aunely: according to Google's documentation, it may send Google technical diagnostic and usage-analytics information: device model, Android version, app name and version, installation identifiers that do not identify a person, event type, performance metrics and error codes. This data is encrypted in transit and Google states it is not transferred to third parties. Aunely's publisher does not receive this data, and Google's published list does not mention the content of scanned codes. It may also download its module from Google Play the first time it is used, which then needs an Internet connection. These transfers are made by Google, under its own policy. This only applies if you scan a code, to pair two phones or to unlock Aunely with another phone.

When you use Google Drive or Google Photos you sign in to your Google account. Aunely only gets from Google the permission described above, a session identifier and, for Google Drive, from version 0.7.22, the address of the account you use for backup. This address is kept encrypted on your phone and shown in Aunely, so that the backup always goes to the same account. It is never sent to the publisher, nor written to logs, the backup, the ZIP file or the copy to the other parent. It is erased when you turn the backup off or change destination. From version 0.7.23, you can change the Google account used for backup. A full encrypted copy is then sent to the new account; nothing is deleted from the old one. Aunely also keeps the address of the old account, encrypted on your phone, to tell you where your old backups are. “Forget this address” erases it, and so does turning the backup off. If protected copies remain in the old account, a fingerprint of its address (not the address itself) stays encrypted on your phone, with the list of those copies, until you turn the backup off.

**Limited use of data received from Google.** Aunely's use and transfer to any other app of information received from Google APIs will adhere to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements, and to the [Google Photos APIs policy](https://developers.google.com/photos/support/api-policy). This data is only used for the feature you asked for. It is not sold, not used for advertising or to train artificial intelligence, and the publisher has no access to it.

## 5. Permissions requested, and why

- **Microphone**: only to record a voice when you press record.
- **Internet, network state, Wi-Fi state**: for Google Drive backup, Google Photos import, the copy between the two parents' phones, payment and the Premium check.
- **Biometrics**: for the fingerprint or face shortcut of the lock.
- **Google Play billing**: to buy Premium and check your subscription.
- **Notifications**: for the birthday reminder and to report that the automatic backup failed, after two failures in a row or, from version 0.7.22, at the first one when access to Google Drive needs to be restored, and, from version 0.7.23, to remind you of a Google account change that is not finished after 48 hours (messages created on the phone, with no first name and no memory content; for the reminder, the lock screen shows "Content hidden"). The permission is only requested for these two features, when you turn on the reminder or the automatic backup, or with the button offered in *Backup and restore*; if you refuse it, the backup still works. A discreet notification is also shown while you pick a photo in Google Photos, if you accepted it.
- **Foreground service**: keeps the network active while you pick a photo in Google Photos so that you come back to Aunely automatically. On Android 10 to 13, it is also used to finish a Google Drive backup or check that you started (section 3).
- **User-initiated data transfer**: on Android 14 and later, to finish a Google Drive backup or check that you started (section 3).
- **Background execution** (keep-awake, start at phone boot): to schedule the birthday reminder and the automatic backup, both optional, as well as the Premium check with Google Play (about every 12 hours), and reschedule them after a restart.

Some permissions are added automatically by the libraries used: keep-awake and start at phone boot (scheduling of the three background tasks above), and the legacy fingerprint permission (biometric reader). They are only used for the purposes described above. Aunely does not use the advertising ID.

Aunely does not ask for your contacts, location, calendar, camera or access to your files (folders are chosen with Android's picker).

## 6. What is not collected

- No account, no advertising ID, no ads.
- The app sends the publisher no usage statistics and no tracking, and contains no third-party analytics, advertising or crash-reporting library. **The publisher receives no analytics.**
- No Aunely server: we receive neither your memories, nor your identifiers, nor your IP address.
- **Two exceptions, handled by Google and not by Aunely's publisher**: (1) the QR code scanner from Google Play services (ML Kit) may send diagnostic and usage data to Google (section 4); (2) Google Play sends the publisher sales information (order number, date, amount, country and sometimes city or postal code) and, for users who accepted it in Android, crash reports (device model, Android version, technical trace).
- No sale or sharing of data with third parties.
- No AI processing of your photos.

## 7. What can be seen of your phone on the local Wi-Fi

So that two paired phones can find each other, Aunely announces its presence on the **local Wi-Fi network** (service `_aunely._tcp`) under a random name, with codes computed from the family key. The name and codes that Aunely announces change with every new announcement: they contain no fixed identifier and do not, on their own, let anyone recognise your phone from one time to the next. Only the other parent's phone can recognise them (and, for 90 days, a removed phone, so it can be told). This only happens **while the app is open** and **a phone is paired** (or a pairing was removed within the last 90 days).

**Other devices on the same network can still see** the phone's IP address, the port number, the `_aunely._tcp` service type (which shows that Aunely is in use), and the time and volume of exchanges. The **host name that Android assigns** to your phone (like `Android_XXXX.local`) is also visible: it does not come from Aunely, which does not choose it, and it may stay the same from one time to the next. Aunely sends no identifier of your phone and no memory in the clear: identifiers and data only travel in the encrypted channel (AES-256-GCM). Before it is set up, a few short unencrypted messages are sent (random values, codes and, at first pairing, public keys that are new for every connection). When pairing, each phone also sends its device name to the other, over the encrypted channel.

If the other phone still runs a version of Aunely older than 0.7.18, copying waits until it is updated. Until then, its old announcement, with a fixed identifier, remains visible.

## 8. Delete my data

<a id="deletion"></a>

**The publisher has no copy of your data, so there is nothing to delete on its side.** Your data is on your phone, and in the backups and files you created yourself. You delete it in these places.

**1. On this phone.** Open *Settings › Sensitive area › Erase all my data*, then confirm. This deletes **on this phone**: children and memories, photos and voices, encryption keys, settings, the access code, the cached Premium status and the list of pairings, then restarts the app from scratch. It also erases the automatic backup settings and cancels its scheduled tasks. **Uninstalling** the app also deletes the data it keeps on this phone, encryption keys included.

**2. What is NOT deleted** by erasing or by uninstalling, and how to delete it yourself:

- **Your backups on Google Drive**: they are in Aunely's hidden folder on your Drive. To erase them, uninstall Aunely from Google Drive's settings, or remove its access from your Google account settings (connected apps), then accept deleting the app's hidden data, under the label Google offers. Menus may change; if in doubt, write to [aunely.app@gmail.com](mailto:aunely.app@gmail.com).
- **Your backups in a folder** (SD card, USB drive, another service): delete Aunely's backup files (they have the `.aunelybak` extension) and the `aunely-key*.json` files, in the folder you had chosen.
- **The copy the other parent has** (the shared memories, never those marked "Only me"): it is on their phone. "Erase all my data" does not touch it; they can erase it with the same function, you cannot erase it for them. Deleting a shared memory one by one, however, also erases its photos and voice from their phone, at the next copy (section 9, with an exception for "Only me"): do that, and wait for the copy, before erasing your phone.
- **Files you exported or shared** (ZIP file, PDF, sound pack), and the copies received by the apps or people you sent them to: delete them yourself where they are.

After erasing, your backups remain readable with your passphrase or recovery code; they also contain your "Only me" memories, encrypted.

**3. Phone lost, stolen or unreachable.** You can no longer run the erase from that phone. From another device or a computer:

- delete Aunely's Drive backup in your Google account (see above); if you changed accounts, do this in each Google account you used;
- remove Aunely's access from your Google account settings (connected apps): Aunely will no longer be able to write to your Drive;
- if you had paired the other parent, they can remove the lost phone from their paired phones.

On the lost phone, the memories stay encrypted (section 2); Aunely's lock, if it was on, protects opening the app.

**4. A question?** Write to [aunely.app@gmail.com](mailto:aunely.app@gmail.com).

## 9. Retention

Your data stays on your phone until you erase it. Deleting a memory removes it from view and erases its photos and voice from this phone. If the other parent is paired and the memory is shared, they are also erased from their phone when the deletion reaches it, at the next copy. **The memory's record stays** in the app's database on both phones (title, text, date, measurements and other information entered), as well as in every new ZIP archive (unencrypted) and in backups. Archives and backups made before the deletion still contain the photos and voice.

A file still used by another memory or by a child's photo is kept. If the other parent edits this memory after your deletion, the most recent version wins: the memory comes back on both phones. If they have it open for editing when the deletion arrives, the files are kept; if they discard the edit, the files are erased at a later app start, at least 24 hours after they arrived. An "Only me" memory is never sent, and neither is its deletion: if it was copied before you set it to "Only me", the other phone keeps its copy, photos and voice included.

Only "Erase all my data" (above) erases everything on this phone; it does not delete the other phone, nor archives or backups already placed: delete those yourself. Backups stay where you placed them until you delete them; among the copies made by this installation since you turned backup on, the automatic backup keeps only the last 3 and deletes the others in the destination (Aunely files only, named `aunely-YYYYMMDD-HHMMSS.aunelybak`, with an added suffix after pairing or removing a device; the older copies are then kept). From version 0.7.23, there are three exceptions. If a photo or a voice can no longer be read on the phone, the last copy that contained it is protected: it is kept in addition to the 3, until you delete it in the app. After a change of Google account, the copies left in the old account, like those already in the new one, are not deleted automatically, even if you go back to the old account. Finally, if photos or voices are missing from the phone when it moves to this version, the copies made before are kept until you delete them in the app; they may contain memories deleted since. After you change your passphrase, code or key, the previous copies are set aside and kept (at most three of those that open with the same key); you can delete them in the app once a new backup has been checked. Copies that were already there when you turned it on, or made before version 0.7.17, are never deleted by the app. Since we hold none of your memories, we have nothing to keep or delete on our side. Google keeps what relates to your Google account and purchases under its own policy.

## 10. Your rights

Because your data is only with you, you exercise your rights of access, rectification, erasure and portability directly in the app: editing and deleting memories, open-format ZIP file, full erase ("Erase all my data"). Deleting a single memory does not erase it completely: see section 9. For any request or complaint: [aunely.app@gmail.com](mailto:aunely.app@gmail.com). You may also contact your country's data protection authority.

## 11. Children

Aunely is intended for **parents and adults** keeping a child's memories, not for use by children. Information about the child (first name, date of birth, photos, voice, growth measurements, place of birth) is entered by the parent, stays on their devices and **no child data is sent to the publisher**. It only leaves the phone through the features of section 3, which the parent triggers.

## 12. Security — what to know

Aunely uses recognised algorithms (AES-256-GCM, Argon2id, X25519, HKDF) and Android's protections. **No independent security audit has been carried out yet.** If you lose your phone, your passphrase and your recovery code, nobody, including us, can recover your memories: that is the price of encryption we cannot bypass. Make at least one backup and keep your recovery code safe.

## 13. Changes to this policy

If this policy changes, the new version will be published at this address with its date. Important changes (for example a new feature that makes data leave the phone) will also be announced in the app's release notes.

## 14. Contact

Haythem Grioui — [aunely.app@gmail.com](mailto:aunely.app@gmail.com).
