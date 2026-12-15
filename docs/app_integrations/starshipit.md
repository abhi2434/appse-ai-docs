---
title: "Starshipit"
slug: /app-integrations/starshipit/
description: Connect Starshipit to appse ai with an API key and subscription key to automate orders, products, address book contacts, rates and tracking.
---

Starshipit is a shipping and fulfilment platform for creating orders, printing courier labels and tracking shipments. With appse ai, you can connect your Starshipit account to sync customers, products and sales orders, quote freight, and receive shipped orders with tracking details.

## Setup Credential

To connect Starshipit, you need the **API key** and the **Subscription key** from your Starshipit account. Both keys are required.

### Required Fields

| Field            | Description                                                                 |
| ---------------- | --------------------------------------------------------------------------- |
| Connection Name  | A name to help you identify this connection.                                |
| API key          | Your Starshipit API key, sent in the `StarShipIT-Api-Key` request header.   |
| Subscription key | Your Starshipit subscription key, sent in the `Ocp-Apim-Subscription-Key` request header. |

### Step-by-Step Guide

1.  **Log in to Starshipit**: Access your Starshipit account at `https://app.starshipit.com/`.
2.  **Open Settings**: In the left navigation, click **Settings** at the bottom of the menu.

    <img src="/img/credentials/starshipit/starshipit_settings_menu.png" alt="Starshipit Settings menu" width="350" style={{border: '1px solid #d0d7de'}}/>

3.  **Open the API page**:

    - In the settings menu, under **Connect**, click **API**.
    - The **API keys** section shows your **API key** and **Subscription key**.
    - Click the copy icon next to each key to copy it.

    :::caution

    Clicking **Regenerate** creates a new key and invalidates the old one. Any existing connections that use the old key will stop working until you update them.

    :::

    <img src="/img/credentials/starshipit/starship_api_keys.png" alt="Starshipit API keys" width="700" style={{border: '1px solid #d0d7de'}}/>

4.  **Connect to appse ai**:
    - Enter a **Connection Name**.
    - Paste the Starshipit API key into the **API key** field.
    - Paste the Starshipit subscription key into the **Subscription key** field.
    - Click **Save**. appse ai validates the keys against your Starshipit account.

    <img src="/img/credentials/starshipit/appse_ai_credential.png" alt="Starshipit credential fields in appse ai" width="500" style={{border: '1px solid #d0d7de'}}/>

---

## Triggers and Actions

Every application has a pre-defined set of triggers and actions that allow users to perform application specific activities within the platform. Here is a list of all the actions and triggers available:

### Triggers

- Orders shipped - Triggers when orders are shipped in Starshipit. Returns each order with its order number, carrier, service and tracking number, ready to create a delivery. Orders updated after shipping, such as a tracking correction, can trigger the workflow again, so make the first step safe to repeat.

### Actions

> Order Actions

- Create order - Create an unshipped order in Starshipit from a sales order. Returns the Starshipit order ID to store on the sales order for later updates.
- Get order - Get a Starshipit order by order number, including its order ID, status, items and packages.
- Update order - Update a Starshipit order by order ID. Works only while the order is unprinted and unshipped; once a label is printed, only the status can change.

> Shipping Actions

- Get rates - Get shipping quotes from the carriers enabled in Starshipit for a destination and set of packages. Returns each service's name, code and total price.
- Get tracking - Get the latest carrier tracking for a Starshipit order: status, carrier, tracking number and URL, and the full list of tracking events.

> Product Actions

- Add product - Add a product to the Starshipit product catalogue with SKU, description, weight and dimensions. Returns the new product ID.
- Search products - Search the Starshipit product catalogue by SKU or title. Use it before Update product to find the product ID, or to decide whether to add the product.
- Update product - Update an existing Starshipit product by its product ID. Starshipit replaces the whole product, so fields you do not map are cleared.

> Address Book Actions

- Create address book contact - Add a customer as a contact in the Starshipit address book. Returns the new contact ID to store on the customer record.
- List address book contacts - Return contacts from the Starshipit address book, one page at a time. To find a contact ID, read the pages and match on contact code or email in a following filter step.
- Update address book contact - Update an existing address book contact by its contact ID. Send the full contact, as Starshipit replaces the saved details.

---

## Support

Contact the support team at [support@appseconnect.com](mailto:support@appseconnect.com).
