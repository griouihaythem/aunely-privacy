# Politique de confidentialité d'Aunely

*Dernière mise à jour : 22 novembre 2026*

Aunely est une application Android pour garder les souvenirs d'un enfant (photos, mots, voix, lettres, mesures) de sa naissance à ses 18 ans. Elle est conçue pour que **vos souvenirs restent à vous** : pas de compte Aunely, pas de serveur Aunely, aucune publicité, aucun pistage.

**Éditeur** : Haythem Grioui. **Contact** : [aunely.app@gmail.com](mailto:aunely.app@gmail.com).

## 1. Ce qu'Aunely enregistre, et où

Tout est enregistré **sur votre téléphone**, chiffré :

- le prénom, la date de naissance et la photo facultative de chaque enfant ;
- les souvenirs : titre, texte, date, photo, enregistrement vocal, lettre, mesures (taille, poids, etc.) ;
- les réglages (langue, verrou, sauvegardes).

La base de données (AES-256, SQLCipher) et chaque photo ou voix sont chiffrées. Les clés de chiffrement sont conservées dans la puce de sécurité d'Android (Keystore) et ne quittent pas le téléphone.

**Nous (l'éditeur) ne recevons aucune de ces données.** Aucun serveur d'Aunely n'existe : nous ne pouvons ni les lire, ni les récupérer, ni les supprimer à votre place.

## 2. Le verrou (code, dessin, empreinte)

Vous pouvez protéger l'ouverture de l'app par un code ou un dessin propres à Aunely. Seule une empreinte cryptographique du code est conservée sur le téléphone, avec une clé qui ne sort pas du Keystore. Le code n'est jamais envoyé, ni synchronisé, ni sauvegardé. L'empreinte digitale (ou la reconnaissance faciale sécurisée, si votre téléphone en propose une), utilisée en raccourci ou comme verrou du téléphone, est gérée par Android : Aunely n'y a pas accès, n'utilise pas la caméra pour cela et ne reçoit qu'un « oui / non ».

## 3. Ce qui peut sortir du téléphone — uniquement si vous le décidez

| Fonction | Ce qui est envoyé | Vers où | Qui y a accès |
|---|---|---|---|
| **Sauvegarde sur Google Drive** (facultative) | Une archive **chiffrée** avec votre mot de passe (Argon2id + AES-GCM) | Le dossier caché d'Aunely dans **votre** Google Drive | Vous seul : Google ne peut pas la lire sans votre mot de passe |
| **Sauvegarde dans un dossier** (facultative) | La même archive chiffrée | Le dossier que vous choisissez (carte SD, clé USB, Nextcloud, OneDrive…) | Vous, et le service que vous avez choisi (il ne voit qu'un fichier chiffré) |
| **Jumelage avec l'autre parent** (facultatif) | Les souvenirs partageables, chiffrés de bout en bout | Directement d'un téléphone à l'autre, sur le même réseau local ; aucun serveur intermédiaire | Les deux téléphones jumelés |
| **Import depuis Google Photos** (facultatif) | Rien de vos souvenirs. Aunely utilise le sélecteur officiel de Google : vous choisissez les photos, Aunely ne reçoit que celles-ci | Depuis votre compte Google vers votre téléphone | Vous ; Aunely n'accède qu'aux photos que vous sélectionnez |
| **Achat Premium** (facultatif) | Aucune donnée de vos souvenirs. Le paiement se fait entièrement dans Google Play | Google Play | Google traite le paiement. Aunely ne reçoit que l'état de l'achat (produit, date, jeton d'achat), jamais vos coordonnées bancaires |
| **Archive manuelle (ZIP)** (facultative) | Vos souvenirs **non chiffrés**, en formats ouverts | Là où vous l'enregistrez | Quiconque obtient ce fichier : gardez-le en lieu sûr |

Les souvenirs marqués « Moi seul » ne sont jamais partagés lors du jumelage.

**Achats.** L'abonnement Premium (mensuel ou annuel, avec essai gratuit) et l'offre Premium à vie sont vendus par Google Play, qui encaisse le paiement selon ses propres conditions et sa politique de confidentialité. Aunely ne voit ni votre carte ni votre moyen de paiement. L'état de votre achat est conservé chiffré sur le téléphone pour que Premium fonctionne hors ligne. Vous gérez ou résiliez l'abonnement dans Google Play → Paiements et abonnements. Si Premium s'arrête, rien n'est supprimé : vos souvenirs restent lisibles et exportables.

Lorsque vous utilisez Google Drive ou Google Photos, vous vous connectez à votre compte Google : Google traite alors ces échanges selon sa propre politique de confidentialité. Aunely n'obtient de Google que l'autorisation d'écrire dans son dossier caché (Drive) ou de recevoir les photos que vous choisissez (Photos), et un identifiant de session.

## 4. Autorisations demandées

- **Microphone** : uniquement pour enregistrer une voix quand vous appuyez sur le bouton d'enregistrement.
- **Internet / état du réseau / Wi-Fi** : pour la sauvegarde Google Drive, l'import Google Photos et le jumelage entre téléphones.
- **Biométrie** : pour le raccourci empreinte ou visage du verrou.
- **Facturation Google Play** : pour acheter Premium et vérifier votre abonnement.

Aunely ne demande ni vos contacts, ni votre position, ni votre agenda.

## 5. Ce qu'Aunely ne fait pas

- Pas de compte, pas d'identifiant publicitaire, pas de publicité.
- Pas de statistiques d'usage, pas de pistage, pas de bibliothèque d'analyse tierce.
- Pas de vente ni de partage de données avec des tiers.
- Pas de traitement de vos photos par une intelligence artificielle.

## 6. Conservation et suppression

Vos données restent sur votre téléphone tant que vous ne les supprimez pas. Vous pouvez à tout moment :

- supprimer un souvenir (menu du souvenir) ;
- **tout effacer** sur le téléphone : onglet *Protection* → *Mes données* → *Effacer toutes mes données* (souvenirs, médias, clés, réglages et code d'accès). Désinstaller l'application efface aussi ces données ;
- supprimer vous-même vos sauvegardes : le dossier caché d'Aunely dans Google Drive (Google Drive → Paramètres → Gérer les applications → Aunely → Supprimer les données masquées) ou le dossier que vous aviez choisi. L'effacement sur le téléphone ne supprime pas les sauvegardes déjà déposées.

Comme nous ne détenons aucune de vos données, nous n'avons rien à supprimer de notre côté. Pour toute question, écrivez à [aunely.app@gmail.com](mailto:aunely.app@gmail.com).

## 7. Données d'enfants

Aunely est destinée aux **parents et aux adultes** qui gardent les souvenirs d'un enfant. Elle n'est pas destinée à être utilisée par des enfants. Les informations sur l'enfant sont saisies par le parent, restent sur ses appareils et ne sont communiquées à personne par Aunely.

## 8. Vos droits

Vos données étant uniquement chez vous, vous exercez directement vos droits d'accès, de rectification, d'effacement et de portabilité dans l'application (modification et suppression des souvenirs, archive ZIP en formats ouverts, effacement complet). Pour toute demande ou réclamation : [aunely.app@gmail.com](mailto:aunely.app@gmail.com). Vous pouvez aussi saisir l'autorité de protection des données de votre pays (en France : la CNIL).

## 9. Sécurité — ce qu'il faut savoir

Aunely utilise des algorithmes reconnus (AES-256-GCM, Argon2id, X25519, HKDF) et les protections d'Android. **Aucun audit de sécurité indépendant n'a encore été réalisé.** Si vous perdez à la fois votre téléphone, votre mot de passe de sauvegarde et votre code de récupération, personne, nous compris, ne pourra retrouver vos souvenirs : c'est le prix d'un chiffrement que nous ne pouvons pas contourner. Faites au moins une sauvegarde et gardez votre code de récupération en lieu sûr.

## 10. Modifications

Si cette politique change, la nouvelle version sera publiée à cette adresse avec sa date.

---

# Aunely privacy policy

*Last updated: November 22, 2026*

Aunely is an Android app for keeping a child's memories (photos, notes, voices, letters, measurements) from birth to age 18. It is designed so that **your memories stay yours**: no Aunely account, no Aunely server, no ads, no tracking.

**Publisher**: Haythem Grioui. **Contact**: [aunely.app@gmail.com](mailto:aunely.app@gmail.com).

## 1. What Aunely stores, and where

Everything is stored **on your phone**, encrypted: each child's first name, date of birth and optional photo; the memories (title, text, date, photo, voice recording, letter, measurements); and settings (language, lock, backups). The database (AES-256, SQLCipher) and every photo or voice are encrypted. Encryption keys are held in Android's security chip (Keystore) and never leave the phone.

**We (the publisher) receive none of this data.** No Aunely server exists: we can neither read it, recover it, nor delete it for you.

## 2. The lock (code, pattern, fingerprint)

You can protect opening the app with a code or pattern specific to Aunely. Only a cryptographic fingerprint of the code is kept on the phone, using a key that never leaves the Keystore. The code is never sent, synced or backed up. Fingerprint (or secure face recognition, if your phone offers it), used as a shortcut or as the phone lock, is handled by Android: Aunely has no access to it, does not use the camera for this and only receives a yes/no.

## 3. What can leave the phone — only if you decide so

- **Google Drive backup (optional)**: an archive **encrypted** with your password (Argon2id + AES-GCM), placed in Aunely's hidden folder in **your** Google Drive. Google cannot read it without your password.
- **Folder backup (optional)**: the same encrypted archive, in the folder you choose (SD card, USB drive, Nextcloud, OneDrive…).
- **Pairing with the other parent (optional)**: shareable memories, end-to-end encrypted, directly from one phone to the other on the same local network; no intermediate server.
- **Google Photos import (optional)**: nothing from your memories is sent. Aunely uses Google's official picker: you choose the photos and Aunely only receives those.
- **Premium purchase (optional)**: nothing from your memories is sent. Payment happens entirely in Google Play; Aunely only receives the purchase status (product, date, purchase token), never your payment details.
- **Manual archive (ZIP) (optional)**: your memories **unencrypted**, in open formats, wherever you save it. Keep it safe.

Memories marked "Only me" are never shared during pairing. When you use Google Drive or Google Photos you sign in to your Google account, and Google handles those exchanges under its own privacy policy.

**Purchases.** The Premium subscription (monthly or yearly, with a free trial) and lifetime Premium are sold by Google Play, which processes payment under its own terms and privacy policy. Aunely never sees your card or payment method. Your purchase status is stored encrypted on the phone so Premium works offline. Manage or cancel your subscription in Google Play → Payments & subscriptions. If Premium ends, nothing is deleted: your memories stay readable and exportable.

## 4. Permissions

**Microphone** (only to record a voice when you press record); **Internet / network and Wi-Fi state** (Google Drive backup, Google Photos import, pairing); **Biometrics** (fingerprint/face lock shortcut); **Google Play billing** (to buy Premium and check your subscription). Aunely does not ask for contacts, location or calendar.

## 5. What Aunely does not do

No account, no advertising ID, no ads, no usage statistics, no third-party analytics, no sale or sharing of data with third parties, no AI processing of your photos.

## 6. Retention and deletion

Your data stays on your phone until you delete it. You can delete a memory; **erase everything** on the phone (*Protection* tab → *My data* → *Erase all my data*: memories, media, keys, settings and access code); or uninstall the app. Backups already placed on Google Drive or in a folder are not removed by this: delete them yourself (Google Drive → Settings → Manage apps → Aunely → Delete hidden app data, or the folder you chose). Since we hold none of your data, we have nothing to delete on our side. Questions: [aunely.app@gmail.com](mailto:aunely.app@gmail.com).

## 7. Children's data

Aunely is intended for **parents and adults** keeping a child's memories, not for use by children. Information about the child is entered by the parent, stays on their devices and is not disclosed to anyone by Aunely.

## 8. Your rights

Because your data is only with you, you exercise your rights of access, rectification, erasure and portability directly in the app (editing and deleting memories, open-format ZIP archive, full erase). For any request or complaint: [aunely.app@gmail.com](mailto:aunely.app@gmail.com). You may also contact your country's data protection authority.

## 9. Security — what to know

Aunely uses recognised algorithms (AES-256-GCM, Argon2id, X25519, HKDF) and Android's protections. **No independent security audit has been carried out yet.** If you lose your phone, your backup password and your recovery code, nobody, including us, can recover your memories: that is the price of encryption we cannot bypass. Make at least one backup and keep your recovery code safe.

## 10. Changes

If this policy changes, the new version will be published at this address with its date.
