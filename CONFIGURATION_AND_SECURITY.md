# HealthSphere configuration (safe source-code copy)

This repository intentionally excludes local `.env` files and credentials. Configure the following values in your local environment or hosting provider before running the services. Never commit real secrets.

## Spring Boot backend (`shms-backend`)

Required / useful environment variables:

- `SPRING_DATASOURCE_URL` — JDBC URL for your MySQL database.
- `SPRING_DATASOURCE_USERNAME` — database username.
- `SPRING_DATASOURCE_PASSWORD` — database password.
- `APP_JWT_SECRET` — a newly generated, random secret of at least 256 bits for JWT signing.
- `SUPERADMIN_PASSWORD` — a new strong initial super-admin password.
- `SUPERADMIN_NAME`, `SUPERADMIN_EMAIL`, `SUPERADMIN_PHONE`, `SUPERADMIN_LANGUAGE` — optional initial super-admin details (defaults for non-secret profile fields remain in `application.properties`).
- `ALLOWED_ORIGINS` — comma-separated frontend origins.
- `NOTIFICATION_SERVICE_URL` — notification service URL.

`APP_JWT_SECRET`, database credentials, and `SUPERADMIN_PASSWORD` must be supplied before starting the backend. Do not reuse credentials from the original project.

## React frontend (`shms-frontend`)

Copy `.env.example` to `.env` for local development and set `REACT_APP_API_BASE_URL` to the Spring Boot API base URL. React build-time variables are public; never put secrets in frontend environment variables.

## ASP.NET Core notification service (`SHMS/SHMS.API`)

Configure SMTP using environment variables: `Smtp__Host`, `Smtp__Port`, `Smtp__Username`, `Smtp__Password`, `Smtp__FromName`, and `Smtp__FromEmail`. Configure Twilio using `Twilio__AccountSid`, `Twilio__AuthToken`, and the corresponding phone-number setting expected by `TwilioSettings`. Set these only in your local environment or hosting provider.

## Before publishing

- Review all configuration and rotate any credentials that were previously shared or committed.
- Keep `.env` files out of Git.
- Use synthetic demo data only; do not commit real patient records or personal information.
