# CoContext

**Different chats. Same context.**

Keep the details you choose from an AI conversation. Pick up where you left off in a new chat with the same AI assistant or a different one. Invite someone else to join the discussion from their own chat.

[Watch the demo](https://cocontext.app/) · [Connect your assistant](https://cocontext.app/#setup) · [Claude Directory](https://claude.ai/directory/cocontext) · [Українською](https://cocontext.app/uk/)

## Try it in two chats

1. Connect CoContext in your AI app and sign in with Google. If the app asks for a remote MCP server URL, enter `https://mcp.cocontext.app`.
2. In your first chat, try this with fictional data.

   > Save a private context called Apartment search. Oak Street costs $950 a month and is 30 minutes from work. Pine Street costs $1,050 and is 10 minutes away. I commute three days a week. Leave out my personal budget.

3. Open another chat. If you switch apps, connect CoContext there using the same Google account.

   > Open the Apartment search context. How much time would Pine Street save me each week if those are one-way commutes?

   You should get **two hours per week**. The second chat can use the saved details without you pasting the conversation again.

4. To save only when you ask in the second chat, switch that chat to Manual.

   > Switch to manual writing here. Save the two-hour weekly difference and add a question about whether either apartment allows pets.

   In your first chat, ask **“What changed in Apartment search?”**

## Invite someone

Review the saved details and their history first. Your original chat stays private. Everyone with access to a context can read its saved history.

> Create a one-time invitation link for an editor. Show me what they'll be able to see before I confirm.

Send the link privately. Anyone holding it can see the inviter’s display name, context title and offered role. The link expires after 72 hours. The recipient signs in and can then open the context from their own connected chat.

| Role | Access |
| --- | --- |
| Viewer | Read the context and history and ask questions |
| Editor | Also save updates and answers |
| Owner | Also manage access and delete the context |

## Control updates

**Auto is the default** when an Owner or Editor first connects a context to a chat. The Owner can choose Manual or Off as an Editor’s starting mode. Viewers can only read.

- **Auto** lets your assistant save agreed decisions and completed work as you talk. Your AI app may still ask for approval.
- **Manual** saves updates only when you ask.
- **Off** lets you read the context without saving changes.

Each chat can open several contexts. Your role applies across chats. Owners and Editors can change the writing mode for one context in one chat without affecting any other connection. Existing connections keep their current mode.

Ask what changed when you return to a chat. CoContext is free to use. Your AI assistant's plan and support for remote MCP still apply.

## How context works

CoContext is a hosted MCP service written in Python. It stores an overview, Markdown sections and their change history in MongoDB. Each change has an author and a timestamp. An assistant can request an overview, individual sections or changes since an earlier visit. It can use those details to answer a question or suggest what to update.

The assistant decides how to interpret a request. CoContext checks access and writing permissions. Changing a participant's role affects their access across chats. Disconnecting a context from a chat leaves other chats connected.

Removing sensitive text from the current version may leave it visible in history. If you want to share only part of a private context, create a new one with just the details you want others to see.

## Help and privacy

This repository contains public documentation and examples for the hosted service. For account or access problems, use [private support](https://cocontext.app/support/). Keep private context text, invitation links and credentials out of public issues.

[FAQ](https://cocontext.app/#faq) · [Privacy](https://cocontext.app/privacy/) · [Terms](https://cocontext.app/terms/)
