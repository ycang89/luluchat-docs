# Add to Ticket Stage

## What is Add to Ticket Stage?

**Add to Ticket Stage** is an action that creates a new ticket for the contact in the ticket pipeline and stage you choose. Use it to turn customer requests into tickets automatically, for example when a customer reports a problem with an order. It can also send the customer a link to the ticket, so they can follow its progress themselves.

This action only appears if your plan includes **Tickets** and you have access to it.

## When to use it?

* **Problem reports**: A customer picks "Report a problem" in a menu, and a ticket is created in *Open*.
* **Failed lookups**: An order lookup [Webhook](webhook.md) fails, so the flow creates a ticket for the team to check by hand.
* **Refund or complaint requests**: Log every request on the Tickets board so nothing is missed.
* **Self-service tracking**: Send the ticket link right after the ticket is created, so customers can check the status without asking your team.

## How to set it up (Step by Step)

{% stepper %}
{% step %}
#### Add the action

Go to **Automations** > **Message Flows**, open the flow and click **Edit Flow**. Click an **Action** step (or add one), then click **Add to Ticket Stage**.

The new card says "Please configure ticket pipeline, stage, and fields." and has a red border until you choose a stage.
{% endstep %}

{% step %}
#### Fill in the ticket details

Click the card and fill in:

| Field | What to enter |
| --- | --- |
| **Ticket Pipeline** | The pipeline for the ticket, e.g. *Customer Support*. |
| **Stage** | The stage the new ticket starts in, e.g. *Open*. The list shows the stages of the pipeline you picked. |
| **Title** | The ticket summary. You can type placeholders, e.g. `Order problem from {{Full Name}}`. |
| **Description** | More details, e.g. `Order {{order_no}} could not be found. Customer phone: {{Contact No}}`. |
| **Collaborators** | Team members to add to the ticket (optional). |
| **Insert a note into the conversation when ticket created** | Turn on to add an internal note to the chat with the ticket number and a link. |
| **Send the ticket link to the customer when ticket created** | Turn on to message the customer a link to the ticket's public page (see the next step). |

<figure><img src="../../../.gitbook/assets/flow-action-add-ticket-stage-form.png" alt="Add to Ticket Stage window with Ticket Pipeline Customer Support, Stage Open, Title Order problem from {{Full Name}}, a Description with {{order_no}} and {{Contact No}}, the Send the ticket link switch turned on, and a Ticket link message containing {{ticketLink}}"><figcaption><p>Add to Ticket Stage settings</p></figcaption></figure>
{% endstep %}

{% step %}
#### Send the ticket link to the customer (optional)

Turn on **Send the ticket link to the customer when ticket created**. A **Ticket link message** box appears with a ready-made message. Edit it to match your tone, in the language your customers use.

* Keep `{{ticketLink}}` in the message. It is replaced with the link to the new ticket. You can't save the message without it.
* Click the **{{}}** button next to the box to insert other placeholders, such as `{{Full Name}}`.

Click **Submit**.

{% hint style="warning" %}
**The ticket pipeline must be Public.** Only Public pipelines give each ticket a public page. If you pick a Private pipeline, a warning appears here and on the action card, and the link will not open for the customer. Change **Pipeline visibility** to **Public** in the pipeline settings on the Tickets [Board](../../../tickets/board.md), or choose a Public pipeline.
{% endhint %}

{% hint style="info" %}
**Channel differences**

* **WhatsApp (Personal)**: The message is sent as usual. Contacts who opted out don't receive it.
* **WhatsApp Cloud API**: The message is only delivered if the customer messaged you in the last 24 hours. To reach customers outside that window, leave the switch off and add a [Message Template](../../content-nodes/message-template.md) step after this action, with `{{ticketLink}}` as a variable in the template **body**.
* **Messenger and Instagram**: The message can only be delivered within 7 days of the customer's last message.
{% endhint %}
{% endstep %}

{% step %}
#### Check the card and publish

The card now shows "Create a ticket in **Customer Support** — stage **Open**.", the title, description and collaborators. If you turned on the note, it also says "A note will be added to the conversation when the ticket is created". If you turned on the ticket link, it shows your **Ticket link message**. Click **Publish Flow**.

