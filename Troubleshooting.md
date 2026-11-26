# Troubleshooting

**"not found on the server (principal …)"**
The username is wrong. For Infomaniak, use the [sync username](Infomaniak) (like `AB12345`), not your email address.

**"login refused"**
The password was rejected. Use an **app password**, which is required if two-factor authentication is on (see your provider's page), and check there is no typo or extra space.

**Nothing is syncing**
Look at the **sync status line** at the bottom of the folder list: "Syncing… 2/3" means it is working, and "Synced … ago" shows when it last finished.

**Mailer stopped trying after a refused login**
This is deliberate: Mailer **never retries a refused login by itself**, to avoid locking your account. Change the settings, then sync manually.

Still stuck? [Open an issue](https://github.com/Lojocats/Mailer-releases/issues) (never include your passwords).

---

## Français

# Dépannage

**« not found on the server (principal …) »**
L’identifiant est incorrect. Pour Infomaniak, utilisez le [nom d’utilisateur de synchronisation](Infomaniak#français) (comme `AB12345`), pas votre adresse e-mail.

**« login refused » (connexion refusée)**
Le mot de passe a été rejeté. Utilisez un **mot de passe d’application**, obligatoire si l’authentification à deux facteurs est active (voir la page de votre fournisseur), et vérifiez qu’il n’y a ni faute de frappe ni espace en trop.

**Rien ne se synchronise**
Regardez la **ligne d’état de synchronisation** en bas de la liste des dossiers : « Synchronisation… 2/3 » signifie que cela fonctionne, et « Synchronisé il y a … » indique la fin de la dernière synchronisation.

**Mailer a arrêté d’essayer après une connexion refusée**
C’est voulu : Mailer **ne retente jamais de lui-même une connexion refusée**, pour ne pas verrouiller votre compte. Modifiez les paramètres, puis synchronisez manuellement.

Toujours bloqué ? [Ouvrez un ticket](https://github.com/Lojocats/Mailer-releases/issues) (sans jamais y indiquer vos mots de passe).
