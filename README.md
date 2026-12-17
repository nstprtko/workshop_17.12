# Compose lab: Paperless-ngx in a Codespace

Paperless-ngx reads scanned documents and makes their text searchable. In this lab you write the Compose file that starts it: three programs (a web server, a broker and a database) that run as three containers.

Work alone, in your own Codespace, in your own copy of this repository. Every command of the lab is in this file.

## Safety

- Use only these sample documents. Never upload your own, because the Codespace belongs to GitHub and not to you.
- Keep the forwarded port Private and use a throwaway password for the superuser.
- A forwarded port is the web address of a port in your Codespace. Private means only you can open it.
- Use a personal GitHub account, not an organization one: organization plans have no free Codespaces hours, and delete old Codespaces.

## Pull the images

Copy this one line, paste it into the terminal of your Codespace and press Enter. It downloads while the talk goes on. Do not retype it. Open a second terminal for other commands.

```
docker pull ghcr.io/paperless-ngx/paperless-ngx:3.6.1 && docker pull postgres:18 && docker pull valkey/valkey:9-alpine
```

When it has finished, `docker images` lists three images.

## Steps

1. Step 1: write `compose.yaml` with three services (`broker`, `db`, `webserver`; the webserver publishes port 8000) and four volumes. Write `.env`. Run `mkdir consume`. Then run the line under `Write PAPERLESS_URL` once, and the commands under `Check`.
2. Step 2: run `docker compose up -d`, then `docker compose ps`. Read the log with `docker compose logs -f webserver`. Open port 8000 from the Ports tab and create the superuser. When something is red, read the last lines of the log first.
3. Step 3: copy the five documents with `cp sample-docs/* consume/`. Run `ls consume` until it is empty. Search for the word in the line that starts with `Ref`. Open that document and read its text.
4. Step 4: give one document a tag with your own name. Run `docker compose down`, then `docker compose ps` and `docker volume ls`. Run `docker compose up -d` and log in again. The tag is still there.
5. Two more tasks: download one sample file from the Explorer and upload it in the web page of Paperless. Run `docker compose exec db psql -U paperless -c '\dt'` (`-U` is your `POSTGRES_USER`), then `docker volume inspect` on one of your volumes.

Windows at home: see [WINDOWS.md](WINDOWS.md).

## Write PAPERLESS_URL

Run this line once, after you have written `.env`. It works in a Codespace only. It adds the address of your Codespace to `.env`. The line starts with a new line, so the address never glues onto the last line of the file.

```
printf '\nPAPERLESS_URL=https://%s-8000.%s\n' "$CODESPACE_NAME" "$GITHUB_CODESPACES_PORT_FORWARDING_DOMAIN" >> .env
```

Check that it ran once: `grep -c PAPERLESS_URL .env` prints `1`. If it prints `2`, delete one of the two lines.

## Pieces for compose.yaml

These are values and blocks, not the file. Copy them, do not retype them.

The `db` service healthcheck, whole. The whole block sits under `db:`, indented to the level of `environment:`. `$$` leaves one `$` for the shell inside the container:

```
healthcheck:
  test: ["CMD-SHELL", "pg_isready -U $${POSTGRES_USER} -d $${POSTGRES_DB}"]
  interval: 10s
  timeout: 10s
  retries: 5
  start_period: 30s
```

The `db` service reads `POSTGRES_DB`, `POSTGRES_USER` and `POSTGRES_PASSWORD` from `.env`.

The webserver waits for this check: `depends_on` in map form, `db` with `condition: service_healthy`, `broker` with `condition: service_started`.

The shape of `.env` (you fill in the empty values; the password is a throwaway of letters and digits, no `$` and no `#`; the key is the output of the command below):

```
POSTGRES_DB=paperless
POSTGRES_USER=paperless
POSTGRES_PASSWORD=
PAPERLESS_SECRET_KEY=
```

```
python3 -c "import secrets; print(secrets.token_urlsafe(64))"
```

Values for the webserver service, in the order of its keys. Keys, in this order: `PAPERLESS_` plus REDIS, DBENGINE, DBHOST, DBNAME, DBUSER, DBPASS, URL:

```
redis://broker:6379
postgresql
db
${POSTGRES_DB}
${POSTGRES_USER}
${POSTGRES_PASSWORD}
${PAPERLESS_URL}
PAPERLESS_CONSUMER_POLLING_INTERVAL: 10
```

The last line is a whole line, key and value.

New lines and paths (every service gets the `restart` line; `consume` is a bind mount: its left side is the folder `./consume`, not a volume name):

```
restart: unless-stopped
ports:
  - "8000:8000"
/usr/src/paperless/data
/usr/src/paperless/media
/usr/src/paperless/consume
  bind mount: ./consume
/var/lib/postgresql    (db)
/data                  (broker)
```

## What the file is made of

Made-up blocks with other names. They are not your file.

```
# example.yaml, made up
shop:
  ports:
    - "8080:80"            # Codespace side : container side
  environment:
    SEARCH_HOST: search    # a service name is its host name
    DB_PASSWORD: ${SHOP_PASSWORD}   # filled from .env
  volumes:
    - shopdata:/var/shop   # a named volume, declared once under volumes:
    - ./inbox:/var/inbox   # a bind mount: a folder you can see
  depends_on:
    search:
      condition: service_healthy
    cache:
      condition: service_started
```

A service is one program. `environment:` is what the container gets: it only gets the variables `environment:` names. A file named `.env` next to `compose.yaml` fills the `${...}` holes of the file; `.env` itself is not handed to the container.

## Check

```
docker compose config | grep -E 'DBHOST|PAPERLESS_URL|POSTGRES_PASSWORD'
git check-ignore -v .env
ls
```

The first command prints three lines and no error; a broken file makes it name the line. The second names a line of `.gitignore`. The third lists `consume`. Do not run `docker compose config` without the `grep`: after Step 2 it prints the secret key.
