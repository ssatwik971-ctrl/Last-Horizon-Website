# Last Horizon — Official Website

Static website for the Last Horizon Android game. Built with HTML, CSS and vanilla JavaScript; no build step or framework required.

## Deploy on Netlify

1. Open the Netlify project and choose **Add new project → Import an existing project**.
2. Select GitHub and authorize access to `ssatwik971-ctrl/Last-Horizon-Website`.
3. Set the production branch to `main`.
4. Leave the build command empty and set the publish directory to `.` (repository root).
5. Deploy. Future pushes to `main` will publish automatically.

## Game download

The download button currently points to the latest GitHub Release of the game:
https://github.com/ssatwik971-ctrl/Last-Horizon/releases/latest

Publish a release and attach the signed APK to make the download available to players.

## Important

- Keep the game repository separate from this website repository.
- Do not commit signing keys, API tokens, passwords or other secrets.
- Add `.netlify` to `.gitignore`; Netlify writes local project state there.
