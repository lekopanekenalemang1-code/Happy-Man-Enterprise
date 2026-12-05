# Happy Man Enterprise — free Render storefront

This deployment keeps the uploaded product catalogue, prices, payment methods and branding. Orders are completed manually on WhatsApp at +267 74066703.

## Customer flow
Choose a product, storage and colour, enter delivery details, choose a payment method, and prepare the WhatsApp order. The final page opens WhatsApp with the product, total, reference and delivery details. The customer must send that message and attach proof of payment in WhatsApp. The website does not claim an order has already been sent, and it does not send automatic email receipts.

## Render configuration
- Service type: Static Site (free).
- Branch: main.
- Build command: unzip -o render-dist.zip -d render-public
- Publish directory: render-public
- No database, server service, secrets or email provider required.

render-dist.zip contains the production website assets. render-source.zip contains the complete editable source used for this deployment. The repository's existing source files are retained.

## Rebuild
Extract render-source.zip, then run:
  pnpm install --frozen-lockfile
  pnpm --filter @workspace/phone-store run build
Zip the contents of artifacts/phone-store/dist/public as render-dist.zip and update it in this repository.

## Validation
Production frontend build and full workspace TypeScript checks passed. The final order link should be tested in a browser without sending a real order. No test order, payment or email is sent by deployment.
