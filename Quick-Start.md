# Quick Start Guide

Get your AI-powered product recommendations running in 10 minutes!

## Prerequisites

Before starting, ensure you have:
- Magento 2.4.6+ installed
- PHP 8.1+ with `json`, `curl`, `openssl` extensions
- Access to install packages via Composer
- ChromaDB server (we'll set this up)

---

## Step 1: Install ChromaDB (5 minutes)

### Using Docker (Recommended)

```bash
# Start ChromaDB server
docker run -d \
  --name chromadb \
  -p 8000:8000 \
  -v chromadb_data:/chroma/chroma \
  chromadb/chroma:latest

# Verify it's running
curl http://localhost:8000/api/v1/heartbeat
# Should return: {"nanosecond heartbeat": ...}
```

### Using Python (Alternative)

```bash
pip install chromadb
chroma run --host 0.0.0.0 --port 8000
```

---

## Step 2: Install Module (3 minutes)

```bash
# Navigate to Magento root
cd /path/to/magento2

# Install via Composer
composer require navindbhudiya/module-product-recommendation

# Enable module
php bin/magento module:enable NavinDBhudiya_ProductRecommendation

# Run setup
php bin/magento setup:upgrade
php bin/magento setup:di:compile
php bin/magento cache:flush
```

---

## Step 3: Configure Module (2 minutes)

### Via Admin Panel

1. Login to Magento Admin
2. Navigate to: **Stores → Configuration → NavinDBhudiya → Product Recommendation**
3. Configure:
   - **Enable Module**: Yes
   - **ChromaDB Host**: `http://localhost:8000`
   - **Collection Name**: `magento_products`
   - **Max Recommendations**: `10`

4. Click **Save Config**

### Via CLI (Faster)

```bash
php bin/magento config:set product_recommendation/general/enabled 1
php bin/magento config:set product_recommendation/chromadb/host "http://localhost:8000"
php bin/magento config:set product_recommendation/chromadb/collection_name "magento_products"
php bin/magento cache:flush
```

---

## Step 4: Index Products (1-5 minutes)

```bash
# Index all products to ChromaDB
php bin/magento productrecommendation:index:products

# You should see:
# Indexing products...
# Indexed 100/500 products...
# Successfully indexed 500 products
```

---

## Step 5: Test It! (1 minute)

### Test Similar Products

```bash
# Get recommendations for product ID 1
php bin/magento productrecommendation:similar:get 1
```

Expected output:
```
Similar products for Product ID 1:
+------------+----------------------------------+-------+
| Product ID | Name                             | Score |
+------------+----------------------------------+-------+
| 45         | Similar Product Name             | 0.89  |
| 67         | Another Similar Product          | 0.85  |
| 23         | Related Item                     | 0.82  |
+------------+----------------------------------+-------+
```

### View on Frontend

1. Navigate to any product page on your store
2. Scroll to "Related Products" section
3. You should see AI-powered recommendations!

---

## What's Next?

### Enable Advanced Features

#### 1. LLM Re-ranking (Optional)

Enhance recommendations with AI intelligence:

```bash
# Configure Claude AI
php bin/magento config:set product_recommendation/llm/enabled 1
php bin/magento config:set product_recommendation/llm/provider "claude"
php bin/magento config:set product_recommendation/llm/api_key "your-api-key"
```

#### 2. Personalization

Enable behavior tracking:

```bash
php bin/magento config:set product_recommendation/personalization/enabled 1
php bin/magento config:set product_recommendation/tracking/track_views 1
php bin/magento config:set product_recommendation/tracking/track_purchases 1
```

#### 3. Add Widget to Homepage

Admin Panel → Content → Pages → Home Page → Edit

Add this widget:
```
{{widget type="NavinDBhudiya\ProductRecommendation\Block\Widget\PersonalizedProducts"
  title="Recommended For You"
  max_products="8"}}
```

### Learn More

- **[Configuration Guide](Configuration.md)** - All configuration options
- **[Usage Examples](Usage-Examples)** - Integration examples
- **[CLI Commands](CLI-Commands)** - Complete CLI reference
- **[API Reference](API-Reference)** - REST & GraphQL APIs

---

## Common Quick Start Issues

### ChromaDB Connection Failed

```bash
# Test connection
php bin/magento productrecommendation:connection:test

# If fails, check ChromaDB is running:
curl http://localhost:8000/api/v1/heartbeat
```

### No Products Indexed

```bash
# Clear and re-index
php bin/magento productrecommendation:collection:clear
php bin/magento productrecommendation:index:products
```

### Module Not Showing

```bash
# Verify module is enabled
php bin/magento module:status NavinDBhudiya_ProductRecommendation

# Clear cache
php bin/magento cache:flush
```

---

## Need Help?

- Check the [Troubleshooting Guide](Troubleshooting)
- Open an [Issue on GitHub](https://github.com/navindbhudiya-aws/magento2-ai-product-recommendations/issues)
- Email: navindbhudiya@gmail.com

---

**Congratulations!** You now have AI-powered product recommendations running on your store! 🎉
