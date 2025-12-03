# Magento 2 AI-Powered Product Recommendation Module

[![Magento 2](https://img.shields.io/badge/Magento-2.4.6+-orange.svg)](https://magento.com/)
[![PHP](https://img.shields.io/badge/PHP-8.1+-blue.svg)](https://php.net/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Version](https://img.shields.io/badge/Version-1.0.0-blue.svg)](Changelog.md)

Welcome to the official documentation for the **AI-Powered Product Recommendation Module** for Magento 2!

## What is This Module?

An advanced AI-powered product recommendation system that uses **ChromaDB vector database** and **Large Language Models (LLMs)** to provide intelligent, personalized product suggestions for your Magento 2 store.

## Quick Navigation

### Getting Started
- **[Quick Start Guide](Quick-Start.md)** - Get up and running in 10 minutes
- **[Installation Guide](Installation.md)** - Detailed installation instructions
- **[Configuration](Configuration.md)** - Configure the module for your store

### Usage & Integration
- **[Usage Examples](Usage-Examples)** - Frontend integration examples
- **[CLI Commands](CLI-Commands)** - Command-line reference
- **[API Reference](API-Reference)** - REST & GraphQL APIs

### Advanced Topics
- **[Architecture](Architecture)** - Module architecture and data flow
- **[Troubleshooting](Troubleshooting)** - Common issues and solutions
- **[Performance Tips](Performance-Tips)** - Optimization guide

### Reference
- **[Changelog](Changelog.md)** - Version history
- **[Requirements](Requirements)** - System requirements

---

## Key Features

### Core Capabilities
- **AI-Powered Recommendations** - Uses vector embeddings and semantic similarity
- **Multi-LLM Support** - Claude AI and OpenAI integration
- **ChromaDB Integration** - Fast, scalable vector database
- **Personalization** - Behavior-based recommendations (views, purchases, wishlist)
- **Real-time Updates** - Automatic indexing on product changes

### Recommendation Types
- Related Products (semantic similarity)
- Cross-sell (complementary products)
- Up-sell (premium alternatives)
- Personalized recommendations (behavior-based)
- Trending products (popularity-based)

### Technical Features
- GraphQL & REST API support
- Hyva theme compatible
- Intelligent caching with configurable TTL
- Circuit breaker for fault tolerance
- Diversity filtering
- Magento indexer integration
- Cron jobs for automated sync

---

## Quick Example

### Get Similar Products (CLI)
```bash
php bin/magento productrecommendation:similar:get 123
```

### Using Widget (CMS Page)
```
{{widget type="NavinDBhudiya\ProductRecommendation\Block\Widget\PersonalizedProducts"
  title="Recommended For You"
  max_products="8"}}
```

### GraphQL Query
```graphql
query {
  personalizedRecommendations(customerId: 123, maxResults: 10) {
    product_id
    sku
    name
    score
  }
}
```

---

## System Requirements

- **Magento**: 2.4.6+ (2.4.7 or 2.4.8 recommended)
- **PHP**: 8.1+ (8.2 or 8.3 recommended)
- **ChromaDB Server**: Latest version
- **LLM Provider** (optional): Claude AI or OpenAI

---

## Support & Community

- **Issues**: [GitHub Issues](https://github.com/navindbhudiya-aws/magento2-ai-product-recommendations/issues)
- **Email**: navindbhudiya@gmail.com
- **Repository**: [GitHub](https://github.com/navindbhudiya-aws/magento2-ai-product-recommendations)

---

## License

This module is licensed under the MIT License.

---

**Current Version**: 1.0.0 | **Author**: Navin D. Bhudiya | **Last Updated**: 2025
