# Messaging

Tools for working with chats: find chats, read the conversation, draft a reply for an agent to approve, and save a summary for your team. Drafts and summaries are part of [AI Assist](../../developer-guide/ai-assist.md).

{% hint style="info" %}
`channel_uuid` and `contact_number` are explained in [Common parameters](index.md#common-parameters).
{% endhint %}

## Chats & Messages

### list\_chatrooms

**Read** · List the chats of one channel, newest last message first, the same list as the Inbox. Each row shows who the chat is with, the assignee, tags and the last message.

**Example prompt:** *"Which chats came in last week?"*

| Parameter | Required | Description |
| --- | --- | --- |
| `channel_uuid` | Yes | Channel UUID |
| `search` | No | Matches the contact's name, username, phone number or group name, 2–100 characters. Message text is **not** searched. |
| `assignee_id` | No | Only chats assigned to this team member (`0` = only unassigned chats) |
| `collaborator_id` | No | Only chats where this team member is a collaborator |
| `tag_id` | No | Only chats whose contact has this tag |
| `from` / `to` | No | Only chats whose **last message** is between these dates (`YYYY-MM-DD`, team timezone) |
| `type` | No | `all` (default), `individual` or `group` |
| `limit` | No | Chats per page, 1–50 (default 20) |
| `cursor` | No | Next page, from the previous response |

{% hint style="info" %}
Archived chats, broadcast lists and chats of deleted contacts are never listed. `from` / `to` look at the chat's last message only, so a chat with an older message in the range but a newer last message is left out.
{% endhint %}

### get\_chat\_messages

**Read** · Read the actual messages exchanged with a contact. Returns the most recent page of the conversation, ordered oldest-first so it reads like a transcript.

**Example prompt:** *"What did Aina say about the refund?"*

| Parameter | Required | Description |
| --- | --- | --- |
| `channel_uuid` | Yes | Channel UUID |
| `contact_number` | Yes | Contact number, or a group ID ending in `@g.us` |
| `limit` | No | Messages per page, 1–100 (default 30) |
| `before_id` | No | Get messages older than this message ID (to page back through history) |
| `after_id` | No | Get messages newer than this message ID |
| `from` / `to` | No | Only messages between these dates (`YYYY-MM-DD`, team timezone) |
| `sent_by` | No | `contact`, `team` or `all` (default) |
| `search` | No | Text search, 2–100 characters |

{% hint style="warning" %}
`search` only covers the **last 4 months** and returns at most about 100 of the newest matches. To read older history, page back with `before_id`. Internal notes are **not** included. Use [`get_contact_notes`](contact-management.md#get_contact_notes) for those.
{% endhint %}

## AI Drafts & Summaries

### create\_ai\_draft

**Write** · Propose a reply to the customer as an **AI draft**. The draft is **never sent by itself**: it appears in the chat in the Inbox, where an agent approves, edits or rejects it. A chat holds one waiting draft, so a new draft replaces the one still waiting.

**Example prompt:** *"Draft a reply to Aina saying we open at 9am tomorrow."*

| Parameter | Required | Description |
| --- | --- | --- |
| `channel_uuid` | Yes | Channel UUID |
| `contact_number` | Yes | Contact number |
| `type` | Yes | `message` (text), `image`, `video`, `audio` or `document` |
| `message` | For text | Reply text up to 4096 characters. The caption for an image, video or document. Leave it out for audio. |
| `url` / `mime` | For files | A public link to the file and its type, e.g. `image/jpeg` or `application/pdf` |
| `seconds` | For audio | Length of the voice message in seconds |
| `confidence` | No | How sure the AI is, 0 to 1. Shown to the agent as a percentage. |
| `is_need_human` | No | `true` shows *Needs a human to check this before sending.* on the card |
| `sent_by` | No | Name shown as the author, up to 100 characters (default **AI Agent (Tools)**) |

{% hint style="info" %}
The AI app usually reads the conversation with `get_chat_messages` first, so the reply fits what the customer asked.
{% endhint %}

### create\_ai\_summary

**Write** · Save a summary of a conversation for your team. It appears in the chat as an **AI summary** card and in the **Summaries** tab of the contact info panel. It is **never sent to the customer**.

**Example prompt:** *"Summarise my chat with Aina for the team."*

| Parameter | Required | Description |
| --- | --- | --- |
| `channel_uuid` | Yes | Channel UUID |
| `contact_number` | Yes | Contact number |
| `text` | Yes | The summary, plain text up to 10,000 characters |
| `sent_by` | No | Name shown as the author, up to 100 characters (default **AI Agent (Tools)**) |

{% hint style="info" %}
Each call saves another summary, and every summary is kept as the chat's summary history. This tool does not answer the **Generate summary** button in the Inbox. That button sends a request to your own AI through [Event Webhooks](../../developer-guide/ai-assist.md#how-it-connects).
{% endhint %}
