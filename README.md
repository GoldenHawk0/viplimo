# VIP Limo — viplimo.ca

Production-ready luxury limousine booking website.

## Prerequisites
- Node.js 18+
- npm

## Installation (3 commands)

```bash
npm install
node server/server.js
# Open http://localhost:3000
```

## Admin Panel
- URL: http://localhost:3000/admin/login.html
- Default credentials: `admin` / `VipLimo2025!`
- **Change immediately** via Admin → Settings → Change Password

## Stripe Setup
1. Log in to Admin panel
2. Go to Settings & API Keys
3. Enter your Stripe Publishable and Secret keys
4. Save — payments will activate immediately

## Email Setup
1. In Admin → Settings, enter your SMTP credentials
2. Test with a booking submission

## Deploy to Shared Hosting (cPanel / VPS)
```bash
# Upload entire folder to server
npm install --production
# Use PM2 or forever to keep alive:
npm install -g pm2
pm2 start server/server.js --name viplimo
pm2 save
```
Point your domain to port 3000 via a reverse proxy (nginx/Apache).

## File Structure
```
viplimo/
├── index.html          # Home page
├── fleet.html          # Fleet page
├── booking.html        # Booking form
├── confirmation.html   # Booking confirmation
├── about.html          # About & Contact
├── assets/
│   ├── css/style.css   # Main stylesheet
│   ├── js/main.js      # Navigation, utilities
│   ├── js/booking.js   # Booking form logic
│   ├── js/map.js       # Leaflet map + OSRM routing
│   └── img/            # Vehicle images (add your own)
├── admin/
│   ├── login.html
│   ├── dashboard.html
│   ├── assets/
│   │   ├── css/admin.css
│   │   └── js/admin.js
│   └── config/
│       └── admin_credentials_CHANGE_ME.txt
├── server/
│   ├── server.js
│   ├── routes/
│   ├── db/
│   └── config/
├── package.json
└── .gitignore
```
