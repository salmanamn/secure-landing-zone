# Case study: secure landing zone

Project 1 of the Cloud AI Architect portfolio, and the base the later ones stood on: its hub network, its log
workspace and its two CI identities served the projects after it. The layout is in the [README](../README.md); every
decision is in [decisions.md](decisions.md), every number below links to the scan or the output it came from.

## The problem

An Azure subscription for a one-person lab, which later projects would deploy into, had to be secure in a way that
could be shown, not just claimed. That meant a storage account and a key vault reachable only privately and only with
Entra ID, logs for every access, controls that refuse a weak configuration before it exists, and no secret anywhere in
the deploy path. Most of it had to be built against a local emulator (floci-az) that accepts the security settings
but doesn't keep them ([D1](decisions.md)), and real Azure was to be used briefly and measured.

## What was built

- **The stack:** one Terraform composition with a `hardened` switch, so the same code deploys a deliberately weak
  profile for the "before" scan and the hardened one for "after" ([D5](decisions.md)). Storage with Entra ID only,
  no public access, TLS 1.2, soft delete and a customer-managed key; a key vault with RBAC, purge protection and its
  firewall closed; both behind private endpoints, with resource logs to Log Analytics ([D7](decisions.md),
  [D9](decisions.md)).
- **Three gates:** Checkov per root module, 13 Conftest rules on the plan with 8 unit tests, and four custom Azure
  Policy definitions assigned with Deny ([D4](decisions.md), [D12](decisions.md), [D22](decisions.md)).
- **Keyless CI:** remote state in an Entra-only account, and two managed identities federated to GitHub: one plans,
  the other applies the exact reviewed plan after an approval ([D14](decisions.md), [D15](decisions.md)).
- **The subscription baseline:** activity log export, the CIS activity-log alerts and Service Health, a hub VNet with
  flow logs and Traffic Analytics, and the state account's access logged, all in a persistent `platform/` root
  ([D17–D20](decisions.md)).

## Three decisions

1. **The emulator proves the shape, never the security** ([D1](decisions.md), [D4](decisions.md),
   [D12](decisions.md)). floci-az accepts `public_network_access_enabled = false` and returns the default, so a
   local apply can't show that anything is locked down. Security is therefore checked where the code's intent is
   visible and where Azure's behaviour is real. At plan time, Conftest reads a plan made from an empty state, so the
   plan shows what the code would create, and CI requires the weak profile to fail the gate. At request time, Azure
   Policy refused a storage account with Shared Key on, with the rule that matched
   ([evidence](evidence/policy-deny-shared-key.txt)). At run time, Prowler scanned the result on real Azure.
2. **Terraform never needs the vault's data plane** ([D3](decisions.md)). The storage account's key lives in a vault
   that is private, and the Deny policy forbids opening it, even for a CI runner's address. `azurerm_key_vault_key`
   would have to reach the vault's data plane, so the key is created through an ARM template instead: the control
   plane ignores the vault's firewall, and the deployer needs a management role, not a data role. The price: ARM keys
   can't be changed or deleted in place, and Checkov's key checks stop applying. Data-plane objects such as secrets
   wait for a runner inside the network.
3. **Two identities, and the apply one only behind a person** ([D15](decisions.md)). The plan identity is a Reader
   trusted by pull requests and `main`; the apply identity is trusted only by the `azure` environment, which needs an
   approval, and applies the encrypted plan that was reviewed. It may grant roles, but an ABAC condition limits which
   ones. No app registration, no client secret. Four later repos deployed through the same pair, each adding only
   its federated credentials and the roles its stack assigns ([D23–D27](decisions.md)). ABAC can't limit a role's
   scope or principal, so each of those repos pins them in its own plan gate.

## Results

| What | Result | Evidence |
|---|---|---|
| Prowler on the stack, weak → hardened | 18 FAIL → 0 FAIL, 4 muted, 28 PASS | [before](prowler/before.txt), [after](prowler/after.txt) |
| Prowler on the subscription | 58 FAIL → 0 FAIL, 46 muted with a reason each, 62 PASS | [before](prowler/subscription-before.txt), [after](prowler/subscription-after.txt) (empty: no unmuted FAIL), [mutes](prowler/mutelist.yaml) |
| Azure Policy at request time | a storage account with Shared Key refused, `RequestDisallowedByPolicy` | [policy-deny-shared-key](evidence/policy-deny-shared-key.txt) |
| Plan gate | 13 rules, 8 policy tests; the weak plan must fail it, in CI | [policy](../policy/storage.rego), [ci.yml](../.github/workflows/ci.yml) |
| Found on Azure, not in the emulator | a 409 on storage create, ARM type-casing drift, share soft delete turned off by azurerm, Service Health conditions nested wrongly | [D21](decisions.md) |

## Cost

This repo didn't record its bill; the later projects did, with a cost script run after each evening. The stack was
deployed for short sessions and destroyed the same night, with a nightly watchdog to catch a forgotten one
([D16](decisions.md)); the state account, which stayed up, cost cents a month ([D14](decisions.md)). The decisions record what the lab declined to pay for: DDoS Network
Protection at about 2,900 USD a month for a VNet with no compute ([D13](decisions.md)), and the paid Defender plans
and Entra ID P1 features, muted with their reasons ([D21](decisions.md)). On 2026-12-08, with every project done, the
persistent layer was destroyed in dependency order and nothing was left in the subscription ([D28](decisions.md)).

## What I would change

- **Build the self-hosted runner in the hub.** Three things waited for it and never got it: the state account's
  public endpoint ([D14](decisions.md)), data-plane objects in Terraform ([D3](decisions.md)), and a flow-log data
  path to test ([D19](decisions.md)).
- **Harden the Entra tenant instead of muting it.** Seven `entra_policy_*` settings are free and were left as
  accepted findings ([D21](decisions.md)).
- **One identity pair per workload, not one for five repos.** Sharing kept Project 2's allowlist simple, but the apply
  identity ended with Network Contributor and AKS Cluster Admin in its list, limited only by each repo's gate
  ([D23–D27](decisions.md)). In production: a subscription per workload, each with its own deploy identities.
- **Assign policy at a management group with the built-in initiatives.** Four custom definitions on one resource
  group were what the emulator could evaluate ([D12](decisions.md)); a real estate needs the Microsoft cloud
  security benchmark and its own definitions above the subscriptions.
- **Commit the bill.** Every later project wrote its cost from Cost Management into its evidence; this one only says
  "cents a month".
