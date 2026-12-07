# Frappe HRMS — Local Setup on Mac (Intel)

This is my local development setup for Frappe HRMS, running with Docker on an Intel Mac.

## Requirements

- Docker Desktop for Mac (Intel) installed and running
- This repository available at `~/hrms`

## First-time setup

Open Terminal and run:

```sh
cd ~/hrms/docker
docker compose up -d
```

The first startup downloads the required images and sets up the Frappe bench, site, ERPNext, and HRMS. It can take several minutes.

To watch startup messages:

```sh
docker compose logs -f frappe
```

When setup finishes, open [http://localhost:8000](http://localhost:8000).

**Login**

- Username: `Administrator`
- Password: `admin`

These credentials are for local development only.

## Start or stop later

Start the app:

```sh
cd ~/hrms/docker
docker compose up -d
```

Stop the app and its containers:

```sh
docker compose down
```

The local site and database are kept in Docker's `mariadb-data` volume. Do not run `docker compose down -v` unless you intend to delete that data.
