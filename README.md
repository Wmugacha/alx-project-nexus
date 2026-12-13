# 🛒 E-Commerce Backend (ALX Project Nexus)

A REST API for an online store, built with Django, Django REST Framework and PostgreSQL. It covers the full buying flow: product catalogue, cart, checkout, payment through Stripe Checkout, and order updates from Stripe webhooks. It is my capstone for the ALX ProDev Backend Engineering program.

**Live API docs:** [shop.wilfredmugacha.com/swagger/](https://shop.wilfredmugacha.com/swagger/) (ReDoc at [/redoc/](https://shop.wilfredmugacha.com/redoc/))

## Highlights

- **JWT authentication** with a custom user model that logs in by email.
- **Catalogue** with categories, products, variants (size, colour, price, stock) and product images, with filtering, search, ordering and pagination.
- **Cart to order checkout** in a single database transaction, with a snapshot of each item's price and of the shipping address.
- **Stripe Checkout Sessions** for payment, and a **signature-verified webhook** that marks the order and payment as paid.
- **Stock and order totals kept in sync by Django signals**, covered by 11 integration tests.
- **Celery worker** with Redis as broker and result backend, for the order confirmation task.
- **Deployed with Docker Compose** on a GCP VPS behind Caddy (automatic HTTPS), with a Supabase PostgreSQL database.

## Architecture

```
                 HTTPS (Caddy, Let's Encrypt)
Client ───────────────▶ shop.wilfredmugacha.com
                               │
                               ▼  127.0.0.1:8002
                    ┌──────────────────────┐        ┌───────────────────┐
                    │ Django + Gunicorn    │───────▶│ Supabase Postgres │
                    │ (web container)      │        └───────────────────┘
                    └──────────┬───────────┘
              task (queue)     │        ▲ webhook (checkout.session.completed)
                    ┌──────────▼───────┐│
                    │ Redis (broker +  ││        ┌────────┐
                    │ task results)    │└────────│ Stripe │
                    └──────────┬───────┘         └────────┘
                    ┌──────────▼───────┐
                    │ Celery worker    │
                    └──────────────────┘
```

The stack is tuned for a small server: one Gunicorn worker with two threads, one Celery process, Redis doing double duty as broker and result store, a 64 MB cap on Redis, and no service ports open to the internet except Caddy's.

## Features

### Users and authentication
- Register with `POST /api/users/register/`, then get an access and refresh token pair from `POST /api/token/` with your email and password.
- Access tokens last 60 minutes and refresh tokens 1 day. Send them as `Authorization: Bearer <token>`.
- `GET /api/users/` returns only the signed-in user's own profile.

### Catalogue
- Categories (with parent categories), products, product variants and product images.
- Anyone can read the catalogue. Only staff users can create, update or delete catalogue items.
- Filters, for example:
  - products: `?category=<slug>&brand=<name>&is_available=true&search=<text>`
  - variants: `?product=<slug>&size=M&color=red&min_price=10&max_price=50&ordering=price`
- Paginated responses: products, variants and orders return 20 per page and accept `?page_size=` up to 100; other lists return 10 per page.

### Cart, checkout and orders
- Adding a variant that is already in the cart increases its quantity instead of adding a duplicate line. The price at the time of adding is stored.
- `POST /api/store/orders/checkout/` with `cart_id` and `shipping_address_id`:
  1. checks the cart and stock,
  2. creates the order, its items and a copy of the shipping address, and a pending payment, all in one transaction,
  3. creates a Stripe Checkout Session and returns its `checkout_url` for the client to redirect to.
- Users only ever see their own carts, orders, payments and addresses.
- Signals keep the data consistent: the order total is recalculated when items change, stock goes down when an item is ordered and back up when it is removed or the order is cancelled (never twice), and the cart is marked checked out once its order exists.

### Payments (Stripe)
- `POST /api/stripe-webhook/` verifies the `Stripe-Signature` header with the webhook secret and rejects anything that fails.
- On `checkout.session.completed` it marks the payment as succeeded and the order as paid, saves the Stripe payment intent ID, and queues the order confirmation task on Celery.
- After paying, Stripe redirects the customer to simple `/payment-success/` or `/payment-cancelled/` pages (set by `FRONTEND_URL`).

### Reviews
- Customers can review products. A review is flagged as a verified purchase when the reviewer has a paid, shipped or delivered order for that product. Reviews can be filtered by product, rating and approval, and searched.

## API endpoints

All store routes are under `/api/store/` and support the usual list, create, retrieve, update and delete actions unless noted.

| Endpoint | Methods | Description |
| --- | --- | --- |
| `/` | GET | Redirects to Swagger UI |
| `/admin/` | GET | Django admin |
| `/api/users/register/` | POST | Create an account |
| `/api/token/` | POST | Log in (email and password), returns access and refresh tokens |
| `/api/token/refresh/` | POST | Get a new access token |
| `/api/users/` | GET | Your own profile (`/api/users/<id>/` to update it) |
| `/api/store/categories/` | GET, POST | Categories (writes are staff only) |
| `/api/store/products/` | GET, POST | Products (writes are staff only) |
| `/api/store/product-variants/` | GET, POST | Variants with price and stock (writes are staff only) |
| `/api/store/product-images/` | GET, POST | Product images (writes are staff only) |
| `/api/store/carts/` | GET, POST | Your carts |
| `/api/store/cart-items/` | GET, POST | Add, update or remove cart items |
| `/api/store/shipping-addresses/` | GET, POST | Your saved addresses |
| `/api/store/orders/` | GET | Your orders, filterable by status and date |
| `/api/store/orders/checkout/` | POST | Turn a cart into an order and start Stripe Checkout |
| `/api/store/order-items/` | GET | Items in your orders |
| `/api/store/order-shipping-addresses/` | GET | Address snapshots stored with your orders |
| `/api/store/payments/` | GET | Your payments |
| `/api/store/reviews/` | GET, POST | Product reviews |
| `/api/stripe-webhook/` | POST | Stripe webhook (signature verified) |
| `/swagger/`, `/redoc/`, `/swagger.json` | GET | API documentation and OpenAPI schema |

## Tech stack

- Python 3.11, Django 4.2, Django REST Framework, Simple JWT, django-filter, drf-yasg
- PostgreSQL (Supabase in production)
- Stripe (Checkout Sessions and webhooks)
- Celery 5 with Redis as the broker and result backend
- Gunicorn, WhiteNoise for static files, Docker Compose, Caddy

## Project structure

```
alx-project-nexus/
├── .github/workflows/keep-supabase-alive.yml   # daily query so the free Supabase database doesn't pause
└── ecommerce-backend/
    ├── ecommerce_project/        # settings, URLs, Celery app
    ├── store/                    # catalogue, cart, orders, payments, reviews
    │   ├── views.py              # viewsets, checkout action, Stripe webhook
    │   ├── signals.py            # order totals, stock and cart status
    │   ├── tasks.py              # Celery order confirmation task
    │   ├── filters.py, permissions.py, pagination.py
    │   ├── tests.py              # signal integration tests
    │   └── management/commands/seed.py   # fake data for development
    ├── users/                    # custom user model (email login), registration
    ├── Dockerfile
    ├── docker-compose.yml        # web, Celery worker, Redis (+ optional Flower)
    └── requirements.txt
```

## Running it locally

You need Docker and a PostgreSQL database. Compose does not start a database: point `DATABASE_URL` at a local Postgres or a free Supabase project.

1. Clone the repo and go into the app folder:

   ```bash
   git clone https://github.com/Wmugacha/alx-project-nexus.git
   cd alx-project-nexus/ecommerce-backend
   ```

2. Create `ecommerce-backend/.env` (next to `manage.py`):

   ```bash
   DEBUG=True
   SECRET_KEY=change-me
   DATABASE_URL=postgres://user:password@host.docker.internal:5432/nexus
   ALLOWED_HOSTS=127.0.0.1,localhost
   CSRF_TRUSTED_ORIGINS=http://localhost:8002
   CORS_ALLOWED_ORIGINS=http://localhost:3000
   FRONTEND_URL=http://localhost:8002
   STRIPE_SECRET_KEY=sk_test_...
   STRIPE_PUBLISHABLE_KEY=pk_test_...
   STRIPE_WEBHOOK_SECRET=whsec_...
   ```

3. Create the Docker network once (the compose file expects it), then start the stack:

   ```bash
   docker network create portfolio-network
   docker compose up -d --build
   ```

4. Create and apply the migrations (migration files are not committed yet, see the roadmap), then add an admin user and sample data:

   ```bash
   docker compose exec web python manage.py makemigrations users store
   docker compose exec web python manage.py migrate
   docker compose exec web python manage.py createsuperuser
   docker compose exec web python manage.py seed
   ```

5. Open http://localhost:8002/swagger/.

To test payments locally, forward Stripe events with the Stripe CLI and put the secret it prints in `STRIPE_WEBHOOK_SECRET`:

```bash
stripe listen --forward-to localhost:8002/api/stripe-webhook/
```

To watch Celery tasks, start Flower with `docker compose --profile monitoring up -d` and open http://localhost:5555. It has no login, so it only listens on localhost.

## Tests

```bash
docker compose exec web python manage.py test
```

The suite has 11 integration tests for the signals: order totals, stock going down and back up (including partial quantity changes and repeated cancellations), cart checkout status, and verified-purchase reviews. The Stripe flow was tested by hand with Stripe test cards and the Stripe CLI.

## Deployment

- **Server:** a GCP VPS running the stack with Docker Compose.
- **HTTPS:** Caddy terminates TLS for `shop.wilfredmugacha.com` with automatic Let's Encrypt certificates and proxies to Gunicorn on `127.0.0.1:8002`. Django trusts Caddy's `X-Forwarded-Proto` header, so it knows requests came in over HTTPS. DNS is on Cloudflare.
- **Database:** Supabase PostgreSQL. A GitHub Actions workflow runs `SELECT 1` every day so the free database is not paused for inactivity.
- **Secrets:** kept in a `.env` file on the server only, never in the repo.
- **Stripe:** the webhook endpoint `https://shop.wilfredmugacha.com/api/stripe-webhook/` is registered in the Stripe Dashboard (test mode).

## Roadmap

- Commit the migration files so a fresh clone can run `migrate` directly.
- Add a GitHub Actions workflow that runs the tests on every push.
- Add API tests for checkout and the webhook, alongside the signal tests.
- Configure an email backend so the order confirmation task sends real emails, and queue it only after the transaction commits.
- Replace `print` calls with structured logging.
- Handle more Stripe events, such as expired sessions and refunds.

## What I learned

- Designing a REST API end to end with Django and DRF, including permissions that scope every query to the signed-in user.
- Integrating Stripe Checkout and treating the webhook, not the redirect, as the source of truth for payment.
- Keeping related data consistent with transactions and signals.
- Running a small production stack on limited hardware: Docker Compose, Gunicorn tuning, Caddy for HTTPS, and a managed Postgres.

## Author

**Wilfred Mugacha**, Backend Developer, ALX ProDev graduate
[GitHub](https://github.com/Wmugacha) · [LinkedIn](https://www.linkedin.com/in/wilfredmugacha) · [Email](mailto:wilfredmugacha@gmail.com)
