# Installation Guide

Complete installation instructions for the AI-Powered Product Recommendation module.

---

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [ChromaDB Setup](#chromadb-setup)
3. [Module Installation](#module-installation)
4. [Post-Installation](#post-installation)
5. [Verification](#verification)
6. [Docker Setup](#docker-setup-optional)

---

## Prerequisites

### System Requirements

- **Magento**: 2.4.6+ (2.4.7 or 2.4.8 recommended)
- **PHP**: 8.1+ (8.2 or 8.3 recommended)
- **MySQL/MariaDB**: 8.0+ / 10.4+
- **Elasticsearch/OpenSearch**: 7.x+ / 1.x+
- **Memory**: Minimum 2GB PHP memory_limit

### Required PHP Extensions

```bash
# Verify required extensions
php -m | grep -E "json|curl|openssl"
```

Required:
- `json`
- `curl`
- `openssl`
- `gd` or `imagick`

### External Services

- **ChromaDB Server**: Vector database (self-hosted or cloud)
- **LLM Provider** (optional): Claude AI or OpenAI API access

---

## ChromaDB Setup

ChromaDB is required for vector storage and similarity search.

### Option 1: Docker (Recommended)

```bash
# Pull and run ChromaDB
docker run -d \
  --name chromadb \
  -p 8000:8000 \
  -e IS_PERSISTENT=TRUE \
  -e ANONYMIZED_TELEMETRY=FALSE \
  -v chromadb_data:/chroma/chroma \
  chromadb/chroma:latest

# Verify it's running
docker ps | grep chromadb

# Test connection
curl http://localhost:8000/api/v1/heartbeat
```

### Option 2: Python Installation

```bash
# Install ChromaDB
pip install chromadb

# Start server
chroma run --host 0.0.0.0 --port 8000

# Or run in background
nohup chroma run --host 0.0.0.0 --port 8000 > chromadb.log 2>&1 &
```

### Option 3: Docker Compose

Create `docker-compose.yml`:

```yaml
version: '3.8'

services:
  chromadb:
    image: chromadb/chroma:latest
    container_name: chromadb
    ports:
      - "8000:8000"
    environment:
      - IS_PERSISTENT=TRUE
      - ANONYMIZED_TELEMETRY=FALSE
      - ALLOW_RESET=TRUE
    volumes:
      - chromadb_data:/chroma/chroma
    restart: unless-stopped

volumes:
  chromadb_data:
    driver: local
```

Start:
```bash
docker-compose up -d
```

---

## Module Installation

### Method 1: Composer (Recommended)

```bash
# Navigate to Magento root directory
cd /path/to/magento2

# Require the module
composer require navindbhudiya/module-product-recommendation

# If private repository, add it first:
composer config repositories.product-recommendation vcs https://github.com/navindbhudiya-aws/magento2-ai-product-recommendations

# Enable the module
php bin/magento module:enable NavinDBhudiya_ProductRecommendation

# Run setup upgrade
php bin/magento setup:upgrade

# Compile dependency injection
php bin/magento setup:di:compile

# Deploy static content (production mode only)
php bin/magento setup:static-content:deploy -f

# Reindex
php bin/magento indexer:reindex

# Clear cache
php bin/magento cache:flush
```

### Method 2: Manual Installation

```bash
# Create module directory
mkdir -p app/code/NavinDBhudiya/ProductRecommendation

# Download/extract module files to:
# app/code/NavinDBhudiya/ProductRecommendation/

# Or clone from Git
cd app/code/NavinDBhudiya
git clone https://github.com/navindbhudiya-aws/magento2-ai-product-recommendations.git ProductRecommendation

# Set permissions
cd /path/to/magento2
find app/code/NavinDBhudiya -type f -exec chmod 644 {} \;
find app/code/NavinDBhudiya -type d -exec chmod 755 {} \;

# Enable and setup
php bin/magento module:enable NavinDBhudiya_ProductRecommendation
php bin/magento setup:upgrade
php bin/magento setup:di:compile
php bin/magento setup:static-content:deploy -f
php bin/magento cache:flush
```

### Method 3: Warden (Development Environment)

If using Warden for development:

```bash
# SSH into Warden environment
warden shell

# Then follow Method 1 or 2 inside the container
composer require navindbhudiya/module-product-recommendation
bin/magento module:enable NavinDBhudiya_ProductRecommendation
bin/magento setup:upgrade
bin/magento setup:di:compile
bin/magento cache:flush
```

---

## Post-Installation

### 1. Verify Module Installation

```bash
# Check module status
php bin/magento module:status NavinDBhudiya_ProductRecommendation
# Should show: Module is enabled

# List all modules
php bin/magento module:status | grep NavinDBhudiya
```

### 2. Database Setup

The module automatically creates these tables during `setup:upgrade`:

- `navindbhudiya_customer_profile` - Customer behavior and preferences
- `navindbhudiya_llm_ranking` - LLM ranking cache

Verify tables:
```bash
mysql -u root -p magento -e "SHOW TABLES LIKE 'navindbhudiya%';"
```

### 3. Set File Permissions

```bash
# From Magento root
chmod -R 755 app/code/NavinDBhudiya/ProductRecommendation
find var generated pub/static pub/media app/etc -type f -exec chmod g+w {} +
find var generated pub/static pub/media app/etc -type d -exec chmod g+ws {} +
chown -R :www-data .
```

### 4. Configure Module

See [Configuration Guide](Configuration.md) for detailed settings.

Quick configuration via CLI:

```bash
# Enable module
php bin/magento config:set product_recommendation/general/enabled 1

# Set ChromaDB connection
php bin/magento config:set product_recommendation/chromadb/host "http://localhost:8000"
php bin/magento config:set product_recommendation/chromadb/port 8000
php bin/magento config:set product_recommendation/chromadb/collection_name "magento_products"

# Set basic options
php bin/magento config:set product_recommendation/general/max_recommendations 10
php bin/magento config:set product_recommendation/general/similarity_threshold 0.7

# Clear config cache
php bin/magento cache:clean config
```

### 5. Index Products

```bash
# Test ChromaDB connection first
php bin/magento productrecommendation:connection:test

# Index all products
php bin/magento productrecommendation:index:products

# Or use Magento indexer
php bin/magento indexer:reindex navindbhudiya_product_embedding
```

---

## Verification

### 1. Test ChromaDB Connection

```bash
php bin/magento productrecommendation:connection:test
```

Expected output:
```
Testing ChromaDB connection...
✓ ChromaDB is reachable
✓ Collection 'magento_products' exists
✓ Connection successful!
```

### 2. Test Product Indexing

```bash
# Check indexer status
php bin/magento indexer:status navindbhudiya_product_embedding

# Test indexing a single product
php bin/magento productrecommendation:index:products --product-ids=1
```

### 3. Get Recommendations

```bash
# Get similar products for product ID 1
php bin/magento productrecommendation:similar:get 1
```

### 4. Frontend Verification

1. Navigate to any product page
2. Check Related Products section
3. Products should appear (may need to refresh cache)

### 5. Admin Panel Check

1. Login to Magento Admin
2. Navigate to: **Stores → Configuration → NavinDBhudiya → Product Recommendation**
3. Verify all settings are visible

---

## Docker Setup (Optional)

For complete Docker-based development environment:

### 1. Clone Repository with Docker Config

```bash
git clone https://github.com/navindbhudiya-aws/magento2-ai-product-recommendations.git
cd magento2-ai-product-recommendations/docker
```

### 2. Start Services

```bash
# Start ChromaDB only
docker-compose -f docker-compose.chromadb.yml up -d

# Or start all services (including embedding service)
docker-compose up -d
```

### 3. Verify Services

```bash
# Check running containers
docker-compose ps

# Test ChromaDB
curl http://localhost:8000/api/v1/heartbeat

# View logs
docker-compose logs -f chromadb
```

### 4. Warden Integration

Copy Warden configuration:

```bash
# Copy to your Magento project
cp docker/warden-env.yml /path/to/magento/.warden/warden-env.yml

# Start Warden environment
cd /path/to/magento
warden env up -d

# Check services
docker ps | grep -E "chromadb|embedding"
```

---

## Troubleshooting Installation

### Composer Install Fails

```bash
# Clear Composer cache
composer clear-cache

# Update Composer
composer self-update

# Try again with verbose output
composer require navindbhudiya/module-product-recommendation -vvv
```

### Module Not Found After Installation

```bash
# Regenerate autoloader
composer dump-autoload

# Clear generated files
rm -rf generated/code/* generated/metadata/*

# Run setup again
php bin/magento setup:upgrade
```

### ChromaDB Connection Issues

```bash
# Test if ChromaDB is accessible
curl -v http://localhost:8000/api/v1/heartbeat

# Check Docker logs
docker logs chromadb

# Restart ChromaDB
docker restart chromadb
```

### Database Errors

```bash
# Reset module setup version
mysql -u root -p magento -e "DELETE FROM setup_module WHERE module='NavinDBhudiya_ProductRecommendation';"

# Re-run setup
php bin/magento setup:upgrade
```

### Permission Errors

```bash
# Fix Magento permissions
cd /path/to/magento2
find var generated vendor pub/static pub/media app/etc -type f -exec chmod g+w {} +
find var generated vendor pub/static pub/media app/etc -type d -exec chmod g+ws {} +
chown -R :www-data .
```

---

## Uninstallation

If you need to remove the module:

```bash
# Disable module
php bin/magento module:disable NavinDBhudiya_ProductRecommendation

# Remove via Composer
composer remove navindbhudiya/module-product-recommendation

# Or manually delete
rm -rf app/code/NavinDBhudiya/ProductRecommendation

# Clean up database (optional)
php bin/magento setup:upgrade

# Or manually drop tables
mysql -u root -p magento -e "DROP TABLE IF EXISTS navindbhudiya_customer_profile, navindbhudiya_llm_ranking;"

# Clear cache
php bin/magento cache:flush
php bin/magento setup:di:compile
```

---

## Next Steps

- **[Configuration Guide](Configuration.md)** - Configure module settings
- **[Quick Start Guide](Quick-Start.md)** - Get started quickly
- **[Usage Examples](Usage-Examples)** - Integration examples
- **[CLI Commands](CLI-Commands)** - Command reference

---

## Need Help?

- Check [Troubleshooting Guide](Troubleshooting)
- Open an [Issue on GitHub](https://github.com/navindbhudiya-aws/magento2-ai-product-recommendations/issues)
- Email: navindbhudiya@gmail.com
