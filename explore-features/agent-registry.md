---
description: >-
  Register any A2A agent once and call it with your FastRouter API key. Control
  access, pricing, rate limits and budgets for every agent in one place.
icon: microchip-ai
---

# Agent Registry

### Overview

The Agent Registry lets you connect agents that support the Agent2Agent (A2A) protocol to FastRouter. You register an agent once using its agent card URL. Your team can then call it through the Chat Completions endpoint with their existing FastRouter API keys.

An **agent card** is a JSON file published by an A2A agent. It describes the agent's name, skills, endpoint and supported authentication methods.

| Capability                  | What it does                                                                                         |
| --------------------------- | ---------------------------------------------------------------------------------------------------- |
| **Card discovery**          | Reads the agent's name, skills, endpoints and auth schemes from its card URL                         |
| **Credential protection**   | Stores the agent's credential in a vault. Callers never see it                                       |
| **Access control**          | Limits who can call the agent to selected projects and agents, or opens it to the whole organization |
| **Agent pricing**           | Charges callers per call, per token, or both                                                         |
| **Limits and budget**       | Caps calls per minute, concurrent tasks and the agent's own monthly spend                            |
| **Chat Completions access** | Makes the agent callable as `agent/<display-name>`                                                   |

***

### How It Works

1. **Discover the agent.** Paste the agent's card URL and choose which skills to expose.
2. **Set the rules.** Add the agent's credential, then choose who can call it and what limits apply.
3. **Call the agent.** Send a Chat Completions request with your FastRouter API key.

On each call, FastRouter checks the caller's access and the agent's limits. It removes the caller's FastRouter key, adds the agent's stored credential, and forwards the request to the agent.

***

### Before You Start

You need:

* The URL of the agent's card, usually ending in `/.well-known/agent-card.json`
* An agent whose card supports A2A 1.0
* The agent's credential, if it requires authentication
* An active FastRouter API key to link to the agent. It must belong to the project that will own the agent, and must not be linked to another agent

***

### Registering an Agent

Go to **Setup → Agents** and click **Add Agent**.

<figure><img src="../.gitbook/assets/Agent Registration - Agent Registry.png" alt=""><figcaption><p>Register an A2A Agent </p></figcaption></figure>

##### Step 1 — Agent Card

1. Paste the **Agent Card URL**.
2. If the card itself is protected, expand **Card URL requires authentication** and enter a header name and value. These are used only to fetch the card.
3. Run discovery. When it succeeds, you see a **Card discovered** badge with the agent's details.

<figure><img src="../.gitbook/assets/Agent Registration - Agent Card 1.png" alt=""><figcaption><p>Agent card URL and discovered agent</p></figcaption></figure>

Then review the agent's details:

| Field                | Required | Description                                                                                          |
| -------------------- | -------- | ---------------------------------------------------------------------------------------------------- |
| **Display Name**     | Yes      | Sets the name callers use. For example, `flightsearch-agent` is called as `agent/flightsearch-agent` |
| **Description**      | No       | Shown to callers in place of the card's own description                                              |
| **Skills to Expose** | —        | Unchecked skills are removed from the card callers see                                               |
| **Protocol**         | —        | Fixed to A2A 1.0                                                                                     |

**Note:** If you change the card URL after discovery, click **Discover Again** before you continue.

<figure><img src="../.gitbook/assets/Agent Registration - Agent Card 2.png" alt=""><figcaption><p>Agent details, skills and protocol</p></figcaption></figure>

##### Step 2 — Connection & Auth

Check the **Agent Endpoint**. FastRouter fills in the JSON-RPC endpoint from the card and forwards every call to it.

Next, choose how FastRouter authenticates with the agent. Methods the card doesn't offer are disabled.

| Method                | When to use it                                                         |
| --------------------- | ---------------------------------------------------------------------- |
| **OAuth 2.0**         | The agent's card offers OAuth 2.0                                      |
| **API Key Header**    | The agent expects a fixed key in a request header, such as `X-API-Key` |
| **No Authentication** | The agent accepts calls without a credential                           |

