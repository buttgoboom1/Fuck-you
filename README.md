miiwiichat — Netlify client deploy

Files:
- index.html  -> drop into Netlify site (publish root)
- netlify.toml -> simple config file (optional)

Steps:
1. Edit index.html and replace 'API_BASE' with your deployed Render server URL, e.g. https://miiwiichat-server.onrender.com
2. Zip these files or drag-and-drop the folder contents into Netlify Sites -> Deploys -> Drag & drop
3. Netlify will host the static client. Ensure your server is running and publicly reachable.
