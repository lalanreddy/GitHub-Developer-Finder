# GitHub Finder 2.0
Redesign of lalanreddy/github-finder. React UI with native CSS animations, public GitHub REST API, hash navigation, saved developers and theme preferences. No secrets required. Language charts count repositories by primary language, not lines of code. Public API limits apply (typically 60 unauthenticated requests/hour, with separate search limits).

## Local development
Node 18+; run `npm install` then `npm start`; open http://localhost:3000. `npm run build` produces dist. The build also works without npm install using bundled React 16 UMD fallback; npm install uses React 17. No Framer Motion dependency; CSS animations respect reduced-motion preferences.

## Netlify
For manual deployment unzip the deployment archive and drag the folder containing index.html into Netlify Drop. For Git deployment push the source and use build command npm run build and publish directory dist. No environment variables needed.

## Verification
Static build and syntax checked locally. Live GitHub API requires internet. Bundled React fallback is older than the source dependency because npm registry access was unavailable during packaging. Upgrade dependencies before long-term production maintenance.
