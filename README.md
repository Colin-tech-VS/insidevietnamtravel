# Inside Vietnam Travel

Site de guide voyage Vietnam (Python / Flask) — contenu SEO + liens affiliés.

**Ce n'est pas une agence de voyage.** Site indépendant : guides, itinéraires, blog et recommandations affiliées.

## Démarrage local

```bash
pip install -r requirements.txt
cp .env.example .env   # puis éditez .env
python app.py
```

→ Site : [http://localhost:5002](http://localhost:5002)  
→ Admin : [http://localhost:5002/admin](http://localhost:5002/admin) (mot de passe dans `.env`)

## Déploiement Railway

Le site est hébergé sur Railway (projet `InsideVietnamTravel`, service `web`). Railway
redéploie à chaque push sur la branche suivie. État, DNS et variables : voir [SUIVI.md](SUIVI.md).

| Fichier | Rôle |
|---------|------|
| `Procfile` / `gunicorn.conf.py` | Processus web Gunicorn (écoute `$PORT`) |
| `requirements.txt` | Dépendances Python |
| `.python-version` | Série Python (3.12 — ne pas figer un vieux correctif, Railpack le refuse) |

Les variables se posent dans Railway › service `web` › *Variables* ; liste dans `.env.example`.
**`SECRET_KEY` et `ADMIN_PASSWORD` sont obligatoires** (valeurs par défaut publiques sinon).

**Moteur IA :** Groq ou Mistral, au moins une clé ; choix actif dans l'admin.

**Supabase :** utilisez le pooler (port 6543) ; l'app convertit aussi l'URL directe IPv6.

### Base de données — Supabase (PostgreSQL)

En production, définissez `DATABASE_URL` (URI PostgreSQL Supabase). Sans cette variable, le site utilise des fichiers locaux (dev uniquement).

| Table / store | Contenu |
|---------------|---------|
| `app_kv` | Articles, destinations, settings, affiliés (JSONB) |
| `page_views`, `affiliate_clicks`, `revenue` | Analytics admin |
| `newsletter_subscribers` | Abonnés newsletter |

**Migration initiale** (une fois `DATABASE_URL` dans `.env`) :

```bash
python scripts/migrate_to_supabase.py
```

Schéma SQL de référence : `supabase/schema.sql`

## Admin (`/admin`)

| Section | Fonction |
|---------|----------|
| **Dashboard** | Stats temps réel, revenus, statut + choix du moteur IA |
| **Guides IA** | Génération d'articles via IA (Groq ou Mistral) → publication blog |
| **Destinations** | Guides ville (IA ou manuel) |
| **Newsletter** | Abonnés + envoi email |
| **Affiliation** | IDs Booking, Agoda, GYG… + GA4 |
| **Revenus** | Suivi commissions + estimations par clics |
| **Analytics** | Vues, top pages, graphique 30j |

## Structure

```
app.py                    # Application Flask (WSGI)
Procfile                  # Gunicorn
config.py                 # Config site (SITE_URL)
data/
  store/                  # JSON persisté (articles, destinations, settings)
  affiliates.py           # Liens affiliés
templates/
static/
```

## Pages publiques

| URL | Description |
|-----|-------------|
| `/` | Homepage |
| `/hanoi`, `/ho-chi-minh-city`, `/hoi-an`, `/da-nang` | Guides ville |
| `/itineraries/3-days-vietnam` | Itinéraires |
| `/blog`, `/blog/[slug]` | Blog SEO |
| `/a-propos` | À propos |
| `/sitemap.xml`, `/robots.txt` | SEO |
