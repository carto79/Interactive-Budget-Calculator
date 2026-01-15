# Taitt Fin Budget Calculator
### Your Wealth Snapshot

A free, privacy-first budget calculator powered by **Taitt Fin**. Fill out your budget and download as Excel or PDF without any data being saved to a server.

Capture your financial picture, one budget at a time.

## 🌟 Features

- ✅ **100% Private** - All calculations happen in your browser, nothing is sent to any server
- ✅ **Download Excel** - Export your budget as a fully-formatted Excel file
- ✅ **Print/Save PDF** - Print directly or save as PDF
- ✅ **Auto-calculating** - All totals calculate instantly as you type
- ✅ **Mobile Friendly** - Works perfectly on phones, tablets, and computers
- ✅ **No Installation** - Just open and use, no software needed
- ✅ **Free Forever** - Open source and completely free

## 📋 Budget Categories

- 💵 Income (salary, freelance, investments, etc.)
- 💰 Savings & Investments
- 🏠 Housing (mortgage/rent, utilities, maintenance)
- 💡 Utilities & Services
- 🍽️ Food & Dining
- 🚗 Transportation
- 🏥 Healthcare
- 👶 Children
- 💇 Personal Care
- 🐾 Pets
- 🎬 Entertainment
- 🎁 Gifts & Donations
- 💳 Debt Payments
- 🛡️ Insurance
- 📋 Miscellaneous

## 🚀 How to Use

### Live Demo
Visit the live calculator at: `https://yourusername.github.io/budget-calculator`

### Local Use
1. Download `index.html`
2. Open it in any web browser
3. Fill out your budget
4. Download as Excel or print as PDF

## 📦 Deploy to GitHub Pages (Free Hosting)

### Step 1: Create GitHub Repository
1. Go to [GitHub.com](https://github.com) and log in
2. Click the "+" in top right corner → "New repository"
3. Name it `budget-calculator` (or any name you want)
4. Make it **Public**
5. Click "Create repository"

### Step 2: Upload the File
1. Click "uploading an existing file"
2. Drag and drop `index.html` into the upload area
3. Click "Commit changes"

### Step 3: Enable GitHub Pages
1. Go to your repository settings (Settings tab)
2. Scroll down to "Pages" in the left sidebar
3. Under "Source", select "main" branch
4. Click "Save"
5. Wait 2-3 minutes for deployment

### Step 4: Access Your Calculator
Your calculator will be live at:
```
https://yourusername.github.io/budget-calculator/
```
Replace `yourusername` with your GitHub username and `budget-calculator` with your repository name.

## 🔒 Privacy & Security

- **No data collection** - Your budget information never leaves your browser
- **No cookies** - We don't track you or store anything
- **No server** - Runs entirely on your device
- **Open source** - All code is visible and auditable

## 💻 Technical Details

- **Pure HTML/CSS/JavaScript** - No frameworks or dependencies (except SheetJS for Excel export)
- **Client-side only** - Works offline after first load
- **Excel export** - Uses SheetJS library loaded from CDN
- **Print-friendly** - Optimized CSS for printing/PDF export

## 🛠️ Customization

To customize the budget categories, edit the `budgetCategories` object in the JavaScript section:

```javascript
const budgetCategories = {
    categoryName: {
        title: '💵 Category Name',
        items: [
            'Item 1',
            'Item 2',
            'Item 3'
        ]
    },
    // Add more categories...
};
```

## 📱 Browser Compatibility

Works on all modern browsers:
- ✅ Chrome/Edge (v90+)
- ✅ Firefox (v88+)
- ✅ Safari (v14+)
- ✅ Mobile browsers (iOS Safari, Chrome Mobile)

## 🤝 Contributing

Contributions are welcome! Feel free to:
- Report bugs
- Suggest new features
- Submit pull requests
- Improve documentation

## 📄 License

This project is open source and available under the MIT License.

## 🙏 Credits

- Excel export powered by [SheetJS](https://sheetjs.com/)
- Inspired by traditional budget worksheets and financial planning tools

## 💬 Support

If you find this tool helpful:
- ⭐ Star this repository
- 🍴 Fork it and create your own version
- 📢 Share it with others who might benefit

---

**Made with ❤️ by Taitt Fin**

*Your Wealth Snapshot - Capturing your financial picture, one budget at a time.*

© 2025 Taitt Fin. Open source under MIT License.
