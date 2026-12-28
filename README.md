# NovaCart — Render-ready demo storefront

A responsive, front-end e-commerce demo built with HTML, CSS and vanilla JavaScript.

## Deploy on Render

### Option A: Deploy from a GitHub repository
1. Create a GitHub repository named `novacart`.
2. Upload the contents of this folder (`index.html`, `render.yaml`, and `README.md`) to the repository root.
3. In Render, choose **New + → Blueprint** and connect the repository.
4. Render detects `render.yaml`. Review the service and click **Apply**.
5. When the deploy finishes, open the `.onrender.com` URL shown in your Render dashboard.

### Option B: Create a Static Site manually
1. Push this project to GitHub.
2. In Render, choose **New + → Static Site** and connect the repository.
3. Set the publish directory to `.`.
4. No build command is needed (or use `echo "No build step required"`).
5. Click **Create Static Site**.

## What is included
- Responsive storefront layout
- Product search and category filters
- Shopping cart with quantity and subtotal
- Demo-only checkout alert

## Important
This is a front-end demonstration. It does not include a backend, database, user accounts, order storage, or real payment processing. Product data and cart state are held in the browser and reset when the page is refreshed. Connect a secure backend and payment provider before accepting real orders.
