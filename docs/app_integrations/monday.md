---
title: "monday.com"
slug: /app-integrations/monday/
description: Connect monday.com to appse ai with a personal API token to create and search board items and trigger workflows on status changes.
---

monday.com is a work management platform for boards, items and team workflows. With appse ai, you can connect your monday.com account to create items such as contacts, accounts and leads, look up items by name or status, and start workflows when an item's status changes on a board.

## Setup Credential

To connect monday.com, you need a **personal API token** from your monday.com account.

:::note

The API token has the same permissions as the user who owns it. appse ai can only read and change the boards and items that user can access.

:::

### Required Fields

| Field           | Description                                        |
| --------------- | -------------------------------------------------- |
| Connection Name | A name to help you identify this connection.       |
| API Token       | Your monday.com personal API token (GraphQL API).  |

### Step-by-Step Guide

1.  **Log in to monday.com**: Access your monday.com account.
2.  **Open the Developers menu**:

    - Click your **profile picture** in the top right corner.
    - Under **Account**, click **Developers**. This opens the monday Developer Center.

    <img src="/img/credentials/monday/home_developers_menu.png" alt="monday.com profile menu with Developers option" width="700" style={{border: '1px solid #d0d7de'}}/>

3.  **Copy the API token**:

    - In the left menu of the Developer Center, click **API token**.
    - Click **Copy** to copy your personal API token. Click **Show** if you want to view it first.

    :::tip

    Admins can also find the token under **Administration > Connections > API**.

    :::

    :::caution

    Clicking **Regenerate** creates a new token and invalidates the old one. Any existing connections that use the old token will stop working until you update them.

    :::

    <img src="/img/credentials/monday/api_token_generate.png" alt="monday.com Developer Center API token page" width="700" style={{border: '1px solid #d0d7de'}}/>

4.  **Connect to appse ai**:
    - Enter a **Connection Name**.
    - Paste the token into the **API Token** field.
    - Click **Save**. appse ai validates the token against your monday.com account.

    <img src="/img/credentials/monday/appse-ai-credential.png" alt="monday.com credential fields in appse ai" width="500" style={{border: '1px solid #d0d7de'}}/>

---

## Triggers and Actions

Every application has a pre-defined set of triggers and actions that allow users to perform application specific activities within the platform. Here is a list of all the actions and triggers available:

### Triggers

- Status changed - Triggers when an item's status changes on a monday.com board, for example a lead moves to Qualified or a deal moves to Won. Returns the item ID with its new and previous status. Add a filter step (for example, new status = Qualified) to act only on the changes you care about.

### Actions

> Item Actions

- Create item - Create an item on a monday.com board, such as a contact, account or lead, with the fields for that type plus any other column values. Returns the created item with its column values.
- Get Items by Status - Get items on a monday.com board whose status column matches a label, for example leads that are Qualified or deals that are Won. Returns matching items with their column values and a paging cursor.
- Search Items by Name - Find items on a monday.com board whose name contains the search text (partial, case-insensitive match). Returns matching items with their column values and a paging cursor.

---

## Support

Contact the support team at [support@appse.ai](mailto:support@appse.ai).
