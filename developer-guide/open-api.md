# Open API

## What is the Open API?

The Luluchat Open API lets your own systems work with your Luluchat workspace. For example, you can keep contacts in sync with your CRM, send messages into existing chats, create and update deals, or look up the message flows you can trigger with a [Webhook Trigger](webhook-trigger.md).

{% hint style="info" %}
This page introduces what the Open API offers and how to get access. The parameters and sample responses of each API are documented in one place only, our [Postman documentation](https://documenter.getpostman.com/view/985588/2s9YJW4RAc), so it is always up to date.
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

A token can only do what its scopes allow. In the **Scopes** list, open **All Open API scopes** and tick the areas your system needs. The **Scope** column in [Endpoints](#endpoints) shows what each API needs.

<figure><img src="../.gitbook/assets/open-api-token-scopes.png" alt="Scope list in the Create Access Token dialog" width="360"><figcaption><p>Open API scopes</p></figcaption></figure>

{% hint style="warning" %}
**Tick the group, not only "Read / Write".** A scope only allows what it names: **Read / Write** lets you make changes but **not** read, which needs **Read Only**. Ticking the group (e.g. **Contact**) includes both.
{% endhint %}

## Step 2: Call the API

Send the token in the `Authorization` header of every request:

```
Authorization: Bearer YOUR_ACCESS_TOKEN
Accept: application/json
Content-Type: application/json
```

**Example: check that your token works**

```bash
curl https://open-api.luluchat.io/v1/teams/me \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  -H "Accept: application/json"
```

## Response format

Every response is JSON with the same wrapper:

```json
{
  "status": true,
  "message": "OK",
  "data": { },
  "http_status": 200
}
```

* `status` is `true` when the request succeeded.
* List endpoints also return `meta` with `page`, `pages`, `perpage` and `total`.

## Endpoints

Each API below links to its page in the Postman documentation, where you will find its parameters and sample responses.

### Team

| API | What it does | Scope |
| --- | --- | --- |
| [Get team profile](https://documenter.getpostman.com/view/985588/2s9YJW4RAc#de644deb-092f-4c29-8c38-d965b5a9d9f2) | Returns the team (workspace) that owns the token. Useful to test your token. | `api:team:read` |
| [List team members](https://documenter.getpostman.com/view/985588/2s9YJW4RAc#6e9029da-b518-42fd-a6dc-b15230bc5b7d) | Lists the people in your team, so your system knows who a contact can be assigned to. | `api:user:read` |
| [Get a team member](https://documenter.getpostman.com/view/985588/2s9YJW4RAc#7e73449b-1689-4abf-914b-9327eceec717) | Returns one team member. | `api:user:read` |

### Channels

| API | What it does | Scope |
| --- | --- | --- |
| [List channels](https://documenter.getpostman.com/view/985588/2s9YJW4RAc#92ba44cb-d711-43b1-8979-8b2b6b04bd25) | Lists your team's channels. Deleted channels are not included. | `api:channel:read` |
| [Send messages](https://documenter.getpostman.com/view/985588/2s9YJW4RAc#d91ab80f-3e2d-44a4-a863-5bacec78495e) | Sends messages into an existing chat, for example a reply from your own chatbot. | `api:message:write` |
| [List message templates](https://documenter.getpostman.com/view/985588/2s9YJW4RAc#751af078-a576-4461-96e2-c9581ca2cde6) | Lists the approved message templates of a WhatsApp Cloud (WABA) or Messenger channel. | `api:template:read` |

### Message flows

| API | What it does | Scope |
| --- | --- | --- |
| [List message flows](https://documenter.getpostman.com/view/985588/2s9YJW4RAc#03d25441-4041-4c57-9cf7-a7c626cd3496) | Lists your message flows, so you can start one with a [Webhook Trigger](webhook-trigger.md). | `api:flow:read` |

### Contacts

| API | What it does | Scope |
| --- | --- | --- |
| [List contacts](https://documenter.getpostman.com/view/985588/2s9YJW4RAc#660b64b1-dcf9-4f30-940a-c70d1d1d4b88) | Lists your team's contacts, newest first. | `api:contact:read` |
| [Create a contact](https://documenter.getpostman.com/view/985588/2s9YJW4RAc#f8f857cd-41ef-4f5e-8f56-a99fae6068ab) | Creates a contact by phone number on a WhatsApp or WhatsApp Cloud (WABA) channel, like adding a contact in Luluchat. | `api:contact:write` |
| [Create or update a contact](https://documenter.getpostman.com/view/985588/2s9YJW4RAc#edf1112a-0ef5-47cf-b9c7-5c0b28f1044e) | Creates the contact if the phone number is new on the channel, otherwise updates the contact that has it. | `api:contact:write` |
| [Get a contact](https://documenter.getpostman.com/view/985588/2s9YJW4RAc#581fb541-c23b-46e4-bffb-28c7b7952367) | Returns one contact with its channel, assignee, collaborators, tags, lists and custom attributes. | `api:contact:read` |
| [Update a contact](https://documenter.getpostman.com/view/985588/2s9YJW4RAc#cecaaf50-2948-410c-a9a8-de0d2cd216b0) | Updates a contact's name, display name, remarks or subscription. | `api:contact:write` |
| [Delete a contact](https://documenter.getpostman.com/view/985588/2s9YJW4RAc#b3657e8e-9564-4ef3-99b5-f9ad4b0ee79b) | Deletes a contact, like deleting it in the Inbox. | `api:contact:write` |
| [Assign a contact](https://documenter.getpostman.com/view/985588/2s9YJW4RAc#d934429b-fc6e-4302-9df8-9fd20c8492a8) | Assigns the contact to a team member. It works like assigning in the Inbox: the member is notified and message flows run. | `api:contact:write` |
| [Unassign a contact](https://documenter.getpostman.com/view/985588/2s9YJW4RAc#7caf5da2-8e0e-46b3-bdab-9aa28dd5ec63) | Removes the contact's assignee. | `api:contact:write` |
| [Add tags to a contact](https://documenter.getpostman.com/view/985588/2s9YJW4RAc#683f9b52-545f-43b1-a042-10a14468303a) | Adds one or more tags to a contact. Tags it already has are kept. | `api:contact:write` |
| [Remove a tag from a contact](https://documenter.getpostman.com/view/985588/2s9YJW4RAc#369d7160-7e6d-4f54-aa9f-1b8aaa07c6af) | Removes one tag from a contact. | `api:contact:write` |
| [Set contact attributes](https://documenter.getpostman.com/view/985588/2s9YJW4RAc#f7807078-6d69-4108-87d2-f36599e1921c) | Sets one or more of a contact's custom attribute values. | `api:contact:write` |
| [Clear a contact attribute](https://documenter.getpostman.com/view/985588/2s9YJW4RAc#f95485d0-9e5e-4998-ad19-57a7323329f5) | Clears one of a contact's custom attribute values. | `api:contact:write` |
| [Add collaborators to a contact](https://documenter.getpostman.com/view/985588/2s9YJW4RAc#d21694c8-8857-46cb-b5ea-57cfcea3e54b) | Adds one or more team members as collaborators on a contact. | `api:contact:write` |
| [Remove a collaborator from a contact](https://documenter.getpostman.com/view/985588/2s9YJW4RAc#0708bfb8-b0db-41fc-81ec-592ee0c7a321) | Removes one collaborator from a contact. | `api:contact:write` |
| [Add a contact to an inbox tab](https://documenter.getpostman.com/view/985588/2s9YJW4RAc#3f0cd4ff-7fa7-45fd-b4e7-f1cb1c91c90b) | Adds a contact to one of your custom inbox tabs. It stays in its other tabs. | `api:contact:write` |
| [Remove a contact from an inbox tab](https://documenter.getpostman.com/view/985588/2s9YJW4RAc#19d8dd19-c7d1-48db-8042-fa1d175823aa) | Removes a contact from one of your custom inbox tabs. | `api:contact:write` |
| [Read message history](https://documenter.getpostman.com/view/985588/2s9YJW4RAc#8aa999a4-e8b6-43b9-ab7c-333560b7b49a) | Reads a contact's messages, newest first: the same messages the Inbox shows for the chat. | `api:message:read` |

### Tags, custom attributes and inbox tabs

| API | What it does | Scope |
| --- | --- | --- |
| [List tags](https://documenter.getpostman.com/view/985588/2s9YJW4RAc#72ff3edd-4fbd-4f3b-b751-8446e83c02ac) | Lists your team's tags. | `api:tag:read` |
| [Create a tag](https://documenter.getpostman.com/view/985588/2s9YJW4RAc#00e83245-89eb-4b50-9e05-73bf8facbd09) | Creates a tag in your team. | `api:tag:write` |
| [List custom attributes](https://documenter.getpostman.com/view/985588/2s9YJW4RAc#7d8c2f9d-5f89-40a5-a2bf-49cb72e7dd32) | Lists your team's custom attributes. | `api:attribute:read` |
| [List inbox tabs](https://documenter.getpostman.com/view/985588/2s9YJW4RAc#4883dae4-b8b6-4b29-a6dc-8d7b2a3fbac6) | Lists your team's inbox tabs, in the order the Inbox shows them. | `api:contact:read` |

### Deals

| API | What it does | Scope |
| --- | --- | --- |
| [List deal pipelines](https://documenter.getpostman.com/view/985588/2s9YJW4RAc#1b6b03a3-e8c0-4d5f-8a53-e46d14cf5c25) | Lists your deal pipelines, each with its stages. | `api:deal:read` |
| [List deal tags](https://documenter.getpostman.com/view/985588/2s9YJW4RAc#464d5cf3-d20f-4130-91d7-70e77a4113de) | Lists your deal tags. These label deals only, not contacts. | `api:deal:read` |
| [Create a deal tag](https://documenter.getpostman.com/view/985588/2s9YJW4RAc#b57c191a-50f0-4733-b360-f0173bb58d1c) | Creates a deal tag on a channel. | `api:deal:write` |
| [List a contact's deals](https://documenter.getpostman.com/view/985588/2s9YJW4RAc#b0835f56-c91f-4d2a-91b9-7b704c33447b) | Lists a contact's deals. | `api:deal:read` |
| [Create a deal for a contact](https://documenter.getpostman.com/view/985588/2s9YJW4RAc#64483354-a7c0-4082-96fd-1c608a72c9ef) | Creates a deal for a contact on a stage of one of its pipelines. | `api:deal:write` |
| [Update a deal](https://documenter.getpostman.com/view/985588/2s9YJW4RAc#b04d498f-0af3-4450-9a0c-4ce96ba624c9) | Moves a deal to another stage, or changes its fields, owner, collaborators or tags. | `api:deal:write` |

### AI Assist

| API | What it does | Scope |
| --- | --- | --- |
| [Post an AI event](https://documenter.getpostman.com/view/985588/2s9YJW4RAc#3d2f3eb6-d774-4688-8ad2-3761c4a38147) | Posts an AI draft for an agent to approve, edit or reject, or a summary of a chat. See [AI Assist](ai-assist.md). | `api:ai:write` |

### Event webhooks

| API | What it does | Scope |
| --- | --- | --- |
| [List available events](https://documenter.getpostman.com/view/985588/2s9YJW4RAc#057372e3-88b6-4d18-9087-744c8029241c) | Lists the events your team can subscribe to. | `api:event-webhook:read` |
| [Register an event webhook](https://documenter.getpostman.com/view/985588/2s9YJW4RAc#623d0a02-7de0-41d8-8833-22b40c0bbc83) | Subscribes a URL to an event. See [Event Webhooks](event-webhooks.md). | `api:event-webhook:write` |
| [List registered event webhooks](https://documenter.getpostman.com/view/985588/2s9YJW4RAc#3dc090b6-47bc-4424-9dc5-80e58d9ab95b) | Lists your subscriptions. | `api:event-webhook:read` |
| [Remove an event webhook](https://documenter.getpostman.com/view/985588/2s9YJW4RAc#18c7a421-b9c3-44e6-b378-725d503e53f2) | Unsubscribes from an event. | `api:event-webhook:write` |

New and changed APIs are announced in the Postman [Changelog](https://documenter.getpostman.com/view/985588/2s9YJW4RAc#45c83bf0-f046-404c-8ed9-b57e9d7a959b).

## Rate limits by plan

Each team can make a set number of Open API requests per minute, based on its Luluchat plan. Reads and writes are counted separately:

* **Read**: every `GET` request, for example [List channels](https://documenter.getpostman.com/view/985588/2s9YJW4RAc#92ba44cb-d711-43b1-8979-8b2b6b04bd25) or [Get a contact](https://documenter.getpostman.com/view/985588/2s9YJW4RAc#581fb541-c23b-46e4-bffb-28c7b7952367)
* **Write**: every other request (`POST`, `PUT`, `PATCH`, `DELETE`), for example [Assign a contact](https://documenter.getpostman.com/view/985588/2s9YJW4RAc#d934429b-fc6e-4302-9df8-9fd20c8492a8)

| Requests per minute | Starter | Pro | Business |
| --- | --- | --- | --- |
| Read | 20 | 120 | 250 |
| Write | 20 | 60 | 120 |

{% hint style="info" %}
**Free trial** follows the Starter limits. After you change plan, the new limits apply within 1 minute.
{% endhint %}

* **Per team, not per token**: All access tokens of a team share the same limit, so creating more tokens does not raise it.
* **Separate budgets**: Using up your writes does not block reads, and the other way round. [MCP](../mcp/index.md#rate-limits-by-plan) tool calls have their own limit and don't count here.
* **Over the limit**: The API answers with HTTP `429` and `{"status": false, "message": "Too Many Attempts.", "http_status": 429}`. The `Retry-After` header tells you how many seconds to wait before trying again.
* **Track your usage**: Every response includes `X-RateLimit-Limit` (your limit per minute) and `X-RateLimit-Remaining` (requests left in the current minute).

## Errors

| Message | What it means | How to fix it |
| --- | --- | --- |
| `Invalid Access Token` | The token is missing, wrong, expired or deleted | Check the `Authorization: Bearer ...` header, or create a new token |
| `Invalid Scope` | The token doesn't have the scope this endpoint needs | Create a token with the right scope. See [Choosing scopes](#choosing-scopes). |
| `Channel not found.` | The `channel_id` doesn't belong to your team | Get the correct `uuid` from [List channels](https://documenter.getpostman.com/view/985588/2s9YJW4RAc#92ba44cb-d711-43b1-8979-8b2b6b04bd25) |
| `Record not found.` on `/contacts/{id}` | The contact `id` doesn't belong to your team | Use the `contact_id` Luluchat sent you, from the same team the token belongs to |
| `Invalid assignee` | The `user_id` is not a member of your team | Pick an `id` from [List team members](https://documenter.getpostman.com/view/985588/2s9YJW4RAc#6e9029da-b518-42fd-a6dc-b15230bc5b7d) |
| `Assignee has no access to this contact's channel` | The member can't see the contact's channel | Pick a member whose `channels` includes the contact's channel |
| `Too Many Attempts.` (HTTP `429`) | Your team went over its requests per minute | Wait for the seconds in the `Retry-After` header, then retry. See [Rate limits by plan](#rate-limits-by-plan). |

{% hint style="warning" %}
**Old API keys no longer work.** Authenticating with the team API key was deprecated on 31 March 2026. Use an access token instead. `Invalid API Key` means the token wasn't recognised at all: check you created it in the same Luluchat environment you're calling, and that it hasn't been deleted.
{% endhint %}

## Best practice 💡

* **One token per integration**: Create a separate token for each system so you can revoke one without breaking the others.
* **Least privilege**: Only tick the scopes the integration needs.
* **Stay under the rate limit**: Spread bulk jobs over time, and on a `429` wait for `Retry-After` before retrying instead of retrying straight away.
* **Keep tokens secret**: Store tokens in environment variables or a secrets manager. Never put them in front-end code or a code repository.
* **Watch Last Used**: The Access Token table shows when each token was last used. Delete tokens that are no longer needed.
