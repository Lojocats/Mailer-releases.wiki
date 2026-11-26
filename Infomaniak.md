# Infomaniak

## 1. Mail

1. In Mailer, add an account with your full Infomaniak email address and its password.
2. If Mailer asks for the servers, use the values below. Your login is your **full email address**.

| Service | Server | Port |
| --- | --- | --- |
| IMAP (incoming) | `mail.infomaniak.com` | 993 |
| SMTP (outgoing) | `mail.infomaniak.com` | 587 |

## 2. Calendar and contacts

Infomaniak's calendar and contacts do *not* use your email address to sign in. You need a **sync username** and an **application password** from Infomaniak's sync assistant.

1. Open Infomaniak's sync assistant: [config.infomaniak.com](https://config.infomaniak.com).
2. Choose a device **other than iOS** (for example *Linux*), then choose **Calendar** and **Contacts**.
3. Copy the **sync username**. It is a short code such as `AB12345`, **not your email address**: your email address lets you sign in to mail but has no calendar behind it.
4. Create an **application password** on the same page. It is required if you use two-factor authentication.
5. In Mailer, open **Settings → Accounts**, pick your Infomaniak account, and click **Connect Infomaniak calendar and contacts**.
6. Paste the sync username and the application password, click **Test**, then **Connect**.

Organisation and shared calendars appear automatically. More details in [Infomaniak's FAQ](https://www.infomaniak.com/en/support/faq/2046/sync-thunderbird-contacts-calendars-desktop-app-with-carddavcaldav).

---

## Français

# Infomaniak

## 1. Courrier

1. Dans Mailer, ajoutez un compte avec votre adresse Infomaniak complète et son mot de passe.
2. Si Mailer demande les serveurs, utilisez les valeurs ci-dessous. Votre identifiant est votre **adresse e-mail complète**.

| Service | Serveur | Port |
| --- | --- | --- |
| IMAP (réception) | `mail.infomaniak.com` | 993 |
| SMTP (envoi) | `mail.infomaniak.com` | 587 |

## 2. Calendrier et contacts

Le calendrier et les contacts Infomaniak n’utilisent *pas* votre adresse e-mail pour se connecter. Il vous faut un **nom d’utilisateur de synchronisation** et un **mot de passe d’application**, fournis par l’assistant de synchronisation d’Infomaniak.

1. Ouvrez l’assistant de synchronisation d’Infomaniak : [config.infomaniak.com](https://config.infomaniak.com).
2. Choisissez un appareil **autre qu’iOS** (par exemple *Linux*), puis **Calendrier** et **Contacts**.
3. Copiez le **nom d’utilisateur de synchronisation**. C’est un court code comme `AB12345`, **pas votre adresse e-mail** : l’adresse e-mail permet de se connecter au courrier, mais aucun calendrier n’y est rattaché.
4. Créez un **mot de passe d’application** sur la même page. Il est obligatoire si vous utilisez l’authentification à deux facteurs.
5. Dans Mailer, ouvrez **Paramètres → Comptes**, choisissez votre compte Infomaniak et cliquez sur **Connecter le calendrier et les contacts Infomaniak**.
6. Collez le nom d’utilisateur de synchronisation et le mot de passe d’application, cliquez sur **Tester**, puis sur **Connecter**.

Les calendriers d’organisation et partagés apparaissent automatiquement. Plus de détails dans la [FAQ d’Infomaniak](https://www.infomaniak.com/fr/support/faq/2046/synchroniser-contacts-calendriers-thunderbird-app-desktop-en-carddavcaldav).
