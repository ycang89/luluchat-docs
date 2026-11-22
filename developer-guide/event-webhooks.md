# Event Webhooks

## What are Event Webhooks?

Event Webhooks let Luluchat notify your system when something changes, for example when a contact is created, updated or tagged, or when a message is sent or received. Instead of asking the API for changes over and over, you give Luluchat a URL and it sends a request to that URL as soon as the event happens.

Use it to keep a CRM, database or spreadsheet in sync with your Luluchat contacts, or to copy chat messages into your own system.

{% hint style="info" %}
Event Webhooks send data **out of** Luluchat. To start a message flow **from** your system, use the [Webhook Trigger](webhook-trigger.md) instead.
{% endhint %}

{% hint style="info" %}
This page introduces what Event Webhooks offer and how to get started. The requests, the data your server receives and the signature check are documented in one place only, our [Event Webhooks Postman documentation](https://documenter.getpostman.com/view/985588/2sBXiqE99Z), so they are always up to date.
{% endhint %}

## Available events

| Event | Sent when | Details in Postman |
| --- | --- | --- |
| `contact.created` | A new contact is created | [Contact events](https://documenter.getpostman.com/view/985588/2sBXiqE99Z#36f567a8-75a9-45d1-a72b-2d7918888fe0) |
| `contact.updated` | A contact is updated, including its assignee, subscription (opt-in/opt-out), collaborators or custom attributes | [Contact events](https://documenter.getpostman.com/view/985588/2sBXiqE99Z#36f567a8-75a9-45d1-a72b-2d7918888fe0) |
| `contact.tag-updated` | Tags are added to or removed from a contact | [Contact events](https://documenter.getpostman.com/view/985588/2sBXiqE99Z#36f567a8-75a9-45d1-a72b-2d7918888fe0) |
| `contact.list-updated` | A contact is added to or removed from a custom list (inbox tab) | [Contact events](https://documenter.getpostman.com/view/985588/2sBXiqE99Z#36f567a8-75a9-45d1-a72b-2d7918888fe0) |
| `message.all` | A contact sends a message, your team sends one, or an Open API send fails. Works on WhatsApp, WhatsApp Cloud (WABA), Messenger and Instagram channels. | [Message events](https://documenter.getpostman.com/view/985588/2sBXiqE99Z#ace778f2-801a-5812-9d81-a874ab9dfeb7) |
| `ai-event.all` | An agent asks for an AI summary, or an AI draft is approved, edited, rejected or replaced. See [AI Assist](ai-assist.md). | [AI Event Catalog](https://documenter.getpostman.com/view/985588/2sBXiqE99Z#cd72e2f0-26ba-4c6e-b06f-6949ff4811f5) |

## Availability by plan

| | Starter | Pro | Business |
| --- | --- | --- | --- |
| Event Webhook | Not included | Included | Included |

Only teams whose plan includes Event Webhook can register webhooks and receive events. On Starter, registering a webhook is refused and no events are sent. To use Event Webhooks, upgrade to Pro or Business in `Plans`.

Event Webhooks have no per-minute limit, but the requests you make to register or manage webhooks count toward your [Open API limits](open-api.md#rate-limits-by-plan).

## Prerequisites

* **A Pro or Business plan.** See [Availability by plan](#availability-by-plan). Check `Settings` > `Account` > `Integration` > **Event Webhook**: it shows *Event webhook is enabled* when it's on.
* **An access token with All Event Webhook Scopes.** See [Open API: Create an access token](open-api.md#step-1-create-an-access-token).
* **A public HTTPS URL** on your server that Luluchat can send events to.

## How to register an event webhook (Step by Step)

{% stepper %}
{% step %}
#### Create an access token

Go to `Settings` > `Account` > [**Integration**](https://app.luluchat.io/settings?view=integration) > **Access Token** and click **Create Access Token**. Under **Scopes**, tick **All Event Webhook Scopes**. Copy the token.

{% hint style="warning" %}
Tick **All Event Webhook Scopes**, not only **Read / Write**. Read / Write alone can register webhooks but can't list them.
{% endhint %}
{% endstep %}

{% step %}
#### Prepare your webhook URL

Create a URL on your server that receives the events, answers quickly and checks that each request really comes from Luluchat. What it receives and how to check it are in the [Postman documentation](https://documenter.getpostman.com/view/985588/2sBXiqE99Z).

{% hint style="success" %}
**Tip:** For a quick test, use a free request inspector such as [webhook.site](https://webhook.site) as your URL and watch the events arrive.
{% endhint %}
{% endstep %}

{% step %}
#### (Optional) Choose one channel

By default a webhook receives events from **all channels** in your team. To receive events from one channel only, look up that channel with [Channel listing](https://documenter.getpostman.com/view/985588/2s9YJW4RAc#92ba44cb-d711-43b1-8979-8b2b6b04bd25) and register the webhook for it.
{% endstep %}

{% step %}
#### Register the webhook

Register your URL once for each event you want to receive. See [Register Webhook](https://documenter.getpostman.com/view/985588/2sBXiqE99Z#694a7528-5e46-414f-92e1-e6be2ae99ad9). To see which events your team can subscribe to, use [List Available Events](https://documenter.getpostman.com/view/985588/2sBXiqE99Z#c25165ac-79ad-439b-8580-87365e3e36e2).
{% endstep %}

{% step %}
#### Save the signing secret

Your first registration returns a signing secret. Store it securely on your server: you use it to check that requests really come from Luluchat. It's the same secret for all webhooks in your team.
{% endstep %}

{% step %}
#### Test it

Make a change in Luluchat, e.g. add a tag to a test contact for `contact.tag-updated`, or send a message to your channel for `message.all`. Your URL should receive a request within a few seconds.
{% endstep %}
{% endstepper %}

## Manage your webhooks

| To | See in Postman |
| --- | --- |
| See your subscriptions and your current signing secret | [List Registered Webhooks](https://documenter.getpostman.com/view/985588/2sBXiqE99Z#10cfb52a-e391-4ae6-84ff-a962ecd33ea1) |
| Change a webhook URL | Register the same event again with the new URL: [Register Webhook](https://documenter.getpostman.com/view/985588/2sBXiqE99Z#694a7528-5e46-414f-92e1-e6be2ae99ad9) |
| Stop receiving an event | [Remove Webhook](https://documenter.getpostman.com/view/985588/2sBXiqE99Z#bdf49bea-487a-4d6e-be88-688e3988672c) |
| Replace a signing secret that may have leaked | [Reset Signing Secret](https://documenter.getpostman.com/view/985588/2sBXiqE99Z#f2ad7c4f-51a8-4d0c-b7a3-b539d3f82d45) |

{% hint style="warning" %}
When you reset the signing secret, the old one stops working immediately. Update your server with the new secret right away, or it will reject every event.
{% endhint %}

## Important behavior to know

* **Team scoped**: Webhooks only receive events for the team that owns the token.
* **One URL per event**: Each event can have one URL for all channels, plus one URL per channel.
* **Plan and subscription**: If your plan doesn't include Event Webhook (for example after moving to Starter) or your subscription expires, no events are sent.
* **Retries**: If your server doesn't answer in time, Luluchat tries again a few times and then drops the event. The same event may therefore arrive more than once, and events may arrive slightly out of order.
* **Bulk imports**: Importing contacts sends events for each contact whose custom lists change, so expect bursts during an import.
* **Message volume**: `message.all` sends every message in and out of your channels, including broadcasts. Make sure your server can keep up, or subscribe one channel only.

## Common issues & solutions

* **Registering is refused**: Your plan doesn't include Event Webhook. Upgrade to Pro or Business. See [Availability by plan](#availability-by-plan).
* **Listing webhooks is refused**: The token only has **Read / Write**. Create a token with **All Event Webhook Scopes**.
* **The channel is not found**: The channel doesn't belong to your team. Look it up with [Channel listing](https://documenter.getpostman.com/view/985588/2s9YJW4RAc#92ba44cb-d711-43b1-8979-8b2b6b04bd25).
* **Nothing arrives**: Check that the URL is public and uses HTTPS, that it answers quickly, and that the webhook shows up in [List Registered Webhooks](https://documenter.getpostman.com/view/985588/2sBXiqE99Z#10cfb52a-e391-4ae6-84ff-a962ecd33ea1).
* **The signature never matches**: Make sure you check the request body exactly as received, before any parsing, and that you use the latest secret.

## Best practice 💡

* **Reply fast, work later**: Acknowledge the event right away and process it in a background job.
* **Always verify the signature** before trusting the data.
* **Handle duplicates**: Your server may receive the same event more than once after a retry.
* **Subscribe only to what you need** to reduce traffic to your server.
