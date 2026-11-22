# AI Assist

## What is AI Assist?

AI Assist lets your own AI system work alongside your team in the Luluchat Inbox. Once connected, your AI can:

* **Suggest replies (AI drafts)**: Your AI writes a reply, and an agent approves, edits or rejects it before anything reaches the customer.
* **Summarise conversations (AI summaries)**: Your AI posts a short summary of a chat, either when an agent asks for one or on its own schedule.

Luluchat does not write the drafts or summaries itself. It gives any AI provider one way to plug in, and shows the results to your team.

{% hint style="info" %}
This page introduces what AI Assist offers. The request and response details live in one place only, our Postman documentation, so they are always up to date: [Post AI Event](https://documenter.getpostman.com/view/985588/2s9YJW4RAc#3d2f3eb6-d774-4688-8ad2-3761c4a38147) for what your AI sends to Luluchat, and the [AI Event Catalog](https://documenter.getpostman.com/view/985588/2sBXiqE99Z#cd72e2f0-26ba-4c6e-b06f-6949ff4811f5) for the events Luluchat sends to your AI.
{% endhint %}

## When to use it?

* You already run an AI assistant (your own or a vendor's) and want its suggestions to appear inside the Inbox.
* You want a person to check AI replies before they are sent.
* You want agents to catch up on a long chat quickly, or to hand a chat over with a summary.

AI Assist works on WhatsApp, WhatsApp Cloud (WABA), Messenger and Instagram channels.

## What your team sees in the Inbox

### AI drafts

A draft appears in the chat as a card titled **AI draft**, marked **Only your team can see this**. The agent chooses one of:

* **Approve & send**: Sends the draft to the customer as it is, in the agent's name.
* **Edit**, then **Save & send**: Sends the agent's corrected version instead.
* **Reject**: Discards the draft. Nothing is sent.

Your AI can add two optional signals to a draft:

* **Confidence**: Shown as a percentage on the card.
* **Needs a human**: Shows the notice *Needs a human to check this before sending.*

Both are for the agent's information only. Luluchat does not block, hide or reorder drafts because of them.

Chats with a draft waiting show a robot icon in the chat list, so agents can spot them without opening each chat.

### AI summaries

A summary appears in the chat as an **AI summary** card, and in the **Summaries** tab of the contact info panel, newest first. Every summary is kept, so the tab is also the chat's summary history.

If your AI is set up to receive requests, the tab also has a **Generate summary** button. It shows *Generating summary…* until your AI answers.

{% hint style="info" %}
Drafts and summaries are for your team only. They are never sent to the customer, are not counted as unread, and do not change the chat's preview in the chat list.
{% endhint %}

## How it connects

AI Assist is built on two things you may already use:

| Direction | What it is for | Built on |
| --- | --- | --- |
| Your AI → Luluchat | Posting a draft or a summary, withdrawing a draft, or reporting that a summary could not be written | The [Open API](open-api.md), with an access token |
| Luluchat → your AI | Asking for a summary, and telling your AI what happened to each draft (approved, edited, rejected or replaced) | [Event Webhooks](event-webhooks.md), with the `ai-event.all` event. See the [AI Event Catalog](https://documenter.getpostman.com/view/985588/2sBXiqE99Z#cd72e2f0-26ba-4c6e-b06f-6949ff4811f5). |

Your AI does not need both. It can post drafts and summaries with only an access token. The event webhook is needed for the **Generate summary** button, and to learn what agents did with each draft.

## How to set it up (Step by Step)

{% stepper %}
{% step %}
#### Create an access token with the AI scope

Go to `Settings` > `Account` > [**Integration**](https://app.luluchat.io/settings?view=integration) > **Access Token** and click **Create Access Token**. Under **Scopes**, tick **All Open API scopes** > **AI Draft & Summary** (`api:ai:*`). See [Open API: Create an access token](open-api.md#step-1-create-an-access-token).

If your AI needs to read the conversation before it writes, also tick **Message** > **Read Only**.
{% endstep %}

{% step %}
#### (Optional) Subscribe to `ai-event.all`

Register an event webhook for `ai-event.all`, the same way as any other event. See [Event Webhooks](event-webhooks.md#how-to-register-an-event-webhook-step-by-step). You can subscribe for the whole team or for one channel.
{% endstep %}

{% step %}
#### Build against the Postman documentation

Follow [Post AI Event](https://documenter.getpostman.com/view/985588/2s9YJW4RAc#3d2f3eb6-d774-4688-8ad2-3761c4a38147) in the Postman documentation for what your AI sends, and the [AI Event Catalog](https://documenter.getpostman.com/view/985588/2sBXiqE99Z#cd72e2f0-26ba-4c6e-b06f-6949ff4811f5) for what it receives.
{% endstep %}

{% step %}
#### Test it

Post a draft to a test chat and open that chat in the Inbox: the **AI draft** card should appear straight away. Then click **Generate summary** in the **Summaries** tab and check that your AI receives the request.
{% endstep %}
{% endstepper %}

## Important behavior to know

* **One waiting draft per chat**: A newer draft replaces the one still waiting. Your AI is told the older draft was replaced.
* **One draft, one message**: A draft is a text, or one image, video, document or voice message. Agents can edit the text or caption but not the file. A voice message can only be approved or rejected.
* **First action wins**: Once one agent approves, edits or rejects a draft, the card disappears for everyone.
* **Sending rules still apply**: An approved draft is sent like any message from the agent. If the reply window is closed (24 hours on WhatsApp Cloud, 7 days on Messenger and Instagram), the draft can't be sent and stays waiting.
* **Summary requests time out**: If your AI does not answer within 10 minutes, the **Summaries** tab shows that it did not answer in time, and the agent can try again.
* **Summaries without a request**: Your AI can post a summary at any time. It does not need to wait for an agent to ask.

{% hint style="warning" %}
The **Generate summary** button needs a plan that includes Event Webhook (Pro or Business) and a webhook subscribed to `ai-event.all`. See [Event Webhooks: Availability by plan](event-webhooks.md#availability-by-plan).
{% endhint %}

## Common issues & solutions

| Issue | What to check |
| --- | --- |
| The **Summaries** tab is missing | It appears once your AI can receive summary requests, or once the chat has at least one summary |
| No **Generate summary** button | Your plan must include Event Webhook, and a webhook must be subscribed to `ai-event.all` for the team or for that channel |
| Posting a draft or summary is refused | The access token needs the **AI Draft & Summary** scope. See [Open API: Choosing scopes](open-api.md#choosing-scopes). |
| *This AI draft was already handled.* | A teammate acted on the draft first, or your AI replaced or withdrew it |
| A draft won't send | The reply window is closed or the message limit is reached. The reason is shown, and the draft stays waiting. |

## Best practice 💡

* **Use the signals honestly**: Set **Needs a human** when your AI is unsure, so agents know which drafts to read carefully.
* **Withdraw stale drafts**: If the customer sends a new message or an agent replies first, withdraw the draft or send a newer one.
* **Answer summary requests quickly**: Acknowledge the request straight away, then post the summary when it is ready.
* **A separate token for your AI**: Give your AI its own access token with only the scopes it needs, so you can revoke it without affecting other integrations.
