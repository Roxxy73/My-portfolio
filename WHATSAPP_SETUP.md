# Automatic WhatsApp contact notifications

The contact form uses a Cloudflare Worker to send a WhatsApp template notification. The portfolio can stay on GitHub Pages; the WhatsApp access token is kept in Cloudflare and is never sent to the browser.

## 1. Set up WhatsApp Cloud API

In Meta for Developers, create an app with the WhatsApp product and connect a WhatsApp Business phone number. In WhatsApp Manager, create and wait for approval of a utility template named `new_portfolio_message` with this body:

> New portfolio message from {{1}} ({{2}}). Subject: {{3}}. Message: {{4}}

Use four text parameters, in this order: sender name, sender email, subject, and message. Configure the recipient number to receive WhatsApp messages from the business and satisfy Meta's opt-in requirements. Business-initiated notifications need an approved template; a normal free-form message cannot be sent outside WhatsApp's customer-service window.

From the Meta app's WhatsApp API setup, note the permanent access token, phone number ID, and supported Graph API version. Do not put the token in this repository or in `index.html`.

## 2. Deploy the Worker

Install Wrangler and authenticate with the Cloudflare account that will host the Worker. From the project directory, set the values in `wrangler.jsonc`:

- `ALLOWED_ORIGIN`: the exact HTTPS origin serving the site, with no trailing slash (for example, `https://yourname.github.io`).
- `GRAPH_API_VERSION`: a currently supported version from Meta, in the form `vNN.0`.
- `WHATSAPP_PHONE_NUMBER_ID`: the ID for the business sender phone number.
- `WHATSAPP_RECIPIENT`: the destination number in international format using digits only, including country code.
- `WHATSAPP_TEMPLATE_NAME` and `WHATSAPP_TEMPLATE_LANGUAGE`: the approved template name and language code.

Set the access token as a Cloudflare Worker secret, not as a plain variable:

```sh
npx wrangler secret put WHATSAPP_ACCESS_TOKEN
npx wrangler deploy
```

Wrangler prints the deployed Worker URL. In Cloudflare, configure a rate-limit rule for the Worker endpoint to reduce automated submissions.

## 3. Connect the contact form

Set the form's `data-endpoint` in `index.html` to the deployed Worker URL, for example:

```html
<form class="contact-form" id="contact-form" data-endpoint="https://portfolio-whatsapp-notifications.YOUR-SUBDOMAIN.workers.dev">
```

The Worker accepts requests only from the exact `ALLOWED_ORIGIN`. Deploy the updated site after setting the endpoint. If Meta or Cloudflare is not configured, the form reports an error rather than claiming the message was sent.

## Django project backend

Project uploads are managed through Django Admin. The public portfolio reads them from Django's `/api/projects/` endpoint. The backend source is in `django_backend/`.

### Run locally

From `hi/django_backend`, create a virtual environment, install the requirements, migrate the database, and create your admin login:

```sh
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
export DJANGO_DEBUG=true
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Open `http://127.0.0.1:8000/admin/` and sign in. Add projects with a title, description, comma-separated technologies, optional HTTPS link, and preview image. Django checks the image and limits uploads to 5 MB. Existing portfolio cards remain in the HTML; new admin entries appear alongside them.

### Connect and deploy

For local development, set the `#projects` section's `data-projects-endpoint` in `index.html` to `http://127.0.0.1:8000`. Before publishing, set it to the public HTTPS origin of your Django service, with no trailing slash. Set `CORS_ALLOWED_ORIGINS` on Django to the exact origin of your GitHub Pages site (for example `https://roxxy73.github.io`). Set `DJANGO_ALLOWED_HOSTS` to your Django hostname, `CSRF_TRUSTED_ORIGINS` to its HTTPS origin, `DJANGO_SECRET_KEY` to a private random value, and `DJANGO_DEBUG=false`. The `.env.example` file lists these settings.

Deploy the service on a Python host that supports Django and persistent uploaded media. Configure `DJANGO_MEDIA_ROOT` to persistent storage so project images survive redeploys. Set `DATABASE_URL` to a PostgreSQL connection string for a hosted database; without it, the app uses a local SQLite database. Run `python manage.py migrate` and `python manage.py createsuperuser` on the host, then start it with `gunicorn portfolio_backend.wsgi:application --bind 0.0.0.0:$PORT`. The host must serve media files from `DJANGO_MEDIA_ROOT`. If you choose object storage or a separate media host, configure Django's storage backend and media URL for that service. Django's deployment guidance distinguishes production static/media serving from the development server. [Django deployment docs](https://docs.djangoproject.com/en/5.2/howto/deployment/)

Keep the admin URL private to you by using a strong password and HTTPS. Anyone can read project names, descriptions, links, technologies, and images published by the API.
