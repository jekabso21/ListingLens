# ListingLens

## About

ListingLens scrapes the ss.lv website daily for apartment listings in a specific city, stores the data in a PostgreSQL database, and sends a daily email report with analytics.

## Requirements

- Docker >= 25.0
- Docker Compose >= 2.20
- AWS CLI (for loading secrets from AWS Secrets Manager)

## Setup

### 1. Clone repository

```bash
git clone git@github.com:jekabso21/ListingLens.git
cd ListingLens
```

### 2. Load secrets

```bash
source scripts/load_secrets.sh
```

This downloads `.env.prod` and `database.ini` from S3 and exports environment variables from AWS Secrets Manager.

### 3. Build and start

```bash
make setup    # downloads secrets and DB backup
make build    # builds all containers (db, ws, ts)
make up       # starts all containers
```

### Manual setup

If not using AWS Secrets Manager, create the files manually:

**database.ini:**
```ini
[postgresql]
host=db
database=new_docker_db
user=new_docker_user
password=<your db password>
```

**.env.prod:**
```bash
DEST_EMAIL=user@example.com
SRC_EMAIL=user@example.com
POSTGRES_PASSWORD=<your db password>
AWS_ACCESS_KEY_ID=<your aws key>
AWS_SECRET_ACCESS_KEY=<your aws secret>
```

Then run:
```bash
make build
make up
```

## Features

- Scrapes ss.lv apartment listings for a specific city
- Stores data in PostgreSQL (listed_ads, removed_ads) for price trend tracking
- Daily email report with listings categorized by room count
- Automated deployment to AWS EC2 via GitHub Actions
- Container health checks for all services
- Cron service for automated DB backups
