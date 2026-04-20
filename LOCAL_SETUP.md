# SmartSpend Local Development Setup Guide

## Prerequisites
- Node.js 18+ and npm
- Docker and Docker Compose
- Git

## Step 1: Clone and Setup Project

```bash
# Clone the repository
git clone <your-repo-url>
cd SmartSpend-WebApp

# Install dependencies
npm install
```

## Step 2: Setup Local PostgreSQL Database

### Option A: Using Docker (Recommended)

```bash
# Start PostgreSQL in Docker
docker run -d \
  --name smartspend-postgres \
  -e POSTGRES_USER=smartspend \
  -e POSTGRES_PASSWORD=<secret> \
  -e POSTGRES_DB=smartspend \
  -p 5432:5432 \
  -v smartspend-db:/var/lib/postgresql/data \
  postgres:16

# Wait for database to be ready
sleep 5

# Verify container is running
docker ps | grep smartspend-postgres
```

### Option B: Using Docker Compose

Create `docker-compose.yml`:
```yaml
version: '3.8'
services:
  postgres:
    image: postgres:16
    container_name: smartspend-postgres
    environment:
      POSTGRES_USER: smartspend
      POSTGRES_PASSWORD: <secret>
      POSTGRES_DB: smartspend
    ports:
      - "5432:5432"
    volumes:
      - smartspend-db:/var/lib/postgresql/data

volumes:
  smartspend-db:
```

Then run:
```bash
docker-compose up -d
```

## Step 3: Setup Environment Variables

```bash
# Set database connection
export DATABASE_URL="postgres://smartspend:<secret>@localhost:5432/smartspend"

# Optional: Set secure session secret (generate a random one)
export SESSION_SECRET="$(openssl rand -base64 32)"

# Optional: Set port (5000 is used by macOS Control Center)
export PORT=5001
```

## Step 4: Initialize Database Schema

```bash
# Push the database schema to create tables
npm run db:push

# Verify schema was created
npm run check
```

## Step 5: Start the Development Server

```bash
# Start the app (includes both backend and frontend)
npm run dev
```

The app will be available at:
- **http://localhost:5001** (or http://localhost:5000 if PORT not set)

## Step 6: Verify Installation

### Check Server Logs
The server should show:
```
Node Version: v25.9.0
PORT: 5001
NODE_ENV: development
Server running at http://0.0.0.0:5001
```

### Test Basic Functionality
1. Open http://localhost:5001 in your browser
2. Register a new user account
3. Login with the new account
4. Add a transaction
5. Verify data appears correctly

## Step 7: Database Inspection

### Connect to Database via psql

```bash
# Connect to the running container
docker exec -it smartspend-postgres psql -U smartspend -d smartspend
```

### Useful Database Commands

```sql
-- List all tables
\dt

-- View users
SELECT id, username, email, created_at FROM users;

-- View transactions
SELECT id, user_id, amount, description, date, category_id FROM transactions;

-- View categories
SELECT id, name, type FROM categories;

-- View transaction with category names
SELECT t.id, t.amount, t.description, t.date, c.name as category
FROM transactions t
JOIN categories c ON t.category_id = c.id;

-- Exit psql
\q
```

### Quick Database Queries (from host)

```bash
# List all tables
docker exec smartspend-postgres psql -U smartspend -d smartspend -c "\dt"

# Show users
docker exec smartspend-postgres psql -U smartspend -d smartspend -c "SELECT id, username, email FROM users;"

# Show transactions
docker exec smartspend-postgres psql -U smartspend -d smartspend -c "SELECT id, user_id, amount, description, date FROM transactions;"

# Show categories
docker exec smartspend-postgres psql -U smartspend -d smartspend -c "SELECT id, name, type FROM categories;"
```

## Step 8: Testing User Isolation

The app includes fixes for proper user data isolation:

