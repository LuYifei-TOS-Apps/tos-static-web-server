# Static Web Server for TOS 7

This application runs Static Web Server 2.44.3. Put `index.html` and its assets in the `DockerAppData/static-web-server` directory on the volume selected for the app. The service mounts this directory read-only as `/public` and serves it at `http://NAS:19164`. Open it from App Center or enter the address in a browser.

The service runs as UID and GID 1000. Keep site files readable by that account. The application serves files to clients who can connect to its port. Publish only files you mean to share and use a trusted HTTPS reverse proxy and access control for restricted sites. Back up the application data directory to recover published files.

[Privacy policy](PRIVACY.md) · [Upstream documentation and license](https://static-web-server.net/v2/)
