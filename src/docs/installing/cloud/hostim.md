Hostim
======

Initiate Deployment
-------------------

[![Deploy NodeBB on Hostim](../../images/deploy-on-hostim.svg)](https://console.hostim.dev/dashboard?preview=1&modal=1&template=nodebb)

The template runs the official NodeBB Docker image with a managed PostgreSQL database, persistent volumes for the config, uploads and compiled assets, a free `*.hostim.dev` subdomain and automatic HTTPS.

Open NodeBB
-----------

1. Deploy the template, then open the app URL once it is running.
2. Finish the web installer: the database fields are prefilled, so set the admin account and click **Install NodeBB**.
3. NodeBB builds its assets and restarts on its own; the forum is then live on the HTTPS address.

See the [Hostim deployment guide](https://hostim.dev/docs/templates/nodebb/) for the Docker Compose file and post-deploy notes.