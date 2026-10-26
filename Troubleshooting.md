# Troubleshooting

squarepeg raises a specific error type for every failure condition it detects, each carrying a fixed process exit code — see [CLI Reference → Exit codes](CLI-Reference#exit-codes) for the summary. This page covers what triggers each one and what to do about it.

## Usage errors (exit code 2)

| Situation | Message tells you |
|---|---|
| Unsupported docker flag (`--network`, `--privileged`, `-p`, ...) | The flag name, why it can't work on a remote cluster, and the config-passthrough equivalent if one exists — see the [full table](Docker-Compatibility#unsupported-flags). |
| Malformed `-e`/`-v`/quantity value | The offending token and the accepted forms. |
| `-e KEY` (bare, no `=`) but `KEY` isn't set in your local shell | Which variable was missing. |
| `-v /host/path:/container/path` (host bind mount) without opting in | Points at a config-defined PVC-backed volume, or `allow_host_path_mounts: true`. |
| `--rm` combined with `--keep` | These are mutually exclusive. |
| `--name` isn't a valid RFC1123 label | What the valid format is (lowercase alphanumeric + `-`, ≤63 chars). |
| A leading-dash token where the image name should be | Names the token, explains it looks like a flag that landed before the image position. |

## Config errors (exit code 2)

| Situation | Message tells you |
|---|---|
| `--config PATH` / a `$SQUAREPEG_CONFIG` entry doesn't exist | The exact path, and which source named it (`--config foo.yaml` vs `$SQUAREPEG_CONFIG`). The **default** location (`~/.config/squarepeg/config.yaml`) is the one exception — silently skipped if absent, since it's never explicitly requested. |
| Malformed YAML | The file path and line number. |
| Unknown top-level config key (e.g. `namesapce:`) | The key name and the exact file it came from. |
| Unknown `--profile NAME` | Every profile name found across all merged config layers. |
| `${VAR}` reference to an unset environment variable | The variable name, the exact key path (e.g. `kubernetes.spec.imagePullSecrets[0].name`), the source file, and a reminder that `${VAR:-default}` exists — see [Environment Variable Interpolation](Environment-Variable-Interpolation). |
| Malformed `${...}` syntax (`${}`, `${1BAD}`, unterminated `${VAR`) | The malformed token itself. |
| A config value squarepeg needs as an int/bool doesn't coerce (e.g. `timeout: "soon"`) | The key name and the value it couldn't parse. |
| `volumes.NAME.mount_path` isn't an absolute path | The volume name, the source file, and the value it got instead. |
| `volumes.NAME.read_only` doesn't coerce to a bool | Same as the general int/bool coercion case above, scoped to that volume's key. |

## Runner errors (exit code 125)

These mean squarepeg itself couldn't get the container to a known-good completed state — as distinct from the container running and exiting with its own non-zero code, which is reported verbatim instead.

| Situation | What happens |
|---|---|
| No kubeconfig found, and not running in-cluster either | Both failures are named in the message — the kubeconfig error and the in-cluster attempt's error — since squarepeg tries in-cluster config as a fallback when no `--context` was given (see [Execution Lifecycle → Connect to the cluster](Execution-Lifecycle#3-connect-to-the-cluster)). |
| `CERTIFICATE_VERIFY_FAILED ... CA cert does not include key usage extension` | Python 3.13+ enforces strict X.509 checks, and some clusters' CA certificates (notably MicroK8s — [canonical/microk8s#4864](https://github.com/canonical/microk8s/issues/4864)) lack the keyUsage extension. Set `lenient_tls: true` in config (e.g. in a profile for that cluster) to relax just those checks; the certificate is still verified against the cluster CA. Alternatively, run squarepeg under Python 3.11/3.12. See [Configuration](Configuration#top-level-schema). |
| Unknown `--context NAME` | Names the context that wasn't found in your kubeconfig. This does **not** fall back to in-cluster config — an explicit `--context` failure is always surfaced directly. |
| Image pull failure (`ImagePullBackOff`, `ErrImagePull`, `InvalidImageName`, ...) | **Fails fast** — doesn't wait out the full `--timeout`. Names the specific reason and message from the container's waiting state. |
| Container never starts within `--timeout` | Any `Warning` events (scheduling failures, unbound volumes, missing runtime class, exceeded quota in `--mode job`, ...) are printed as they occur during the wait, with a note that squarepeg keeps waiting until the timeout — Ctrl+C to give up early. On timeout, prints the remaining events, then cleans up (unless `--keep`). See [Execution Lifecycle → Create and wait for start](Execution-Lifecycle#4-create-and-wait-for-start). |
| Container terminates but its exit code can't be read (evicted, deleted mid-run) | Falls back to `125`, matching `docker run`'s own convention for "the runner failed" rather than fabricating a container exit code. |

### Kubernetes API errors (also exit 125, via `ApiError`)

These same statuses, hints, and exit code also arise from `--dry-run-server` — it makes a real authenticated apiserver call (just one that persists nothing), so a rejection there is identical to a rejection on a real run, minus anything to clean up afterwards.

squarepeg always tries to surface the apiserver's own `Status.message` (from the response body) rather than just the bare HTTP reason phrase — so instead of a bare `Bad Request`, you should see the specific field the apiserver rejected, e.g. `Pod "x" is invalid: spec.nodeSelector: Invalid value: ...`. This is the single most useful thing in the error, since it usually names the exact malformed field.

| HTTP status | Hint squarepeg adds |
|---|---|
| 400 | "the apiserver rejected the manifest as malformed; run with `--dry-run` to inspect it" — commonly a field with the wrong *shape* in `kubernetes`/`job` passthrough config (e.g. `nodeSelector` written as a bare `key=value` string instead of a mapping, or `annotations` written as a list instead of a mapping) |
| 401 | "authentication failed; try `kubectl get pods` to check your credentials" |
| 403 (RBAC) | "permission denied; check with `kubectl auth can-i create pods`" |
| 403 (ResourceQuota) | A **different** hint replaces the RBAC one above when the message contains `failed quota` — see [below](#resourcequota-rejections-403). |
| 404 | "not found; check the namespace exists" |
| 409 | "already exists; omit `--name`, or clean up a `--keep`'d previous run" |
| 422 | "the apiserver rejected the manifest; run with `--dry-run` to inspect it" — the most common symptom of a typo in `kubernetes`/`job` passthrough config, since that section is otherwise unvalidated by squarepeg |

#### ResourceQuota rejections (403)

Some clusters/namespaces enforce a `ResourceQuota` that requires every container to declare CPU/memory requests (and sometimes limits). Because squarepeg doesn't set any resources block unless you ask it to, a plain `squarepeg run alpine ...` on such a cluster fails with something like:

```
squarepeg: failed to create pod 'squarepeg-alpine-163c34': pods "squarepeg-alpine-163c34"
is forbidden: failed quota: quota: must specify requests.cpu for: main; requests.memory for: main
(the target namespace enforces a ResourceQuota requiring cpu/memory requests (and possibly
limits) on every container; set --cpus/--memory (or --request-cpu/--request-memory/--limit-cpu/
--limit-memory), or 'defaults.cpus'/'defaults.memory' in config so you don't have to pass them
on every run)
```

This is an HTTP 403 from the apiserver, but it has **nothing to do with RBAC permissions** — squarepeg detects the `failed quota` wording in the rejection message and swaps in this quota-specific hint instead of the generic "check with `kubectl auth can-i`" one, since that would send you down the wrong troubleshooting path entirely.

Fix by either passing `--cpus`/`--memory` (or the more explicit `--request-cpu`/`--request-memory`/`--limit-cpu`/`--limit-memory`) on each run, or — the more usual fix for a cluster you use repeatedly — setting `defaults.cpus`/`defaults.memory` in your config so every run gets sane defaults without needing the flags each time. See [Configuration → The `defaults` section](Configuration#the-defaults-section).

## Interrupt (exit code 130)

Ctrl+C (or SIGTERM) during a run. See [Execution Lifecycle → Interrupt handling](Execution-Lifecycle#interrupt-handling-ctrl-c) for the two-stage behaviour — the first press cleans up and exits `130`; a second press abandons the resource running instead.

## Unexpected resource deletion

Every run's cleanup step also sweeps *your own* other orphaned squarepeg resources in the namespace (see [Execution Lifecycle → The orphan sweep](Execution-Lifecycle#the-orphan-sweep)). This can surprise you in a few specific ways:

**"An old pod I expected to still be there is gone."** Two recognisably different scenarios:

- *A pod that had finished* — it was `Succeeded`/`Failed` for longer than `orphan_sweep_min_age` (default 300s).
- *A pod that was stuck and never started* — typically one showing `ImagePullBackOff`/`ErrImagePull`/`InvalidImageName` in `kubectl get pods`, left behind by a squarepeg process that was killed before it could clean up after its own typo'd image reference. This is the scenario most likely to catch you off guard, since such a pod can sit in `Pending` for days and start to feel permanent — and you may well have been about to `kubectl describe` it to find out what was wrong with the image reference.

If you want to keep a pod like this around for inspection, pass `--keep` on the run (or set `orphan_sweep: false`) — `kubectl describe pod`, or the events squarepeg already printed to `stderr` on fail-fast, give the same diagnosis without needing the pod to survive. To see exactly what's currently sweepable in a namespace — including *why* each resource qualifies and how long it's been eligible — run `squarepeg clean --dry-run`. (The equivalent raw query, if you want it, is `kubectl get pods,jobs -l app.kubernetes.io/managed-by=squarepeg,squarepeg.io/created-by=<you>`, but it won't show you which of those are actually eligible.)

**"My `--keep`'d pod disappeared."** A pod kept by a version of squarepeg *older than the orphan sweep feature* carries no `squarepeg.io/keep` label, so it's indistinguishable from a genuine orphan — the first post-upgrade run may sweep it. There's no way to recover that distinction after the fact. If you have something in this state right now: label it manually (`kubectl label pod NAME squarepeg.io/keep=true`), or set `orphan_sweep: false` before your first run on the upgraded version. Note the sweep only ever touches resources matching *your own* `created-by`, so a teammate's `--keep`'d pod was never at risk. `squarepeg clean --dry-run` is the safe way to check whether a specific resource is currently at risk before running anything that sweeps.

**`orphan sweep skipped: ... 403 ...` printed on every run.** The namespace's Role likely lacks `list` on pods/jobs (a broader grant than the `create`/`delete`/`get` squarepeg otherwise needs). Harmless — this run's own outcome is never affected — but if it bothers you, either set `orphan_sweep: false` in config, or ask whoever manages the namespace's RBAC for the `list` verb. The line is tagged with the run id of the invocation that attempted the sweep, so in parallel output you can tell which one hit it — the swept resources themselves always belong to earlier runs. The same missing `list` verb makes `squarepeg clean` fail outright with exit `125` rather than being silently swallowed — a useful way to *diagnose* the RBAC gap if you're not sure whether it's actually missing.

## General debugging tips

| Symptom | Try |
|---|---|
| "Why is my namespace/resource-size/whatever what it is?" | `squarepeg config` — prints every config file that was loaded, in merge order, plus the fully resolved (post-interpolation) result. (`squarepeg config show` is the same thing — `show` is an optional alias.) |
| "Is my config producing the manifest I expect?" | `squarepeg run --dry-run ...` — renders the exact manifest without touching the cluster at all. |
| "Will the cluster actually accept it?" | `squarepeg run --dry-run-server ...` — the same manifest, but validated by the real apiserver (RBAC, ResourceQuota, admission webhooks) and discarded without being persisted. The natural next step once `--dry-run` shows the manifest looks right on the client side — see [Execution Lifecycle → Dry run](Execution-Lifecycle#dry-run). |
| A run seems to hang with no output | Check `stderr` — squarepeg's own progress/event messages go there, separately from container stdout. If the pod is blocked from starting, the Kubernetes warning explaining why is printed there within a few seconds of it occurring; if genuinely stuck past `--timeout`, it will time out. |
| Several parallel runs' output is interleaved and unattributable | Each line's prefix carries that invocation's run id — `[squarepeg:1a2b3c4d] `. `grep 'squarepeg:1a2b3c4d'` pulls one run out of a merged log, and the same value works as `kubectl get pods -l squarepeg.io/run-id=1a2b3c4d`. See [CLI Reference → The run-id tag](CLI-Reference#the-run-id-tag). |
| "What would the orphan sweep delete right now?" | `squarepeg clean --dry-run` — lists every eligible resource with its category and age, and deletes nothing. See [CLI Reference → `squarepeg clean`](CLI-Reference#squarepeg-clean). |
| A container that reads stdin hangs after `-t` | This is the documented `tty` implying `stdin` hazard — see [Docker Compatibility → Interactive mode](Docker-Compatibility#behavioural-divergences). Real stdin forwarding isn't implemented; avoid `-t` for containers that block on input. |
| "Why is this volume mounted — I never passed `-v`?" | A config layer declared it as an auto-mount (`volumes.NAME.mount_path`) — see [Configuration → Volumes](Configuration#volumes). `squarepeg config` will show you exactly which `volumes.NAME` entries have a `mount_path` set, and which config file set it. |
| GPU pod rejected with `RuntimeClass "nvidia" not found` | Your cluster doesn't use a RuntimeClass for the GPU runtime, or names it differently. Check `kubectl get runtimeclass`, then set `defaults.gpu_runtime_class` to the right name, or to `null` to stop squarepeg setting one. See [Configuration → GPUs](Configuration#gpus). |
| Spinner/colour output looks garbled | Only happens if you've merged `stderr` into `stdout` (`2>&1`) while a spinner is animating — pass `--no-color` for clean plain output in that case. See [CLI Reference → Colour and progress output](CLI-Reference#colour-and-progress-output). |