1. **Register User A** → Add transactions → Logout
2. **Register User B** → Should see empty transaction list (not User A's data)
3. **Login as User A** → Should see only User A's transactions

## Troubleshooting

### Port 5000 Already in Use
```bash
# Kill process using port 5000
lsof -ti:5000 | xargs kill -9

# Or use a different port
export PORT=5001
```

### Database Connection Issues
```bash
# Check if container is running
docker ps | grep postgres

# Check container logs
docker logs smartspend-postgres

# Restart container
docker restart smartspend-postgres
```

### Reset Database
```bash
# Stop and remove container + volume
docker stop smartspend-postgres
docker rm smartspend-postgres
docker volume rm smartspend-db

# Restart from Step 2
```

## Development Workflow

### Making Code Changes
```bash
# Frontend changes (React/TypeScript)
# Files in client/src/ - hot reload enabled

# Backend changes (Node.js/Express)
# Files in server/ - requires server restart
```

### Database Schema Changes
```bash
# After modifying shared/schema.ts
npm run db:push
```

## Production Deployment

For production deployment to Azure:
1. Set `NODE_ENV=production`
2. Use Azure PostgreSQL connection string
3. SSL will be automatically enabled
4. Use proper SESSION_SECRET

---

## 📋 Quick Reference

```bash
# Full setup in one go
docker run -d --name smartspend-postgres -e POSTGRES_USER=smartspend -e POSTGRES_PASSWORD=<secret> -e POSTGRES_DB=smartspend -p 5432:5432 -v smartspend-db:/var/lib/postgresql/data postgres:16
sleep 5
export DATABASE_URL="postgres://smartspend:<secret>@localhost:5432/smartspend"
export PORT=5001
npm install
npm run db:push
npm run dev
```

**Access the app at: http://localhost:5001**</content>
<parameter name="filePath">/Users/khushals/github/SmartSpend-WebApp/LOCAL_SETUP.md# SmartSpend Local Development Setup Guide

## Prerequisites
- Node.js 18+ and npm
- Docker and Docker Compose
- Git

## Step 1: Clone and Setup Project

```bash
# Clone the repository
git clone <your-repo-url>
cd SmartSpend-WebApp

# Install dependencies
npm install
```

## Step 2: Setup Local PostgreSQL Database

### Option A: Using Docker (Recommended)

```bash
# Start PostgreSQL in Docker
docker run -d \
  --name smartspend-postgres \
  -e POSTGRES_USER=smartspend \
  -e POSTGRES_PASSWORD=<secret> \
  -e POSTGRES_DB=smartspend \
  -p 5432:5432 \
  -v smartspend-db:/var/lib/postgresql/data \
  postgres:16

# Wait for database to be ready
sleep 5

# Verify container is running
docker ps | grep smartspend-postgres
```

### Option B: Using Docker Compose

Create `docker-compose.yml`:
```yaml
version: '3.8'
services:
  postgres:
    image: postgres:16
    container_name: smartspend-postgres
    environment:
      POSTGRES_USER: smartspend
      POSTGRES_PASSWORD: <secret>
      POSTGRES_DB: smartspend
    ports:
      - "5432:5432"
    volumes:
      - smartspend-db:/var/lib/postgresql/data

volumes:
  smartspend-db:
```

Then run:
```bash
docker-compose up -d
```

## Step 3: Setup Environment Variables

```bash
# Set database connection
export DATABASE_URL="postgres://smartspend:<secret>@localhost:5432/smartspend"

# Optional: Set secure session secret (generate a random one)
export SESSION_SECRET="$(openssl rand -base64 32)"

# Optional: Set port (5000 is used by macOS Control Center)
export PORT=5001
```

## Step 4: Initialize Database Schema

```bash
# Push the database schema to create tables
npm run db:push

# Verify schema was created
npm run check
```

## Step 5: Start the Development Server

```bash
# Start the app (includes both backend and frontend)
npm run dev
```

The app will be available at:
- **http://localhost:5001** (or http://localhost:5000 if PORT not set)

## Step 6: Verify Installation

### Check Server Logs
The server should show:
```
Node Version: v25.9.0
PORT: 5001
NODE_ENV: development
Server running at http://0.0.0.0:5001
```

### Test Basic Functionality
1. Open http://localhost:5001 in your browser
2. Register a new user account
3. Login with the new account
4. Add a transaction
5. Verify data appears correctly

## Step 7: Database Inspection

### Connect to Database via psql

```bash
# Connect to the running container
docker exec -it smartspend-postgres psql -U smartspend -d smartspend
```

### Useful Database Commands

```sql
-- List all tables
\dt

-- View users
SELECT id, username, email, created_at FROM users;

-- View transactions
SELECT id, user_id, amount, description, date, category_id FROM transactions;

-- View categories
SELECT id, name, type FROM categories;

-- View transaction with category names
SELECT t.id, t.amount, t.description, t.date, c.name as category
FROM transactions t
JOIN categories c ON t.category_id = c.id;

-- Exit psql
\q
```

### Quick Database Queries (from host)

```bash
# List all tables
docker exec smartspend-postgres psql -U smartspend -d smartspend -c "\dt"

# Show users
docker exec smartspend-postgres psql -U smartspend -d smartspend -c "SELECT id, username, email FROM users;"

# Show transactions
docker exec smartspend-postgres psql -U smartspend -d smartspend -c "SELECT id, user_id, amount, description, date FROM transactions;"

# Show categories
docker exec smartspend-postgres psql -U smartspend -d smartspend -c "SELECT id, name, type FROM categories;"
```

## Step 8: Testing User Isolation

The app includes fixes for proper user data isolation:

1. **Register User A** → Add transactions → Logout
2. **Register User B** → Should see empty transaction list (not User A's data)
3. **Login as User A** → Should see only User A's transactions

## Troubleshooting

### Port 5000 Already in Use
```bash
# Kill process using port 5000
lsof -ti:5000 | xargs kill -9

# Or use a different port
export PORT=5001
```

### Database Connection Issues
```bash
# Check if container is running
docker ps | grep postgres

# Check container logs
docker logs smartspend-postgres

# Restart container
docker restart smartspend-postgres
```

### Reset Database
```bash
# Stop and remove container + volume
docker stop smartspend-postgres
docker rm smartspend-postgres
docker volume rm smartspend-db

# Restart from Step 2
```

## Development Workflow

### Making Code Changes
```bash
# Frontend changes (React/TypeScript)
# Files in client/src/ - hot reload enabled

# Backend changes (Node.js/Express)
# Files in server/ - requires server restart
```

### Database Schema Changes
```bash
# After modifying shared/schema.ts
npm run db:push
```

## Production Deployment

For production deployment to Azure:
1. Set `NODE_ENV=production`
2. Use Azure PostgreSQL connection string
3. SSL will be automatically enabled
4. Use proper SESSION_SECRET

---

## 📋 Quick Reference

```bash
# Full setup in one go
docker run -d --name smartspend-postgres -e POSTGRES_USER=smartspend -e POSTGRES_PASSWORD=<secret> -e POSTGRES_DB=smartspend -p 5432:5432 -v smartspend-db:/var/lib/postgresql/data postgres:16
sleep 5
export DATABASE_URL="postgres://smartspend:<secret>@localhost:5432/smartspend"
export PORT=5001
npm install
npm run db:push
npm run dev
```

**Access the app at: http://localhost:5001**</content>
<parameter name="filePath">/Users/khushals/github/SmartSpend-WebApp/LOCAL_SETUP.md