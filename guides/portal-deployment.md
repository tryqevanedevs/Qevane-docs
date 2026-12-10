# Developer portal deployment

The portal is static HTML, CSS, JavaScript modules and JSON. No runtime package dependencies or hosted API are required.

## Local preview

Run `python3 -m http.server 8080` at the repository root, then visit http://localhost:8080. Run `npm test` with Node.js 22 for syntax and fixture checks. The digest laboratory requires HTTPS or localhost.

## GitHub Pages

Configure Pages in repository settings: Deploy from a branch, main, / (root). For the intended docs.qevane.com hostname, set a CNAME record in the domain's DNS for host docs pointing to tryqevanedevs.github.io. Set docs.qevane.com as the custom domain in this repository's Pages settings and enable HTTPS once GitHub validates the configuration. Do not alter the apex qevane.com records or main Lens repository custom domain. Verify ownership using GitHub's recommended domain verification procedure.

The portal is prepared for hosting; DNS and Pages settings must be confirmed by the repository owner. Do not represent the hostname as active until deployment succeeds.
