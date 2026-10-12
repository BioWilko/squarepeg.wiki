# CLI Reference

```
squarepeg run [OPTIONS] IMAGE [COMMAND...]
squarepeg clean [OPTIONS]
squarepeg config [OPTIONS]
squarepeg --version
```

Once `IMAGE` is reached, everything after it — including tokens that look like flags — is passed straight through to the container as `COMMAND`, exactly like `docker run`:

```bash
squarepeg run alpine ls --color -la     # --color and -la go to `ls`, not to squarepeg
```

## `squarepeg run` — all flags

### Container basics

| Flag | Description |
|---|---|
| `-e`, `--env KEY=VALUE` | Set an environment variable in the container. Repeatable. A bare `-e KEY` (no `=`) inherits the value from *your local shell's* environment, docker-style — errors if that variable isn't set locally. |
| `-v`, `--volume SPEC` | Mount a volume. Repeatable. See the [volume forms table](#volume-forms) below. |
| `--name NAME` | Pod/Job name. Must be a valid lowercase RFC1123 label (alphanumeric + `-`, ≤63 chars). If omitted, squarepeg generates one from the image name plus a random suffix (e.g. `squarepeg-alpine-a1b2c3`). |
| `-w`, `--workdir PATH` | Container working directory. |
| `--entrypoint CMD` | Override the image's `ENTRYPOINT` (maps to Kubernetes `command`). See [why this exists](Docker-Compatibility#entrypoint-vs-cmd). |
| `-i`, `--interactive` | Accepted, but stdin is **never actually forwarded** — the log endpoint squarepeg reads from is read-only. See [Docker Compatibility](Docker-Compatibility#behavioural-divergences). |
| `-t`, `--tty` | Sets `tty: true` on the container (better line-buffering/colour in streamed output). If passed without `-i`, squarepeg auto-enables `stdin` too and warns — some clusters reject `tty` without `stdin`, and a process that then blocks reading stdin will hang. |
| `--rm` | Accepted as a no-op — cleanup is already the default. Errors if combined with `--keep`. |
| `--pull always\|missing\|never` | Sets `imagePullPolicy` to `Always` / `IfNotPresent` / `Never` respectively. |
| `--container-name NAME` | Name of the container inside the Pod. Default `main`. |

### Resources

| Flag | Units | Description |
|---|---|---|
| `--cpus VALUE` | docker-style (e.g. `0.5`, `2`) | Sets **both** CPU request and limit, converted to millicores (`0.5` → `500m`). |
| `-m`, `--memory VALUE` | docker-style (e.g. `512m`, `1g`) | Sets **both** memory request and limit, converted to the equivalent binary k8s quantity (`512m` → `512Mi` — see [why this matters](Docker-Compatibility#memory-units)). |
| `--request-cpu VALUE` | k8s-native (e.g. `500m`) | CPU request only, passed through verbatim. |
| `--limit-cpu VALUE` | k8s-native | CPU limit only, passed through verbatim. |
| `--request-memory VALUE` | k8s-native (e.g. `512Mi`) | Memory request only, passed through verbatim. |
| `--limit-memory VALUE` | k8s-native | Memory limit only, passed through verbatim. |
| `--gpus N` | whole GPUs (`2`, or docker's `count=2`) | Sets **both** the GPU request and limit (`nvidia.com/gpu` by default), and sets `runtimeClassName: nvidia` on the Pod. docker's `all` and `device=...` forms are rejected — Kubernetes needs an explicit count and picks the devices itself. |

Explicit `--request-*`/`--limit-*` flags override the `--cpus`/`--memory` shorthand for the side they name — e.g. `--memory 1g --limit-memory 2g` gives a 1Gi request and a 2Gi limit.

There are no `--request-gpu`/`--limit-gpu` flags: Kubernetes doesn't allow GPUs (or any other extended resource) to be overcommitted, so the request must always equal the limit and `--gpus` already sets both. The resource name and runtime class are configurable for clusters that need something other than the NVIDIA defaults — see [Configuration → GPUs](Configuration#gpus).

### Where and how it runs

| Flag | Description |
|---|---|
| `--mode pod\|job` | Create a Pod (default) or a Job. See [Execution Lifecycle](Execution-Lifecycle#pod-vs-job) for the difference. |
| `-n`, `--namespace NAME` | Target namespace. Falls back to config, then the kubeconfig context's namespace (or the in-cluster service account's namespace — see [Execution Lifecycle → Connect to the cluster](Execution-Lifecycle#3-connect-to-the-cluster)), then `default`. |
| `--context NAME` | kubeconfig context to use, instead of the current one. If this fails to load, squarepeg does **not** fall back to in-cluster config — see [Execution Lifecycle → Connect to the cluster](Execution-Lifecycle#3-connect-to-the-cluster). |
| `--timeout SECONDS` | How long to wait for the container to *start* (image pull, scheduling, container creation) before giving up. Default 300. Once the container is running, log streaming and the wait for completion are unbounded — this timeout only bounds startup. Warnings that explain a slow start are printed as they occur, and Ctrl+C ends the wait early. |

### Lifecycle

| Flag | Description |
|---|---|
| `--keep` | Don't delete the Pod/Job after it finishes, **and** label it so future runs' [orphan sweeps](Execution-Lifecycle#7-clean-up) skip it too — `--keep` means "keep indefinitely", not "keep until my next run". Prints the `kubectl describe`/`kubectl logs` commands to inspect it. Covers a pod that never started, too (e.g. debugging a bad image reference). |
| `--dry-run` | Print the fully-resolved manifest as YAML and exit, without creating anything or requiring a reachable cluster at all. |
| `--dry-run-server` | Submits the manifest to the apiserver as a **server-side dry run** (`dryRun=All`): fully validated, defaulted, and run through admission/mutating webhooks, then discarded without ever being persisted. Prints **the apiserver's own response object** as YAML — so you see server-applied defaults and webhook mutations, not just what squarepeg rendered. Unlike `--dry-run`, this **requires a working cluster connection** (kubeconfig or in-cluster) and honours `--context`/`-n`. Exits `0` on acceptance; on rejection it fails exactly like a real create would — exit `125` with the same [API error hints](Troubleshooting#kubernetes-api-errors-also-exit-125-via-apierror). Mutually exclusive with `--dry-run`. |
| `--quiet` | Suppress squarepeg's own status/progress messages (still prints container output). |
| `--no-color` | Disable colour and progress animation in squarepeg's own `stderr` output. See [Colour and progress output](#colour-and-progress-output) below. |

There is intentionally **no flag** to disable the orphan sweep — it's controlled by the `orphan_sweep`/`orphan_sweep_min_age` config keys instead (see [Configuration](Configuration)), since the reasons to disable it are cluster/policy-level, not per-invocation. For on-demand cleanup outside a run, use [`squarepeg clean`](#squarepeg-clean).

### Config

| Flag | Description |
|---|---|
| `--config PATH` | Load an additional config file layer. Repeatable; later `--config` flags win over earlier ones. See [Configuration](Configuration). |
| `--no-default-config` | Skip `~/.config/squarepeg/config.yaml` even if it exists — useful for a hermetic, reproducible resolution (e.g. in CI or when debugging). |
| `--profile NAME` | Select a named profile from the merged config, deep-merged over everything else. |

## `squarepeg config`

```
squarepeg config [--config PATH]... [--no-default-config] [--profile NAME]
```

Prints:
- to **stderr**: every config file that was loaded, in the order it was merged (or `no config files loaded` if none were found).
- to **stdout**: the fully merged, resolved config as YAML — including [`${VAR}` interpolation](Environment-Variable-Interpolation) already applied.

Use this to debug "why is my namespace/resource/whatever what it is" once you have more than one config layer in play.

`squarepeg config show` is a supported alias for the exact same thing — `show` is optional, and both forms keep working indefinitely.

## `squarepeg clean`

```
squarepeg clean [--dry-run] [--min-age SECONDS] [-n NAMESPACE] [--context NAME] [--quiet] [--no-color] [--config PATH]... [--no-default-config] [--profile NAME]
```

Deletes this user's own orphaned Pods/Jobs on demand — the same two categories the [automatic per-run sweep](Execution-Lifecycle#the-orphan-sweep) uses (finished-but-undeleted, and stuck-before-starting on a fail-fast image/container error), without starting a new Pod/Job to do it. Scoped to your own resources only, and `--keep`'d resources are always exempt — there is no flag to override either. **Runs regardless of the `orphan_sweep` config key**, which only governs the automatic sweep that rides along with `run`.

**There is no confirmation prompt.** Every candidate is, by construction, either already finished or stuck and unable to ever start, so nothing running is ever at risk — the same guarantee the automatic sweep already relies on every time `squarepeg run` finishes. Use `--dry-run` to preview what would be deleted before running for real. If you need to protect a specific resource that would otherwise qualify, `--keep` it *before* it becomes an orphan, or add the label after the fact: `kubectl label pod NAME squarepeg.io/keep=true`.

| Flag | Description |
|---|---|
| `--dry-run` | List candidates on `stdout`, one per line (`kind/name`, category, and a human-readable age/reason), and delete nothing. Never colourised, so it pipes cleanly — e.g. `squarepeg clean --dry-run \| awk '{print $1}' \| xargs kubectl delete`. |
| `--min-age SECONDS` | How long a resource must have been eligible (finished, or stuck) before `clean` will touch it. Default: the resolved `orphan_sweep_min_age` config value, else `300`. `0` is allowed, but see the caveat below. |
| `-n`, `--namespace NAME` | Target namespace. Same resolution as `run`'s `-n`. |
| `--context NAME` | kubeconfig context to use. Same semantics as `run`'s `--context`. |
| `--quiet` | Suppress status output (`--dry-run`'s `stdout` listing is unaffected — it's data, not chatter). |
| `--no-color` | Disable colour/animation, same as `run`. |
| `--config` / `--no-default-config` / `--profile` | Same as `run` — needed since `--namespace`/`--quiet`/`--min-age` can all come from config. |

**About `--min-age 0`:** the category gate (finished, or stuck on a fail-fast reason) is what makes deletion safe with respect to work in progress — age alone doesn't guard against that. What the age threshold *does* guard against is a narrower race: another shell of yours whose pod just reached `Succeeded` but hasn't yet read its exit code (`extract_exit_code` runs a moment after the pod goes terminal). Deleting it out from under that in-flight read would make that other run silently report `125` instead of the container's real exit code. The default threshold exists to make that window practically impossible to hit; `--min-age 0` removes that margin entirely, so use it only when you're sure no other invocation of yours is mid-cleanup.

Examples:

```bash
$ squarepeg clean --dry-run
pod/squarepeg-alpine-a1b2c3   terminal  finished 10m12s ago
pod/squarepeg-badimage-9f0e   stuck     ImagePullBackOff for 3h14m
job/squarepeg-bwa-77aa11      terminal  finished 2d4h ago

$ squarepeg clean --min-age 0 -n my-ns
```

## Colour and progress output

squarepeg's own status/progress output (banners, stage-transition lines, spinners, warnings — everything going through `[squarepeg:<run-id>] ...`) is coloured and, on a real terminal, animated with a spinner for stages that can take a noticeable while (image pull, waiting for a container to start, waiting for it to finish, deleting, sweeping orphans). All of it is written to **stderr only** — it never touches `stdout`, so a redirected `squarepeg run ... > out.txt` captures exactly the container's own output, and `--dry-run`/`--dry-run-server`'s YAML is never colourised or decorated regardless of any of the settings below.

### The run-id tag

Every status line from a real run is prefixed `[squarepeg:1a2b3c4d] `, where `1a2b3c4d` is that invocation's run id — a fresh 8-hex-character value generated per `squarepeg run`. The prefix is a fixed width, so when several invocations are running in parallel (background shell jobs, GNU `parallel`, a CI matrix) and their `stderr` interleaves in one terminal or one aggregated log, every line is attributable to the invocation that produced it, and `grep 'squarepeg:1a2b3c4d'` isolates one run's output.

The tag is the *same value* as the `squarepeg.io/run-id` label on the Pod/Job that run created, so it doubles as a selector:

```
kubectl get pods -l squarepeg.io/run-id=1a2b3c4d
```

`squarepeg config` has no run associated with it and prints the plain `[squarepeg] ` prefix. `--dry-run-server` is tagged (it contacts the cluster, and the manifest it validates carries that run id); `--dry-run` prints only the manifest to `stdout` and no status lines at all. `squarepeg clean` also generates and shows its own tag, for the same parallel-invocation reason — but since `clean` creates nothing, that tag corresponds to no `squarepeg.io/run-id` label; it's a display-only correlation id for that invocation of `clean` itself. See [Execution Lifecycle → Labels](Execution-Lifecycle#labels).

| Mechanism | Effect |
|---|---|
| Not a terminal (piped/redirected `stderr`) | Colour and animation are both off automatically; status lines print once, plainly, including any "this can take a while" hint upfront. |
| Real terminal | The spinner line redraws in place about four times a second, and is truncated with `…` to fit the terminal width so it never wraps. If a stage runs long (e.g. waiting for a pod to schedule or pull a large image), a "this can take a while" hint is printed **once**, on its own line above the spinner. |
| `--quiet` | Suppresses all of squarepeg's own output, colour and animation included. |
| `--no-color` | Forces colour and animation off, even on a real terminal. |
| `$NO_COLOR` (any non-empty value) | Same as `--no-color`, the [community convention](https://no-color.org/). |
| `$FORCE_COLOR` (any non-empty value) | Forces colour on even when `stderr` isn't a terminal (animation still requires a real terminal). |

If you redirect `stderr` into the same stream as `stdout` (`2>&1`), pass `--no-color` — a spinner's `\r` redraws can otherwise land oddly next to partial container output on the merged stream.

## Volume forms

| Form | Example | Result |
|---|---|---|
| Anonymous | `-v /data` | `emptyDir` volume mounted at `/data`. Scratch space only — gone when the Pod/Job is deleted. |
| Named, config-defined | `-v refdata:/ref` | Looks up `volumes.refdata` in your resolved config (a PVC, `emptyDir` with a size limit, etc.) and mounts it at `/ref`. |
| Named, undeclared | `-v scratch:/tmp/x` | Falls back to `emptyDir` if `scratch` isn't declared in config — matches docker's "just works" ergonomics for named volumes, but **doesn't persist** between runs the way a real docker named volume would. |
| Host bind mount | `-v /host/path:/container/path` | **Rejected by default** — there's no "host" to bind to on a remote cluster. Errors with a suggestion to use a config-defined PVC-backed volume, or set `allow_host_path_mounts: true` in config if you're genuinely targeting a local cluster (e.g. kind/minikube). |
| Read-only/read-write suffix | `-v refdata:/ref:ro` | Any of the above, plus `:ro` or `:rw` to set `readOnly` on the mount. |

**Not every mounted volume comes from `-v` at all.** A config's `volumes.NAME` entry can declare `mount_path`, which mounts it automatically on *every* run with no `-v` flag needed — see [Configuration → Volumes](Configuration#volumes). If a user's `-v` references a volume that's already auto-mounted this way, both mounts coexist in the container at their respective paths.

## Exit codes

| Code | Meaning |
|---|---|
| container's own exit code | The container ran and exited; squarepeg reports that code verbatim (including e.g. `137` for an OOM kill — squarepeg also prints the `OOMKilled` reason to `stderr` since a bare 137 is opaque). |
| `2` | Usage error: bad flag value, unsupported flag, malformed config. |
| `125` | squarepeg itself failed to run the container to completion (couldn't create the resource, image pull failure, startup timeout, couldn't determine the exit code, etc.) — matches `docker run`'s own convention for "the runner failed", as distinct from the container's own exit code. Also used by `squarepeg clean` if it failed to list resources, or found some orphans but failed to delete one or more of them. |
| `130` | Interrupted (Ctrl+C / SIGTERM) — `128 + SIGINT`, standard shell convention. |

See [Troubleshooting](Troubleshooting) for the full table of specific failure conditions and what squarepeg tells you about each one.
