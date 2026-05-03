# PayNow Store

A simple online store built with a **C# ASP.NET Core Web API backend** and a **React frontend**, integrated with the **Paynow payments gateway** for checkout.

## Stack

- Backend: ASP.NET Core 8 Web API
- Database: SQLite
- Auth: JWT + ASP.NET password hashing
- Frontend: React + Vite
- Payments: Paynow initiate transaction, callback validation, and status polling

## Features

- Product catalog with seeded store items
- Register and login before checkout
- Cart add, update, and remove flows
- Checkout endpoint that redirects the buyer to Paynow
- Paynow callback endpoint with SHA512 hash validation
- Order history page with manual payment-status refresh via Paynow `pollurl`

## Project Structure

- [backend/PayNowStore.Api/Program.cs](C:/Users/MUX/Downloads/PAYNOW/backend/PayNowStore.Api/Program.cs)
- [backend/PayNowStore.Api/Controllers](C:/Users/MUX/Downloads/PAYNOW/backend/PayNowStore.Api/Controllers)
- [backend/PayNowStore.Api/Services/PaynowService.cs](C:/Users/MUX/Downloads/PAYNOW/backend/PayNowStore.Api/Services/PaynowService.cs)
- [frontend/src/App.jsx](C:/Users/MUX/Downloads/PAYNOW/frontend/src/App.jsx)

## Backend Setup

1. Install the .NET 8 SDK on your machine.
2. Open `backend/PayNowStore.sln`.
3. Update [backend/PayNowStore.Api/appsettings.json](C:/Users/MUX/Downloads/PAYNOW/backend/PayNowStore.Api/appsettings.json):
   - `Jwt:Key`
   - `Paynow:IntegrationId`
   - `Paynow:IntegrationKey`
   - `Paynow:ReturnUrl`
   - `Paynow:ResultUrl`
4. Run:

```powershell
cd backend\PayNowStore.Api
dotnet restore
dotnet run
```

The API defaults to `http://localhost:5155` and `https://localhost:7155`.

## Frontend Setup

1. Copy [frontend/.env.example](C:/Users/MUX/Downloads/PAYNOW/frontend/.env.example) to `.env`.
2. Run:

```powershell
cd frontend
npm install
npm run dev
```

The frontend runs on `http://localhost:5173`.

## Paynow Notes

This project follows the official Paynow flow:

- Initiate transaction: `POST /interface/initiatetransaction`
- Hashing: concatenate values, append integration key, SHA512, uppercase hex
- Store `pollurl` after initiation
- Validate hashes on inbound callback messages
- Poll status with an empty `POST` to the stored `pollurl`

Official references used:

- [Initiate a transaction](https://developers.paynow.co.zw/docs/initiate_transaction.html)
- [Generating Hash](https://developers.paynow.co.zw/docs/generating_hash.html)
- [Validating inbound hash](https://developers.paynow.co.zw/docs/validating_hash.html)
- [Polling for status](https://developers.paynow.co.zw/docs/polling_status.html)

## Testing

Backend test file:

- [backend/PayNowStore.Api.Tests/Services/PaynowServiceTests.cs](C:/Users/MUX/Downloads/PAYNOW/backend/PayNowStore.Api.Tests/Services/PaynowServiceTests.cs)

Suggested manual test flow:

1. Register a buyer account.
2. Add products to cart.
3. Checkout and confirm redirect to the Paynow sandbox page.
4. Complete or simulate payment with sandbox credentials.
5. Confirm the callback updates the order.
6. Use the Orders page refresh button to poll the latest payment state.

## Submission Checklist

- Push the repository to GitHub
- Host frontend and backend
- Replace placeholder Paynow credentials with your sandbox values
- Test the full register -> cart -> checkout -> callback -> poll flow
