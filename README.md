# docker-flask-demo

A minimal Flask app that serves **"Hello from my Docker container"** on port 5000 —
a tiny example of containerizing a Python web app with Docker.

## What it does

- `app.py` — a single-route Flask app returning a greeting at `/`.
- `Dockerfile` — builds a container image from `python:3.9.21-slim`, installs
  `requirements.txt`, copies the app in, and exposes port 5000.

## Run locally without Docker

```bash
pip install -r requirements.txt
python app.py
# → http://localhost:5000
```

## Build the Docker image

```bash
docker build -t docker-flask-demo .
```

## Run the container

```bash
docker run --rm -p 5000:5000 docker-flask-demo
# → http://localhost:5000
```

Stop it anytime with `Ctrl+C`; `--rm` cleans up the container when it exits.

## Why `host='0.0.0.0'` matters

Inside a container, `app.run(host='0.0.0.0')` is required. If Flask bound to the
default `127.0.0.1`, the port mapping (`-p 5000:5000`) would find nothing to forward
to — `0.0.0.0` makes the app listen on the container's network interface so Docker
can route traffic into it.

## Files

- `app.py` — the Flask app.
- `requirements.txt` — just `flask`.
- `Dockerfile` — container build recipe.
- `.gitignore` — Python caches, venvs, logs, SQLite files.

## Building on this

This is a hello-world, but the same pattern scales to a real app: expose a different
port, pin dependencies with versions in `requirements.txt`, and use docker-compose
when you need extra services (database, cache) alongside the web app.

## License

MIT.
