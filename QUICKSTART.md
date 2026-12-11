# Run the Order Rescue workshop on your laptop

Use this guide to recreate the Tech Talk demo. You’ll run the original workshop locally, trace a slow order lookup, approve a small fix in Kiro Crew, and show the same order facts with **one backend read instead of three**.

## 1. Prerequisites

| What you need | What to check |
| --- | --- |
| Laptop tools | Node.js **22 or newer** with npm, Git, Bash, curl, lsof, and AWS CLI v2. The commands below are for macOS or Linux. |
| AWS credentials | Use your own approved AWS sandbox account and a working AWS CLI profile or approved credential provider. For SSO, use your organization’s IAM Identity Center details. |
| Amazon Bedrock | Your account must be able to use **Anthropic Claude Haiku 4.5**. For first use, ask your AWS account administrator to complete Anthropic’s use case form and any AWS Marketplace subscription setup required for your account. Your demo role needs `bedrock:InvokeModel` on the inference profile and its underlying model resources. The default is the US geography profile from `us-east-1`. Your organization must allow its destination Regions. |
| Dynatrace | Use an environment where you can ingest OTLP traces and sign in to view them in **Distributed Tracing**. Have the environment ID (the part before `.apps.dynatrace.com` in your browser) ready. Create one of the trace ingest tokens below. Viewing traces requires separate user permissions, such as `storage:spans:read` and access to the relevant Grail buckets. |
| Kiro Crew | Install [Kiro Crew](https://kiro.dev/downloads/) and confirm you can sign in and open a local folder. Use your organization’s approved Kiro sign in. |
| Network | You need HTTPS access to GitHub, the npm registry, your AWS endpoints, and your Dynatrace environment. |

| Dynatrace token type | Required scope | Authorization |
| --- | --- | --- |
| Platform token | `openpipeline:traces:ingest` | `Bearer` |
| Classic API token | `openTelemetryTrace.ingest` | `Api-Token` |

The workshop exports traces only. The setup script prompts privately for the token and uses the Dynatrace SaaS endpoint `https://<environment-id>.live.dynatrace.com/api/v2/otlp/v1/traces`.

## 2. Confirm AWS access before the demo

Replace `your-sandbox-profile` with your AWS CLI profile. If you use a different approved credential provider, authenticate through that provider and use its profile or credential settings in the same Terminal.

```bash
export AWS_PROFILE=your-sandbox-profile
export AWS_REGION=us-east-1
aws sso login --profile "$AWS_PROFILE"
aws sts get-caller-identity --query Account --output text
```

Confirm the account printed is the sandbox you intend to use. Then make one small Bedrock request to check model access. This consumes Bedrock usage.

```bash
aws bedrock-runtime converse \
  --region "$AWS_REGION" \
  --model-id us.anthropic.claude-haiku-4-5-20251001-v1:0 \
  --messages '[{"role":"user","content":[{"text":"Reply with OK."}]}]' \
  --inference-config '{"maxTokens":32}' \
  --query 'output.message.content[0].text' --output text
```

## 3. Clone, configure and launch

Use the same Terminal. If you received the ZIP, unzip it and open Terminal in the extracted folder. Otherwise clone the workshop:

```bash
git clone https://github.com/enl1104/Reinvent-order-rescue-workshop-public.git
cd Reinvent-order-rescue-workshop-public
```

From the workshop folder, run:

```bash
bash scripts/setup.sh
bash scripts/start-local.sh
```

Accept the generated seat name or enter your own. Enter your Dynatrace environment ID and paste your token at the hidden prompt. Setup stores the settings in a local, Git ignored `.env`. Keep this file and all tokens out of any recording or shared repo. AWS credentials stay in your approved credential provider.

Open [the local workshop](http://127.0.0.1:8080/workshop). The local workflow calls Bedrock and sends traces directly to your environment. It requires no Lambda deployment.

## 4. Present the demo

1. **Reproduce.** Select **Ask the agent**. Confirm the app is using Bedrock and shows **three backend reads**. Copy the trace ID.
2. **Diagnose.** In Dynatrace, find that trace in **Distributed Tracing**. Expand the agent and the order status tool to show three `orders.lookup` spans. If available, use **AI Observability** for the agent view.
3. **Review and approve.** Open the cloned folder in Kiro Crew. Use the prompt provided in the workshop. Ask Crew to show the proposed edit to `app/flow.js` before applying it. Approve only the change that reads the order once and preserves all returned fields.
4. **Verify.** Select **Ask again** once the workshop loads the saved edit. Show **one backend read** and the same order ID, status, expected delivery and address change eligibility. Open the new trace to verify a single `orders.lookup` span.
5. **Reset.** Between demonstrations use **Reset demo → Restore three-read baseline** and start a fresh Kiro Crew chat.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| AWS credentials have expired | Sign in again with your configured profile and rerun the Bedrock preflight. |
| Bedrock denies the model call | Verify the AWS account, Anthropic first use setup, Marketplace subscription where required, `bedrock:InvokeModel`, and the inference profile’s destination Regions. |
| Dynatrace returns 401 or 403 | Check the token type, trace ingest scope, expiry and environment ID. |
| The app answers but there is no trace | Confirm the ingest endpoint uses `.live.dynatrace.com`, then look up the new trace ID in the correct Dynatrace environment and time range. Check your view permissions if spans are missing. |
| Port 8080 is already in use | Run `PORT=8081 bash scripts/start-local.sh` and use the URL it prints. |
| The initial run shows one read | Restore the three read baseline with the workshop’s reset button. |

For a rehearsal without AWS or Dynatrace credentials, run `npm --prefix app ci`, then `MODEL_MODE=mock npm --prefix app start`. This demonstrates the local flow with a simulated model.

### References

- [Amazon Bedrock model access and Anthropic first use](https://docs.aws.amazon.com/bedrock/latest/userguide/model-access.html)
- [Claude Haiku 4.5 inference profile and Regions](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-anthropic-claude-haiku-4-5.html)
- [IAM prerequisites for model inference](https://docs.aws.amazon.com/bedrock/latest/userguide/inference-prereq.html)
- [Dynatrace OpenTelemetry trace ingest and token scopes](https://docs.dynatrace.com/docs/dynatrace-api/environment-api/opentelemetry/post-traces)
- [Dynatrace trace viewer permissions](https://docs.dynatrace.com/docs/observe/application-observability/distributed-tracing/permissions)
