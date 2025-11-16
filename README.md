# 🛍️ Sale Alert - Shopping Wishlist Tracker

A beautiful, modern, and responsive one-page web application to track items you want to buy and get notified when they go on sale below your target price.

## ✨ Features

- **Beautiful Modern UI**: Clean, sleek design with gradient backgrounds and smooth animations
- **Responsive Design**: Works perfectly on desktop, tablet, and mobile devices
- **Real-time Updates**: Instantly see your wishlist as you add items
- **Local Storage**: All data persists in your browser (client-side)
- **Accessibility**: Full ARIA labels and keyboard navigation support
- **SEO Optimized**: Proper meta tags for search engines and social sharing
- **No Dependencies**: Pure HTML, CSS, and JavaScript - no frameworks needed

## 🎯 What You Can Track

For each item, you can save:
- Item name
- Current price
- Target price (alert threshold)
- Store name
- Product URL
- Automatic savings calculation

## 🚀 Deployment Options

### Option 1: GitHub Pages (Recommended for Static Hosting)

#### Quick Deploy from Local Machine

1. **Ensure you're on the correct branch:**
   ```bash
   git checkout claude/sale-alert-website-01HXKt1dRPHVrENZNnh9rBct
   ```

2. **Commit and push your changes:**
   ```bash
   git add .
   git commit -m "Add sale alert website"
   git push -u origin claude/sale-alert-website-01HXKt1dRPHVrENZNnh9rBct
   ```

3. **Enable GitHub Pages:**
   - Go to your repository on GitHub
   - Click **Settings** → **Pages**
   - Under "Source", select your branch: `claude/sale-alert-website-01HXKt1dRPHVrENZNnh9rBct`
   - Click **Save**
   - Your site will be live at: `https://[username].github.io/[repository-name]/`

#### Alternative: Deploy to `gh-pages` branch

```bash
# Create and checkout gh-pages branch
git checkout --orphan gh-pages

# Add and commit the index.html
git add index.html
git commit -m "Deploy to GitHub Pages"

# Push to gh-pages
git push -u origin gh-pages

# Go back to your main branch
git checkout claude/sale-alert-website-01HXKt1dRPHVrENZNnh9rBct
```

Then enable GitHub Pages from the `gh-pages` branch in repository settings.

### Option 2: AWS Lambda + API Gateway

For a serverless deployment with potential backend integration:

#### Step 1: Create Lambda Function

1. **Create a new Lambda function in AWS Console:**
   - Runtime: Node.js 18.x or later
   - Function name: `sale-alert-website`

2. **Lambda Function Code:**

```javascript
exports.handler = async (event) => {
    const fs = require('fs');
    const path = require('path');

    // Read the HTML file
    const html = `[PASTE YOUR index.html CONTENT HERE]`;

    return {
        statusCode: 200,
        headers: {
            'Content-Type': 'text/html',
        },
        body: html
    };
};
```

#### Step 2: Create API Gateway

1. Create a new **HTTP API** in API Gateway
2. Add a route: `GET /` → Link to your Lambda function
3. Deploy the API
4. Your website will be available at the API Gateway URL

#### Step 3: (Optional) Add Custom Domain

1. Use **Route 53** or **CloudFront** for a custom domain
2. Create an SSL certificate in **AWS Certificate Manager**
3. Configure CloudFront distribution pointing to API Gateway

### Option 3: Simple Local Development

Just open the file in your browser:

```bash
# On Linux/Mac
open index.html

# On Windows
start index.html

# Or use Python's built-in server
python -m http.server 8000
# Then visit: http://localhost:8000
```

### Option 4: Other Static Hosting Services

Upload `index.html` to any of these services:

- **Netlify**: Drag and drop the file to netlify.com/drop
- **Vercel**: Deploy with Vercel CLI or web interface
- **Cloudflare Pages**: Deploy via Git or direct upload
- **AWS S3 + CloudFront**: Host as static website
- **Azure Static Web Apps**: Deploy via GitHub Actions

## 📱 How to Use

1. **Add Items to Your Wishlist:**
   - Fill in the item name, current price, and target price
   - Optionally add store name and product URL
   - Click "Add to Wishlist"

2. **View Your Wishlist:**
   - See all tracked items with their details
   - View potential savings for each item
   - Click product links to visit the store

3. **Manage Items:**
   - Remove items when no longer needed
   - All data is saved automatically in your browser

## 🔮 Future Enhancements

This is currently a client-side application. Future versions could include:

- **Backend Integration**: Connect to AWS Lambda, Firebase, or Node.js backend
- **Email Notifications**: Automatic alerts when prices drop
- **Price Tracking API**: Integration with price tracking services (e.g., Keepa, CamelCamelCamel)
- **User Authentication**: Multi-user support with login
- **Price History Charts**: Visualize price trends over time
- **Browser Extension**: Quick add from any shopping website

## 🛠️ Technical Details

- **Framework**: Vanilla JavaScript (no dependencies)
- **Storage**: Browser localStorage
- **Styling**: Custom CSS with CSS Grid and Flexbox
- **Responsive**: Mobile-first design with media queries
- **Accessibility**: WCAG 2.1 compliant with ARIA labels
- **Browser Support**: All modern browsers (Chrome, Firefox, Safari, Edge)

## 🔒 Privacy & Security

- All data is stored locally in your browser
- No data is sent to external servers
- No cookies or tracking
- Works completely offline after initial load
- XSS protection with HTML escaping

## 📄 License

This project is open source and available for personal and commercial use.

## 🤝 Contributing

Feel free to fork, modify, and enhance this project for your needs!

---

**Built with ❤️ for deal hunters everywhere**
