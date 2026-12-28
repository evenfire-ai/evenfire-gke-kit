# 11 — Upgrading an existing install

Use this page when a cluster already runs Evenfire and you are moving it to a
newer release. A first install starts at the [README](README.md#install-path).
Step names (A1, B5, C6, ...) are the steps of the deploy sequence in
[07](07-deploy-sequence-and-verification.md).

## Find where you are

| You need | How |
|---|---|
| the platform release the cluster runs | `kubectl --context "$CONTEXT" -n control-plane get deploy control-api -o jsonpath='{.spec.template.spec.containers[0].image}'` prints the image; its tag is the release (for example `v0.10.0`) |
| the kit tag your overlay came from | the `gke-kit-vX.Y.Z` tag you copied `overlay-template/` from; `NOTICE.md` in that kit checkout names it |
| the target | the newest `gke-kit-vX.Y.Z` tag of this kit, and the platform release its `NOTICE.md` names |

Then read the notes below for every release after yours, up to the target.

## Skipping releases

You can move more than one release in a single upgrade: a v0.10.x cluster can
go straight to v0.14.0. Apply the notes of **every** release in between,
oldest first, as one change:

- **CRDs:** apply them once, from the target release. They include every
  earlier change.
- **Overlay:** compare from the kit tag you installed from to the target,
  for example `git diff gke-kit-v0.10.0 gke-kit-v0.14.0 -- overlay-template/`,
  and make every change the notes mark as required.
- **Phase B:** once, at the target release. B2 applies every schema migration
  in between. A jump that ends at v0.14.0 does not apply every workload in
  one step: follow [v0.13.0 to v0.14.0](#upgrading-from-v0130-to-v0140).
  That note's three apply stages also cover the v0.13.0 edge-before-
  control-api rule.
- **Behaviour changes and rollback rules:** those of every release in between
  apply.

[From v0.10.0 to v0.12.0 in one deploy](#from-v0100-to-v0120-in-one-deploy)
puts the v0.11.0 and v0.12.0 notes together. v0.12.1 adds the image tag only
([v0.12.0 to v0.12.1](#upgrading-from-v0120-to-v0121)). Ending at v0.14.0
does the v0.10–v0.12.0 prep, then the v0.14.0 steps. The v0.13.0 note
still applies for its overlay, CRD and behaviour changes.

## Every upgrade

Before any upgrade, take the C6 snapshot ([06 › Backup](06-secrets-keys-rbac-crds.md#backup)):
Secrets, ConfigMaps and the Postgres disk. A release can run schema
migrations, which rolling the images back does not undo. When the upgrade
note says the release changes Host volumes in place (v0.12.0 does), also take
a PD snapshot of each Host workspace PVC.

1. Bump the tag ([05](05-images-registry-and-pinning.md)); re-assemble at the new tag
   (fresh public tree + your unchanged overlay), then run the upstream-drift
   checks in [02 › Keeping the overlay honest](02-assembly-and-overlay-structure.md#keeping-the-overlay-honest-over-time)
   (DNS patch targets, overlay-owned ConfigMaps, new Deployments).
   Also compare your overlay with this kit's template: in your kit clone,
   `git diff gke-kit-<old> gke-kit-<new> -- overlay-template/` lists every
   template change since the kit tag you installed from, and the upgrade note
   below says which ones are required.
2. A1 (CRDs, re-apply) and A3 (RBAC) again if the release changed them.
3. Phase B in full. Always read the B6 diff: expect the two JWT ConfigMaps to
   show their key being replaced/blanked (B8 restores them — do not "fix" the
   diff), image tags, and whatever the release notes announce.
4. HCC rolls out before WRC by itself (`Recreate` + `replicas: 1`); if WRC
   reports `ExternalEgressReady` not fresh during the window, it is waiting
   for HCC to reconcile existing `McpServer`s — it clears on its own.

## From v0.10.0 to v0.12.0 in one deploy

This combines [v0.10.0 to v0.11.0](#upgrading-from-v0100-to-v0110) and
[v0.11.0 to v0.12.0](#upgrading-from-v0110-to-v0120); each step names the
note it comes from.

1. **Back up**, as under [Every upgrade](#every-upgrade): the C6 snapshot and
   a PD snapshot of each Host workspace PVC.
2. **With v0.10.x still running**, from a v0.12.0 clone: run
   `host-layout-merge.sh inventory` until `UPGRADE_BLOCKERS=0`, and copy the
   history out of any desktop Host (v0.12.0 note, steps 1 and 2).
3. **Update your overlay** from
   `git diff gke-kit-v0.10.0 gke-kit-v0.12.0 -- overlay-template/`:
   - add `RPC_PROXY_ARTIFACT_DOWNLOAD_TIMEOUT_MS: "300000"` to
     `configmaps/rpc-proxy-config.yaml` (v0.11.0 note, step 2);
   - remove `STDIO_BRIDGE_IMAGE` and add
     `patches/hcc-workspace-layout-merge.yaml` with `"true"` (v0.12.0 note,
     step 4);
   - set every Desktop App URL: the `CONTROL_API_DESKTOP_*` keys in
     `configmaps/control-api-config.yaml` and the public URLs in
     `patches/external-rest-api-public-urls.yaml` (v0.12.0 note, step 4;
     [03 › The Desktop App](03-ingress-and-hostnames.md#the-desktop-app));
   - optionally, the feature defaults in [10](10-feature-defaults.md).

   Render; the value gate in
   [02](02-assembly-and-overlay-structure.md#render-and-verify-no-cluster-needed)
   must print `values ok`.
4. **CRDs from v0.12.0 (A1)**, before Phase B. They carry both releases'
   changes; no RBAC change, so A3 is not needed.
5. **Phase B in full, at v0.12.0.** Run B4 first if `control-api`,
   `control-postgres` or `host-context-controller` still carry
   `RollingUpdate`. Read the B6 diff against both notes. Every running Host
   restarts once and merges on that start.
6. **After B13:**
   - Desktop App users who already added the environment remove it and add
     `https://api.<BASE_DOMAIN>` again; re-send pending invitations
     ([03 › The Desktop App](03-ingress-and-hostnames.md#the-desktop-app),
     "After correcting a wrong value").
   - Run `host-layout-merge.sh verify`, then turn the merge switch off in a
     separate deploy (v0.12.0 note, step 7).
7. **Tell your users** about the v0.12.0 behaviour changes (v0.12.0 note,
   step 6).
8. **Rollback rules from both notes:** never roll control-api back to v0.10.x
   once the new release has served logins (v0.11.0 note, step 4); before
   rolling HCC back, set the merge switch to `"true"` and deploy that first
   (v0.12.0 note, step 8). The general rules are in
   [07 › Rollback](07-deploy-sequence-and-verification.md#rollback).

## Release notes, newest first

### Upgrading from v0.13.0 to v0.14.0

v0.14.0 changes the schema, the Host and CommunicationChannel CRDs, RBAC,
channel credential rules and approval behaviour. It is not an image-only
bump. The long form is in the clone:
`docs/deploy/releases-and-upgrades.md` (Slack email linking, per-Host
channel-reader RBAC, approval mode, session catalog rollout).

**Published coordinates.** Tag [`v0.14.0`](https://github.com/evenfire-ai/evenfire/releases/tag/v0.14.0)
is commit `5a1280f2878968f2c48afb79f0732d9cf80ac27d`, and `main` is that
same commit. Every platform image is `ghcr.io/evenfire-ai/<name>:v0.14.0`
(the release asset `release-images-v0.14.0.json` lists the digests). Set
`<IMAGE_TAG>` to `v0.14.0` and assemble the public tree at that tag.
Desktop source version is `0.14.0`. `minimumDesktopVersion` is still
`0.1.252`. Signed installers are on that release:
`evenfire-desktop-v0.14.0-mac-arm64.zip`, `mac-x64`, `windows-x64`,
`windows-arm64`, `linux-x64` and `linux-arm64`. Ship Desktop 0.14.0 only
after the catalog rebuild below. Older Desktop apps do not show
**Desktop update required**.

**Order.** Evenfire's deploy applies a release in three partitions, and
this upgrade follows that order. A single B7 apply can leave old External
REST serving against the new control-api, which fails team create, team
switch and password reset. The public v0.14.0 note lists control-api
before External REST; the customer procedure keeps the edge first, which
is the order the managed deploy runs on every apply, including this one.
New External REST against the old control-api is the supported mixed
state.

1. Back up, as under [Every upgrade](#every-upgrade).
2. **Slack, before the migration Job.** Add the `users:read.email` bot
   scope to every Slack app that serves a channel, reinstall the app, and
   store the bot token again if the reinstall issued a new one. Leave the
   scope out only in a workspace your company does not administer. Then
   remove Slack accounts linked to two Evenfire users. The query is in
   `docs/how-to/connect-slack.md` in the clone, "Before upgrading: Slack
   accounts linked to two users". Migration
   `0163_external_channel_identities` stops on such an account: the Job
   fails and the old control-api keeps serving.
3. **Repair shared channel Secrets.** Each CommunicationChannel must name
   `cc-<channel>-credentials`. List the others:

   ```bash
   kubectl --context "$CONTEXT" get communicationchannels.clerum.io --all-namespaces -o json \
     | jq -r '.items[]
         | select(.spec.credentialsSecretRef != null
             and .spec.credentialsSecretRef.name != "cc-\(.metadata.name)-credentials")
         | "\(.metadata.namespace)/\(.metadata.name) -> \(.spec.credentialsSecretRef.name)"'
   ```

   No output means there is nothing to repair. Copy the credentials into
   the channel's own Secret and point the channel at it, as in
   `docs/crds/communicationchannel.md`. The v0.14.0 channel-reader refuses
   a channel that names another Secret. If you manage CommunicationChannel
   resources declaratively, update the matching manifests in your overlay's
   `instances/` directory before Phase B. B10 reapplies `$OV/instances/`
   unless you pass `--skip-instances`, and an old manifest restores the
   shared Secret reference. If you manage instances outside that directory,
   pass `--skip-instances` as B10 describes. After the deploy, confirm each
   channel references `cc-<channel>-credentials` and that its
   `SecretResolved` condition is true.
4. **Title key, before the new control-api starts.** `gen-jwt-keys.sh`
   creates `SESSION_CATALOG_TITLE_ENCRYPTION_KEY` on a new install. On this
   cluster do not run that script again. Add the key with the guarded block
   in the clone's "Session catalog rollout" note. Store `$KEY` before you
   run anything else, then `unset KEY`. Without the key, control-api still
   starts and stores every session without a title.
5. Update the overlay from
   `git diff gke-kit-v0.13.0 gke-kit-v0.14.0 -- overlay-template/`. The
   template's rendered values do not change in this release. Re-apply
   `instances/host.yaml` after the CRDs if you want the comment's approval
   rules; the `modeCeiling: allow_all` value is unchanged. Render until the
   value gate prints `values ok`.
6. **CRDs (A1)** before any new pod writes a Host or a CommunicationChannel.
   `kubectl --context "$CONTEXT" apply -f ./charts/clerum-crds/crds/`.
   The chart version is `0.8.1`. Host gains `spec.subAgents` and restates
   the approval rules. CommunicationChannel declares `status.conditions`.
   An older CRD drops `subAgents` with no error. control-api refuses an
   approval change the installed Host CRD cannot store (`422`
   `approval_field_unsupported`).
7. **RBAC (A3)** before the new host-context-controller image.
   `CONTEXT="$CONTEXT" bash deploy/scripts/bootstrap-rbac.sh`. The channels
   Role `host-context-controller-channels-runtime` gains ServiceAccount,
   Role and RoleBinding verbs, and `get`/`patch` on
   `communicationchannels/status`. The shared `clerum-channel-reader`
   ServiceAccount, Roles and bindings leave `deploy/base`. An apply does
   not delete them. Delete them only after the rollback window closes.
8. Run Phase B through **B5**: tokens, the migration Job, runtime DB
   roles, the Recreate repair if you need it, and the render. Wait until
   the migration Job succeeds. It applies `0163` through `0168`, including
   `0168_session_catalog`. Do not roll images before it finishes. Diff the
   full render (B6) before the first apply.
9. From that render, apply only ConfigMap
   `profiles/external-rest-api-config` and Deployments
   `profiles/external-rest-api` and `profiles/profile-ui`. Wait for
   `kubectl rollout status` on both Deployments, and confirm no pod of an
   older ReplicaSet is left.
10. From the same render, apply ConfigMap `control-plane/control-api-config`
    and Deployments `control-plane/control-api` and
    `control-plane/codex-llm-proxy`. v0.14.0 changes that ConfigMap:
    `CONTROL_API_ADMIN_JWT_TTL_SECONDS` becomes `604800`, and it adds
    `SESSION_CATALOG_TITLE_KEY_VERSION` and the session-catalog rate
    limits. Wait until both Deployments are Ready. Leave
    host-context-controller, the Host images and the other workloads on
    the previous release until this wait succeeds.
11. Apply the rest of the render, then continue Phase B from B8. After
    B11, wait for the gateway restart to finish, then confirm every
    `nginx-workflow-approval-gateway` pod serves both session-catalog
    routes. B11 restarts that gateway and does not wait for it. Each
    remaining pod must print `2`:

   ```bash
   kubectl --context "$CONTEXT" -n control-plane rollout status \
     deployment/nginx-workflow-approval-gateway
   for pod in $(kubectl --context "$CONTEXT" -n control-plane get pods \
       -l app=nginx-workflow-approval-gateway -o name); do
     printf '%s %s\n' "$pod" "$(kubectl --context "$CONTEXT" -n control-plane exec "$pod" -- \
       grep -c 'location = /api/v1/mcp-host/session-catalog/' /etc/nginx/nginx.conf)"
   done
   ```

   A pod that prints `0` still runs the old configuration. `/health` does
   not tell the two configurations apart.
12. Check that host-context-controller moved every channel-reader and Host
    to the v0.14.0 images, and that
    `Fleet reconcile failed for Host` is absent from its recent log. The
    commands are in the clone's Slack rollout note.
13. Rebuild the catalog once:

    ```bash
    CONTEXT="$CONTEXT" ALLOWED_CONTEXTS="$CONTEXT" \
      bash deploy/scripts/rebuild-session-catalog.sh --all
    ```

    Exit `0` means every Host completed. On `1`, `2` or `3`, do not start
    another run immediately: keep the nonce the script logs and follow
    "Session catalog rollout" in the clone. Ship Desktop 0.14.0 after exit
    `0`.

The overlay sets both `CONTEXT_MAPPER_CHANNEL_READER_IMAGE` and
`CONTEXT_MAPPER_HOST_IMAGE` on host-context-controller, so step 11 updates
them together. HCC then rolls the readers and the Hosts. The public note
asks for channel-reader before mcp-host, and this apply cannot hold the
Host image back after the reader image is published. Until both have
rolled, a new mcp-host with an old channel-reader can drop one channel's
pending approval when another channel of the same Host asks in the same
conversation. A new channel-reader with an old mcp-host can leave an
approval prompt up for as long as 10 minutes after that approval has
ended; a click in that window is refused. Between the control-api rollout
and the mcp-host rollout, Slack approval requests, run results and plugin
notifications stop. Keep the time from step 10 to the reader and Host
check in step 12 short. Each Slack, Teams and Telegram conversation starts
a new agent session on its first message after the deploy. Earlier turns
stay in the old session. A scheduled job created in such a conversation
keeps running in the old session until you recreate it.

**What changes without an overlay edit.**

- Base sets `CONTROL_API_ADMIN_JWT_TTL_SECONDS` to `604800` (7 days; it was
  `3600`). Desktop and Profile sessions last 30 days.
- `EXTERNAL_REST_API_JSON_BODY_LIMIT` is `1mb` (it was `150mb`). A larger
  JSON body gets HTTP 413. GFS uploads are unchanged: chunks are not JSON,
  and a GFS JSON write may be up to 24 MB.
- webhook-proxy gains `WEBHOOK_PROXY_RATE_LIMIT_PER_MINUTE=3000`,
  `WEBHOOK_PROXY_TARGET_RATE_LIMIT_PER_MINUTE=600` and
  `WEBHOOK_PROXY_READER_MAX_CONCURRENT_PER_ADDRESS=40`.
- `workflow-approval-request-reader` limits rise to 1 CPU and 512Mi. The
  template does not patch that Deployment, so the new base limits apply.
- Helper sub-agents stay off until a Host sets `spec.subAgents.enabled`.
- Telegram, Slack and Teams sessions run at `allow_all` unless the Host
  ceiling or that channel's `allowModeChange: false` is lower. A Host whose
  `modeCeiling` was never set moves those channels to `allow_all`. Desktop
  and email sessions still read an absent ceiling as `manual`. The template
  Host sets `modeCeiling: allow_all`. To keep approval cards in those three
  channels, set a lower ceiling, or `allowModeChange: false`, before the
  mcp-host image rolls.
- Control UI sessions last 7 days. Invitation acceptance puts OIDC first.

No new namespace or DNS NetworkPolicy. The image list in
`kustomization.yaml` is unchanged; set `<IMAGE_TAG>` to `v0.14.0` and
re-assemble at that tag.

**Rollback.** Roll control-api back before External REST and Profile UI.
The schema stays at v0.14.0.
Leave the shared channel-reader RBAC in place until the rollback window
closes: a rollback needs those objects if HCC has not yet been rolled
forward again. A Slack link removed while an older control-api serves the
migrated schema comes back; remove it again after the upgrade. General
rules are in [07 › Rollback](07-deploy-sequence-and-verification.md#rollback).

### Upgrading from v0.12.1 to v0.13.0

v0.13.0 changes the schema, the CRDs, RBAC and the order of the rollout. It
is not an image-only bump. The long form is in the clone:
`docs/deploy/releases-and-upgrades.md`,
`docs/deploy/user-access-foundation-upgrade.md` and
`docs/deploy/llm-catalog-seed-retirement-upgrade.md`. The NGINX update and
the startup checks below ship in this release.

**Published coordinates.** Tag [`v0.13.0`](https://github.com/evenfire-ai/evenfire/releases/tag/v0.13.0)
is commit `023555993ffd5a0ce1591e96c8adfc82d368644e`. Every platform image is
`ghcr.io/evenfire-ai/<name>:v0.13.0` (the release asset
`release-images-v0.13.0.json` lists the digests). Set `<IMAGE_TAG>` to
`v0.13.0` and assemble the public tree at that tag. Desktop source version
is `0.13.0`. `minimumDesktopVersion` is still `0.1.252`, so older Desktop
apps are not forced to update. Signed installers are on that release:
`evenfire-desktop-v0.13.0-mac-arm64.zip`, `mac-x64`, `windows-x64`,
`windows-arm64`, `linux-x64` and `linux-arm64`.

**Order.** This replaces the single B7 apply in
[07](07-deploy-sequence-and-verification.md#phase-b--every-deploy-first-install-and-upgrades).

1. Back up, as under [Every upgrade](#every-upgrade). Migrations do not undo
   when you roll the images back.
2. Update the overlay from
   `git diff gke-kit-v0.12.1 gke-kit-v0.13.0 -- overlay-template/`. The
   required edits are listed below. Render until the value gate prints
   `values ok`.
3. **CRDs (A1) before any new pod writes a Host or an McpServer.**
   `kubectl --context "$CONTEXT" apply -f ./charts/clerum-crds/crds/`.
   `helm upgrade` does not update CRDs. The chart version is still `0.8.0`;
   judge the CRDs by the applied YAML, not by that version.
4. **RBAC (A3) before the new host-context-controller image.**
   `CONTEXT="$CONTEXT" bash deploy/scripts/bootstrap-rbac.sh`. The
   `mcp-server` Role gains `watch` on `deployments`. The `rpc-proxy` Role
   gains `list` on pods and `get` on the `rpc-proxy` Deployment.
5. Run Phase B through **B2** and wait until the migration Job succeeds. Do
   not roll images before it finishes.
6. Roll **only** `profiles/external-rest-api` and `profiles/profile-ui`.
   Wait for `kubectl rollout status` on both, and confirm no pod of an older
   ReplicaSet is left.
7. Then the rest of Phase B (B4 if you still need it, then B5 through B14).
   That rolls control-api, host-context-controller, workflow-recipes and the
   other workloads.

Do not bump `CONTEXT_MAPPER_GFSC_IMAGE` by itself ahead of control-api.
Migration `0152_gfs_upload_authority_bindings` has to be applied first.
workflow-recipes of this release needs `0151_workflow_authority_bindings` and
`0155_workflow_run_failure_reason` before a new run can start. Step 7 is
after the migration Job, which is that order. A run already in progress
continues if workflow-recipes rolls first; new runs stay `Pending` and are
retried until those two migrations are applied.

**Why External REST rolls first.** Between steps 6 and 7 the new External
REST runs against the old control-api. Team switch and team create work, a
password reset asks the user to sign in again, and a Profile UI sign-out can
receive `404 {"error":"Not Found"}` while the cookie is cleared. The other
way around is not supported: old External REST against the new control-api
fails team create, team switch and password reset. Roll back control-api
first, then External REST and Profile UI.

Before step 6, confirm `EXTERNAL_REST_API_CORS_ORIGIN` on
`profiles/external-rest-api` lists `https://profile.<BASE_DOMAIN>` (scheme
and host, no path). The template does. If the Profile UI origin is missing,
login, logout, password reset, invitation accept and set-password answer
`403 forbidden` with `The browser request origin is not allowed.`

A cluster that has only run published release tags does not need the
"earlier head" SQL in the upstream note. That script is for a database that
already applied a pre-release build of this change.

Notify triggers installed by migrations `0141` through `0147` stay after a
rollback. They only call `pg_notify`. A sign-in that only refreshes the
user's name and picture does not fire them.

**Overlay edits.** All of these are in the template.

- `configmaps/rpc-proxy-config.yaml`: `RPC_PROXY_UPSTREAM_TIMEOUT_MS` is
  `8000` (was `60000`) and `RPC_PROXY_ARTIFACT_DOWNLOAD_TIMEOUT_MS` is
  `100000` (was `300000`). Twice the upstream timeout plus the download
  timeout is 116 seconds, under Cloudflare's 125 second origin read timeout.
  The old pair waited up to 420 seconds, and Cloudflare closed the download
  with HTTP 524. `RPC_PROXY_ARTIFACT_DOWNLOAD_MAX_MB` stays `250`. A body
  that size needs about 2.5 MiB/s to finish inside 100 seconds. Keep the old
  timers only after your edge timeout is above
  `2 * upstream + download`. Stream caps in this file are already whole
  numbers of at least 1; any other spelling now stops rpc-proxy at startup.
- `configmaps/mcp-host-config.yaml`: `HCC_AUTHORITY_MAX_STALENESS_MS` is
  `180000`. The previous template did not set the key, so an overlay copied
  from it already uses that default and can omit the line. A value of
  `60000` (the old minikube pin) makes every Host refuse to start. The rule
  is under [Startup checks](#startup-checks) below.
- `patches/dynamic-images.yaml`: `CONTEXT_MAPPER_HOST_IMAGE_PULL_SECRET` and
  `CONTEXT_MAPPER_WFC_IMAGE_PULL_SECRET` are `""`. The code default is now
  empty, so the first reconcile removes
  `imagePullSecrets: [{name: clerum}]` from every running non-Desktop Host
  and every workspace-files-controller pod, and those pods restart once.
  Suspended Hosts stay suspended until they wake. Public GHCR, and a node
  identity that can pull, need no pull Secret. If your registry requires
  one, set both variables to its name **before** the upgrade. The template
  already sets `CONTEXT_MAPPER_HOST_RESOURCES_LIMIT_MEMORY` to `2Gi`, so
  Hosts do not roll for the new 2Gi default when that line is present.
  Leave `CONTEXT_MAPPER_HOST_WORKSPACE_STORAGE_CLASS` set. Unset, a new Host
  workspace PVC takes the cluster default StorageClass instead of the old
  `do-block-storage-retain` default. An existing PVC keeps its class.

**CRDs an operator has to know about.**

- **Host.** Optional `spec.approval.modeCeiling` (`manual`, `auto`,
  `allow_all`), per-channel `allowModeChange` (Telegram, email, Slack and
  Teams) and `spec.shellClassifierModel`. The shipped CRD's ceiling enum is
  those three values. Absent `modeCeiling` means `manual`, so a session
  cannot switch to always-approve (`allow_all`) until you set the ceiling.
  The template Host `instances/host.yaml` sets `modeCeiling: allow_all`.
  Sessions still start at manual. Telegram, Slack and Teams may switch up
  to that ceiling. Email stays at manual unless
  `channels.email.allowModeChange` is `true`. Re-apply each existing Host
  after step 3. The API server drops a field the installed CRD does not
  know, with no error, and an absent ceiling reads as manual. On Telegram,
  Slack and Teams an absent `allowModeChange` means a session may change
  mode, so a `false` written while the old CRD was installed does not stick.
- **McpServer.** `spec.contextRef` is removed. A server is not owned by a
  Context. Which servers a Host can call is `Context.spec.mcpServers`, and
  the Host's own `spec.contextRef` is unchanged. control-api strips
  `contextRef` on write. The v0.12.1 CRD still requires it, so the new
  control-api must not roll until step 3 has been applied. `kubectl apply`
  of an old manifest that still sets `contextRef` succeeds and drops the
  field.
- **WorkflowRecipe and CommunicationChannel.** Validation text and a few
  description fields change. Nothing you already run gains a new required
  field. Re-apply so the next write is checked against the new rules.

**What else changes without an overlay edit.**

- Base sets `HCC_EXTERNAL_EGRESS_OVERLAP_SEC` and
  `WRC_EXTERNAL_EGRESS_OVERLAP_SECONDS` to `3600`, and
  `WRC_EXTERNAL_EGRESS_MAX_ENTRIES` to `256`. The template does not override
  them. A resolved egress IP stays allowed for up to an hour. A value
  supplied only through `envFrom` no longer applies, because base now sets
  the env entries. Do not delete `CONTEXT_MAPPER_RUNTIME_NAMESPACES` or
  `CONTEXT_MAPPER_MINIMAL_INFRA_NAMESPACES`; the template leaves the base
  values in place.
- External REST no longer serves `GET /api/v1/entity-changes/stream` (404,
  like any unknown path). Desktop 0.13.0 watches GFS on
  `/api/v1/me/gfs/watch`. Older Desktop apps keep calling the retired stream,
  retry every 15 to 18 seconds, and stop live-updating without an error.
  They do not show **Desktop update required**: `minimumDesktopVersion` in
  this release is still `0.1.252`. Ask users to install Desktop 0.13.0.
  Ship that build only after step 7.
- Migration `0135_llm_retire_seeded_catalog` keeps placeholder prices and
  starts tracking 28 seeded provider/model pairs. Read the catalog note in
  the clone before you trust a `cost` budget.
- The snippet runner image in the template is Node 24 and enforces the Node
  permission model. A custom `CLERUM_SNIPPET_RUNNER_IMAGE` must be Node 24.x.
  Node 25 starts, but snippet workers cannot open network connections.
- Channel-reader requires `CLERUM_CONVERSATION_QUEUE_MAX_DEPTH=64` and
  `CLERUM_CONVERSATION_QUEUE_MAX_TOTAL=256`. Both are in base. The overlay
  merges its ConfigMap and does not remove them. Do not replace that
  ConfigMap with a copy that omits them: channel-reader refuses to start.

No new image, namespace or DNS NetworkPolicy. The image list in
`kustomization.yaml` is unchanged; set `<IMAGE_TAG>` to `v0.13.0` and
re-assemble at that tag.

**Rollback.** control-api first, then External REST and Profile UI. The
schema stays at v0.13.0. General rules are in
[07 › Rollback](07-deploy-sequence-and-verification.md#rollback).

#### NGINX 1.30.7

v0.13.0 changes the image reference in
the four base gateway Deployments to `nginx:1.30.7-alpine` and rebuilds
`nginx-egress-proxy` on NGINX 1.30.7. This includes the November 2026 security
fixes. [NGINX security advisories](https://nginx.org/en/security_advisories.html).

Kubernetes rolls the gateway Deployments when their image changes. After the
upgrade, verify that `nginx -v` reports `nginx/1.30.7` in every gateway and
existing egress proxy.

#### Startup checks

These checks ship in v0.13.0 (evenfire-ai/evenfire#1339). A non-empty value
that passes them also works on earlier releases, so you can correct your
overlay before you upgrade. Each check runs when the pod starts, and a value
that fails it stops the pod. A failing value in the shared `mcp-host-config`
therefore stops **every** Host. Check your overlay before you roll the new
images. The template and `deploy/base` set no value that fails.

"Plain digits" below means a positive whole number written with the digits
0-9 only: no leading zero, unit, sign, exponent, decimal point or surrounding
white space.

1. **mcp-host (`configmaps/mcp-host-config.yaml`).**
   - `CLERUM_CONTEXT_MAPPER_POLL_INTERVAL` must be a positive whole number of
     milliseconds in plain digits, at most `2147483647`, in every mode. Unset
     means `30000`; an empty value stops the Host. `30s`, `3e4` and `30_000`
     used to be read as 30, 3 and 30 ms and now stop the Host; so do
     `030000`, ` 30000`, `+30000` and `30000.5`.
   - `HCC_AUTHORITY_MAX_STALENESS_MS` must be plain digits too, in every mode.
     Unset or empty means `180000`; a value above `600000` is capped at
     `600000`. Values that earlier releases replaced with the default (`abc`,
     `0`, `-5`) or read loosely (`180s` as 180 ms, `0180000` as 180000) now stop
     the Host. On a cluster (`CLERUM_DEV_MODE` not `true`) the value must also
     absorb two missed polls:

     ```
     HCC_AUTHORITY_MAX_STALENESS_MS >= interval + 2 × max(interval, 10000) + 10000 + 1000
     ```

     At the default 30000 ms interval the minimum is `101000`; below it every
     Host refuses to start. A `mcp-host-config` that sets `60000`, the old
     minikube value, is one such case. The minimum is a validity check, not a
     recommended value: keep the `180000` default or remove the key.
   - The same rule caps the poll interval. With the default
     `HCC_AUTHORITY_MAX_STALENESS_MS` the interval may be at most `56333` ms.
2. **host-context-controller.** The template sets none of these, and
   `deploy/base` sets only `HCC_HOST_K8S_REQUEST_TIMEOUT_MS: "30000"`. If your
   overlay patches any of them:
   - `HCC_K8S_REQUEST_TIMEOUT_MS` (default `30000`),
     `HCC_HOST_K8S_REQUEST_TIMEOUT_MS` (default `30000`) and
     `HCC_NETPOL_PASS_HARD_LIMIT_MS` (default `1800000`, above `300000` and at
     most `2147483647`) must be plain digits. Unset or empty means the default.
   - Both request timeouts must be below `HCC_NETPOL_PASS_HARD_LIMIT_MS`, or
     HCC refuses to start. A refused value stops the HCC pod, so check these
     before you roll the HCC image.
   - Host request timeouts now log with the same error code and name as the
     other bounded clients: `HCC_K8S_REQUEST_TIMEOUT` and
     `K8sRequestTimeoutError` (earlier releases used
     `HCC_HOST_K8S_REQUEST_TIMEOUT` and `HostK8sRequestTimeoutError`). Update
     any log filter or alert that matches the old names.
3. **Rolling out.** mcp-host reads these values through `envFrom` when each
   Host pod starts, so fix `mcp-host-config` in the same deploy as the new
   image, or before it.
4. **Behaviour change.** A NetworkPolicy pass that reaches
   `HCC_NETPOL_PASS_HARD_LIMIT_MS` makes HCC exit with status 1, and
   Kubernetes restarts it. That restart is expected, not a crash to roll back.
   It is a backstop, not continuity: if a pass is stuck on anything other than
   a Kubernetes request (which ends at its 30 s deadline and retries), mcp-host
   revokes each Host's MCP servers `HCC_AUTHORITY_MAX_STALENESS_MS` (180 s by
   default) after its last successful poll, and mcp-proxy stops being ready
   after 300 s, up to the 30-minute exit. Act on the first
   `networkpolicy-pass-overrun` log line (5 minutes). The upstream release notes
   (`docs/deploy/releases-and-upgrades.md` in the evenfire repository at the
   release you deploy, section "HCC NetworkPolicy pass bounds") list the log
   lines and the metric.

### Upgrading from v0.12.0 to v0.12.1

v0.12.1 is a security patch release and an image-only upgrade.

- **What changed:** `control-ui` and `profile-ui` move Next.js 16.3.5 to
  16.4.6 for CVE-2026-126187 ([GHSA-xqc2-xf4c-x3h3](https://github.com/advisories/GHSA-xqc2-xf4c-x3h3),
  a critical React Server Components remote-code-execution advisory).
  `external-rest-api` is rebuilt only because it reports the release version.
  The other 27 images are byte-identical to v0.12.0.
- **Do:** set the image tag to `v0.12.1` (the overlay uses one `<IMAGE_TAG>`
  for every image) and follow the usual path in
  [Every upgrade](#every-upgrade) and [05 › Bumping a release](05-images-registry-and-pinning.md#bumping-a-release).
  Re-assemble at the `v0.12.1` tag.
- **Expect:** three pods restart, `control-ui`, `profile-ui` and
  `external-rest-api`.
- **Not needed:** no CRD, database migration, RBAC or overlay-template
  change that affects a rendered manifest (`git diff gke-kit-v0.12.0 gke-kit-v0.12.1 -- overlay-template/`
  shows only a comment in `patches/hcc-workspace-layout-merge.yaml`), so A1
  and A3 can be skipped. Desktop 0.12.1 is a version-only
  rebuild.
- **Security:** upgrade every v0.12.0 install. See the
  [v0.12.1 release notes](https://github.com/evenfire-ai/evenfire/releases/tag/v0.12.1).

### Upgrading from v0.11.0 to v0.12.0

v0.12.0 gives every Host one storage layout on its workspace PVC
(evenfire-ai/evenfire#1111). On v0.10.x and v0.11.x, a Host that ran
stateless had its PVC split into `state/` (the conversation database) and
`workspace/` (the agent's files). v0.12.0's HCC renders a
`workspace-layout-merge` init container that moves a split tree back to the
PVC root on the Host's next start, once; on any other tree it exits 0 and
changes nothing. The steps below wrap that; the product reference is
`docs/deploy/host-pvc-layout-upgrade.md` in the clone.

1. **Inventory Host storage, with your current release (v0.10.x or v0.11.x)
   still running.** From the v0.12.0
   clone (the script is new in this release and needs `jq`):

   ```bash
   bash deploy/scripts/host-layout-merge.sh inventory --context "$CONTEXT"
   # expected: exit 0, UPGRADE_BLOCKERS=0 (PRE_825=yes is normal before the upgrade)
   ```

   It only reads, except for one short-lived Pod per Host PVC (claim mounted
   read-only, no service-account token, deleted after its log is read).
   Repair every `WILL_REFUSE_F<n>` line first (*Repairs* in the upstream note)
   and re-run until `UPGRADE_BLOCKERS=0`: a refused Host stays in
   `Init:Error` after the upgrade, and B13 fails on it because `mcp-host` is a
   gating namespace. `WILL_MERGE` and `WILL_SUPERSEDE` need nothing.
2. **Desktop Hosts: copy their history out first.** A desktop Host
   (`spec.desktop`) kept its conversation database inside the container,
   outside the PVC, so the first v0.12.0 rollout loses it. `inventory` prints
   `DESKTOP_HOSTS=<n>`; for each one, copy `/workspace/state.db*` (the
   database and its `-wal` / `-shm` files) out of the running Pod with
   `kubectl --context "$CONTEXT" -n mcp-host cp` before step 5.
3. **CRDs first (A1), before Phase B.** `mcpservers.clerum.io` gains the
   optional, immutable `spec.oauth.asProfile` (`entra-v2`, accepted only with
   a Microsoft Entra ID tenant issuer); `hosts`, `globalfilesystems` and
   `llmhooks` change descriptions only. No RBAC, ServiceAccount or namespace
   change: A3 is not needed.
4. **Overlay changes, all in the template.** Two come with the release.
   Remove `STDIO_BRIDGE_IMAGE`
   from the HCC block of `patches/dynamic-images.yaml` (no release reads it
   and the base no longer sets it; keep `CONTEXT_MAPPER_STDIO_BRIDGE_IMAGE`).
   Add `patches/hcc-workspace-layout-merge.yaml` with the value `"true"` and
   list it under `patches:`. **Never set it to `"false"` in the upgrade
   deploy**: without the init, a split Host starts on an empty database and
   reports no error.

   The template also changed since `gke-kit-v0.11.0`
   (`git diff gke-kit-v0.11.0 gke-kit-v0.12.0 -- overlay-template/`; from
   v0.10.0, diff from `gke-kit-v0.10.0` instead):
   - **Desktop App URLs, required.** `configmaps/control-api-config.yaml`
     now sets `CONTROL_API_DESKTOP_EXTERNAL_REST_API_BASE_URL`,
     `CONTROL_API_DESKTOP_RPC_PROXY_BASE_URL` and `CONTROL_API_DESKTOP_APP_NAME`,
     and `patches/external-rest-api-cors.yaml` is now
     `patches/external-rest-api-public-urls.yaml` (an overlay that keeps the
     old file name works unchanged). Any of these keys missing from your
     overlay hands the Desktop App a `127.0.0.1` URL. The value gate (B5)
     must print `values ok`. If users already connected with wrong values,
     follow "After correcting a wrong value" in
     [03 › The Desktop App](03-ingress-and-hostnames.md#the-desktop-app).
   - **Feature defaults, optional.** LLM subscriptions (Codex, Grok), GFS
     upload v2 and the control-api pool size: adopt them as described in
     [10](10-feature-defaults.md).
5. **Phase B in full.** B2 applies one schema migration,
   `workflow_schedules.concurrency_policy` (default `Forbid`); it waits at
   most 60 s for the table lock, then the Job fails and retries. The B6 diff
   shows, besides tags and the JWT ConfigMap lines: the base nginx gateways
   moving from `nginx:1.30.1-alpine` to `nginx:1.30.6-alpine`, a new public
   route in `profile-control-funnel-nginx` for the OAuth client metadata
   document ([03](03-ingress-and-hostnames.md)), `webhook-proxy`'s port 9090
   renamed from `metrics` to `health`, and, on `host-context-controller`,
   `STDIO_BRIDGE_IMAGE` removed and `CONTEXT_MAPPER_WORKSPACE_LAYOUT_MERGE`
   added. **Every running Host restarts once** (its pod template gains the
   init container) and merges on that start; suspended Hosts merge on their
   next wake. The mcp-host images are larger in this release (fonts for the
   document tools), so the first pull on each node takes longer. After the
   upgrade each Host gets one 401 on its control token and renews it; that
   log line is expected. control-api must stay at one replica with the
   `Recreate` strategy, as the base sets (the OAuth broker binds tokens to
   it); the template changes neither.
6. **Behaviour changes to tell your users about.**
   - **Scheduled workflow runs no longer overlap.**
     `spec.triggers.schedule.concurrencyPolicy` was accepted but not enforced
     before. v0.12.0 enforces its default, `Forbid`: a scheduled tick is
     skipped while a run of the same recipe is still pending or running.
     Recipes that relied on overlapping runs must set
     `concurrencyPolicy: Allow` (`Replace` behaves like `Allow`).
   - **Chat-generated files are per user** (evenfire-ai/evenfire#931).
     Files written before v0.12.0 to the shared `<workspace>/outputs` are no
     longer listed or served. They stay on the Host's PVC, and mcp-host logs
     how many there are at startup. To give one back to its owner, move it
     into `<workspace>/users/<key>/.clerum-outputs/` (mode `700`), where
     `<key>` is `printf 'rpc:%s' "$USER_ID" | shasum -a 256 | cut -c1-16`.
   - **A user's OAuth token on a Host needs direct access.** Context
     membership alone no longer grants it: the user must enter that Host
     directly or through an active team.
   - **New invitations expire after 7 days**, including desktop and Control
     Admin invitations and setup resends. Invitations sent before the
     upgrade keep their expiry.
7. **After B13: verify, then turn the switch off in a separate deploy.**

   ```bash
   bash deploy/scripts/host-layout-merge.sh verify --context "$CONTEXT"
   # turn off only on: exit 0, HOST_LAYOUT_VERIFY=PASS and ORPHAN_SPLIT=0
   ```

   `HOST_LAYOUT_VERIFY=PRE_825` or a non-zero `template_stale` right after
   the upgrade means HCC has not reconciled that Host yet (its first full
   reconcile can take 15–20 min): wait and run `verify` again.
   `SPLIT` is a Host that has not started since the upgrade (typically a
   suspended one): wake it once, for example by opening one of its chats, and
   run `verify` again. `ORPHAN_SPLIT` above 0 is a split PVC whose Host was
   deleted; a Host created later under that name would reuse the PVC, so
   delete it or recreate the Host while the switch is still `"true"`.
   `UNKNOWN`, `UNREADABLE` and `UNVERIFIED` never count as merged. Then set
   `"false"` in `patches/hcc-workspace-layout-merge.yaml`, re-render and run
   Phase B; every running Host restarts once more. While the switch is on, the
   init runs at every Host start, and an agent-created `state/state.db*`
   entry on a stateful Host can trigger a merge or a refusal; turning it off
   closes that window.
8. **Rolling HCC back to v0.11.x or older:** if the switch is already
   `"false"`, set it back to `"true"` and deploy that first. The init in those
   releases re-splits stateless trees, and only a roll-forward with the merge
   rendered brings them back to the PVC root.

### Upgrading from v0.10.0 to v0.11.0

1. **CRDs first (A1), before Phase B.** `mcpservers.clerum.io` gains the
   extended OAuth schema (`spec.oauth.source`, new transition rules);
   `workflowrecipes.clerum.io` changes descriptions only. Until the CRD is
   current the API server prunes the new fields (see [06](06-secrets-keys-rbac-crds.md#crds-first-always)).
   No RBAC, ServiceAccount or namespace change: A3 is not needed.
2. Add `RPC_PROXY_ARTIFACT_DOWNLOAD_TIMEOUT_MS: "300000"` to your
   `configmaps/rpc-proxy-config.yaml` (new in the template). The key is new in
   v0.11.0; unset, rpc-proxy caps each artifact download body at 60 s.
3. Phase B in full. B2 applies the new schema migrations and checks the
   runtime-role privileges they grant; B3 stays where it is. The B6 diff
   shows, besides tags and the JWT ConfigMap lines: `codex-llm-proxy` /
   `grok-llm-proxy` memory limit 2048Mi, a new `grok-llm-proxy-config` key,
   per-route rate limits in `control-api-config`, the approval gateway's
   larger body size and timeouts, and four stateless-Host env vars on
   `host-context-controller` (equal to its code defaults; HCC restarts and
   needs its long first reconcile, as on any image bump). All are base
   defaults: no overlay change. B11 restarts the consumers of those
   ConfigMaps (`grok-llm-proxy` rolls anyway: its Deployment changed).
4. `control-api` must stay `Recreate` (the base default; B4 if your cluster
   still carries `RollingUpdate`): v0.11.0 password verification must not run
   alongside an older control-api. Do not roll control-api back to v0.10.0
   once v0.11.0 has served logins
   (`docs/how-to/password-work-ownership-recovery.md` in the clone).
