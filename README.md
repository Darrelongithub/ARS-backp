# ARS Staging Backups information pages

Static homepage and privacy notice for the private backup OAuth utility.

## Publish
1. Create a separate public repository named `ars-backup-info` under your own GitHub account.
2. Upload index.html, privacy.html, and .nojekyll to main. Never upload credentials, rclone configs, backups or keys.
3. In repository Settings → Pages, select deployment from main, root.
4. Open the actual deployment URL and verify both pages load without authentication.
5. Use the actual homepage URL and its privacy.html URL in Google OAuth Branding.

Do not invent URLs or assume domain acceptance. If Google requires domain ownership verification that cannot be completed for the chosen GitHub Pages hostname, stop and assess supported alternatives. Publishing pages does not guarantee OAuth approval. Review the text against actual settings before publishing.
