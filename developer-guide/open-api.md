# Open API

## What is the Open API?

The Luluchat Open API lets your own systems work with your Luluchat workspace. For example, you can keep contacts in sync with your CRM, send messages into existing chats, create and update deals, or look up the message flows you can trigger with a [Webhook Trigger](webhook-trigger.md).

{% hint style="info" %}
This page introduces what the Open API offers and how to get access. Every request, response and error is documented in one place only, our [Postman documentation](https://documenter.getpostman.com/view/985588/2s9YJW4RAc), so it is always up to date.
{% endhint %}

## Prerequisites

* A Luluchat account with access to `Settings` > `Account` > `Integration`
* An **access token** with the right scopes (see below)

## Step 1: Create an access token

{% stepper %}
{% step %}
#### Open the Access Token section

Go to `Settings` > `Account` > [**Integration**](https://app.luluchat.io/settings?view=integration) and scroll to **Access Token**.
{% endstep %}

{% step %}
#### Click Create Access Token

Fill in the form:

* **Name**: Where the token is used, e.g. `CRM sync`
* **Expiry**: 1, 3, 6 or 12 months, or **Never**
* **Scopes**: Tick the scopes for what your system needs to do. See [Choosing scopes](#choosing-scopes).
{% endstep %}

{% step %}
#### Copy the token

Click **Submit**. Copy the token from the **Access Token Created Successfully** window and store it somewhere safe.

{% hint style="danger" %}
The token is **only shown once**. If you lose it, delete it and create a new one.
{% endhint %}
{% endstep %}
{% endstepper %}

### Choosing scopes

A token can only do what its scopes allow. In the **Scopes** list, open **All Open API scopes** and tick the areas your system needs. The table in [What you can do](#what-you-can-do) shows which area to tick for each task.

<figure><img src="../.gitbook/assets/open-api-token-scopes.png" alt="Scope list in the Create Access Token dialog" width="360"><figcaption><p>Open API scopes</p></figcaption></figure>

{% hint style="warning" %}
**Tick the group, not only "Read / Write".** A scope only allows what it names: **Read / Write** lets you make changes but **not** read, which needs **Read Only**. Ticking the group (e.g. **Contact**) includes both.
{% endhint %}

## Step 2: Call the API

Send your access token with every request. The base URL, the headers and a first request to test your token are in the [Postman documentation](https://documenter.getpostman.com/view/985588/2s9YJW4RAc).

## What you can do

Each link opens the matching section of the Postman documentation, with the request, its parameters and sample responses.

| Area | What your system can do | Tick under **All Open API scopes** | Postman |
| --- | --- | --- | --- |
| Team | Read your team profile and list your team members | **Team**, **Team User** | [Team](https://documenter.getpostman.com/view/985588/2s9YJW4RAc#01d05f13-8572-4319-ba3f-33e108bb2734) |
| Channels | List your channels | **Channel** | [Channel listing](https://documenter.getpostman.com/view/985588/2s9YJW4RAc#92ba44cb-d711-43b1-8979-8b2b6b04bd25) |
| Message flows | List your message flows, to start one with a [Webhook Trigger](webhook-trigger.md) | **Message Flow** | [Automation Flow](https://documenter.getpostman.com/view/985588/2s9YJW4RAc#67d6c7ba-fcf8-47ed-9b68-87a0772fb02a) |
| Messages | Send messages into existing chats and read a contact's message history | **Message** | [Send Messages](https://documenter.getpostman.com/view/985588/2s9YJW4RAc#d91ab80f-3e2d-44a4-a863-5bacec78495e), [Message History](https://documenter.getpostman.com/view/985588/2s9YJW4RAc#8aa999a4-e8b6-43b9-ab7c-333560b7b49a) |
| Message templates | List a channel's message templates | **Message Template** | [Message Templates](https://documenter.getpostman.com/view/985588/2s9YJW4RAc#751af078-a576-4461-96e2-c9581ca2cde6) |
| Contacts | List, create, update and delete contacts, and change their assignee, tags, custom attributes, collaborators and inbox tabs | **Contact** | [Contact](https://documenter.getpostman.com/view/985588/2s9YJW4RAc#d5126584-45d4-40fd-9c15-40358ccc3d05) |
| Tags | List and create tags | **Tag** | [Tag](https://documenter.getpostman.com/view/985588/2s9YJW4RAc#4935e4a6-784c-45f9-a25e-1c9f49b5b19f) |
| Custom attributes | List your custom attributes | **Custom Attribute** | [Custom Attribute](https://documenter.getpostman.com/view/985588/2s9YJW4RAc#cafae4b9-7c91-4b39-8e89-ab01749c7597) |
| Inbox tabs | List your inbox tabs | **Contact** | [Inbox Tab](https://documenter.getpostman.com/view/985588/2s9YJW4RAc#fc83487e-f7e7-4f48-bc47-746fc67a673e) |
| Deals | List pipelines and deal tags, and create and update deals | **Deal** | [Deal Pipeline](https://documenter.getpostman.com/view/985588/2s9YJW4RAc#79392bd6-ddc6-440b-a33b-20d955acfca7), [Deal Tag](https://documenter.getpostman.com/view/985588/2s9YJW4RAc#2e285c01-d731-47d6-991a-21a7ff85a8f2), [Deal](https://documenter.getpostman.com/view/985588/2s9YJW4RAc#dca49bf3-d17b-47b1-9373-bbc004d6f61c) |
| AI Assist | Post AI drafts and summaries from your own AI. See [AI Assist](ai-assist.md). | **AI Draft & Summary** | [Post AI Event](https://documenter.getpostman.com/view/985588/2s9YJW4RAc#3d2f3eb6-d774-4688-8ad2-3761c4a38147) |
| Event webhooks | Have Luluchat notify your system when something changes. See [Event Webhooks](event-webhooks.md). | **All Event Webhook Scopes** | [Event Webhook](https://documenter.getpostman.com/view/985588/2s9YJW4RAc#1e039b7f-bdcb-4fdc-9b28-fb730a23c736) |

New requests are announced in the Postman [Changelog](https://documenter.getpostman.com/view/985588/2s9YJW4RAc#45c83bf0-f046-404c-8ed9-b57e9d7a959b).

## Rate limits by plan

Each team can make a set number of Open API requests per minute, based on its Luluchat plan. The limits for each plan are listed under **Rate limits** in the [Postman documentation](https://documenter.getpostman.com/view/985588/2s9YJW4RAc).

* **Per team, not per token**: All access tokens of a team share the same limit, so creating more tokens does not raise it.
* **Reads and writes are counted separately**: Using up one does not block the other. [MCP](../mcp/index.md#rate-limits-by-plan) tool calls have their own limit and don't count here.
* **Plan changes**: After you change plan, the new limits apply within 1 minute.

## Errors

Error codes and what they mean are listed under **Responses and errors** in the [Postman documentation](https://documenter.getpostman.com/view/985588/2s9YJW4RAc). The two you are most likely to meet first:

* **The token is not accepted**: Check that you copied the whole token and that it has not expired or been deleted.
* **The token lacks a scope**: Create a token with the right area ticked. See [Choosing scopes](#choosing-scopes).

{% hint style="warning" %}
**Old API keys no longer work.** Authenticating with the team API key was deprecated on 31 March 2026. Use an access token instead.
{% endhint %}

## Best practice 💡

* **One token per integration**: Create a separate token for each system so you can revoke one without breaking the others.
* **Least privilege**: Only tick the scopes the integration needs.
* **Stay under the rate limit**: Spread bulk jobs over time, and when you are told to wait, wait before retrying instead of retrying straight away.
* **Keep tokens secret**: Store tokens in environment variables or a secrets manager. Never put them in front-end code or a code repository.
* **Watch Last Used**: The Access Token table shows when each token was last used. Delete tokens that are no longer needed.
