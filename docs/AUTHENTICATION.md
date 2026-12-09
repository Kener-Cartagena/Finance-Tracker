# Authentication

## Users

- A custom user model (`apps.users.User`) uses **email as the login**. There is no username.
- Profile fields: `first_name`, `last_name`, `currency` (display preference) and `exchange_rate` (lempiras per dollar, default `26`).
- Passwords go through Django's validators (similarity, minimum length 8, common passwords, numeric only).
- Superusers for `/admin/` are created with `python manage.py createsuperuser`, which prompts for email and password.

## JWT

The API uses [djangorestframework-simplejwt](https://django-rest-framework-simplejwt.readthedocs.io/) with `Authorization: Bearer <token>`.

| Setting | Value |
|---|---|
| Access token lifetime | `ACCESS_TOKEN_LIFETIME_MINUTES` (default 60) |
| Refresh token lifetime | `REFRESH_TOKEN_LIFETIME_DAYS` (default 7) |
| `ROTATE_REFRESH_TOKENS` | `True`: each refresh returns a new refresh token |
| `BLACKLIST_AFTER_ROTATION` | `True`: the previous refresh token stops working |
| Blacklist app | `rest_framework_simplejwt.token_blacklist` (installed, has its own tables) |

### Flow

```
POST /api/auth/register/        → {user, tokens: {access, refresh}}   (signs the user in immediately)
POST /api/auth/login/           → {access, refresh}
  … requests with Authorization: Bearer <access> …
401 → POST /api/auth/token/refresh/ {refresh} → {access, refresh}   (old refresh is blacklisted)
POST /api/auth/logout/ {refresh} → refresh token blacklisted
```

- **Logout** blacklists the given refresh token, so it can no longer mint access tokens. An invalid or expired token returns `400`. Access tokens already issued remain valid until they expire, because they are stateless.
- **Change password** (`POST /api/auth/change-password/`) checks `old_password` and validates `new_password`. Existing tokens are not revoked.

These behaviours are covered by `backend/apps/users/tests.py`: logout blacklists the token, an invalid token is rejected, and refresh rotates and blacklists the previous token.

## Frontend handling

`frontend/src/services/api.js`:

1. Stores `access_token` and `refresh_token` in `localStorage`.
2. A request interceptor adds `Authorization: Bearer <access_token>`.
3. On a `401`, the response interceptor calls `/api/auth/token/refresh/` once. It saves the new access token **and the rotated refresh token**, then retries the original request.
4. Requests that fail while a refresh is in flight are queued and replayed with the new token.
5. If the refresh fails, both tokens are removed and the browser goes to `/login`.

`AuthContext` loads the user from `/api/auth/me/` on start-up when a token exists. `AppLayout` redirects to `/login` when there is no user.

## Authorization

- Global default: `IsAuthenticated`. Public endpoints set `AllowAny` explicitly (register). Login and refresh are SimpleJWT views.
- There are no roles. Each user sees and changes only their own data, because every `get_queryset()` filters by `request.user` and `perform_create()` injects the user.
- `POST /api/auth/shutdown/` also requires the request to come from a loopback address. See [DESKTOP_LAUNCHER.md](DESKTOP_LAUNCHER.md).

## Production notes

- Set a strong `SECRET_KEY` and `DEBUG=False`.
- Behind a proxy, add the public origin to `CSRF_TRUSTED_ORIGINS` so the Django admin login works.
- Serve the app over HTTPS. Tokens in `localStorage` are readable by any script on the page, so avoid third-party scripts you do not trust.
