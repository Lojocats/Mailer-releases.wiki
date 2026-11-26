# User guide

A short tour of what Mailer can do.

## Add your accounts

Click Add account in the sidebar, then enter your email address. Mailer works with any mailbox that supports IMAP and SMTP: Infomaniak, iCloud, Fastmail, your own provider and more.

With a password or an app password: enter it when asked. Many providers (Gmail, iCloud, Fastmail) require an app password instead of your usual one. The account pages of this wiki ([Infomaniak](Infomaniak), [Google / Gmail](Google-and-Gmail), [iCloud](iCloud), [Fastmail](Fastmail)) show where to create it.

For Gmail, “Sign in with Google” is simpler: no password to copy, and it also syncs your Google calendar and contacts. Google may warn that Mailer is not verified yet; that is expected.

Passwords and sign-in tokens are kept only in your system’s keychain. In Settings, under Accounts, you can sign in again, set up an account’s contacts and calendars, or remove it.

## The three panes and All inboxes

Mailer shows three panes: your accounts and folders on the left, the message list in the middle and the message you are reading on the right. You can move the reading pane below the list in Settings, under Appearance.

All inboxes shows the inbox of every account in a single list. Choose a folder of one account to see only that account.

The sidebar also has views such as Starred, Snoozed, Scheduled and Failed.

## Focused and Other

With the Focused and Other tabs, the inbox separates mail from people (Focused) from newsletters and automated notifications (Other). Nothing is deleted: open Other whenever you like.

Turn the tabs on or off in Settings, under Mail.

## Conversations

Use the “Show as conversations” button in the message list bar to group replies into one line per conversation. Opening a conversation marks all its emails as read.

With conversations on, archive, delete, move, snooze, mark as read and categories apply to the whole conversation: from the toolbar, the keyboard and the command palette.

Star and follow-up flags stay on each email, and your replies in Sent are never moved.

## Searching your mail

Press `/` or click the search box, then type words to find messages. Accents and capitals do not matter.

Narrow the search with operators: `from:alice, to:bob, subject:invoice, is:unread (is:read, is:starred, is:flagged), has:attachment`.

Filter by date with `after:2026-01-31` and `before:2026-02-15` (year-month-day), or with `newer_than:7d` and `older_than:7d` for the last or earlier days.

Put a - before a word or an operator to leave it out (`-newsletter, -from:bob`), and use quotes for an exact phrase ("quarterly report"). You can combine them all.

## Command palette and keyboard shortcuts

Press `Ctrl+K` (`⌘K` on Mac) to open the command palette. Type what you want to do (write a message, go to a folder, open a setting, snooze…) and press `Enter`.

Press `?` to see every keyboard shortcut.

Choose the Outlook or Gmail preset, or set your own keys, in Settings, under Keyboard shortcuts.

## Snooze, follow-up and send later

Snooze hides a message until the time you choose (later today, tomorrow, this weekend, next week or a date of your own). It comes back to the inbox then. Snoozed messages are in the Snoozed view.

Flag for follow-up gives a message a due date (today, tomorrow, this week, next week or a custom date). Flagged messages show up in the Flagged / Due view. Mark the flag complete or clear it when you are done.

In the composer, Send later schedules a message for a time you choose. It waits in the Scheduled view until it goes out.

Undo send keeps a message for a few seconds after you click Send, so you can still cancel. Set the delay in Settings, under Compose.

## Rules and quick steps

Rules sort, flag or move new mail for you. Create them in Settings, under Rules and quick steps.

A quick step runs several actions in one click, from the toolbar, the command palette or a shortcut of your choice.

## Categories

Colour categories label your mail, as in Outlook. Use Categorise on a message (or its keyboard shortcut) to apply one.

Create, rename and recolour your categories in Settings, under Categories.

## Calendar and contacts

Open the calendar and your contacts (People) from the buttons in the sidebar, or from the command palette.

With a Google account, signing in with Google syncs your calendar and contacts: turn them on in the account’s page in Settings, under Accounts.

