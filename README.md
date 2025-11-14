# StaticServer (dev only)

Purpose: serve any project's wwwroot folder and easily expose CSS files via ngrok. The server is reusable: simply pass the path to the target wwwroot.

Prerequisites:
- .NET 8 SDK installed
- ngrok installed and authenticated (ngrok config add-authtoken ...)

Add this project to Git (quick start):
1. Create an empty repository on your Git host (GitHub/GitLab/Azure DevOps) and copy its URL.
2. In a terminal at the project root (this folder), initialize and commit:
   - git init -b main
   - git add .
   - git commit -m "Initial commit: StaticServer (dev-only)"
3. Add the remote and push:
   - HTTPS example: git remote add origin https://github.com/<you>/<repo>.git
   - SSH example:   git remote add origin git@github.com:<you>/<repo>.git
   - git push -u origin main

Notes:
- A .gitignore is included to avoid committing bin/, obj/, Rider/VS files, etc. If you had already committed those before adding .gitignore, untrack them:
  - git rm -r --cached bin obj .vs .idea
  - git commit -m "chore: stop tracking build and IDE files"

Usage (macOS / Windows / Linux):
1. Open a terminal at the repository root
2. Start the static server pointing to a wwwroot:
   - Via CLI argument:  cd Source/StaticServer && dotnet run -- --wwwroot="/absolute/path/to/your/project/wwwroot"
   - Or via environment variable:  export STATICSERVER_WWWROOT="/absolute/path/to/your/project/wwwroot" && dotnet run
   The server listens on http://localhost:5005 by default (unless ASPNETCORE_URLS is set).
3. In another terminal, expose it via ngrok:
   ngrok http 5005
4. Copy the public URL provided by ngrok (e.g., https://XXXX.ngrok-free.app)
5. Open the home page: https://XXXX.ngrok-free.app/ — it automatically lists all CSS files found under /css of your wwwroot and (optionally) the MudBlazor link.

Features:
- Serves static files from the provided wwwroot path at root "/".
- Also serves package static web assets under /_content/* (e.g., MudBlazor) when available.
- Minimal home page that automatically lists CSS files under /css.
- Permissive CORS enabled by default (dev only), useful to reference these CSS files from other projects.

Configuration (env vars & arguments):
- --wwwroot=ABSOLUTE_PATH or STATICSERVER_WWWROOT=ABSOLUTE_PATH
- ASPNETCORE_URLS to change listening URL/port, e.g., ASPNETCORE_URLS=http://localhost:6000

Notes:
- CORS is open only to simplify sharing during development. Do not expose as-is in production.
- If you use MudBlazor, the public link is: /_content/MudBlazor/MudBlazor.min.css (when present).

Troubleshooting (NU1301 / 401 on a private NuGet source):
- This project is configured to use only nuget.org via StaticServer.csproj:
  - `<RestoreSources>https://api.nuget.org/v3/index.json</RestoreSources>`
  - `<RestoreIgnoreFailedSources>true</RestoreIgnoreFailedSources>`
- This isolates StaticServer from private feeds defined at solution/user level (nuget.config).


# Author

[Vianney Ngaleu](https://www.linkedin.com/in/vianney-ngaleu/)
