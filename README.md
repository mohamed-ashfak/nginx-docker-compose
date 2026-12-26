# Nginx with Docker Compose

## Architecture

[![nginx-docker-compose architecture diagram](https://gitdiagram.com/mohamed-ashfak/nginx-docker-compose/diagram.png)](https://gitdiagram.com/mohamed-ashfak/nginx-docker-compose)

Simple project: Nginx web server in Docker, serving my own static
page. I made this to understand Docker Compose properly - ports,
volumes and healthcheck in one file.

Personal learning project.

## How to run

```bash
docker compose up -d
```

Open in browser: http://localhost:8080

Check container health:

```bash
docker compose ps
docker compose logs
```

Stop it:

```bash
docker compose down
```

## How it works

- `image: nginx:alpine` - small Nginx image
- `ports: "8080:80"` - my computer port 8080 goes to container port 80
- `volumes: ./site:/usr/share/nginx/html:ro` - my page folder is
  mounted read-only, so editing index.html updates site without rebuild
- `healthcheck` - Docker checks every 10 seconds if page is responding
- `restart: unless-stopped` - container comes back after reboot

## What I learned

- Difference between `docker run` long command and Compose file.
  Compose is easy to read and share.
- Volume mount vs copying files in image. For static page, mount
  is simple, but for real deployment image copy is better because
  same image runs everywhere.
- Healthcheck status shows in `docker compose ps` as (healthy).

## Limitations

Only static page, no HTTPS, no custom nginx.conf yet. Next step
is adding my own nginx config and reverse proxy practice.
