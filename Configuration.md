# Configuration Guide

Complete configuration reference for the AI-Powered Product Recommendation module.

---

## Table of Contents

1. [Admin Configuration](#admin-configuration)
2. [ChromaDB Settings](#chromadb-settings)
3. [Embedding Provider](#embedding-provider)
4. [LLM Configuration](#llm-configuration)
5. [Recommendation Settings](#recommendation-settings)
6. [Personalization & Tracking](#personalization--tracking)
7. [Caching Configuration](#caching-configuration)
8. [CLI Configuration](#cli-configuration)
9. [Advanced Settings](#advanced-settings)

---

## Admin Configuration

Access configuration: **Stores → Configuration → NavinDBhudiya → Product Recommendation**

---

## ChromaDB Settings

### Basic Connection

| Setting | Config Path | Default | Description |
|---------|-------------|---------|-------------|
| **ChromaDB Host** | `product_recommendation/chromadb/host` | `http://localhost` | ChromaDB server URL |
| **ChromaDB Port** | `product_recommendation/chromadb/port` | `8000` | ChromaDB server port |
| **Collection Name** | `product_recommendation/chromadb/collection_name` | `magento_products` | ChromaDB collection name |
| **Connection Timeout** | `product_recommendation/chromadb/timeout` | `30` | Connection timeout (seconds) |
| **Enable SSL** | `product_recommendation/chromadb/ssl_enabled` | `No` | Use HTTPS for connection |

#### CLI Configuration

```bash
# Basic ChromaDB setup
php bin/magento config:set product_recommendation/chromadb/host "http://chromadb.example.com"
php bin/magento config:set product_recommendation/chromadb/port 8000
php bin/magento config:set product_recommendation/chromadb/collection_name "magento_products"
php bin/magento config:set product_recommendation/chromadb/timeout 30

# For SSL connection
php bin/magento config:set product_recommendation/chromadb/ssl_enabled 1
php bin/magento config:set product_recommendation/chromadb/host "https://chromadb.example.com"
```

#### Connection Examples

**Local Docker**:
```
Host: http://localhost
Port: 8000
```

**Remote Server**:
```
Host: http://chromadb.yourcompany.com
Port: 8000
```

**Warden Environment**:
```
Host: http://chromadb
Port: 8000
```

---

## Embedding Provider

Configure how product text is converted to vectors.

### Provider Selection

| Setting | Config Path | Options | Description |
|---------|-------------|---------|-------------|
| **Embedding Provider** | `product_recommendation/embedding/provider` | `chromadb`, `custom` | Which service generates embeddings |
| **Embedding Service URL** | `product_recommendation/embedding/service_url` | - | Custom embedding service URL |
| **Embedding Model** | `product_recommendation/embedding/model` | `all-MiniLM-L6-v2` | Model for text embeddings |
| **Embedding Dimensions** | `product_recommendation/embedding/dimensions` | `384` | Vector dimensions (read-only) |

#### CLI Configuration

```bash
# Use ChromaDB embedding (default)
php bin/magento config:set product_recommendation/embedding/provider "chromadb"

# Use custom embedding service
php bin/magento config:set product_recommendation/embedding/provider "custom"
php bin/magento config:set product_recommendation/embedding/service_url "http://embedding-service:8001"

# Set model (if supported)
php bin/magento config:set product_recommendation/embedding/model "all-MiniLM-L6-v2"
```

### Supported Models

| Model | Dimensions | Speed | Quality | Use Case |
|-------|------------|-------|---------|----------|
| `all-MiniLM-L6-v2` | 384 | Fast | Good | Default, general purpose |
| `all-mpnet-base-v2` | 768 | Medium | Better | Higher quality needed |
| `paraphrase-multilingual` | 384 | Fast | Good | Multi-language stores |

---

## LLM Configuration

Optional: Use Large Language Models for intelligent re-ranking.

### Enable LLM

| Setting | Config Path | Default | Description |
|---------|-------------|---------|-------------|
| **Enable LLM Ranking** | `product_recommendation/llm/enabled` | `No` | Use LLM for re-ranking |
| **LLM Provider** | `product_recommendation/llm/provider` | `claude` | Claude or OpenAI |
| **API Key** | `product_recommendation/llm/api_key` | - | Provider API key (encrypted) |
| **Model Name** | `product_recommendation/llm/model` | `claude-3-sonnet-20240229` | Specific model to use |
| **Max Tokens** | `product_recommendation/llm/max_tokens` | `1000` | Response token limit |
| **Temperature** | `product_recommendation/llm/temperature` | `0.7` | Creativity (0.0-1.0) |

#### CLI Configuration

```bash
# Enable LLM with Claude
php bin/magento config:set product_recommendation/llm/enabled 1
php bin/magento config:set product_recommendation/llm/provider "claude"
php bin/magento config:set product_recommendation/llm/api_key "sk-ant-..."
php bin/magento config:set product_recommendation/llm/model "claude-3-sonnet-20240229"

# Or use OpenAI
php bin/magento config:set product_recommendation/llm/provider "openai"
php bin/magento config:set product_recommendation/llm/api_key "sk-..."
php bin/magento config:set product_recommendation/llm/model "gpt-4"

# Adjust parameters
php bin/magento config:set product_recommendation/llm/max_tokens 1000
php bin/magento config:set product_recommendation/llm/temperature 0.7
```

### Supported LLM Models

#### Claude (Anthropic)
- `claude-3-opus-20240229` - Most capable, slower
- `claude-3-sonnet-20240229` - Balanced (recommended)
- `claude-3-haiku-20240307` - Fastest, most affordable

#### OpenAI
- `gpt-4` - Most capable
- `gpt-4-turbo` - Faster, cheaper
- `gpt-3.5-turbo` - Fast, affordable

---

## Recommendation Settings

### General Settings

| Setting | Config Path | Default | Description |
|---------|-------------|---------|-------------|
| **Enable Module** | `product_recommendation/general/enabled` | `Yes` | Master enable switch |
| **Max Recommendations** | `product_recommendation/general/max_recommendations` | `10` | Maximum products to return |
| **Similarity Threshold** | `product_recommendation/general/similarity_threshold` | `0.7` | Minimum similarity score (0.0-1.0) |
| **Enable Diversity** | `product_recommendation/general/enable_diversity` | `Yes` | Filter redundant suggestions |
| **Diversity Threshold** | `product_recommendation/general/diversity_threshold` | `0.85` | Similarity for "too similar" |
| **Debug Mode** | `product_recommendation/general/debug_mode` | `No` | Enable detailed logging |

#### CLI Configuration

```bash
# Basic settings
php bin/magento config:set product_recommendation/general/enabled 1
php bin/magento config:set product_recommendation/general/max_recommendations 10
php bin/magento config:set product_recommendation/general/similarity_threshold 0.7

# Diversity filtering
php bin/magento config:set product_recommendation/general/enable_diversity 1
php bin/magento config:set product_recommendation/general/diversity_threshold 0.85

# Enable debug mode
php bin/magento config:set product_recommendation/general/debug_mode 1
```

### Product Attributes for Embeddings

Select which attributes to include when generating embeddings:

| Setting | Config Path | Default | Description |
|---------|-------------|---------|-------------|
| **Attributes** | `product_recommendation/attributes/selected` | `name,description,short_description` | Comma-separated attribute codes |
| **Include Categories** | `product_recommendation/attributes/include_categories` | `Yes` | Add category names |
| **Include Brand** | `product_recommendation/attributes/include_brand` | `Yes` | Add brand/manufacturer |
| **Include SKU** | `product_recommendation/attributes/include_sku` | `No` | Add SKU to embedding |

#### CLI Configuration

```bash
# Select attributes
php bin/magento config:set product_recommendation/attributes/selected "name,description,short_description,color"
php bin/magento config:set product_recommendation/attributes/include_categories 1
php bin/magento config:set product_recommendation/attributes/include_brand 1
```

---

## Personalization & Tracking

### Enable Personalization

| Setting | Config Path | Default | Description |
|---------|-------------|---------|-------------|
| **Enable Personalization** | `product_recommendation/personalization/enabled` | `Yes` | Use customer behavior |
| **Tracking Cookie Name** | `product_recommendation/personalization/cookie_name` | `pr_tracking` | Cookie identifier |
| **Cookie Lifetime** | `product_recommendation/personalization/cookie_lifetime` | `365` | Days |
| **Min Interactions** | `product_recommendation/personalization/min_interactions` | `3` | Minimum for personalization |

#### CLI Configuration

```bash
php bin/magento config:set product_recommendation/personalization/enabled 1
php bin/magento config:set product_recommendation/personalization/cookie_name "pr_tracking"
php bin/magento config:set product_recommendation/personalization/cookie_lifetime 365
php bin/magento config:set product_recommendation/personalization/min_interactions 3
```

### Behavior Tracking

| Setting | Config Path | Default | Description |
|---------|-------------|---------|-------------|
| **Track Product Views** | `product_recommendation/tracking/track_views` | `Yes` | Log product page views |
| **Track Purchases** | `product_recommendation/tracking/track_purchases` | `Yes` | Log order completion |
| **Track Wishlist** | `product_recommendation/tracking/track_wishlist` | `Yes` | Log wishlist additions |
| **Track Cart Adds** | `product_recommendation/tracking/track_cart` | `Yes` | Log add to cart |

#### Behavior Weights

Adjust how much each action influences recommendations:

| Setting | Config Path | Default | Description |
|---------|-------------|---------|-------------|
| **View Weight** | `product_recommendation/weights/view` | `1.0` | Product view importance |
| **Cart Weight** | `product_recommendation/weights/cart` | `2.0` | Add to cart importance |
| **Purchase Weight** | `product_recommendation/weights/purchase` | `3.0` | Purchase importance |
| **Wishlist Weight** | `product_recommendation/weights/wishlist` | `2.5` | Wishlist importance |

#### CLI Configuration

```bash
# Enable tracking
php bin/magento config:set product_recommendation/tracking/track_views 1
php bin/magento config:set product_recommendation/tracking/track_purchases 1
php bin/magento config:set product_recommendation/tracking/track_wishlist 1
php bin/magento config:set product_recommendation/tracking/track_cart 1

# Adjust weights
php bin/magento config:set product_recommendation/weights/view 1.0
php bin/magento config:set product_recommendation/weights/cart 2.0
php bin/magento config:set product_recommendation/weights/purchase 3.0
php bin/magento config:set product_recommendation/weights/wishlist 2.5
```

---

## Caching Configuration

### Cache Settings

| Setting | Config Path | Default | Description |
|---------|-------------|---------|-------------|
| **Enable Caching** | `product_recommendation/cache/enabled` | `Yes` | Cache recommendations |
| **Cache Lifetime (TTL)** | `product_recommendation/cache/ttl` | `3600` | Cache duration (seconds) |
| **Cache Type** | `product_recommendation/cache/type` | `redis` | `redis` or `file` |
| **Cache Key Prefix** | `product_recommendation/cache/prefix` | `pr_` | Cache key prefix |

#### CLI Configuration

```bash
php bin/magento config:set product_recommendation/cache/enabled 1
php bin/magento config:set product_recommendation/cache/ttl 3600
php bin/magento config:set product_recommendation/cache/type "redis"
php bin/magento config:set product_recommendation/cache/prefix "pr_"
```

### Cache Management

```bash
# Clear recommendation cache
php bin/magento cache:clean product_recommendation

# Flush all cache
php bin/magento cache:flush

# Disable recommendation cache temporarily
php bin/magento config:set product_recommendation/cache/enabled 0
```

---

## CLI Configuration

Complete configuration via command line:

### Quick Setup Script

```bash
#!/bin/bash
# configure-recommendations.sh

# Enable module
php bin/magento config:set product_recommendation/general/enabled 1

# ChromaDB connection
php bin/magento config:set product_recommendation/chromadb/host "http://localhost"
php bin/magento config:set product_recommendation/chromadb/port 8000
php bin/magento config:set product_recommendation/chromadb/collection_name "magento_products"

# Basic settings
php bin/magento config:set product_recommendation/general/max_recommendations 10
php bin/magento config:set product_recommendation/general/similarity_threshold 0.7

# Enable personalization
php bin/magento config:set product_recommendation/personalization/enabled 1
php bin/magento config:set product_recommendation/tracking/track_views 1
php bin/magento config:set product_recommendation/tracking/track_purchases 1

# Caching
php bin/magento config:set product_recommendation/cache/enabled 1
php bin/magento config:set product_recommendation/cache/ttl 3600

# Clear cache
php bin/magento cache:clean config

echo "Configuration complete!"
```

Make executable and run:
```bash
chmod +x configure-recommendations.sh
./configure-recommendations.sh
```

---

## Advanced Settings

### Indexing Configuration

| Setting | Config Path | Default | Description |
|---------|-------------|---------|-------------|
| **Batch Size** | `product_recommendation/indexing/batch_size` | `100` | Products per batch |
| **Auto Index** | `product_recommendation/indexing/auto_index` | `Yes` | Index on product save |
| **Index Disabled Products** | `product_recommendation/indexing/include_disabled` | `No` | Include disabled products |
| **Index Out of Stock** | `product_recommendation/indexing/include_oos` | `Yes` | Include OOS products |

#### CLI Configuration

```bash
php bin/magento config:set product_recommendation/indexing/batch_size 100
php bin/magento config:set product_recommendation/indexing/auto_index 1
php bin/magento config:set product_recommendation/indexing/include_disabled 0
php bin/magento config:set product_recommendation/indexing/include_oos 1
```

### Circuit Breaker

Fault tolerance for external API calls:

| Setting | Config Path | Default | Description |
|---------|-------------|---------|-------------|
| **Enable Circuit Breaker** | `product_recommendation/circuit_breaker/enabled` | `Yes` | Fault tolerance |
| **Failure Threshold** | `product_recommendation/circuit_breaker/failure_threshold` | `5` | Failures before open |
| **Timeout** | `product_recommendation/circuit_breaker/timeout` | `60` | Reset timeout (seconds) |

---

## Configuration Validation

### Test Your Configuration

```bash
# Test ChromaDB connection
php bin/magento productrecommendation:connection:test

# View current configuration
php bin/magento config:show | grep product_recommendation

# Test recommendations
php bin/magento productrecommendation:similar:get 1
```

---

## Environment-Specific Configuration

### Development

```bash
# More verbose logging
php bin/magento config:set product_recommendation/general/debug_mode 1

# Shorter cache
php bin/magento config:set product_recommendation/cache/ttl 600

# Smaller batches for testing
php bin/magento config:set product_recommendation/indexing/batch_size 10
```

### Production

```bash
# Disable debug mode
php bin/magento config:set product_recommendation/general/debug_mode 0

# Longer cache
php bin/magento config:set product_recommendation/cache/ttl 7200

# Larger batches for efficiency
php bin/magento config:set product_recommendation/indexing/batch_size 500

# Enable all optimizations
php bin/magento config:set product_recommendation/cache/enabled 1
php bin/magento config:set product_recommendation/general/enable_diversity 1
```

---

## Next Steps

- [Usage Examples](Usage-Examples) - See how to use recommendations
- [CLI Commands](CLI-Commands) - Command reference
- [Troubleshooting](Troubleshooting) - Common issues

---

**Need Help?** Check the [Troubleshooting Guide](Troubleshooting) or open an [issue on GitHub](https://github.com/navindbhudiya-aws/magento2-ai-product-recommendations/issues).