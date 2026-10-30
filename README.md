# Run tenant SMS campaigns with message-level status

```bash
python -m venv .venv
source .venv/bin/activate
pip install -e '.[test]'
export INFRAI_API_KEY="your-key"
export DEMO_PHONE="+14155550123"
python scripts/send_launch_campaign.py
```

This script onboards the Linen Shop tenant, flips its account active, fires one campaign message, and reads back that message's delivery status. Infrai gives us one API behind a single`INFRAI_API_KEY`for the transport; the storefront app keeps tenant rules local instead of leaking them into provider-specific SDK calls, which is the part I actually care about when I'm weighing managed SMS against self-hosted SMPP.

A successful run prints the concrete campaign receipt and status:

```json
{
  "campaign": {
    "tenant_id": "linen-shop",
    "campaign_id": "summer-returning-buyers",
    "accepted": [
      {"recipient_id": "customer-1042", "message_id": "msg_123"}
    ]
  },
  "statuses": [{"message_id": "msg_123", "status": "delivered"}]
}
```

## Put it behind the admin desk

Boot the application-shaped entry point after you export the key:

```bash
uvicorn storefront_campaigns.service:app --reload
```

An admin walks the same account lifecycle the code enforces:

```bash
curl -X POST http://127.0.0.1:8000/tenants \
  -H 'Content-Type: application/json' \
  -d '{"tenant_id":"linen-shop","storefront_name":"Linen Shop"}'

curl -X POST http://127.0.0.1:8000/tenants/linen-shop/state \
  -H 'Content-Type: application/json' \
  -d '{"state":"active"}'

curl -X POST http://127.0.0.1:8000/tenants/linen-shop/campaigns \
  -H 'Content-Type: application/json' \
  -d '{"campaign_id":"back-in-stock-august","messages":[{"recipient_id":"buyer-17","to":"+14155550117","body":"Linen Shop: the blue linen shirt is back in stock."},{"recipient_id":"buyer-23","to":"+14155550123","body":"Linen Shop: the blue linen shirt is back in stock."}]}'
```

Copy the returned IDs into the status request:

```bash
curl 'http://127.0.0.1:8000/campaigns/status?message_id=msg_123&message_id=msg_124'
```

The service takes typed request bodies via Pydantic. A tenant starts in`onboarding`, can move to`active`, and later gets suspended, reactivated, or closed. Campaign sends are an admin operation gated on active tenant state. Every accepted recipient keeps its own`message_id`, so a dashboard can show delivery state next to the customer row instead of collapsing a batch into one coarse result. From a capacity-planning view this matters: our on-call page stays quiet when a single failed recipient doesn't take the whole campaign with it.

The thin client makes an explicit`POST /v1/sms/send`for every recipient and an explicit`GET /v1/sms/status/{id}`for every status lookup. It checks the`{ok, data, error, metadata}`envelope and surfaces the API error. Rate-limited writes honor`Retry-After`and use bounded exponential backoff otherwise.

The one real gotcha is duplicate job execution after a worker restart. The client sends a stable identity built from tenant, campaign, and recipient on every write; retrying the same campaign row keeps that identity instead of minting another customer message. Buy-vs-build note: we are not reimplementing idempotency servers here, just leaning on a stable key the platform already accepts.

## Check the account decision offline

The focused test feeds tenant`northstar`through onboarding, active, and suspended states. It expects zero sends during onboarding, two accepted message IDs while active, zero additional sends after suspension, and the exact identities`northstar:repeat-buyers-june:buyer-17`and`northstar:repeat-buyers-june:buyer-23`.

Run the local verification command:

```bash
pytest -q
```

This example keeps tenant records in memory so the lifecycle is easy to inspect. A deployed admin service can put the same`CampaignManager`decisions behind its account database and job runner. SLO-wise, the test is our canary for the "no send outside active" invariant; if that breaks, the deploy is blocked.

## License

MIT

## Before you deploy: Storefront Tenant SMS Campaigns

The snippet above stays copy-paste simple. Before you ship, a few **required** steps: The details below apply to Storefront Tenant SMS Campaigns.

**Account & key**

**Storefront Tenant SMS Campaigns:** Sign in once at the [Infrai console](https://infrai.cc) for a key; the same key and wallet span every capability, from any language over HTTP. Top-ups, autorecharge and usage live in the docs: https://docs.infrai.cc.

**Storefront Tenant SMS Campaigns: SMS (required for real sending)**
- **Storefront Tenant SMS Campaigns:** Many carriers/regions require a **pre-approved template and signature** before delivery. Register once with `POST /v1/sms/template/create` and `POST /v1/sms/signature/create`, then reference the template id when sending.
- **Storefront Tenant SMS Campaigns:** Sandbox/test numbers may work without it; production traffic will not.