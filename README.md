# Proj1

Basic ecommerce web page for learning system integration.

This project includes:
- Product CRUD using Supabase.
- Frontend using HTML, and JavaScript.
- Test payment checkout using PayMongo.
- Local backend using Node.js and Express.

## Accounts Needed

- Supabase: https://supabase.com/
- PayMongo: https://www.paymongo.com/products/accept-payments/payments-api

## Setup
- Install Extension/s: Live Server
- Install dependencies (just do npm install)

- Create a .env file. In the project root: PAYMONGO_SECRET_KEY=your_paymongo_test_secret_key_here
- Run Project: node server.js
- Backend URL: http://localhost:3000

### Notes
- localhost:5500 is the ecommerce page.
- localhost:3000 is the payment backend.
- If localhost:3000 shows Cannot GET /, that is normal unless a homepage route is added.
- The Buy button sends a request to http://localhost:3000/create-checkout.
#### Keep your PayMongo secret key only in .env, never in frontend JavaScript.
