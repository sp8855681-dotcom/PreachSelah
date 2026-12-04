# PreachSelah

PreachSelah is a small Flask app with email accounts, Scripture-based sermon prompts, and a King James Version Bible reader.

## Run locally

1. Create and activate a virtual environment (optional but recommended).
2. Install dependencies: `pip install -r requirements.txt`
3. Start the app: `python app.py`
4. Visit [http://127.0.0.1:5000](http://127.0.0.1:5000), create an account with your email and password, and sign in.

## Publish on Render Free

The included `render.yaml` configures a free Render web service. Because free Render services have temporary local filesystems, the hosted app uses a separate PostgreSQL database to keep accounts across restarts. The app still uses SQLite by default for local development.

1. Create a free PostgreSQL project with [Neon](https://neon.com/), then copy its connection string from the project dashboard. Keep it private.
2. Push this project to GitHub. The `.venv/` environment and `instance/` account database are excluded; do not upload local account data.
3. In Render, choose **New + → Blueprint**, connect the repository, and apply the `render.yaml` configuration. Set `PREACHSELAH_DATABASE_URL` to the Neon connection string when prompted or in the service's environment settings.
4. Wait for the service to finish deploying, then open its `onrender.com` URL. The same URL works on laptops and phones.

Both free plans have limits: Render spins down an idle service, and Neon's database compute scales to zero after inactivity. The next visit can take longer while they start again. Neon Free also has a 1 GB database limit and 100 compute-hours per project. Keep the generated `PREACHSELAH_SECRET_KEY` private and do not replace it after users have signed in; changing it signs everyone out. A custom domain can be connected in the Render service settings.

## What’s inside

- An email sign-in and account creation screen as the first interface.
- Passwords stored as secure hashes in SQLite locally and in PostgreSQL for the hosted app.
- A personalized welcome popup after registration or sign-in; the name is derived from the email address.
- A sign-out control and a dashboard protected behind sign-in.
- A topic finder with Scripture references, sermon hints, and possible outline threads.
- A full Bible reader with all 66 books and chapter navigation.
- Light, dark, and sage color themes, with the selected theme saved in the browser.
- A rotating daily KJV verse, personal reflection prompt, and optional check-in streak. Reflections and check-ins stay in the current browser.
- A dashboard sidebar for daily reflection, sermon topics, and the Bible, plus a guided 2- or 5-minute reflection timer suggested from the selected sermon topic.
- A custom open-Bible-and-star emblem used across the app.

KJV chapters are loaded on demand from bible-api.com, so reading them requires an internet connection. Account creation does not send a verification email. Set the `PREACHSELAH_SECRET_KEY` environment variable to a long random value when deploying; without it, the app creates a temporary key for local development and existing sessions will expire when the app restarts. Custom topic ideas are sermon-planning prompts, not a substitute for reading and interpreting the full passage.
