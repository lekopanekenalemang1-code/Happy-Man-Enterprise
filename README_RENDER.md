# Tech Inc — free Render storefront with Jotform checkout

Live website: https://happy-man-enterprise.onrender.com/

## Customer flow

Choose a device, storage and colour. Enter delivery/contact details. Use the generated unique reference when paying outside the website through the displayed manual payment methods. Upload one proof-of-payment PDF/JPG/PNG (maximum 2 MB), review the order and submit. The successful provider page says **Order received**. Tech Inc checks actual funds and follows up directly if needed. Delivery estimate is 14 working days from confirmed payment.

The website submits the order and actual file to the owned Jotform Classic form 263623337698065. Jotform automatically emails the complete order and receipt attachment to happymanrentals@outlook.com and sends the customer a separate Order received acknowledgement. The sender uses Jotform's verified sending address with the business display name. No online payment gateway, Azure signup, mailbox password or API key is used by the website.

Saved submissions and uploaded file links require a Jotform login. Owner email attachments remain in Outlook. Customer details travel in the submitted POST body, not prefill URLs. The owner must compare order details with the agreed quote and funds before fulfilment.

Jotform Starter currently permits 100 monthly submissions, 100 MB upload storage and 500 stored submissions. Monitor these limits in the Jotform account. Do not pay for an upgrade automatically. The public form identifiers in jotform.ts are not credentials.

## Render configuration

- Service type: Static Site (free).
- Branch: main.
- Build command: unzip -o render-dist.zip -d render-public
- Publish directory: render-public

render-dist.zip contains the production website assets. render-source.zip contains the editable source used for this deployment. The repository's other existing source files are retained.

## Rebuild

Extract render-source.zip, install with pnpm install --frozen-lockfile and run pnpm --filter @workspace/phone-store run build. Zip the contents of artifacts/phone-store/dist/public as render-dist.zip. Retain the verified Jotform form ID and input names. Changes to the form's fields require matching updates to the website mapping.

## Validation

Frontend typecheck, production build and checkout validation checks passed. A real synthetic order was accepted by Jotform with the Order received page. Its complete owner email and actual PDF attachment arrived at happymanrentals@outlook.com, alongside the customer acknowledgement. The first owner notification was marked as not junk and the provider sender was marked to avoid Junk in that mailbox. No payment was made and the synthetic order must not be fulfilled.
