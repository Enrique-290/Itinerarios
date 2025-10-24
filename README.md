# NeuralTravelTools – Separar Itinerario por Pasajero (v1.2)

Static app ready for **Vercel**. Upload this folder to a repo (GitHub/GitLab/Bitbucket) and import in Vercel as a **Static Site**. No build step required.

## Features
- Works on desktop & mobile.
- **Auto-run:** just upload the PDF and it immediately generates `Itinerarios_SanFrancisco_2025.zip` with a PDF per passenger.
- Fallback **Paste Text Mode** if the mobile PDF viewer blocks file access.
- No branding added.

## Deploy (Vercel)
1. Create a new repository and push these files.
2. In Vercel, **Add New Project** → import the repo.
3. Framework preset: **Other** (Static).
4. Build Command: _empty_  | Output Directory: `/` (root).
5. Deploy.

## Local use
Open `index.html` in Chrome. On Android, prefer uploading from the **Files** app (not a viewer).