With other providers, Mailer syncs calendars over CalDAV and contacts over CardDAV. On the account’s page, fill in the Calendars and Contacts blocks (the address can often be left empty: Mailer looks for it) and click Save, then Sync now.

Calendar reminders appear even when the calendar is closed. Set them in Settings, under Notifications.

On Android, reminders arrive even when Mailer is closed, for the next 90 days from the last time you opened it. Allow On-time reminders in Settings, under Notifications, or Android may show them up to an hour late.

## Signatures and templates

Create one or more signatures in Settings, under Compose.

In the composer, save a message as a template and insert it later in a new message. Manage your templates in the same page.

Choose the font and the format (rich text or plain text) of new messages there too.

## Notifications and the tray

In Settings, under Notifications, choose what notifies you (all new mail, important mail only or nothing), set quiet hours, pause notifications for a while and turn the unread badge on the taskbar icon on or off.

With Close to tray, closing the window keeps Mailer running in the notification area, so mail keeps arriving and notifying you.

The tray icon has a menu to open Mailer, write a new message or sync now.

## Backup and transfer

Settings, under Advanced, lets you export your accounts (with their passwords) and, if you choose, your settings and rules to a single file protected by a passphrase. Import it on another computer to be ready in a minute.

It can also carry your templates, categories and quick steps, and your contacts saved only in Mailer if you tick them. Choose what to bring in when you import it.

The file never holds your messages or events, nor contacts synced from your provider: they download again after the import.

## S/MIME: signed and encrypted mail

S/MIME lets people sign mail (to prove who sent it) or encrypt it with a certificate. A signed message shows a badge in the reader, such as “Signed and verified” or “Signature invalid”.

To read encrypted mail, import your certificate (a .p12 or .pfx file) in Settings, under Accounts, in S/MIME certificates. Its private key stays in your system’s keychain, never in the mail database or in a backup.

When writing, use Sign to sign the message and Encrypt to encrypt it. Encryption needs each recipient’s certificate, which Mailer collects from signed mail they sent you, or that you import on their page in People.

## Updates

Mailer updates itself: it checks when it starts and every few hours, downloads the new version and offers to restart to install it. On Android, it opens the system installer. Settings, under About, shows your version, lets you check now and lists what changed.

Choose the update channel there too: Stable gets tested versions, Beta gets new versions earlier but may have more bugs. Going back to Stable never installs an older version: you get the next stable one when it is newer than yours.

---

## Français

# Guide d’utilisation

Un tour rapide de ce que Mailer sait faire.

## Ajouter vos comptes

Cliquez sur Ajouter un compte dans le volet de gauche, puis saisissez votre adresse de messagerie. Mailer fonctionne avec toute boîte aux lettres compatible IMAP et SMTP : Infomaniak, iCloud, Fastmail, votre propre fournisseur, etc.

