# SplitPay

[Try SplitPay online](https://bipashabi.github.io/SplitPay/#/home)

SplitPay lets you break a large bill into smaller payments and track what’s left to pay. You can try the whole process without moving any real money.

## What you can do

- **Plan a payment.** Split a bill evenly or pay up to ₹1,999 at a time. For example, a ₹7,500 bill splits evenly into four payments of ₹1,875.
- **Track each payment.** View one QR code at a time, mark each part as paid and see the remaining balance.
- **Check what the merchant received.** Match payments against a simulated statement and spot missing credits, even when the customer has marked the bill as paid.
- **Try it as a guest** or sign in with Google or email.

## Run locally

With [Git](https://git-scm.com/downloads) and [Node.js](https://nodejs.org/) installed, run these commands in a terminal.

```sh
git clone https://github.com/BipashaBi/SplitPay.git
cd SplitPay
npx --yes serve@14 . -l tcp://localhost:4173
```

Open [http://localhost:4173](http://localhost:4173). Press **Ctrl+C** in the terminal to stop the server.

Local sign-in uses the same Firebase accounts as the live site. To explore without creating an account, choose **Continue as guest**.
