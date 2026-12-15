---
title: "Epicor Kinetic"
description: Step-by-step guide to set up Epicor Kinetic credentials and automate ERP and eCommerce workflows in appse ai.
slug: /app-integrations/epicor-kinetic/
---

**Epicor Kinetic** is Epicor's cloud ERP platform for manufacturers and distributors, covering parts, pricing, inventory, customers, quotes, sales orders, shipments, and finance. With **appse ai**, you connect to the Kinetic REST API v2 (OData + RPC) and automate product, inventory, order-to-cash, and returns workflows end to end. No custom BPMs or middleware needed.

---

## Key Features

- **Product & Pricing Sync**: List parts, look them up by part number, and read price lists and part-level prices for eCommerce catalogs.
- **Inventory Sync**: Read on-hand quantities per part and warehouse, and trigger workflows when stock levels change.
- **Customer Management**: Run a duplicate check by email, then create or update customer records.
- **Quote-to-Order Automation**: Create sales quotes and sales orders with their lines, update order headers, and trigger workflows on new quotes and orders.
- **Shipment Tracking**: Create pack slips and shipment lines, read shipments by order, and publish tracking back to your storefront.
- **Finance Automation**: Create, update, and read A/R and A/P invoices and their lines.
- **Returns Management**: Create and read return merchandise authorizations (RMAs).
- **AI Order Validation**: Agent tools for credit-limit, stock, price, PO date, and ship-to checks on incoming orders.

---

## Setup Credential

Epicor Kinetic REST v2 requires **two things on every call**: an Epicor user (Basic Authentication) and a REST v2 **API key**. You create a dedicated integration user in Epicor, issue an API key, and then enter both in appse ai.

### Required Fields

| Field              | Description                                                                                                                                  |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| Connection Name    | A name to help you identify this connection                                                                                                      |
| Kinetic Server URL | The URL you use to sign in to Kinetic, up to and including the instance name, with no trailing slash (e.g. `https://epicor.example.com/kinetic2025`) |
| Company ID         | The Epicor Company ID this connection works against (e.g. `EPIC03`)                                                                              |
| Username           | The Epicor user used for Basic Authentication                                                                                                    |
| Password           | The password for the Epicor user above                                                                                                           |
| API Key            | The Kinetic REST v2 API key, sent in the `x-api-key` header                                                                                      |

:::info
Only users with **Security Manager** rights in Epicor can create user accounts and API keys. If you don't have this access, ask your Epicor administrator to complete Steps 1 to 6.
:::

:::tip
Use a **dedicated integration user** rather than an administrator or a named employee's account. It keeps audit trails clean and lets you scope access to exactly what your workflows need.
:::

---

### Step-by-Step Guide

#### 1. Create a New User

In Epicor, open **User Account Maintenance** and click **New User**. Enter the required details: **User ID**, **Name**, **Address**, **City**, and **Language**.

<img src="/img/credentials/epicor/user-account-new-user.png" alt="appse ai Epicor Kinetic - User Account Maintenance, new user details" width="700"/>

<br/>

:::note
Leave the **Authorized** list on the **Group** tab empty. The integration calls only standard ERP business-object services over REST v2, so it needs no access groups. Admin groups such as **Functions Administrator** or **Data Fabric Administrator** grant far more than it needs. The user's company access (Step 2) and the API key's access scope (Step 6) control what it can reach.
:::

#### 2. Add Company Access

Open the **Company** tab and click **New Company**. Select the **Company** this connection will work against, then move the required sites from **Available Sites** to **Authorized Sites**.

<img src="/img/credentials/epicor/user-account-company-access.png" alt="appse ai Epicor Kinetic - Company access with authorized sites" width="700"/>

<br/>

:::note
The company you authorize here must match the **Company ID** you enter in appse ai.
:::

#### 3. Reset the Password

Back on the **Detail** tab, click **Reset Password**. In the **Set Temporary Password** dialog, check **Set temporary password to blank** and click **OK**.

<img src="/img/credentials/epicor/user-account-reset-password.png" alt="appse ai Epicor Kinetic - Reset Password with blank temporary password" width="700"/>

<br/>

#### 4. Enable and Save the Account

Click **Enable Account**, then click **Save** on the toolbar.

<img src="/img/credentials/epicor/user-account-enable.png" alt="appse ai Epicor Kinetic - Enable Account button" width="700"/>

<br/>

Once saved, the button changes to **Disable Account**, confirming the account is active.

<img src="/img/credentials/epicor/user-account-enabled.png" alt="appse ai Epicor Kinetic - Account enabled, Disable Account button shown" width="700"/>

<br/>

#### 5. Set the User's Password

Sign in to Epicor as the new user with a **blank password**. Epicor reports the password has expired. Click **Yes** to change it.

