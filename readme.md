# Namma Kada Billing (நம்ம கடை பில்லிங்)

Namma Kada Billing is a modern, offline-first billing and inventory management application designed for small retail businesses such as grocery stores, medical shops, hardware stores, bakeries, textile shops, and other local businesses.

The application is built entirely using HTML, CSS, and JavaScript and runs directly in the browser without requiring a backend server or database. All business data is stored locally on the shop owner's device, making the software simple to deploy, easy to use, and highly portable.

Deployed Link: https://fftopper.github.io/Namma-Kada-Inventory-and-Billing-Software/

---

## Overview

Namma Kada Billing provides a complete solution for managing day-to-day retail operations, including:

- Secure shop login
- Product and inventory management
- Customer management
- Invoice generation
- Automatic stock updates
- Revenue analytics
- Backup and restore
- Print support

The application is designed to be lightweight, responsive, and production-ready, while maintaining an attractive and professional user interface.

---

## Features

### Shop Account Login

- First-time shop registration with shop name and password
- Password-protected access
- Dynamic branding using the shop's name
- Private local data storage for each shop

### Product Management

- Add products with:
  - Product name
  - Selling price
  - Stock quantity
  - Category
- View and manage product inventory
- Automatic stock deduction after billing

### Customer Management

- Add customer details
- Store customer names and phone numbers
- Select customers while generating invoices

### Billing and Invoice Generation

- Create invoices with multiple products
- Support walk-in customers
- Automatic total calculation
- Save invoices permanently

### Dashboard and Analytics

- Total products
- Total customers
- Total invoices
- Total revenue
- Monthly revenue chart based on actual invoice data

### Data Backup and Restore

- Export all business data as a JSON file
- Import previously saved backups

### Printing

- Print invoices and reports using the browser print function

### User Interface

- Glassmorphism design
- Animated particle background
- Responsive layout for desktop and tablet
- Professional and intuitive interface

---

## Screenshots

### Shop Account Login

![Shop Account](screenshots/Shop_Account.png)


### Dashboard

![Dashboard](screenshots/dashboard.png)


### Product Management

![Products](screenshots/products.png)


### Customer Management

![Customers](screenshots/Customers.png)


### Invoice Generation

![Invoice](screenshots/Invoice.png)


### Revenue Dashboard

![Revenue Dashboard](screenshots/Revenue_Dashboard.png)


---

## Technology Stack

| Technology | Purpose |
|----------|----------|
| HTML5 | Application structure |
| CSS3 | Styling and animations |
| JavaScript (ES6) | Business logic |
| localStorage | Persistent browser storage |
| Canvas API | Charts and animated background |

---

## Project Structure

```text
namma-kada-billing/
│
├── index.html
├── README.md
│
└── screenshots/
    ├── Shop_Account.png
    ├── dashboard.png
    ├── products.png
    ├── Customers.png
    ├── Invoice.png
    └── Revenue_Dashboard.png
```

## Installation

### Clone the repository

```bash
git clone https://github.com/ADHEJE/namma-kada-billing.git
cd namma-kada-billing
```

Open `index.html` in any modern web browser.

## Deployment

The application can be deployed directly to any static hosting platform, including:

- GitHub Pages
- Netlify
- Vercel
- Cloudflare Pages

### Deploying to GitHub Pages

1. Push the repository to GitHub.
2. Open the repository settings.
3. Navigate to Pages.
4. Select:
   - Branch: main
   - Folder: / (root)
5. Save the configuration.

Your application will be available at:

https://your-username.github.io/namma-kada-billing/

## Data Storage and Privacy

All data is stored locally in the browser using localStorage.

Stored information includes:

- Shop account credentials
- Products
- Customers
- Invoices
- Revenue information

### Important Notes

- Data remains available after closing the browser.
- Data is isolated per browser profile.
- Clearing browser storage removes all saved data.
- Export backups regularly to prevent data loss.

## Multi-Shop Support

The same deployed application can be used by multiple independent shops.

Each shop's data remains isolated because data is stored locally in each user's browser. No data overlap occurs between different devices or browser profiles.

## Backup and Restore

### Export Backup

Download all application data as a JSON file.

### Import Backup

Restore data from a previously exported backup.

This feature enables simple migration between devices and regular data backups.

## Ideal Use Cases

Namma Kada Billing is suitable for:

- Grocery stores
- Medical shops
- Hardware stores
- Textile shops
- Bakeries
- Mobile stores
- Stationery shops
- Small supermarkets

## Future Enhancements

Planned improvements include:

- GST and tax calculations
- Thermal printer receipt layout
- Barcode scanner integration
- Customer due and credit tracking
- Supplier management
- Purchase management
- Cloud synchronization
- Multi-device access
- Role-based authentication

## Version

Current release: v1.0.0

## 📄 License

This project is licensed under the MIT License.

## 👤 Author

B. Adheje

- GitHub: https://github.com/FFTOPPER
- 
- LinkedIn: https://www.linkedin.com/in/b-adheje/
- 
- Email: adhejebalaejie779@gmail.com

Namma Kada Billing is designed to provide small businesses with a reliable, elegant, and easy-to-use billing solution that works entirely within the browser.
