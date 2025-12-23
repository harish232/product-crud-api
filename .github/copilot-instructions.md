# Copilot instructions (concise)

Small Django REST API (Django 5.x) with one app: `app`.

- Big picture: single project `API/` exposing CRUD for `Product` via `ProductCrud` in `app/views.py` using `ProductModelSerializer` in `app/serializers.py`.

- Key files to inspect:
  - [API/settings.py](API/settings.py) — SQLite DB at `BASE_DIR / 'db.sqlite3'`, `DEBUG=True`.
  - [API/urls.py](API/urls.py) — `ProductCrud` mounted at `ProductCrud/<id>/`.
  - [app/views.py](app/views.py) — `ProductCrud(APIView)` (GET/POST/PUT/PATCH/DELETE).
  - [app/models.py](app/models.py) — `ProductCategory` and `Product` (fields prefixed with `product_`).
  - [app/serializers.py](app/serializers.py) — `ProductModelSerializer` uses `fields='__all__'`.

- Project-specific conventions:
  - Field naming: model fields use `product_*` prefixes (follow this when adding fields/serializers).
  - PKs: `ProductCategory.product_category_id` is an explicit `primary_key`; `Product.product_id` is a plain `IntegerField`. Code currently uses `id` (the Django auto PK) in lookups — confirm intent before refactoring.
  - Imports: code uses wildcard imports (e.g. `from app.models import *`). Prefer explicit imports when adding code but be consistent near existing files.

- Known issues & exact fixes:
  - Incorrect import in `app/views.py`: it currently has

    from rest_framework.decorators import APIView

    Replace with the correct import:

    from rest_framework.views import APIView

  - Endpoint behavior: `GET /ProductCrud/<id>/` currently returns all `Product` objects (ignores `id`). `PUT`/`PATCH`/`DELETE` assume `Product.objects.get(id=id)`.

- Dev workflows (Windows):
  - Create & activate venv:
    ```powershell
    python -m venv venv
    .\\venv\\Scripts\\Activate.ps1
    ```
  - Install deps:
    ```powershell
    pip install django==5.2.5 djangorestframework
    ```
  - Migrate & run:
    ```powershell
    python manage.py makemigrations
    python manage.py migrate
    python manage.py runserver
    ```

- Safety notes & PR checklist:
  - `API/settings.py` contains a hard-coded `SECRET_KEY` and `DEBUG=True`. Do not ship these to production.
  - If you change models: run `makemigrations` and include migration files.
  - If you change URLs/views: update [API/urls.py](API/urls.py) and confirm route consumers.
  - Run `python manage.py test` and a local `runserver` smoke test before PR.

If you want, I can also apply the `APIView` import fix in `app/views.py` and run the test suite — tell me which to do next.
