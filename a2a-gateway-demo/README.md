# Zilla A2A Gateway Demo

Plan a trip with three [A2A](https://a2a-protocol.org) agents behind one Zilla endpoint. Zilla checks each caller's
token, routes by agent, answers discovery, delivers push notifications to webhooks, and serves the same agents to
people through AG-UI frontends, Slack and Microsoft Teams.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".assets/a2a_demo_flow.png">
  <img src=".assets/a2a_demo_flow_light.png" alt="AG-UI frontends, Slack and Teams reach the public namespace on ports 7117 and 7119, which routes to the A2A gateway in the internal namespace on port 7118, in front of the hotels, weather and flights agents">
</picture>

`etc/zilla.yaml` has two namespaces. `internal` is for agents: the A2A endpoint, discovery, push and the agents
themselves. `public` is for people: the AG-UI, Slack and Teams bindings, which route to bindings in `internal`.

- **weather** is an A2A agent over HTTP. It streams forecasts from the weather REST API, and runs a long rain-alert
  task when asked to alert you.
- **flights** is an A2A agent over HTTP that books seats on flights and lists your bookings.
- **hotels** is a REST API with no A2A-specific code. Zilla serves it from `etc/specs/hotels.openapi.yaml`, matching
  each message to an operation with a local embedding model and asking for any missing input.
- **discovery** is answered by Zilla itself, ranking the cached agent cards against a query.

Every A2A and AG-UI call carries a JWT, and Zilla checks the `agents:*` scope for each agent on both ports. The agents
are small scripts with no model behind them, so the demo needs no API keys.

The gateway runs on Zilla Plus, which can also serve the weather agent as a [Slack app](#add-slack) and as a
[Microsoft Teams bot](#add-microsoft-teams).

## Requirements

- Docker Compose
- Slack and Teams only: [ngrok](https://ngrok.com), or another tunnel that gives `localhost:7119` a public HTTPS URL
- Slack only: a Slack workspace where you can create and install apps
- Teams only: a Microsoft 365 tenant where you can upload custom Teams apps, and an Azure subscription that can create
  an Azure Bot

## Setup

Copy `.env.example` to `.env`:

```bash
cp .env.example .env
```

On an arm64 host, such as an Apple silicon Mac, uncomment `TEI_VERSION=cpu-arm64-1.9` in `.env`. Then start the stack:

```bash
docker compose up -d --build --wait
```

The first start downloads the embedding model for `hotels`, which takes a minute or two.

Zilla Plus starts in evaluation mode, which needs no license key and stops Zilla after 60 minutes. Restart it to start
another 60 minutes:

```bash
docker compose restart zilla
```

To run it for longer, [request a license key](https://www.aklivity.io/request-demo) and set `ZILLA_PLUS_LICENSE_KEY` in
`.env`.

| Service | URL |
| --- | --- |
| Gradio app | <http://localhost:7860> |
| A2A | <http://localhost:7118/a2a/{agent}> |
| AG-UI | <http://localhost:7117/agents/{agent}> |
| Grafana | <http://localhost:3000> |
| Prometheus | <http://localhost:9090> |
| Slack and Teams | <http://localhost:7119/slack/events>, <http://localhost:7119/api/messages> |

## Walkthrough

Open the Gradio app. The **Caller token** at the top is minted by the app from `private.pem` for each request.

1. **Discover agents.** On the **Discover** tab, ask `What will the weather be in Paris, and where can I stay?`.
   Zilla ranks the agents it has cached cards for. Pick one and choose **Use in Chat**.
2. **Ask the weather agent.** On the **Chat** tab, pick `weather` and send `What is the weather in Paris on Saturday?`
   with **Stream** on. Zilla relays the task, a status update, and the answer as they arrive.
3. **Find a hotel.** Pick `hotels`, clear **Data** and send `Find a hotel`. The task stops in
   `TASK_STATE_INPUT_REQUIRED`, naming the missing `city`. Set **Data** to `{"city": "Paris"}` and send again to
   continue the task.
4. **Book a flight.** Pick `flights` and send `Book a flight from London to Paris on Friday for Ada Lovelace`. The
   booking comes back as the task's artifact.
5. **Get a rain alert by push.** On the **Push** tab, send `Alert me if it rains in Lisbon on Friday`. The app
   registers a webhook for the task. The agent posts every task update to Zilla, and Zilla forwards it to the webhook
   until the task completes.
6. **Cancel a task.** Send the alert again and choose **Cancel task**. The canceled state reaches the webhook too.
7. **Use an AG-UI frontend.** On the **AG-UI** tab, run `hotels` with `Find a hotel`. The run finishes with an
   `interrupt`. Choose **Resume** with `{"city": "Paris"}` to continue it.
8. **Switch tokens.** Choose **Partner (weather only)**. `weather` still answers, `flights` and `hotels` are refused
   with `403 insufficient_scope`, and **Agent Cards** shows only the `weather` card. Choose **No token** and every
   message is refused, with `401` on the A2A port and `403` on the AG-UI port.
9. **Watch it in Grafana.** Open Grafana for requests and latency per agent, task outcomes, refused or failed
   requests, push registrations, canceled tasks, and every A2A operation.

The **Traffic** tab shows the JSON-RPC exchanged with Zilla for the last call.

### Command line

The `a2a-client` service runs one request and prints the reply:

```bash
docker compose run --rm -e AGENT=weather -e STREAM=1 a2a-client
```

```bash
docker compose run --rm -e AGENT=hotels -e PROMPT="Find a hotel" -e DATA='{"city":"Paris"}' a2a-client
```

```bash
docker compose run --rm -e AGENT=flights -e PROMPT="Book a flight from London to Paris on Friday for Ada Lovelace" a2a-client
```

Set `AGENT`, `PROMPT`, `DATA`, `STREAM` and `TOKEN` (`full`, `partner` or `none`).

### curl

Mint a token with the same key, then call an agent directly:

```bash
TOKEN=$(docker run --rm -v "$PWD/private.pem:/private.pem:ro" bitnamilegacy/jwt-cli encode \
  --alg RS256 --kid example --iss https://auth.example.com --aud https://api.example.com \
  --exp=+1h --no-iat --sub traveler \
  --payload "scope=agents:weather agents:flights agents:hotels" \
  --secret @/private.pem)
```

```bash
curl -s http://localhost:7118/a2a/weather/.well-known/agent-card.json -H "Authorization: Bearer $TOKEN"
```

```bash
curl -s http://localhost:7118/a2a/weather \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" -H "A2A-Version: 1.0" \
  -d '{"jsonrpc":"2.0","id":1,"method":"SendMessage","params":{"message":{"messageId":"m-1","role":"ROLE_USER","parts":[{"text":"What is the weather in Paris on Saturday?"}]}}}'
```

```bash
curl -N http://localhost:7117/agents/weather \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" -H "Accept: text/event-stream" \
  -d '{"threadId":"thread-1","runId":"run-1","messages":[{"id":"msg-1","role":"user","content":"What is the weather in Rome on Sunday?"}]}'
```

## Slack and Teams

Zilla Plus adds two bindings that put an A2A agent in a chat app: `slack-a2a` answers as a Slack app, and
`msft-teams-a2a` answers as a Teams bot. Both are already in `etc/zilla.yaml`, and both stream the weather agent's reply
into the conversation as it arrives. Add your credentials for Slack, Teams, or both.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".assets/slack_flow.png">
  <img src=".assets/slack_flow_light.png" alt="Slack sends a signed event through the tunnel to Zilla Plus on port 7119, where slack-a2a in the public namespace hands it to the a2a proxy and client in the internal namespace, and on to the weather agent">
</picture>

### Give Zilla a public URL

Slack and Teams deliver messages to a public HTTPS URL. Both use port `7119`, on different paths, so one tunnel is
enough. ngrok needs a free account: sign up, then run `ngrok config add-authtoken <your-authtoken>` once. Then start the
tunnel:

```bash
ngrok http 7119
```

Note the host it forwards from, such as `abc-123.ngrok-free.dev`, and keep it running. ngrok gives your account one
fixed domain, so the URLs you set in Slack and Azure stay valid when you restart the tunnel.

### Add Slack

1. Print the app manifest with your tunnel host:

   ```bash
   sed "s/TUNNEL_HOST/abc-123.ngrok-free.dev/" chat-apps/slack/manifest.yaml
   ```

2. Open [api.slack.com/apps](https://api.slack.com/apps?new_app=1), create an app **From a manifest**, pick your
   workspace and paste the manifest.
3. On **Install App**, choose **Install to Workspace** and allow.
4. Add three values to `.env`: the **Bot User OAuth Token** from **OAuth & Permissions**, the **Signing Secret** from
   **Basic Information**, and your workspace ID, which is the `team_id` that
   `curl -s -X POST https://slack.com/api/auth.test -H "Authorization: Bearer <bot token>"` returns.

   ```text
   SLACK_BOT_TOKEN=xoxb-...
   SLACK_SIGNING_SECRET=<signing secret>
   SLACK_WORKSPACE_ID=T...
   ```

5. Recreate the `zilla` service so it reads the new values:

   ```bash
   docker compose up -d --wait
   ```

6. Slack checked the request URL when you created the app, before Zilla had its signing secret. In the app's
   **Event Subscriptions**, choose **Retry** next to the request URL. Zilla answers Slack's challenge, and the URL shows
   as verified. Slack doesn't deliver messages sent before this, so send them after.

   <img src=".assets/slack_event_subscriptions.png" alt="Slack Event Subscriptions with the request URL verified" width="560">

Open the app's **Messages** tab, or find **Zilla Weather** under **Apps**, and send
`What is the weather in Paris on Saturday?`. The reply streams into a thread on your message.

<img src=".assets/slack_dm.png" alt="Zilla Weather answering a direct message with the Paris forecast in a thread" width="560">

Replies in a thread go to the agent too. Ask without a city, such as `What is the weather on Saturday?`, and the agent
lists the cities it knows. Each message is answered on its own, so reply in the thread with the city and the day, such
as `Paris on Saturday`.

In a channel, invite the app with `/invite @Zilla Weather` and mention it with the same question.

<img src=".assets/slack_channel_mention.png" alt="Zilla Weather answering a mention in a channel" width="560">

Zilla checks the signature and timestamp on every request from Slack and rejects requests from any other workspace.
It hands the text to the weather agent over A2A and streams the reply back with Slack's streaming messages. When Slack
retries a delivery, Zilla drops the retry, so each message gets one reply.

### Add Microsoft Teams

Teams signs the user in, and Zilla exchanges that sign-in for a token the agent accepts, on behalf of the user. Teams
calls go to a second copy of the weather agent, `weather-agent-entra`, which only answers requests that carry an Entra
ID token issued for it.

1. **Register the bot.** In the Azure portal, create an **Azure Bot**, pricing tier **F0**, with **Single tenant** and
   a new app registration. From **Settings** > **Configuration**, copy the **Microsoft App ID** and the
   **App Tenant ID**. Next to **Microsoft App ID**, choose **Manage**, then **Certificates & secrets** >
   **New client secret**, and copy the secret value. Under **Channels**, add **Microsoft Teams**.
2. **Set up single sign-on** on the bot's app registration:
   - **Manifest**: set `requestedAccessTokenVersion` to `2`.
   - **Expose an API**: set the **Application ID URI** to `api://botid-<Microsoft App ID>` and add a scope named
     `access_as_user`.
   - Under **Authorized client applications**, add `1fec8e78-bce4-4aaf-ab1b-5451cc387264` (Teams desktop and mobile)
     and `5e3ce6c0-2b1f-4285-8d4b-75ee78787346` (Teams web), each for `access_as_user`.
3. **Register the weather agent.** Under **App registrations**, add a single tenant registration named `weather-agent`,
   and copy its **Application (client) ID**. Set its `requestedAccessTokenVersion` to `2`. Under **Expose an API**,
   keep the **Application ID URI** `api://<weather-agent client ID>`, add a scope named `access_as_user` that admins
   and users can consent to, and add the bot's **Microsoft App ID** as an authorized client application for it.
4. Add the values to `.env`. `COMPOSE_PROFILES=teams` starts `weather-agent-entra`.

   ```text
   COMPOSE_PROFILES=teams
   TEAMS_APP_ID=<Microsoft App ID>
   TEAMS_APP_SECRET=<client secret value>
   TEAMS_TENANT_ID=<App Tenant ID>
   WEATHER_APP_ID=<weather-agent client ID>
   ```

5. Recreate the services so they read the new values:

   ```bash
   docker compose up -d --wait
   ```

6. In the Azure Bot's **Settings** > **Configuration**, set the **Messaging endpoint** to
   `https://abc-123.ngrok-free.dev/api/messages`, with your tunnel host, and choose **Apply**.
7. Build the Teams app package:

   ```bash
   mkdir -p teams-app && sed -e "s/TEAMS_APP_ID/$(sed -n 's/^TEAMS_APP_ID=//p' .env)/g" -e "s/TEAMS_PACKAGE_ID/$(uuidgen | tr A-Z a-z)/" chat-apps/teams/manifest.json > teams-app/manifest.json && cp chat-apps/teams/*.png teams-app/ && (cd teams-app && zip -q ../zilla-weather.zip manifest.json color.png outline.png)
   ```

   In Teams, choose **Apps** > **Manage your apps** > **Upload an app** > **Upload a custom app**, and pick
   `zilla-weather.zip`.

   <img src=".assets/teams_app_details.png" alt="The Zilla Weather app details in Teams while it is being added" height="320">
   <img src=".assets/teams_app_added.png" alt="Teams confirming Zilla Weather was added, with an Open button" height="320">

Open **Zilla Weather** in a 1:1 chat and send `What is the weather in Paris on Saturday?`. The agent refuses the first
request, which carries no token, so Zilla answers with a sign-in card that Teams completes through single sign-on.
Zilla then exchanges the sign-in token for one issued to the weather agent, and the reply streams in, ending with your
name from that token.

<img src=".assets/teams_dm.png" alt="Zilla Weather answering a 1:1 chat in Teams with the Paris forecast and the signed-in user's name" width="560">

In a group chat or a channel, mention the app with the same question.

## Configuration

| File | What it holds |
| --- | --- |
| `etc/zilla.yaml` | The `internal` namespace, with the A2A server, agent routes, push and metrics, and the `public` namespace, with the AG-UI, Slack and Teams bindings |
| `etc/specs/hotels.openapi.yaml` | The hotels REST API, served as the `hotels` agent |
| `agents/server.mjs` | The `weather` and `flights` agents, configured in `compose.yaml` |
| `webhook/server.mjs` | The webhook that receives push notifications |
| `client/` | The Gradio app and command line client |
| `chat-apps/slack/manifest.yaml` | The Slack app manifest |
| `chat-apps/teams/` | The Teams app manifest and icons |

## Teardown

```bash
docker compose down
```
