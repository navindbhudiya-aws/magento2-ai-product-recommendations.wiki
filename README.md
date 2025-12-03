# Wiki Pages for GitHub - v1.0.0

This directory contains all wiki pages ready to upload to GitHub Wiki.

## Files Generated

✅ **Home.md** - Main landing page with overview
✅ **Quick-Start.md** - 10-minute quick start guide
✅ **Installation.md** - Complete installation instructions
✅ **Configuration.md** - Comprehensive configuration guide
✅ **Changelog.md** - Version 1.0.0 consolidated changelog
✅ **_Sidebar.md** - Navigation sidebar for wiki

## How to Upload to GitHub Wiki

### Method 1: Clone and Push (Recommended)

```bash
# Navigate to wiki directory
cd app/code/NavinDBhudiya/ProductRecommendation/wiki

# Clone your wiki repository
git clone https://github.com/navindbhudiya-aws/magento2-ai-product-recommendations.wiki.git temp-wiki

# Copy files to wiki repo
cp *.md temp-wiki/

# Commit and push
cd temp-wiki
git add .
git commit -m "Release v1.0.0 - Complete wiki documentation"
git push origin master

# Cleanup
cd ..
rm -rf temp-wiki

echo "✅ Wiki uploaded successfully!"
echo "Visit: https://github.com/navindbhudiya-aws/magento2-ai-product-recommendations/wiki"
```

### Method 2: Manual Upload (via GitHub Web)

1. Go to your repository: https://github.com/navindbhudiya-aws/magento2-ai-product-recommendations
2. Click on **"Wiki"** tab
3. For each file:
   - Click **"New Page"** or **"Edit"** (for existing pages)
   - Page name should be the filename without `.md` (e.g., `Home`, `Quick-Start`)
   - Copy content from the `.md` file
   - Click **"Save Page"**

### Method 3: Use the Upload Script

```bash
cd app/code/NavinDBhudiya/ProductRecommendation
chmod +x upload-wiki.sh
./upload-wiki.sh
```

## Page Structure

```
Home.md                 → Wiki homepage
├── Quick-Start.md      → Fast setup guide
├── Installation.md     → Detailed installation
├── Configuration.md    → All configuration options
├── Changelog.md        → Version history
└── _Sidebar.md         → Navigation menu
```

## Wiki URLs (After Upload)

- Home: `https://github.com/navindbhudiya-aws/magento2-ai-product-recommendations/wiki`
- Quick Start: `https://github.com/navindbhudiya-aws/magento2-ai-product-recommendations/wiki/Quick-Start`
- Installation: `https://github.com/navindbhudiya-aws/magento2-ai-product-recommendations/wiki/Installation`
- Configuration: `https://github.com/navindbhudiya-aws/magento2-ai-product-recommendations/wiki/Configuration`
- Changelog: `https://github.com/navindbhudiya-aws/magento2-ai-product-recommendations/wiki/Changelog`

## Verification

After uploading, verify:
1. All pages are accessible
2. Internal links work correctly
3. Sidebar navigation appears
4. Images display (if any added later)
5. Code blocks render properly

## Updating Wiki Later

To update any page:

```bash
# Clone wiki
git clone https://github.com/navindbhudiya-aws/magento2-ai-product-recommendations.wiki.git

# Edit files
cd magento2-ai-product-recommendations.wiki
nano Home.md  # or any other page

# Commit and push
git add .
git commit -m "Update documentation"
git push origin master
```

## Tips

- **Markdown Preview**: Use VS Code or GitHub preview to check formatting
- **Links**: Use `[Page Title](Page-Name)` for internal links
- **Images**: Upload to `/images/` in wiki repo, reference as `![Alt](images/file.png)`
- **Code Blocks**: Use triple backticks with language identifier

## Need Help?

If you encounter issues uploading:
1. Ensure you have write access to the repository
2. Check if wiki is enabled in repository settings
3. Verify git credentials are configured
4. Try the manual method via GitHub web interface

---

**Generated for**: v1.0.0 Release
**Date**: 2025
**Author**: Navin D. Bhudiya