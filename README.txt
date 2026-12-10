OSCEwize – OSCE and OSPE stations in Community Medicine, website version 2.2
A WizeLabs initiative of WizeLabs Health.
Created and compiled by Dr Surendran Venkataraman and Dr Angusubalakshmi Rajasivachalam. (c) 2026 WizeLabs Health. All rights reserved.

Upload every file in this folder (including .nojekyll) to the top level of a GitHub repository named oscewize, then turn on
GitHub Pages: Settings > Pages > Build and deployment > Source: Deploy from a branch > Branch: main, folder / (root) > Save.
The site opens at https://docsuren.github.io/oscewize/ within a few minutes.
If you use another account or repository name, the links between the website and the Android app point to the wrong
address: ask for the files to be rebuilt with the new address.

index.html             The application (works offline after the first visit)
manifest.webmanifest   Makes the site installable as an app (Install / Add to Home screen)
sw.js                  Offline use. Its version number changes with each release
config.json            Address of the forum ("api"). Edit it on GitHub after setting up the forum script;
                       do not replace it when you upload a new release, or the forum address is lost
OSCEwize.apk           The Android app offered on the "Get the app" page
icon-192.png, icon-512.png, maskable-512.png, favicon-48.png   Icons
.nojekyll              Tells GitHub Pages to publish the files exactly as they are

Keep the signing key (oscewize-release.jks) and its password safe and private. Never upload them to GitHub.
Every future version of the Android app must be signed with the same key, or phones will refuse to update it.
