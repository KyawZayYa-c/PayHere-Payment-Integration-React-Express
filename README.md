# PayHere Payment Integration

This project is an implementation of the **PayHere Payment Gateway** using React (Frontend) and Express.js (Backend).

## 🚀 Features
* **Sandbox Testing:** Securely test your payment integration in the PayHere Sandbox environment.
* **Hash Generation:** Secure hash generation handled on the backend.
* **Notification Handling:** Server-side verification for payment status updates.

## 🛠 Tech Stack
* **Frontend:** React.js
* **Backend:** Node.js, Express.js
* **Security:** Crypto (MD5 Hashing)

## Frontend Configuration
* **Ensure your payment object has the following settings**

## Frontend Implementation
// Frontend Configuration
const payment = {
  sandbox: true, // Set to true for testing
  merchant_id: "YOUR_MERCHANT_ID",
  notify_url: "YOUR_PUBLIC_URL/payment/notify", 
  // ... other order details (amount, currency, etc.)
};

## Sandbox Testing Guide
| Card Type    | Test Card Number |
|--------------|------------------|
| Visa         | 4916217501611292 |
| MasterCard   | 5307732125531191 |
| AMEX         | 346781005510225  |

Note: Using any other card number will result in a ***Payment Declined** status.

## ⚙️ Setup Instructions

### Backend Configuration
```bash
# 1. Update merchant_id and merchant_secret in your backend code
# 2. Install dependencies
npm install

# 3. Start the server
npm start

