# Git Integration on Hostinger Business Hosting

## Overview
Hostinger's Business plans allow connecting a GitHub/GitLab repository directly to a directory on your server. This enables a simple CI/CD pipeline where pushing to your repo updates the live site.

## Setup Steps
1. **Prepare Repo**: Ensure your code is in a supported repository (GitHub, GitLab, Bitbucket).
2. **hPanel Access**: Go to **Websites > Manage > Advanced > Git**.
3. **Add Repository**:
   - Enter the **Repository URL**.
   - Specify the **Branch** (e.g., `main` or `master`).
   - Leave the install path empty to deploy to `public_html`, or specify a subdirectory.
4. **Webhooks**:
   - Hostinger usually provides a "Webhook URL".
   - Add this to your GitHub Repository Settings > Webhooks to trigger auto-deployment on push.

## Deployment Script
You can customized the post-deployment actions (e.g., `bun install`, `composer install`) if you have a custom deployment script, though on shared hosting this is often limited.
