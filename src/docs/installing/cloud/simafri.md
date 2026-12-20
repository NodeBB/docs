Simafri
=======

Simafri runs managed VPS: the Simafri team keeps the server up to date, monitors it and backs it up, and you install and run NodeBB on it.

The [Simafri guide](https://www.simafri.com/en/guides/self-host-nodebb/) installs NodeBB with the official Docker image and PostgreSQL, then serves it over HTTPS with Caddy.

Steps
-----

1. Create `/opt/nodebb` with a `.env` file that holds random passwords for PostgreSQL and the administrator.
2. Write the `compose.yaml` of the guide: `ghcr.io/nodebb/nodebb` with `NODEBB_INIT_VERB: setup` and the `NODEBB_*` variables, PostgreSQL 18, and port 4567 on `127.0.0.1` only.
3. Start it with `docker compose up -d`: the first start installs the forum and creates the administrator.
4. Turn on maintenance mode with `./nodebb maintenance true --config=/opt/config/config.json`, restart NodeBB, then add the Caddy block.
5. Sign in as the administrator, choose who may register under Settings, Users, then turn maintenance mode off under Settings, Advanced.

The guide also covers backups with `pg_dump`, restoring, and updating by changing the image tag.
