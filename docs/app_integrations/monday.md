---
title: "Monday"
slug: /app-integrations/monday/
description: Connect Monday to appse ai with a personal API token to create and search board items and trigger workflows on status changes.
---

Monday is a work management platform for boards, items and team workflows. With appse ai, you can connect your Monday account to create items such as contacts, accounts and leads, look up items by name or status, and start workflows when an item's status changes on a board.

## Setup Credential

To connect Monday, you need a **personal API token** from your Monday account.

:::note

The API token has the same permissions as the user who owns it. appse ai can only read and change the boards and items that user can access.

:::

### Required Fields

| Field           | Description                                        |
| --------------- | -------------------------------------------------- |
| Connection Name | A name to help you identify this connection.       |
| API token       | Your Monday personal API token (GraphQL API).  |

### Step-by-Step Guide

1.  **Log in to Monday**: Access your Monday account.
2.  **Open the Developers menu**:

    - Click your **profile picture** in the top right corner.
    - Under **Account**, click **Developers**. This opens the monday Developer Center.

    <img src="/img/credentials/monday/home_developers_menu.png" alt="Monday profile menu with Developers option" width="400" style={{border: '1px solid #d0d7de'}}/>

3.  **Copy the API token**:

    - In the left menu of the Developer Center, click **API token**.
    - Click **Copy** to copy your personal API token. Click **Show** if you want to view it first.

    :::tip

    Admins can also find the token under **Administration > Connections > API**.

    :::

    :::caution

    Clicking **Regenerate** creates a new token and invalidates the old one. Any existing connections that use the old token will stop working until you update them.

    :::

    <img src="/img/credentials/monday/api_token_generate.png" alt="Monday Developer Center API token page" width="700" style={{border: '1px solid #d0d7de'}}/>

4.  **Connect to appse ai**:
    - Enter a **Connection Name**.
    - Paste the token into the **API token** field.
    - Click **Save**. appse ai validates the token against your Monday account.

    <img src="/img/credentials/monday/appse-ai-credential.png" alt="Monday credential fields in appse ai" width="500" style={{border: '1px solid #d0d7de'}}/>

---

## Triggers and Actions

Every application has a pre-defined set of triggers and actions that allow users to perform application specific activities within the platform. Here is a list of all the actions and triggers available:

### Triggers

- Status changed - Triggers when an item's status changes on a Monday board, for example a lead moves to Qualified or a deal moves to Won. Returns the item ID with its new and previous status. Add a filter step (for example, new status = Qualified) to act only on the changes you care about.

### Actions

> Item Actions

- Create item - Create an item on a Monday board, such as a contact, account or lead, with the fields for that type plus any other column values. Returns the created item with its column values.
- Get items by status - Get items on a Monday board whose status column matches a label, for example leads that are Qualified or deals that are Won. Returns one record per matching item, with its column values, up to the limit you set.
- Search items by name - Find items on a Monday board whose name contains the search text (partial, case-insensitive match). Returns one record per matching item, with its column values, up to the limit you set.

---

## Support

Contact the support team at [support@appseconnect.com](mailto:support@appseconnect.com).
