# Paperless-ngx on a Windows PC at home

Written from Docker's documentation; links below. Each part says what the page says and names the page. Read the page itself before you change anything on your PC. This guide is for you if you want this at home. It is not homework.

Paperless-ngx runs on Linux only: Paperless's setup page says "Paperless runs on Linux only, Windows is not supported." On Windows you run it in containers, with Docker Desktop. The `compose.yaml` of the lab is the file you use. The finished file is added to the template repository after the last group of the day; create a new repository from the template to get it. A file in a Codespace that you deleted is gone.

## 1. Check your edition and your PC

Docker's documentation lists Windows 11 Pro, Enterprise and Education. Check your edition first.

The install page says:

- "Windows 11 64-bit: Enterprise, Pro, or Education version 23H2 (build 22631) or higher."
- "WSL version 2.1.5 or later."
- "8GB system RAM"
- "Enable hardware virtualization in BIOS/UEFI."

Windows 11 Home is not in that list. The page has one sentence that names Home: "Windows Home or Education editions only allow you to run Linux containers." It sits in a note about Windows containers and is not a statement that Home is supported. If you have Home, read the install page and decide from it.

Page: https://docs.docker.com/desktop/setup/install/windows-install/

## 2. WSL 2 and administrator rights

Docker's documentation says: "Docker Desktop for Windows supports three backends: WSL 2, Hyper-V, and Docker VMM. WSL 2 is the default and works for most users without administrator privileges."

It also says:

- "In per-user mode, Docker Desktop can be installed and updated without administrator privileges."
- "Enabling WSL 2 for the first time also requires administrator privileges, but this is a one-time, per-machine operation."

Microsoft's page says: open PowerShell in administrator mode (right-click, Run as administrator), enter the `wsl --install` command, then restart your machine.

The first WSL 2 setup on a PC needs someone with administrator rights, once. The lab PCs have none.

Pages: https://docs.docker.com/desktop/setup/install/windows-install/ and https://learn.microsoft.com/en-us/windows/wsl/install

## 3. Licence

Docker's documentation says: "The Docker Subscription Service Agreement states: Docker Desktop is free for: Small businesses (fewer than 250 employees AND less than $10 million in annual revenue) Personal use Education Non-commercial open source projects". Read the page for your own case.

Page: https://docs.docker.com/subscription-billing/desktop-license/

## 4. Where to keep the project folder

Docker's documentation says: "Performance is much higher when files are bind-mounted from the Linux filesystem, rather than accessed from the Windows host filesystem." Keep the folder with `compose.yaml` inside your WSL 2 Linux home folder, not in a Windows folder such as Documents.

The same page links to the limits you can set on memory, CPU and swap of the WSL 2 virtual machine (`.wslconfig`).

Page: https://docs.docker.com/desktop/features/wsl/best-practices/

## 5. The address at home

In the lab, `PAPERLESS_URL` was the address of your Codespace. At home the address is your own PC. Put this line in `.env`:

```
PAPERLESS_URL=http://localhost:8000
```

Paperless's documentation says that with only `PAPERLESS_URL` set it accepts the host name from the URL and the loopback hosts `localhost`, `127.0.0.1` and `[::1]`, and that the value cannot end with a slash or contain a path. Then open `http://localhost:8000` in your browser.

Page: https://docs.paperless-ngx.com/configuration/

At home you choose the key and the password yourself: generate the key with the same `python3` line as in the lab (or any long random text) and use a real password for the superuser. Documents that you upload at home are yours; the lab rule about sample documents was for the Codespace only.

## 6. Start Docker Desktop and your containers after a reboot

Two things have to be true: Docker Desktop is running, and the containers are allowed to come back.

Docker Desktop. Docker's documentation lists a setting named `Start Docker Desktop when you sign in to your computer`. Its default is Disabled. Docker's documentation says this setting starts Docker Desktop when you sign in. It does not say what runs when nobody is signed in.

Page: https://docs.docker.com/desktop/settings-and-maintenance/settings/

The containers. Your `compose.yaml` has `restart: unless-stopped`. Docker's documentation says: "`unless-stopped`: Similar to `always`, except that when the container is stopped (manually or otherwise), it isn't restarted even after Docker daemon restarts." It also says: "If you manually stop a container, the restart policy is ignored until the Docker daemon restarts or the container is manually restarted." So if you run `docker compose stop` before you shut the PC down, Paperless stays off after the next start.

Page: https://docs.docker.com/engine/containers/start-containers-automatically/

## 7. A backup of your documents

Paperless's documentation describes the document exporter: `docker compose exec -T webserver document_exporter ../export`. It says that `../export` is the path inside the container that is mounted on your host in a folder named `export`. Your lab `compose.yaml` has no `export` mount, so add one line to the `volumes:` list of the `webserver` service:

```
      - ./export:/usr/src/paperless/export
```

Then run `docker compose up -d` again and the exporter command above. Keep the `export` folder on a second disk or another PC as well.

Page: https://docs.paperless-ngx.com/administration/

## Pages used

- https://docs.docker.com/desktop/setup/install/windows-install/
- https://learn.microsoft.com/en-us/windows/wsl/install
- https://docs.docker.com/subscription-billing/desktop-license/
- https://docs.docker.com/desktop/features/wsl/best-practices/
- https://docs.docker.com/desktop/settings-and-maintenance/settings/
- https://docs.docker.com/engine/containers/start-containers-automatically/
- https://docs.paperless-ngx.com/configuration/
- https://docs.paperless-ngx.com/administration/
- https://docs.paperless-ngx.com/setup/