Avec un mot de passe ou un mot de passe d’application : saisissez-le quand il vous est demandé. Beaucoup de fournisseurs (Gmail, iCloud, Fastmail) exigent un mot de passe d’application à la place du mot de passe habituel. Les pages des comptes de ce wiki ([Infomaniak](Infomaniak#français), [Google / Gmail](Google-and-Gmail#français), [iCloud](iCloud#français), [Fastmail](Fastmail#français)) indiquent où le créer.

Pour Gmail, « Se connecter avec Google » est plus simple : aucun mot de passe à copier, et votre agenda et vos contacts Google sont aussi synchronisés. Google peut afficher un avertissement indiquant que Mailer n’est pas encore validé : c’est normal.

Les mots de passe et les jetons de connexion sont conservés uniquement dans le trousseau de votre système. Dans les paramètres, sous Comptes, vous pouvez vous reconnecter, configurer les contacts et les calendriers d’un compte, ou le supprimer.

## Les trois volets et Toutes les boîtes de réception

Mailer affiche trois volets : vos comptes et vos dossiers à gauche, la liste des messages au milieu et le message que vous lisez à droite. Vous pouvez placer le volet de lecture sous la liste dans les paramètres, sous Apparence.

Toutes les boîtes de réception affiche la boîte de réception de chaque compte dans une seule liste. Choisissez un dossier d’un compte pour ne voir que ce compte.

Le volet de gauche propose aussi des affichages comme Avec étoile, Reportés, Envois différés et Échecs d’envoi.

## Prioritaire et Autres

Avec les onglets Prioritaire et Autres, la boîte de réception sépare le courrier de vos contacts (Prioritaire) des lettres d’information et des notifications automatiques (Autres). Rien n’est supprimé : ouvrez Autres quand vous voulez.

Activez ou désactivez les onglets dans les paramètres, sous Courrier.

## Conversations

Utilisez le bouton « Afficher par conversation » de la barre de la liste des messages pour regrouper les réponses sur une seule ligne par conversation. Ouvrir une conversation marque tous ses messages comme lus.

Avec l’affichage par conversation, archiver, supprimer, déplacer, reporter, marquer comme lu et catégoriser s’appliquent à toute la conversation : depuis la barre d’outils, le clavier et la palette de commandes.

Les étoiles et les indicateurs de suivi restent propres à chaque message, et vos réponses dans Éléments envoyés ne sont jamais déplacées.

## Rechercher dans votre courrier

Appuyez sur `/` ou cliquez dans la zone de recherche, puis saisissez des mots pour trouver des messages. Les accents et les majuscules n’ont pas d’importance.

Affinez la recherche avec des opérateurs : `from:alice, to:bob, subject:invoice, is:unread (is:read, is:starred, is:flagged), has:attachment`.

Filtrez par date avec `after:2026-01-31` et `before:2026-02-15` (année-mois-jour), ou avec `newer_than:7d` et `older_than:7d` pour les derniers jours ou les jours plus anciens.

Placez un - devant un mot ou un opérateur pour l’exclure (`-newsletter, -from:bob`), et utilisez des guillemets pour une expression exacte ("rapport trimestriel"). Vous pouvez tout combiner.

## Palette de commandes et raccourcis clavier

Appuyez sur `Ctrl+K` (`⌘K` sur Mac) pour ouvrir la palette de commandes. Saisissez ce que vous voulez faire (écrire un message, aller à un dossier, ouvrir un paramètre, reporter…) et appuyez sur `Entrée`.

Appuyez sur `?` pour afficher tous les raccourcis clavier.

Choisissez le jeu de raccourcis Outlook ou Gmail, ou définissez vos propres touches, dans les paramètres, sous Raccourcis clavier.

## Reporter, assurer le suivi et différer l’envoi

Reporter masque un message jusqu’à l’heure de votre choix (plus tard aujourd’hui, demain, ce week-end, la semaine prochaine ou une date personnalisée). Il revient alors dans la boîte de réception. Les messages reportés se trouvent dans l’affichage Reportés.

Marquer pour suivi donne une échéance à un message (aujourd’hui, demain, cette semaine, la semaine prochaine ou une date personnalisée). Les messages marqués apparaissent dans l’affichage Suivis / Échéances. Marquez l’indicateur comme terminé ou effacez-le quand vous avez fini.

Dans la fenêtre de rédaction, Envoi différé planifie un message à l’heure de votre choix. Il attend dans l’affichage Envois différés jusqu’à son envoi.

Annuler l’envoi garde un message quelques secondes après un clic sur Envoyer, pour que vous puissiez encore l’annuler. Réglez le délai dans les paramètres, sous Rédaction.

## Règles et actions rapides

Les règles trient, marquent ou déplacent le nouveau courrier à votre place. Créez-les dans les paramètres, sous Règles et actions rapides.

Une action rapide exécute plusieurs actions en un clic, depuis la barre d’outils, la palette de commandes ou un raccourci de votre choix.

## Catégories

Les catégories de couleur étiquettent votre courrier, comme dans Outlook. Utilisez Catégoriser sur un message (ou son raccourci clavier) pour en appliquer une.

Créez, renommez et recolorez vos catégories dans les paramètres, sous Catégories.

## Calendrier et contacts

Ouvrez le calendrier et vos contacts (Personnes) depuis les boutons du volet de gauche, ou depuis la palette de commandes.

Avec un compte Google, la connexion avec Google synchronise votre agenda et vos contacts : activez-les sur la page du compte, dans les paramètres, sous Comptes.

Avec les autres fournisseurs, Mailer synchronise les calendriers en CalDAV et les contacts en CardDAV. Sur la page du compte, remplissez les blocs Calendriers et Contacts (l’adresse peut souvent rester vide : Mailer la recherche) puis cliquez sur Enregistrer, puis sur Synchroniser maintenant.

Les rappels d’événements s’affichent même quand le calendrier est fermé. Réglez-les dans les paramètres, sous Notifications.

Sur Android, les rappels arrivent même quand Mailer est fermé, pour les 90 jours qui suivent sa dernière ouverture. Autorisez les Rappels à l’heure dans les paramètres, sous Notifications, sinon Android peut les afficher jusqu’à une heure en retard.

## Signatures et modèles

Créez une ou plusieurs signatures dans les paramètres, sous Rédaction.

Dans la fenêtre de rédaction, enregistrez un message comme modèle et insérez-le plus tard dans un nouveau message. Gérez vos modèles sur la même page.

Vous y choisissez aussi la police et le format (texte enrichi ou texte brut) des nouveaux messages.

## Notifications et zone de notification

Dans les paramètres, sous Notifications, choisissez ce qui vous notifie (tout le nouveau courrier, le courrier important uniquement ou rien), réglez des heures calmes, suspendez les notifications un moment et activez ou désactivez la pastille de non-lus sur l’icône de la barre des tâches.

Avec Fermer dans la zone de notification, fermer la fenêtre laisse Mailer actif en arrière-plan : le courrier continue d’arriver et de vous notifier.

L’icône de la zone de notification a un menu pour ouvrir Mailer, écrire un nouveau message ou synchroniser maintenant.

## Sauvegarde et transfert

Dans les paramètres, sous Avancé, vous pouvez exporter vos comptes (avec leurs mots de passe) et, si vous le souhaitez, vos paramètres et vos règles dans un seul fichier protégé par une phrase secrète. Importez-le sur un autre ordinateur pour être prêt en une minute.

Il peut aussi contenir vos modèles, vos catégories et vos actions rapides, ainsi que les contacts enregistrés uniquement dans Mailer si vous les cochez. Choisissez ce que vous reprenez au moment de l’importation.

Le fichier ne contient jamais vos messages ni vos événements, ni les contacts synchronisés avec votre fournisseur : ils sont téléchargés de nouveau après l’importation.

## S/MIME : courrier signé et chiffré

S/MIME permet de signer un message (pour prouver son expéditeur) ou de le chiffrer avec un certificat. Un message signé affiche un badge dans le volet de lecture, par exemple « Signé et vérifié » ou « Signature non valide ».

Pour lire du courrier chiffré, importez votre certificat (un fichier .p12 ou .pfx) dans les paramètres, sous Comptes, dans Certificats S/MIME. Sa clé privée reste dans le trousseau de votre système, jamais dans la base de données du courrier ni dans une sauvegarde.

Lors de la rédaction, utilisez Signer pour signer le message et Chiffrer pour le chiffrer. Le chiffrement nécessite le certificat de chaque destinataire, que Mailer récupère dans le courrier signé qu’il vous a envoyé, ou que vous importez sur leur fiche dans Personnes.

## Mises à jour

Mailer se met à jour tout seul : il vérifie au démarrage et toutes les quelques heures, télécharge la nouvelle version et propose de redémarrer pour l’installer. Sur Android, il ouvre l’installateur du système. Dans les paramètres, sous À propos, vous voyez votre version, vous pouvez vérifier tout de suite et lire les nouveautés.

Choisissez-y aussi le canal de mise à jour : Stable reçoit les versions testées, Bêta reçoit les nouvelles versions plus tôt mais peut contenir plus de bugs. Revenir à Stable n’installe jamais une version plus ancienne : vous recevez la prochaine version stable dès qu’elle est plus récente que la vôtre.