For **API Key Header**, enter the **Header Name** and **Key**. The key is stored in the vault and is never shown again.

Click **Test Connection** and look for **Connection verified** before you continue.

<figure><img src="../.gitbook/assets/Agent Registration - Connection &#x26; Auth.png" alt=""><figcaption><p>Connection and authentication settings</p></figcaption></figure>

##### Step 3 — Access

Choose who can call the agent.

| Option                           | Who gets access                                                                                   |
| -------------------------------- | ------------------------------------------------------------------------------------------------- |
| **Selected projects and agents** | API keys in the projects you select, plus any agents you select. At least one project is required |
| **All organization API keys**    | Every API key in the organization, including agent keys                                           |

Select an agent under **Agents** to let it use this agent as a sub-agent. This is optional.

<figure><img src="../.gitbook/assets/Agent Registration - Access.png" alt=""><figcaption><p>Access settings</p></figcaption></figure>

##### Step 4 — Governance

Set the agent's pricing, limits and budget. You can change these later from the agent's **Overview** tab.

**Agent Pricing** is charged to callers.

| Field                    | Description                                         |
| ------------------------ | --------------------------------------------------- |
| **Per Call**             | Flat price for each call                            |
| **Input per 1M Tokens**  | Price for tokens in the caller's message            |
| **Output per 1M Tokens** | Price for tokens in the agent's reply and artifacts |

**Note:** If the agent calls its models through FastRouter, leave the token prices empty. That spend is already counted, so adding token prices would count it twice. Use token prices only when the agent's model spend happens outside FastRouter.

<figure><img src="../.gitbook/assets/Agent Registration - Governance 1.png" alt=""><figcaption><p>Agent pricing and agent-wide limits</p></figcaption></figure>

**Agent-wide Limits** apply across all of the agent's keys and all callers.

| Field                    | Required | Description                             |
| ------------------------ | -------- | --------------------------------------- |
| **Calls per Minute**     | Yes      | Maximum calls to the agent each minute  |
| **Max Concurrent Tasks** | Yes      | Maximum tasks the agent can run at once |

Token and request limits for a single deployment are set on each agent key instead.

**Budget** caps what the agent itself spends on models, MCP servers and sub-agents each month. Leave **Monthly Budget for Its Own Spend** empty for no limit. Fees paid by callers count against the callers' budgets, not this one.

<figure><img src="../.gitbook/assets/Agent Registration - Governance 2.png" alt=""><figcaption><p>Agent-wide limits and monthly budget</p></figcaption></figure>

##### Step 5 — Agent Key

An agent key is the FastRouter API key that the agent's own code uses for its model, MCP and sub-agent calls. It is separate from the keys callers use.

1. Select the **Owner Project**.
2. Select the **Key to Link**. The list shows only active keys in that project that aren't linked to another agent.
3. Click **Register Agent**.

<figure><img src="../.gitbook/assets/Agent Registration - Agent Key.png" alt=""><figcaption><p>Agent key settings</p></figcaption></figure>

The confirmation screen shows the agent ID, its connection details and a sample request. Click **Go to Agent** to open the agent's page.

<figure><img src="../.gitbook/assets/Agent Registration - Confirmation.png" alt=""><figcaption><p>Confirmation of A2A agent registration</p></figcaption></figure>

***

#### Calling an Agent

##### Using the A2A JSON-RPC Endpoint

If your client already supports A2A, you can call the agent through FastRouter over JSON-RPC, with streaming responses over Server-Sent Events (SSE). Authenticate with any FastRouter API key that has access to the agent.

Copy both URLs from **Call This Agent → A2A** on the agent's page:

| URL                   | Format                                                                   | Use                                                        |
| --------------------- | ------------------------------------------------------------------------ | ---------------------------------------------------------- |
| **Agent card**        | `https://api.fastrouter.ai/a2a/<agent-path>/.well-known/agent-card.json` | A2A clients read the agent's skills and endpoint from here |
| **JSON-RPC endpoint** | `https://api.fastrouter.ai/a2a/<agent-path>/jsonrpc`                     | Send messages to the agent here                            |