<img src="/img/credentials/epicor/login-password-expired.png" alt="appse ai Epicor Kinetic - Password expired prompt on first login" width="600"/>

<br/>

In the **Change Password** dialog, leave **Current password** blank, enter and confirm a new password, then click **OK**. Store this password securely; you'll enter it in appse ai.

<img src="/img/credentials/epicor/login-change-password.png" alt="appse ai Epicor Kinetic - Change Password dialog" width="600"/>

<br/>

#### 6. Generate a REST v2 API Key

Kinetic REST v2 rejects calls without an API key. In Epicor:

1. Open **Access Scope Maintenance**, create (or reuse) an access scope, and assign the integration user to it.
2. Add the services your workflows use to the scope. `Erp.BO.CustomerSvc` is always required, because appse ai reads a customer record to validate the connection.
3. Open **API Key Maintenance**, create a new key linked to that access scope, and copy the generated key.

| Operations                          | Services the access scope must include                                                                                                      |
| ----------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| All (connection validation)         | `Erp.BO.CustomerSvc`                                                                                                                          |
| Products, pricing, and inventory    | `Erp.BO.PartSvc`, `Erp.BO.PriceLstSvc`, `Erp.BO.WarehseSvc`                                                                                   |
| Customers                           | `Erp.BO.CustomerSvc`, `Erp.BO.CustGrupSvc`, `Erp.BO.SalesRepSvc`, `Erp.BO.SalesTerSvc`, `Ice.BO.CompanySvc`                                   |
| Sales quotes and sales orders       | `Erp.BO.QuoteSvc`, `Erp.BO.SalesOrderSvc`, `Erp.BO.SalesTerSvc`, `Erp.BO.ShipViaSvc`                                                          |
| Shipments                           | `Erp.BO.CustShipSvc`, `Erp.BO.PlantSvc`, `Erp.BO.WarehseSvc`, `Erp.BO.ShipViaSvc`                                                             |
| A/R invoices                        | `Erp.BO.ARInvoiceSvc`, `Erp.BO.InvcGrpSvc`, `Erp.BO.CurrencySvc`, `Erp.BO.TranDocTypeSvc`, `Erp.BO.TermsSvc`, `Erp.BO.FiscalCalSvc`           |
| A/P invoices                        | `Erp.BO.APInvoiceSvc`, `Erp.BO.APInvGrpSvc`, `Erp.BO.VendorSvc`, `Erp.BO.FAssetSvc`, `Erp.BO.TermsSvc`, `Erp.BO.FiscalCalSvc`                 |
| Returns                             | `Erp.BO.RMAProcSvc`, `Erp.BO.ReasonSvc`                                                                                                       |
| Search records                      | `Erp.BO.PartOnHandWhseSvc`, plus the service of each entity you query                                                                         |
| Triggers and AI tools               | `Erp.BO.CustomerSvc`, `Erp.BO.PartSvc`, `Erp.BO.QuoteSvc`, `Erp.BO.SalesOrderSvc`, `Erp.BO.CustShipSvc`, `Erp.BO.ARInvoiceSvc`, `Erp.BO.PriceLstSvc`, `Ice.BO.CompanySvc` |

:::warning
Treat the API key like a password. Anyone holding it plus valid user credentials can call your Kinetic REST API.
:::

#### 7. Enter Credentials in appse ai

In **appse ai**, go to **Credentials**, click **Add Credential**, and select **Epicor Kinetic**. For the general flow, see [Add a credential](/platform/key-concepts/credentials/add-a-credential).

Choose **Basic Auth + API Key**, enter a **Connection Name**, and fill in the fields below.

##### Kinetic Server URL and Company ID

- **Kinetic Server URL**: the address you use to sign in to Kinetic in the browser, up to and including the instance name. Copy it from your browser's address bar after signing in, and drop everything after the instance name (e.g. `https://epicor.example.com/kinetic2025`). No trailing slash and no `/api/v2` path; appse ai adds those for you.
- **Company ID**: the ID of the company you authorized for the user in Step 2 (e.g. `EPIC03`). In Kinetic, find it in **Company Maintenance**, or in the company picker at the top of the Kinetic home page. Use the **ID**, not the company name.

<img src="/img/credentials/epicor/credential-company.png" alt="appse ai Epicor Kinetic - Kinetic Server URL and Company ID fields" width="500"/>

<br/>

:::note
Every request on this connection runs against this Company ID. To work with a second company, create a separate credential for it.
:::

##### Username, Password, and API Key

- **Username**: the **User ID** of the integration user you created in Step 1.
- **Password**: the new password you set at first sign-in in Step 5.
- **API Key**: the key you generated in **API Key Maintenance** in Step 6. appse ai sends it in the `x-api-key` header on every call.

