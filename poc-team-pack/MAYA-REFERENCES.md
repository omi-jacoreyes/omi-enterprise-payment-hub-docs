# Maya developer hub: the pages we use

Maya's docs live at [developers.maya.ph](https://developers.maya.ph). These are the pages this POC builds on, grouped by task. Before coding against an endpoint, open its page, check the path and fields, and record any difference from our docs in the ticket.

Keys, test card numbers and 3DS passwords are on Maya's Sandbox Credentials page. Read them there and put them in your own `.env` or Postman current values. Never copy them into this repo.

## Start here

| Page | Why |
|---|---|
| [Know before you code](https://developers.maya.ph/reference/know-before-you-code-1) | Maya's overview of products and terms |
| [API Environments](https://developers.maya.ph/reference/api-environments) | Sandbox and production base URLs |
| [Basic Authentication](https://developers.maya.ph/reference/basic-authentication) | `base64("<key>:")`; which calls take the public key and which take the secret key |
| [Sandbox Credentials and Cards](https://developers.maya.ph/reference/sandbox-credentials-and-cards) | Public sandbox keys per product (Vault and Pay with Maya are separate), test cards, 3DS passwords, sandbox wallet accounts |
| [How to Try Our Online Payment Endpoints](https://developers.maya.ph/reference/how-to-try-our-online-payment-endpoints) | Trying calls from the docs page |
| [Business Rules to Code for Online Payments](https://developers.maya.ph/reference/business-rules-to-code-for-online-payments) | Rules Maya expects every integration to follow |
| [Payment Statuses](https://developers.maya.ph/reference/payment-statuses) | Every status Maya returns; the source for EPH's status mapping (Tasks 4 and 7) |
| [Limits on API Requests](https://developers.maya.ph/reference/limits-on-api-requests) | Rate limits (not tested on shared public keys; AC5) |

## Cards with Maya Vault (Tasks 4, 6, 10, 11)

| Page | Used for |
|---|---|
| [One-Time Card Payment using Maya Vault](https://developers.maya.ph/reference/one-time-card-payment-using-maya-vault) | The new-card flow with 3DS (Task 6) |
| [Pay and Save a Card](https://developers.maya.ph/reference/pay-and-save-a-card) | Pay and save (Task 10) |
| [Save a Card Only](https://developers.maya.ph/reference/save-a-card-only) | Save-only with the ₱10 verification (Task 11) |
| [Pay using Vaulted Cards](https://developers.maya.ph/reference/pay-using-vaulted-cards) | Paying with a saved card (Task 10) |
| [Create Payment Token](https://developers.maya.ph/reference/createv1paymenttoken) | Tokenizing a card with the public key (the app, and the demo page in Task 20) |
| [Create Payment](https://developers.maya.ph/reference/createv1payment) | One-time card payment with a token |
| [Create Customer](https://developers.maya.ph/reference/createv1customer) | One Maya customer per shopper and merchant account |
| [Create Card of Customer](https://developers.maya.ph/reference/createv1customercard) | Linking a card to the customer |
| [Retrieve Cards of Customer](https://developers.maya.ph/reference/getv1customercards) | Listing a customer's cards |
| [Retrieve a Card of Customer](https://developers.maya.ph/reference/getv1customercardtoken) | Reading a card's state (`VERIFIED`) on return and in the card requery |
| [Delete a Card of Customer](https://developers.maya.ph/reference/deletev1customercardtoken) | Removing a card (Task 11) |
| [Create Customer Payment](https://developers.maya.ph/reference/createv1customerpayments) | Charging a saved card; the result comes back in the response |

## Maya Wallet with Pay with Maya (Task 12)

| Page | Used for |
|---|---|
| [One-time Payment using Maya Wallet](https://developers.maya.ph/reference/one-time-payment-using-maya-wallet) | The wallet flow |
| [Create Single Payment](https://developers.maya.ph/reference/createv2singlepayment) | The wallet create call, with the Pay with Maya keys |

## Status and lookup (Tasks 6, 7, 9)

| Page | Used for |
|---|---|
| [Retrieve Payment via ID](https://developers.maya.ph/reference/getpaymentviapaymentid-1) | Confirming a payment on return and in the requery |
| [Retrieve Payment via RRN](https://developers.maya.ph/reference/getpaymentviarequestreferencenumber-1) | Looking up by our reference after a timeout (returns a list) |
| [Retrieve Payment Status](https://developers.maya.ph/reference/getpaymentstatusviapaymentid-1) | The shorter status-only call |
| [Cancel Payment via ID](https://developers.maya.ph/reference/cancelv1paymentviaidviapostmethod) | Cancelling an unpaid payment (staging follow-up) |

## Webhooks (Task 8)

| Page | Used for |
|---|---|
| [Managing Webhooks](https://developers.maya.ph/reference/receive-real-time-payment-information-using-webhooks) | Events and payloads |
| [Webhook Security](https://developers.maya.ph/reference/webhook-security) | Signature headers and the signed message; copy the exact header names into the ticket |
| [Create Webhook](https://developers.maya.ph/reference/createv1webhook-1) | Registering our URL. Staging only, on SM's own account: never register webhooks on the shared public keys |

## Errors (Task 4 mapping, AC5)

| Page | Used for |
|---|---|
| [Online Payment Errors](https://developers.maya.ph/reference/payment-errors) | Create and status errors |
| [Customer, Account and Card Related Errors](https://developers.maya.ph/reference/customer-account-and-card-related-errors) | Vault customer and card errors, including a reused token |
| [Direct Pay with Maya Related Errors](https://developers.maya.ph/reference/direct-pay-with-maya-related-errors) | Wallet errors |
| [Authentication and API Key Errors](https://developers.maya.ph/reference/authentication-and-api-key-error) | Key and scope errors, such as `K007` when a Vault key calls Pay with Maya |
| [QRPH Payment Related Errors](https://developers.maya.ph/reference/qrph-payment-related-errors) | QR Ph write-up |

## Refunds and voids (Task 21, optional)

| Page | Used for |
|---|---|
| [Voids and Refunds](https://developers.maya.ph/reference/voids-and-refunds) | The rules: same-day void (full amount), refund from the next day up to 180 days, manual refunds for some methods. It has no endpoint spec for Vault or Pay with Maya yet |
| [Managing Voids and Refunds in Maya Checkout](https://developers.maya.ph/reference/managing-voids-and-refunds-in-maya-checkout) | Checkout's version of the rules, including partial refunds |

## Write-ups and later work

| Page | Used for |
|---|---|
| [Link a Maya Wallet](https://developers.maya.ph/reference/link-a-maya-wallet) and [Create Wallet Link](https://developers.maya.ph/reference/createv2walletlink) | Wallet linking write-up (AC9) |
| [Generate a Maya QRPh](https://developers.maya.ph/reference/generate-a-maya-qrph) | QR Ph write-up (AC2 and AC7) |
| [Authorize (Hold) and Capture Payments in Maya Checkout](https://developers.maya.ph/reference/authorize-hold-and-capture-payments-in-maya-checkout) | Authorize and capture assessment (AC11) |
| [Daily Transaction Reconciliation](https://developers.maya.ph/reference/daily-transaction-reconciliation) | Settlement and reconciliation (AC10) |
