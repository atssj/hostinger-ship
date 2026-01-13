# FTP/SFTP Deployment on Hostinger

## Overview
File Transfer Protocol (FTP) is the traditional way to upload files. Use **SFTP** (Secure FTP) whenever possible to encrypt your credentials and data.

## Getting Credentials
1. Go to **Websites > Manage > Files > FTP Accounts**.
2. Note your:
   - **Hostname**: (e.g., `ftp.yourdomain.com` or an IP address).
   - **Port**: Usually `21` for FTP, `2221` for SFTP.
   - **Username**.
   - **Password**.

## Recommended Clients
- **FileZilla**: Industry standard.
- **WinSCP**: Great for Windows users.

## Workflow
1. Build your site locally (`bun run build`).
2. Connect via SFTP.
3. Upload the contents of your `dist` or `build` folder to `public_html`.
