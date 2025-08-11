# Deploy Flutter Web to GitHub Pages

## Steps
1) Put this workflow in your Flutter repo and push to **main**.
2) In GitHub: Settings → Pages → set Source = **GitHub Actions**.
3) After the action runs, your app will be live at:
   https://<your-username>.github.io/<repo-name>/

## Backend URL
Update `lib/config.dart` to point `API_BASE_URL` to your hosted backend (e.g., Render URL).
If you only want a demo without backend, stub endpoints or run local backend and use a CORS tunnel.