These URLs stay the same if you rename the agent.

**cURL**

```bash
curl -N -X POST "https://api.fastrouter.ai/a2a/<agent-path>/jsonrpc" \
  -H "Authorization: Bearer <YOUR_FASTROUTER_API_KEY>" \
  -H "Content-Type: application/json" \
  -H "A2A-Version: 1.0" \
  -d '{
    "jsonrpc": "2.0",
    "id": "1",
    "method": "SendStreamingMessage",
    "params": {
      "message": {
        "role": "ROLE_USER",
        "messageId": "m1",
        "parts": [{ "text": "Flights from London to Paris" }]
      }
    }
  }'
```

`SendStreamingMessage` streams updates as the agent works. To get a single response instead, use `SendMessage`. Use a new `messageId` for each message.

##### Using the Chat Completions Endpoint

Send a request to the Chat Completions endpoint and set `model` to `agent/<display-name>`. You can use any FastRouter API key that has access to the agent.

**Endpoint:** `POST https://api.fastrouter.ai/api/v1/chat/completions`

{% tabs %}
{% tab title="cURL" %}
```bash
curl -X POST "https://api.fastrouter.ai/api/v1/chat/completions" \
  -H "Authorization: Bearer <YOUR_FASTROUTER_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "agent/flightsearch-agent",
    "messages": [
      {
        "role": "user",
        "content": "Flights from Mumbai to Delhi"
      }
    ]
  }'
```
{% endtab %}

{% tab title="Python" %}
```python
from openai import OpenAI

client = OpenAI(
    base_url="https://api.fastrouter.ai/api/v1",
    api_key="<YOUR_FASTROUTER_API_KEY>",
)

response = client.chat.completions.create(
    model="agent/flightsearch-agent",
    messages=[{"role": "user", "content": "Flights from Mumbai to Delhi"}],
)

print(response.choices[0].message.content)
```
{% endtab %}
{% endtabs %}

***

#### How Costs Are Calculated

| Cost          | What it includes                                                                                              |
| ------------- | ------------------------------------------------------------------------------------------------------------- |
| **Agent fee** | Per-call price + (input tokens × input price) + (output tokens × output price)                                |
| **Task cost** | Agent fee + the cost of every model, MCP and sub-agent call tagged with the task, at normal FastRouter prices |

The agent fee is charged only for calls that complete or that end with the agent asking the caller for more input.

**Example:** An agent's model spend happens outside FastRouter. It charges $1 per call, $2 per 1M input tokens and $4 per 1M output tokens. A completed call with 500 input tokens and 1,500 output tokens costs:

| Component     | Calculation            | Amount     |
| ------------- | ---------------------- | ---------- |
| Per call      | —                      | $1.000     |
| Input         | 500 × $2 / 1,000,000   | $0.001     |
| Output        | 1,500 × $4 / 1,000,000 | $0.006     |
| **Agent fee** |                        | **$1.007** |

***

#### Managing Agents

The **Agents** page lists your registered agents. You can search by agent name, ID or host. Open an agent to view or change its settings.

<figure><img src="../.gitbook/assets/Agent Details.png" alt=""><figcaption><p>Agent details page</p></figcaption></figure>

| Area                | What you can do                                                                                                     |
| ------------------- | ------------------------------------------------------------------------------------------------------------------- |
| **Overview**        | Copy sample requests, view exposed skills and governance settings, and click **Edit Settings** to change governance |
| **Agent Keys**      | View the keys linked to the agent                                                                                   |
| **Access**          | View who can call the agent                                                                                         |
| **Runtime Details** | View the agent's host and when its card was last saved. Visible to admins only                                      |

Use the buttons at the top of the page to edit or delete the agent. Click **Re-discover Card** to fetch the agent's card again after its owner updates it.

***

#### Usage Notes

* The `agent/` prefix is required in the `model` field.
* A key can be linked to only one agent at a time.
* To let one agent call another, add the calling agent under **Access** on the agent being called, or allow all organization API keys.
* FastRouter removes the caller's API key before forwarding a request, so the agent never receives it.