<figure><img src="../../../.gitbook/assets/flow-action-add-ticket-stage-card.png" alt="Escalate to Support Action step with the Add to Ticket Stage card: Create a ticket in Customer Support, stage Open, with the title, description, collaborators Daniel Wong and Priya Nair, and a blue note saying a note will be added to the conversation"><figcaption><p>The saved action card</p></figcaption></figure>
{% endstep %}
{% endstepper %}

## What happens after it triggers?

* A new ticket is created and linked to the contact, in the pipeline and stage you chose, with **Medium** priority.
* Placeholders in **Title** and **Description** are replaced with the contact's details.
* The collaborators you chose are added to the ticket.
* If **Insert a note** is on, an internal note from the automation is added to the chat, e.g. `🎫 Ticket created: [SUP-12] https://…`. The customer doesn't see it. Your team can click the link to open the ticket.
* If **Send the ticket link** is on, the customer receives your **Ticket link message** with the link to the ticket.
* The flow continues to the next step. `{{ticketLink}}` stays available, so you can also use it in **Message** and **Message Template** steps that run after this action.

## Important behavior to know

* **A new ticket every time**: If the same contact reaches this action twice, they get two tickets. It doesn't move an existing ticket.
* **Pick the pipeline first**: Changing **Ticket Pipeline** clears **Stage**. Choose the stage again.
* **The note needs a ticket**: The note is only added if the ticket was created.
* **The link belongs to the new ticket**: `{{ticketLink}}` always points to the ticket this action just created. If the ticket could not be created, no link message is sent.
* **Anyone with the link can open it**: The public page needs no login. Don't put sensitive details in the ticket's title or description.
* **Only after this action**: `{{ticketLink}}` is empty in steps that run before the ticket is created. It appears in the **Content Parameters** list of Message and Message Template steps once the flow has an Add to Ticket Stage action.
* **The link message counts as a message**: If your message limit is reached, the ticket is still created but the link message is skipped.
* **One per Action step**: You can't add this action twice in one Action step. The app shows "This action already exists in the current Action Node."

## Common issues & solutions

* **The button is missing**: Your plan doesn't include Tickets, or you don't have access to it.
* **No ticket was created**: Check that the flow is published and the contact actually took the path with this action. Make sure a **Stage** is selected (the card isn't red).
* **Duplicate tickets**: Place the action where each contact only passes once, for example after a menu choice instead of at the start of the flow.
* **The pipeline or stage isn't in the list**: Create it on the Tickets [Board](../../../tickets/board.md), then reopen the action.
* **The customer didn't get the link (WhatsApp Cloud API)**: The customer's last message was more than 24 hours ago, so the message shows as failed in the chat. Use a **Message Template** step with `{{ticketLink}}` instead.
* **The link doesn't open**: The ticket's pipeline is **Private**. Change **Pipeline visibility** to **Public**.
* **"Please add {{ticketLink}} to the message…"**: The **Ticket link message** is missing the placeholder. Insert it with the **{{}}** button.
* **The customer received the text `{{ticketLink}}`**: The Message or Message Template step ran before the ticket was created. Move it after this action.
* **Placeholders show up as text**: Check the spelling. It must match exactly, such as `{{Full Name}}`, `{{Contact No}}`, or a custom attribute name in double curly brackets, such as `{{order_no}}`.

## Best practice 💡

* Use a clear **Title** with placeholders, such as `Order problem from {{Full Name}}`, so tickets are easy to recognise on the board.
* Turn on **Insert a note** so agents in the Inbox can open the ticket straight from the chat.
* Add collaborators so the right people see the ticket right away.
* Send the ticket link so customers can track progress themselves, and say what happens next, e.g. "We'll reply within 1 working day."
* Pair it with [Send WhatsApp Message](send-whatsapp-message.md) to alert the manager on duty.

## Related Documentation

* [Tickets](../../../tickets/index.md)
* [Tickets Board](../../../tickets/board.md)
* [Internal Note](../../../inbox/internal-note.md)
* [Add to Deal Stage](add-deal-stage.md)
* [Logic: Actions](../actions.md)
