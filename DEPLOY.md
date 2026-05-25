# Deployment to Render

This document describes how to deploy the app to Render with PostgreSQL and Cloudinary.

1. Create a new Web Service on Render:
   - Environment: Python
   - Build Command: `pip install -r requirements.txt && python manage.py collectstatic --no-input --clear && python manage.py migrate`
   - Start Command: `gunicorn recipe_project.wsgi:application --bind 0.0.0.0:$PORT`

2. Add a PostgreSQL database on Render and note the `DATABASE_URL`.

3. Add the following environment variables in Render (copy values from your local `.env` or Cloudinary dashboard):
   - `SECRET_KEY`
   - `DEBUG` = `False`
   - `DATABASE_URL` (from the managed DB)
   - `CLOUDINARY_CLOUD_NAME`
   - `CLOUDINARY_API_KEY`
   - `CLOUDINARY_API_SECRET`
   - `EMAIL_HOST`, `EMAIL_PORT`, `EMAIL_USE_TLS`, `EMAIL_HOST_USER`, `EMAIL_HOST_PASSWORD` (optional)

4. Ensure `render.yaml` is present (it is included in this repo). Render will provision the web service and database according to that file.

5. After deploy, check Logs for `python manage.py migrate` and `collectstatic` output. Visit the Live URL and use the admin to create accounts or seed data.