<img src="/img/credentials/epicor/credential-apikey.png" alt="appse ai Epicor Kinetic - Username, Password, and API Key fields" width="500"/>

<br/>

Click **Save**. appse ai validates the connection by reading one customer record from the company. If validation fails, check that the user is enabled, has access to the Company ID, and that the API key's access scope includes the customer service (`Erp.BO.CustomerSvc`).

:::note
If your Kinetic server uses an internal or self-signed TLS certificate, the machine running the workflow must trust it, otherwise the connection fails validation.
:::

---

## Triggers

All triggers poll Epicor using **SysRevID**, a sequential change marker (not a timestamp). Leave **Fetch data since (SysRevID)** at `0` on the first run to fetch everything; appse ai advances it automatically after each successful poll so no record is skipped. Because any change to a record raises its SysRevID, every trigger fires on updates as well as on creation; check the record's state in your workflow if you only want new records.

| Trigger                              | Description                                                                                                   |
| ------------------------------------ | --------------------------------------------------------------------------------------------------------------- |
| **New customer created**             | Triggers when a customer is created in Epicor. Also fires when an existing customer is updated.                                                             |
| **Product created or updated**       | Triggers when a part is created or changed, for eCommerce product sync.                                        |
| **Inventory level changed**          | Triggers when a part's warehouse stock record (PartWhse) is created or changed, for inventory sync.            |
| **Quote created or updated**         | Triggers when a sales quote is created or changed, for syncing quotes to CRM or eCommerce.                     |
| **New sales order created**          | Triggers when a sales order is created, to confirm orders back to the eCommerce platform. Also fires when an existing order is updated.                  |
| **New shipment (pack slip) created** | Triggers when a pack slip is created, including partial shipments, to publish tracking and shipped quantities. Also fires when an existing pack slip is updated. |

---

## Tools

AI tools expose Epicor Kinetic data to an AI agent inside an appse ai agentic workflow. The agent picks the tool and fills its parameters from conversation context. This set is built for **order validation**: identifying the customer, then checking credit, stock, price, dates, and ship-to. All tools are **read-only**; they never create, release, or ship anything.

| Tool                                    | Description                                                                                                         |
| --------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| **Get customer by email**               | Finds a customer by exact email match and returns the CustNum the other tools need.                                    |
| **Get customer credit info**            | Returns a customer's credit limit, credit-hold flag, payment terms, and currency, looked up by CustNum, email, or name. |
| **Get open AR invoices for customer**   | Returns a customer's open (unpaid) A/R invoices, used to compute outstanding balance for the credit-limit check.       |
| **Get sales order by PO number**        | Finds sales orders by the customer's PO number, resolving the OrderNum and CustNum.                                    |
| **Search sales orders**                 | Searches sales order headers for the PO date check and the last-order ship-to address check.                           |
| **Get sales order lines**               | Returns an order's lines (part, quantity, UOM, unit price) to drive the stock and price checks.                        |
| **Get item stock by warehouse**         | Returns on-hand, allocated, and reserved quantities for a part across warehouses.                                      |
| **Get item prices**                     | Returns every price-list entry for a part, to compare against the order line price.                                    |
| **Get order shipment releases**         | Returns an order's shipment releases with required and shipped quantities, for the pick/pack check.                    |
| **Get packed shipment lines for order** | Returns every pack slip line recorded against an order, to see what is already packed.                                 |

:::tip
The tools return explicit outcomes such as `NOT_FOUND`, `AMBIGUOUS`, `OVER_LIMIT`, `SHORT`, or `PRICE_MISMATCH`. When a lookup is ambiguous, the agent returns the candidates instead of picking one, so route those cases to a human review step.
:::

---

## Actions

Here is the list of available actions in Epicor Kinetic.

### Products & Pricing

| Action                         | Description                                                                                          |
| ------------------------------ | ------------------------------------------------------------------------------------------------------ |
| **List products**              | Retrieves active parts for eCommerce product sync, with paging and field selection.                   |
| **Get parts**                  | Retrieves parts using a range of filters.                                                             |
| **Get product by part number** | Looks up a single part by its part number.                                                            |
| **Get price list**             | Retrieves price list headers to confirm the eCommerce price list, currency, and effective dates.     |
| **Get part price**             | Retrieves the price-list lines for a specific part on a specific price list.                          |

### Inventory

| Action                       | Description                                                                                          |
| ---------------------------- | ------------------------------------------------------------------------------------------------------ |
| **Get inventory on hand**    | Retrieves on-hand inventory per part and warehouse, filtered by part, site, warehouse, stock status, or change marker. |

### Customers

