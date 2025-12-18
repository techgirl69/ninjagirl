Django E-commerce Department Store

Quick start (development):

1. Create a virtualenv and install deps:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

2. Copy `.env.sample` to `.env` and set DATABASE settings and `STRIPE_SECRET_KEY`.

3. Run migrations and start server:

```bash
python manage.py migrate
python manage.py runserver
```

4. API endpoints:
- `/api/products/` — list products
- `/api/products/<id>/` — product detail
- `/api/stripe/create-checkout/` — (placeholder) create Stripe Checkout session

Next steps: implement cart, checkout flow, admin UX, tests, CI/CD, and Docker deployment.
