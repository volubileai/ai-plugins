# Volubile

Volubile builds voice AI agents that answer your phone calls. This plugin connects Claude to your Volubile account so you can review calls and manage your agents in a conversation.

## What it does

- Lists calls and reads their transcripts and event logs, to understand why an agent answered the way it did.
- Counts calls over a period.
- Reads and edits the prompt, voice, initial message, post-call processing and conversation flow of an agent.
- Creates agents and manages their live and post-call actions.
- Writes test scenarios that simulate a call to an agent, and reads their results, when your plan includes agent testing.
- Lists the voices and knowledge sources available to your account.

A bundled skill teaches the assistant how to use these tools: which one to call, in which order, and how to read call logs.

## What the tools can send, publish or delete

Most tools only read. These are the ones that change something:

- **Drafts.** Changes to an agent's prompt, voice, greeting, call labels, collected data and conversation flow are saved as a draft. Calls do not change until you publish the draft in the Volubile app. The assistant cannot publish an agent.
- **Send.** The assistant can set up what an agent sends: an email after calls (recipients, subject, conditions), a webhook that sends call data to a web address you choose, and the transfer of a live call to a phone number. A new action starts turned off, and you turn it on in the Volubile app. A change to an existing action, or to an agent's name, applies to the next calls at once.
- **Publish and run workflows.** When your plan includes integrations, the assistant can build workflows that connect an agent to another tool, such as a calendar or a CRM. It can add, change and delete workflow steps, run a step or a whole workflow as a test, which really acts in the connected tool (for example it creates an event or sends a message), and publish a workflow so that it runs on live calls.
- **Delete.** The assistant can delete a workflow step and an agent's test case, and remove call labels or collected data in a draft. It cannot delete an agent, a call or a recording.
- **Never.** No tool pays or charges anything, and no tool changes users, roles, access or billing. Turning an agent on or off and setting up phone numbers stay in the Volubile app.

The assistant asks you to confirm before each change.

## People your agents talk to

Your agents talk with people who do not use this plugin: the callers of an inbound agent and the people an outbound agent phones. Each call is transcribed, and its audio is recorded when recording is turned on for the agent. When you ask about a call, the assistant reads their phone number, the transcript, the summary and the data the agent collected. It never gets the audio.

Every agent the assistant creates or edits tells these people at the start of each call that they are talking with an AI assistant and that the call is recorded. An outbound agent also says that it calls on behalf of your business. The assistant keeps these sentences whenever it changes the greeting, and it refuses to remove them. Keep them too when you edit the greeting in the Volubile app. You remain responsible for informing them as your local law requires, for example in your privacy notice.

## Sign in

The first time you use it, you are sent to the Volubile sign-in page. Each operator signs in with their own Volubile account, no shared key or password is stored in this package. The assistant only sees what your account can see in the Volubile app.

On Claude (chat, Cowork), add the Volubile connector from the Connectors tab of the plugin and sign in. On Team and Enterprise plans, an Owner adds it first.

## Roles

Your role in Volubile decides what the assistant can do for you:

| Role | What the assistant can do |
| --- | --- |
| Viewer | Read-only on calls: list calls, read transcripts and event logs, count calls. List voices and knowledge sources. |
| Editor | Everything a Viewer can do, plus read and edit agents (prompt, voice, initial message, post-call processing, conversation flow), create agents and manage their actions. |
| Admin | Everything an Editor can do. Settings reserved to admins in the Volubile app stay reserved to them. |

Some tools depend on the options of your plan, for example integrations or agent testing. A tool you cannot use is not listed.

## Data

The package contains text files only and runs no code on your machine. The assistant sends your requests to the Volubile server at `https://mcp.volubile.ai/v1/mcp`, and nothing is sent anywhere else. Call data, including transcripts, stays in your Volubile account and is returned to the conversation only when you ask for it.

## Support

Questions or problems: https://support.volubile.ai

Website: https://volubile.ai

## License

MIT, see `LICENSE`.