| Action                       | Description                                                                                          |
| ---------------------------- | ------------------------------------------------------------------------------------------------------ |
| **Search customer by email** | Duplicate check before creating a customer; returns the CustNum if one already exists.                |
| **Get customers**            | Retrieves customers filtered by Customer ID, name, email, type, group, territory, sales rep, credit hold, active status, or change date. |
| **Create customer**          | Creates a new customer, typically after Search customer by email finds no match.                     |
| **Update customer**          | Updates an existing customer by Customer Number. Only mapped fields are sent; blank fields keep their current value. |

### Sales Quotes

| Action                      | Description                                                                                          |
| --------------------------- | ------------------------------------------------------------------------------------------------------ |
| **Create sales quote**      | Creates a sales quote header for an existing customer.                                               |
| **Create sales quote line** | Adds a line to an existing sales quote. Map the QuoteNum returned by Create sales quote.              |
| **Get sales quotes**        | Retrieves sales quotes filtered by quote, PO, stage, territory, status, entry date, or change date.  |
| **Get sales quote lines**   | Retrieves quote lines filtered by quote, part, product group, territory, status, or change date.     |

### Sales Orders

| Action                             | Description                                                                                          |
| ---------------------------------- | ------------------------------------------------------------------------------------------------------ |
| **Create sales order**             | Creates a sales order header for an existing customer.                                               |
| **Create sales order line**        | Adds a line to an existing sales order. Map the OrderNum returned by Create sales order.              |
| **Update sales order**             | Updates a sales order header by Company and Order Number: dates, shipping, comments, hold status, or void. |
| **Get sales orders**               | Retrieves sales orders filtered by order, PO, ship-to, ship via, open/held/web status, order date, or change date. |
| **Get sales order by order number** | Reads a single sales order by its OrderNum, typically to verify an order after creation.            |
| **Get sales order lines**          | Retrieves order lines filtered by order, part, product group, source quote, open status, need-by date, or change date. |

### Shipments

| Action                                | Description                                                                                          |
| ------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| **Create shipment**                   | Creates a customer shipment (pack slip) header.                                                      |
| **Create shipment line**              | Adds a line to a pack slip, shipping a sales order release. Map the pack number returned by Create shipment. |
| **Get shipments**                     | Retrieves shipments filtered by pack number, tracking number, ship-to, ship via, site, status, ship date, or change date. |
| **Get shipments by order number**     | Retrieves all pack slips for a sales order, including partial shipments.                             |
| **Get shipment lines by packing slip** | Retrieves the shipped line detail (part, quantity) for a specific pack slip.                        |
| **Get all shipment lines**            | Retrieves shipment lines filtered by shipment, order, customer, part, warehouse, or invoicing status. |

### A/R Invoices

| Action                    | Description                                                                                          |
| ------------------------- | ------------------------------------------------------------------------------------------------------ |
| **Create A/R invoice**    | Creates an A/R invoice with its lines in an open invoice group, in one step.                         |
| **Update A/R invoice**    | Updates an unposted A/R invoice by Company and Invoice Number, and changes or adds its lines.        |
| **Get A/R invoices**      | Retrieves A/R invoices filtered by invoice, order, PO, type, open/posted status, invoice date, or change date. |
| **Get A/R invoice lines** | Retrieves A/R invoice lines filtered by invoice, order, shipment, ship-to, part, warehouse, or change date. |

### A/P Invoices

| Action                    | Description                                                                                          |
| ------------------------- | ------------------------------------------------------------------------------------------------------ |
| **Create A/P invoice**    | Creates a supplier invoice with its lines in an open AP invoice group, in one step.                  |
| **Update A/P invoice**    | Updates an unposted supplier invoice header by Company, Supplier, and invoice number: dates, terms, group, or fiscal period. |
| **Get A/P invoices**      | Retrieves supplier invoice headers filtered by supplier, invoice number, group, open/posted status, debit memo, or invoice date. |
| **Get A/P invoice lines** | Retrieves supplier invoice lines filtered by supplier, invoice number, or purchase order.            |

### Returns

| Action         | Description                                                                                          |
| -------------- | ------------------------------------------------------------------------------------------------------ |
| **Create RMA** | Creates a return merchandise authorization for a customer, with the returned items, in one step.     |
| **Get RMAs**   | Retrieves RMAs filtered by RMA number, customer, open status, or RMA date.                           |

### Advanced

| Action             | Description                                                                                          |
| ------------------ | ------------------------------------------------------------------------------------------------------ |
| **Search records** | Runs a generic OData query against a Kinetic entity (customer, part, inventory, sales order, quote, shipment) with a filter, field list, sort, and paging. |

:::note
**Search records** passes your OData filter straight to Kinetic. Restrict who can configure this action to trusted workflow builders.
:::

---

## Support

If you need assistance, contact the appse ai support team at [support@appseconnect.com](mailto:support@appseconnect.com).
