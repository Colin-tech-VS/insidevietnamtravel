# Suivi — migration Scalingo → Railway

> À lire en premier à chaque reprise, à mettre à jour à chaque passage. Aucun secret ici.

Dernière mise à jour : 30/12/2026

## Railway
- Projet `InsideVietnamTravel` : `6034d58f-9105-4a3f-be07-abf46de969ee`, environnement `production` (`fb990684-eb1d-4a2e-acde-882ea413e007`)
- Service `web` : `1cc9cd1d-fe64-4ad0-b70d-e90986b909fb`, région Europe de l'Ouest, sonde `/healthz`
- URL Railway : https://web-production-87e2aa65.up.railway.app
- Branche suivie : `claude/youthful-thompson-pt8441` (provisoire ; repasser sur `main` après fusion)
- `main` ne se construit pas sur Railway tant que `.python-version` y vaut 3.12.8 (pas d'attestation → refus Railpack)

## DNS (chez LWS, ns21–24.lwsdns.com)
| Type | Nom | Valeur |
|---|---|---|
| CNAME | `www` | `1wqve6qd.up.railway.app` (remplace `insidevietnamtravel.osc-fr1.scalingo.io`) |
| TXT | `_railway-verify.www` | `railway-verify=6edf0c4572cd78c883e08d9095e16ac6bd74cd2c50a3b152d962ae27b98e96d8` |
| ALIAS/ANAME, ou CNAME aplati | `@` | `78lg2671.up.railway.app` |
| TXT | `_railway-verify` | `railway-verify=69c8aa3ea0eeffe730cd1c3b603df00500bb515cbfeaace7f37ee56e3b6c05dd` |

- Au 30/12/2026, l'apex n'a aucun enregistrement A. Un CNAME simple est interdit à la racine.
- Ne pas toucher à MX, SPF, `mail` : ils servent aux emails LWS.
- Ne jamais combiner apex → www et www → apex (boucle déjà vécue).

## Variables
- Posées : SECRET_KEY et ADMIN_PASSWORD (nouveaux, aléatoires), SITE_*, hôtes/ports/comptes SMTP et IMAP, URI GSC, prix.
- À fournir (étaient sur Scalingo) : DATABASE_URL, MISTRAL_API_KEY ou GROQ_API_KEY, SMTP_PASSWORD, CONTACT_SMTP_PASSWORD, STRIPE_SECRET_KEY, GOOGLE_GSC_CLIENT_ID/SECRET ; facultatif : PIXABAY_API_KEY, FACEBOOK_PAGE_ID, FACEBOOK_PAGE_ACCESS_TOKEN, ANALYTICS_EXCLUDED_IPS, SITE_SOCIAL_URLS.
- Sans DATABASE_URL, le site sert le contenu embarqué et stocke en SQLite éphémère : inscrits, leads et stats perdus à chaque redéploiement.
- Reprendre l'ancien SECRET_KEY si possible : il signe les liens de désinscription des newsletters déjà envoyées.

## Code
- Tests : `python -m pytest tests` → 62/62 le 30/12/2026.
- Mentions légales et confidentialité mises à jour (hébergeur Railway).
