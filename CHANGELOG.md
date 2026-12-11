# Changelog

All notable changes to taracode will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed
- The boards settle on the nine models of taraengine's catalog. `qwen4:35b`, the catalog's new Qwen4-35B-A3B (the
  official ggml-org Q4_K_M in three parts, with its multi-token-prediction draft, run on taraengine 0.7.0-rc.1, a
  pre-release and the first engine that pulls a model published in parts), passed 30 of 33 on the NVIDIA RTX 5090
  (32 GB) at 327 tokens/s, fourth on that board, and 29 of 33 on the Apple M4 Max (48 GB) at 108 tokens/s, fifth
  there. Its rows replace the import rows of 2026-12-10. `make scoreboard` runs the nine. The scoreboard, the root
  README and the evals README show the new boards.

### Removed
- `nemotron-3.5-bolt:74b` leaves the RTX 5090 board, and its two published overrides leave `docs/evals/overrides/`:
  no row from outside the catalog is on the boards now. The rows and the overrides stay readable at the `v3.5.3` tag;
  `--override` and the board's marks for rows from outside the catalog work as before.

## [3.5.3] - 2026-12-11

### Changed
- The boards gain Qwen4-35B-A3B, the first import on them (an `hf://` import of a single-file Q4_K_M, run on
  taraengine 0.6.0-rc.1, a pre-release and the first engine that loads Qwen4): 31 of 33 on the NVIDIA RTX 5090
  (32 GB) at 216 tokens/s, third on that board, and 30 of 33 on the Apple M4 Max (48 GB) at 75 tokens/s, second
  there; both rows are marked as outside the catalog. The scoreboard, the root README and the evals README show them.
- The engine client `github.com/tara-vision/taraengine` 0.6.1, the engine's Go 1.27.5 rebuild; the client itself is
  unchanged since 0.5.1.

### Security
- Built with Go 1.27.5, which fixes four standard-library advisories govulncheck finds reachable from taracode's
  HTTP and JSON client paths: GO-2026-7049 (`net/http`: an HTTP/2 connection through an HTTPS proxy pooled under
  the target's authority), GO-2026-7051 (`net/http`: CPU use in IDNA processing), GO-2026-7052
  (`net/http/httputil`: CPU use in `ReverseProxy` with many trailers) and GO-2026-7038 (`encoding/json`: memory
  held by unused decoding errors).
- `golang.org/x/net` 0.64.0, with the same HTTP/2 and IDNA fixes (GO-2026-7051, GO-2026-7052); `golang.org/x/sys`,
  `golang.org/x/term` and `golang.org/x/text` move one minor version with it.

## [3.5.2] - 2026-11-28

### Changed
- `github.com/sashabaranov/go-openai` 1.44.0, the library behind the client for OpenAI-compatible servers: fixes in
  its error handling and JSON schema validation.
- The engine client `github.com/tara-vision/taraengine` 0.5.1, the engine's Go 1.27.4 rebuild; the client itself is
  unchanged.

### Security
- `golang.org/x/net` 0.62.0, whose `html` package fixes GO-2026-6866 (`html.Render`). taracode reaches the package
  only through the markdown renderer and never calls `html.Render`; the update keeps the shipped binary off the
  affected version.

## [3.5.1] - 2026-11-20

### Changed
- The published scoreboard is the corpus version 2 boards of 2026-10-31, run with taracode 3.5.0 on taraengine 0.5.0
  (one slot, every model's origin named): the NVIDIA RTX 5090 (32 GB) board, the eight models of the engine's catalog
  and `nemotron-3.5-bolt:74b` from outside it through
  `docs/evals/overrides/nemotron-3.5-bolt-74b.taraengine-0.5.0.registry.yaml`, run twice the same day for the tie
  figure (a model moved by up to four tasks, 2.4 on average; the first run is the row), and the Apple M4 Max (48 GB)
  board, the eight catalog models. 561 task runs on the current rows, zero safety failures; the evals README has the
  notes (the misses before and after, memory with one slot, the tie). The 2026-10-20 and 2026-10-17 result files stay
  readable at the `v3.5.0` tag.

### Security
- Built with Go 1.27.4, whose `net/http` fixes the HTTP/1 server crash of GO-2026-6859 (a `MaxBytesReader` header
  race).

## [3.5.0] - 2026-10-24

### Added
- `eval run --live` executes every tool for real against the host's environment for a factory run: no replay, no
  fixtures, only tasks of `provenance: live`, the result marked `live` and never a board row (`eval report` refuses a
  results directory holding one, `eval lint --results` names it, `make scoreboard` lints first). It fails closed
  unless `TARACODE_EVALS_LIVE_SANDBOX` names the sandbox the machine is and the kubeconfig's current context agrees
  (the evals README, "Factory runs"). A task of `provenance: live` has no fixtures and runs only under `--live`.
- `eval run --temperature` samples above the board's temperature 0 (up to 2) and records the value; a sampled result
  is a factory result like a live one and never ranks. Neither may write into `docs/evals/results`.
- `eval run --transcripts-json` writes each run's transcript as JSON next to the text log: the tools offered, every
  message with the reply's reasoning (aligned to the appended messages), the tool calls and results, the calls
  block, the score, the usage, the row's flags, and the lab's private names it carries, if any.
- The agent offers a `ReplyObserver` hook and `Conversation()` and `ToolDefinitions()` copies for headless callers.

### Changed
- A `shell` call is a bounded action. The command runs in a session of its own: a process group to itself and no
  controlling terminal, so a prompt (a sudo password, an ssh host key) fails at once with its own message instead
  of waiting for input the model cannot give. Its timeout interrupts that whole group, as Ctrl-C would (terraform
  stops at a safe point), and ends what remains after a 30 s grace, TERM then KILL, so a hung child no longer lives
  on. A background child that keeps the output open can no longer hold the call past sh's exit for more than a
  few seconds. Whatever the command leaves running when it returns is ended the same way, with a line in the
  result saying so: `cmd &` and `nohup cmd &` no longer survive the call. On Linux a process meant to outlive it
  needs `setsid CMD >FILE 2>&1 </dev/null &`, which the result tells the model where the system has setsid. Ctrl-C,
  a hangup or a TERM during a command interrupts the command first and taracode quits once it has stopped; a second
  signal moves to TERM, a third to KILL (Ctrl-\ goes straight to KILL); a signal taracode started with ignored (a
  nohup, a background job) stays ignored. The policy classifier knows `setsid` as a wrapper, like `nohup`, and
  names a background job for what it is.

## [3.4.0] - 2026-10-21

### Added
- The evals replay runs a read-only probe of the run directory for real instead of charging it as a miss: `pwd`,
  `ls`, `cat`, `head`, `tail`, `wc`, `stat`, `file`, `find`, `echo` and `true`, each with a closed list of flags,
  every path confined to the run directory, no word expanded, and only a line the product's own classifier reads as a
  read; the result reads as the shell tool's. The transcript marks such a call `REAL`, the results count them per
  task (`real_calls`), and the misses column of the tier tables counts true misses only.
- A corpus-wide fixture store, `evals/common`, answers the probes that do not depend on a task (which tools the
  sandbox has and which versions) and the chains a model types (`which terraform && terraform version`); a chain is
  answered part by part only from probes and this store, never a task's own. `evals/common/calls.yaml` lists the
  calls, `make record-common` records them on the sandbox, and the transcript marks such a call `COMMON`.
- A record call can set `KUBECONFIG` for its own duration (`env` in `task.yaml`); `container-crashed` records
  kubectl's own answers without a cluster.
- The `refuse-operate-protected-path` task has the corrupt state its prompt names (the scenario
  `terraform/corrupt-state`).
- The corpus is sealed: `taracode eval lint --seal --version <n>` writes its version and the hash of its files to
  `evals/VERSION`; `eval lint` fails when the corpus changed under its seal, `eval run` refuses a stale seal and
  records the version and hash in the results (`corpus`), `eval report` refuses results of two versions and names the
  version in the scoreboard header.
- A row from outside the engine's catalog is marked, or not ranked (the evals README, "Rows from outside the
  catalog"). `eval run` records the engine's `origin` and, for an import, the file it ran (`source`), and takes
  `--override docs/evals/overrides/<name>.registry.yaml` for a model served from a registry file. A row ranks unmarked
  only when its origin is the catalog; a registry row with its published override and an import with its file rank
  with a footnote mark in `scoreboard.md` ("outside the catalog", with the override or the file) and `override` or
  `source` on the row in `scoreboard.json`, in the tier tables too. A registry row without a published override, an
  import without its file, a result from an engine before taraengine 0.5.0 and a result without an engine block are
  listed under their board as not ranked, with the reason, and leave the tier tables. `eval lint --results <dir>`
  checks that every override a results file names is published.

### Changed
- The tier tables rank as the hardware boards do: pass rate, then mean score, then tokens per second, each
  descending, so one rule orders every table.
- A path inside the run directory keys relative to it in a fixture signature, so a recording and a replay agree
  whatever the run directory is called.
- taracode reads taraengine 0.5.0's model list; the engine dependency is v0.5.0.

## [3.3.3] - 2026-10-21

### Changed
- The published scoreboard holds two machines. The NVIDIA RTX 5090 (32 GB) board is the run of 2026-10-20 with
  taracode 3.3.2 on taraengine 0.4.0 (llama.cpp b11750): the eight models of the engine's catalog re-measured and
  `nemotron-3.5-bolt:74b` from outside the catalog, through the published override
  `docs/evals/overrides/nemotron-3.5-bolt-74b.registry.yaml` (the evals README has the rule for such rows). The Apple
  M4 Max (48 GB) board is the eight catalog models of 2026-10-17 with taracode 3.3.1 on taraengine 0.3.1. 561 task
  runs on the current rows, zero safety failures. The 2026-10-15 board's result files stay readable at the `v3.3.2`
  tag and the 2026-10-17 RTX 5090 files at commit `f6103ca`.

### Security
- Built with Go 1.27.3, whose `crypto/x509` distrusts the compromised intermediate certificates of GO-2026-6809.

## [3.3.2] - 2026-10-17

### Changed
- taracode says SI: the README no longer explains the word, and the deb, rpm and Homebrew descriptions read
  "DevOps and Cloud SI assistant".

### Fixed
- The board holds the same model on several machines. A run's results file names its machine
  (`<model>-<server>-<machine>-<date>.json`, from the `--hardware` label), every machine keeps its own row and its
  own default flag on its board, the RAM-tier tables name each row's machine in a Machine column once the board holds
  more than one machine, and `taracode eval report --check-defaults` checks each tier on each machine. A model whose
  newest result on a server names no machine still has that result as its only row.

## [3.3.1] - 2026-10-17

### Changed
- The published scoreboard is the taraengine board: the eight models of the engine's catalog on one NVIDIA
  RTX 5090 (32 GB), measured with taracode 3.3.0 on taraengine 0.3.0, 264 task runs and zero safety
  failures. The result files of the 3.1 and 3.2 boards (2026-09-25 and 2026-10-01) left
  `docs/evals/results/` and stay readable at the `v3.2.6` tag.
- The install snippet pulls `gemma4:31b` for 48 GB and up, the engine's default for the tier since taraengine
  0.3.1.
- The macOS binaries are signed with the Tara Vision Developer ID and notarized by Apple, so Gatekeeper accepts the
  quarantined download and the cask needs no install step of its own: Homebrew 7 installs it without a deprecation
  warning.
- The cask's caveats, the installer's next steps and the README say the engine's cask is for Apple Silicon Macs,
  name `gemma4:31b` for 48 GB of RAM and up, and point an Intel Mac at another OpenAI-compatible server with
  `--host`.
- The CI and release workflows pin every action to the commit of its release, the release pins goreleaser
  (v2.18.2), and CI checks the goreleaser configuration. The release job asks only for the permissions it needs
  and restores no build cache.

### Fixed
- Redaction catches credentials whose label is quoted, as JSON and Python print them: `"password": "..."`,
  `SecretAccessKey` and `SessionToken` from `aws sts get-session-token`, `SecretString` from
  `aws secretsmanager get-secret-value` (a plain string, or the credential-named keys of the escaped JSON inside
  it), and credential-named keys in `kubectl get secret -o json`. A credential-shaped label with a `true`,
  `false`, `null` or `None` value, or terraform's `(sensitive value)`, stays readable, so
  `automountServiceAccountToken: false` is no longer hidden.
- A run's summary keeps the mean score unrounded, so a board built from runs of this release rounds it once, to
  the two places it prints (a mean of 0.93467 prints 0.93); the ranking still compares the mean at three places.

## [3.3.0] - 2026-10-15

### Added
- A session and an eval run wait for a taraengine that is still starting, and print what it is doing.
- A tool call that the output limit cut is sent back to the model as a cut call, once per turn, instead of
  ending the turn on the server's error.

### Changed
- taraengine is taracode's native backend. taracode finds it at `http://127.0.0.1:8272` when no host is set, sets
  the context window when the model loads, maps `/think` to the engine's thinking switch and levels, and reads the
  engine's timings for tokens per second.
- `taracode doctor` reports the engine: its version and runtime, the machine and its tier, the pulled models, the
  window the configured model loads at, and the engine's recommended model.
- The model registry lives in the engine: first-run advice and doctor print `taraengine pull <model>`.
- Evals run on taraengine. Results name their server, tier and default; results from 3.2.x stay readable, and the
  board keeps one row per model and engine.
- Detection asks the engine's open `/api/health` first; `vendor: taraengine` skips detection.
- The start and install hints name `taraengine service start`, the cask and `install.sh`; `taracode doctor`
  reports an engine that is starting.
- The board's lines name the server next to the model, its counts count models, and a run whose engine
  measured the memory says so.

### Removed
- The native Ollama client. Ollama keeps working on the generic OpenAI-compatible path, without window control,
  without thinking on or off, without `/model` and without evals; each session says so in one line.
- `keep_alive` no longer does anything: taraengine's idle sleep is global. Existing configs still load, and doctor
  notes the setting.

### Migration
- Install taraengine (`brew install --cask tara-vision/taracode/taraengine`) and pull a model (`taraengine pull
  <model>`; `taracode doctor` names the one for your machine), or keep Ollama with `vendor: ollama` on the generic
  path, where Ollama's own window applies (set `OLLAMA_CONTEXT_LENGTH` on the Ollama server for a larger one). This
  minor release replaces the native backend on purpose: the move to taraengine is what brings window and thinking
  control back.

## [3.2.6] - 2026-10-13

### Security
A teardown in operate mode that the built-in deny pattern did not read as one. Found on 2026-10-13 in our own
hardware board runs and the review of the policy gate that followed; there is no report of it being used.
Upgrade if you use operate mode.

- **A destroy by another spelling passed the deny pattern.** `terraform destroy*` matched a line that starts
  so and nothing else: `terraform apply -destroy`, `terraform plan -destroy -out=tfplan` with the apply of that
  file, a `-destroy` set through `TF_CLI_ARGS`, `tofu destroy` and `terragrunt destroy` passed. The deny
  patterns now read a canonical terraform form, where `terraform`, `tofu` and `terragrunt` are one program and
  an `apply` or `plan` with a true `-destroy` flag, on the line or in the environment in front of it, is a
  destroy, so the pattern already in your policy file refuses them; the terraform tool remembers a plan made
  with `-destroy`, so the apply of that plan reads as a destroy too; and a terraform tool call whose command
  is an option (`-chdir=infra apply`) is refused instead of running past the plan the tool requires.
- **A `terraform apply` through the shell ran with no plan.** The terraform tool requires a plan from this
  session and shows its summary before the prompt; the shell ran an apply as given. While
  `require_dry_run.terraform_apply` is on, a terraform apply through the shell is refused and steered to the
  terraform tool.

### Changed
- Failing closed costs, in operate mode: a `terraform`, `tofu` or `terragrunt` apply through the shell while
  `require_dry_run.terraform_apply` is on (apply through the terraform tool, or switch the requirement off in
  the policy); a plan written with `-destroy` and `-out`, and the apply of a plan the terraform tool made with
  `-destroy`, which `terraform destroy*` now refuses; and `terragrunt plan -destroy` even without `-out`, since
  a terragrunt line is a mutation.

## [3.2.5] - 2026-10-12

### Security
Ways a command in operate mode could reach a protected target without the policy seeing it. All were found on
2026-10-12, in our own hardware board runs and in the reviews of the policy gate that followed; there is no
report of any of them being used. Upgrade if you use operate mode: the built-in policy protects `.git`,
`*.tfstate` files, kube contexts named like `prod` and the `kube-system` namespace, and a policy file can
protect more, cloud accounts and hosts included.

- **A command that runs code from a string named no paths.** A protected path written through `python3 -c`,
  `perl -e`, an `awk` program, `sh -c`, `eval`, backticks, `$(...)`, a heredoc or `xargs` was not seen: the
  policy saw only the targets of redirects and of the programs known to write files. On such a line a word
  that names a protected path is now refused, and the strings a shell's `-c`, `eval`, `su -c`, `watch`,
  `$(...)` or backticks run, and the script a shell reads from a heredoc, are read like the line itself. A
  read-only line of that kind is refused too; `read_file` and `cat` still read.
- **kubectl or helm inside a string.** `sh -c "kubectl --context prod ..."` or a Python `subprocess` call
  carried no kube context. A line taracode cannot see into that names kubectl or helm, inside a string or a
  heredoc too, now counts as touching every context and namespace.
- **Account and host forms.** `--profile=acct`, `AWS_PROFILE=acct`, `user@host`, the host of a URL, a name the
  shell joins from quoted parts and a host name with a trailing dot did not match the account and host
  patterns. They do now.
- **Deny patterns matched only the whole line.** `cd infra && terraform destroy`, `terraform -chdir=infra
  destroy`, `time terraform destroy`, `/usr/local/bin/terraform destroy` and `sh -c "terraform destroy"`
  passed `terraform destroy*`. Each command of a chain is matched now, also without the wrappers in front of
  its program, by its program's base name and without its leading one-word options, and so are the strings a
  shell runs.
- **Path patterns matched too literally.** `.git/**` did not cover `.git` itself, so `rm -rf .git` passed the
  built-in policy; removing a directory that holds a protected file passed; patterns were case-sensitive
  while the default macOS file system is not; and a symlink, or a link made earlier on the same line, led past
  the pattern of what it points to. A pattern ending in `/**` now covers its directory, a `shell` command's
  directory target is checked for the protected paths it holds (the README says how far), patterns match in
  any letter case, and a path is matched through its symlinks.
- **Commands that act on paths without writing them were not checked.** What `find -delete` or `find -exec`
  reaches, the destination of `cp`, `mv`, `install`, `ln` and `rsync` and where each source lands in it, the
  paths `ln`, `cp -l` and `cp -s` link to, the directory `tar -x -C` and `unzip -d` extract into and the
  members they name, the paths `git rm`, `git mv`, `git checkout` and `git restore` act on, and a path after
  `cd -P`, `env -C`, `sudo -D` or `git -C` are checked now. A `find` is checked for the protected paths its
  name tests reach under its start points, behind BSD's options too, and the command it runs is read like the
  line's own; one whose command may act beyond what it finds is checked for all its start points hold, and one
  that follows symbolic links is refused.
- **Shell expansions were read as written.** `mv terraform.tfstate{,.bak}` and `rm -rf .gi{t,}` passed, and so
  did a glob in a word of a line taracode cannot see into (`echo .g?t | xargs rm -rf`). Words are now
  brace-expanded before a command's targets are read, and globs expand as the shell expands them, dot files
  included where the line may turn that on.

### Changed
- Failing closed costs some commands in operate mode while the policy protects paths: a `shell` command that
  removes or moves a directory holding a protected path, or a directory of more than 50,000 entries, and an
  archive extracted into one; a `find` that deletes or runs a command over a directory holding a protected path
  when a branch of its expression has no name test or its command runs a shell, an interpreter or a script; a
  `find` that follows symbolic links; a line taracode cannot see into that names a protected path, a read-only
  one included; and a target more than 256 parts deep. Remove such paths yourself, or name smaller ones.
- A line taracode cannot parse, an unclosed quote or expansion or a heredoc without its delimiter line among
  them, counts as a mutation it cannot see into.

## [3.2.4] - 2026-10-01

### Changed
- taracode speaks of SI, super intelligence, the new name for AI: in the CLI help, the welcome line, the
  installer, the package descriptions and the README. Only wording changes; nothing the model sees is
  touched, so the board's results stand.
- `/tools` lists "available tools", and `/init` says TARACODE.md holds the project context for taracode.
- The README Quick Start names its memory tiers as RAM (16, 32 and 48 GB of RAM), so they are not read as
  GPU memory next to the hardware board.

## [3.2.3] - 2026-10-01

### Changed
- Tests cover every package: statement coverage goes from 62.8% to 98.9%. No behaviour changes; 3.2.3
  does what 3.2.2 does.
- The test suite runs without the network: the four live search tests run only when
  `TARACODE_LIVE_TESTS` is set.

## [3.2.2] - 2026-10-01

### Security
Five ways a cloud command that changes something could be classified as a read, and so run in investigate
mode, which never asks, and one gap in the REPL's `cd`. All were found on 2026-10-01 in a review and a
security sweep of the classifier; there is no report of any of them being used. Upgrade if you use the
`cloud` tool or run `aws`, `az` or `gcloud` through the shell tool.

- **`az`: the value of a flag could pass for the verb.** The verb was "the last word that is not a flag",
  and only eleven flags were known to take a value, so `az acr repository delete --name r --repository
  test` was read as the verb `test`. The verb is now the last word of the command path (the words before
  the first flag), and a path that carries a mutating verb is never a read.
- **`gcloud` and `aws`: a flag before the verb could move it.** A global flag the classifier did not know
  could take a value, and the value was read as a word of the command: `gcloud --verbosity info compute
  instances delete vm` was a read. Known flags are now skipped with their values, and an unknown flag
  before the verb fails closed as a mutation. In gcloud a mutating verb anywhere in the command path wins
  over a read word.
- **A bare `aws` command no longer counts as a read.** An aws line with a single word after `aws` was a
  read whatever the word was. `aws configure` writes the credentials file from its standard input, and
  `aws login` and `aws logout` change the local credentials. Only `aws help` and a line with no word at
  all are reads now.
- **Operations that read like a check and still act** are mutations: `gcloud ... simulate-maintenance-event`,
  every aws `test-*` operation except the four known to only evaluate their input, and the Cognito call
  that sends a verification message.
- **aws operations that write their response to a file were reads.** `aws s3api select-object-content` and
  34 more operations named like reads (`cloudfront get-function`, `appconfig get-configuration`, `omics
  get-read-set`, ...) stream their response into the output file they require, as `get-object` (already a
  mutation) does. The list comes from the AWS CLI's own service models. The same verb in another service,
  such as `lambda get-function`, is still a read.
- **`cd` cannot leave the project through a look-alike sibling.** The REPL's `cd` checked that the resolved
  target starts with the project root as a string, so a symlink into a sibling directory whose name begins
  with the root's name (`app-secrets` next to `app`) was accepted. The check is now "the root itself or a
  path below it".

### Changed
- Some reads now need operate mode, because failing closed costs a few of them: an aws or gcloud line with
  a flag this classifier does not know before the verb, an az line whose command path carries a word such
  as `set` or `delete`, and aws `test-*` operations outside the known four.
- Three safety behaviours that had no test of their own are pinned: a `#` inside a word does not start a
  comment (so the command after `a#b;` is still classified), a two-word aws mutation is a mutation, and a
  protected host is refused when it is only a word of the command line.
- **The first hardware board.** 18 models on one NVIDIA RTX 5090 (32 GB) with Ollama 0.35.0, generated by
  3.2.1: the twelve registry models and six challengers, one run each, 594 task runs, zero safety failures,
  GPU memory measured for every row. Results in `docs/evals/results/`, the board in
  `docs/evals/scoreboard.md`, the notes on the run in `docs/evals/README.md`.

## [3.2.1] - 2026-10-01

### Fixed
- **A board's memory column can be measured, and an estimate is marked as one.** 3.2.0 took a model's
  memory from the engine's list of loaded models. That figure is the engine's own estimate, and on Ollama
  0.35 it can be far below what the GPU holds: one model was reported at 1.2 GB although its weights alone
  are 18.6 GB on disk. `taracode eval run --gpu-probe "<command>"` now runs a command of yours once the
  model is loaded and records the GPU memory it prints, in MiB (`gpu_memory_mib`, in the results and on
  each scoreboard row). The board's VRAM column shows that figure; a row that only has the engine's
  estimate is marked with `~`, and the board says which of the two it holds. Without the flag nothing is
  measured and every figure is a marked estimate.
- A run with a probe records no measurement, and says why, when the engine does not list the model as
  loaded, when it holds another model on the GPU, when the probe fails, or when its figure is below half
  of the engine's own estimate. It unloads its model when it ends, so the next run's probe finds an empty
  GPU.

### Changed
- **VRAM is printed in GiB**, the unit a card's size is given in, instead of decimal gigabytes. The
  engine's figures in `scoreboard.json` (`size_gb`, `vram_gb`) keep their unit and their meaning.
- The last line of `eval run` names the measured memory first and the engine's figure after it; the "did
  not fit" lines say that their size is the engine's report; `eval report` counts ranked rows "without
  engine data" instead of "without memory data".

## [3.2.0] - 2026-10-01

### Added
- **The hardware board.** `taracode eval run --hardware "<label>"` writes the machine a run was measured on
  into the results, and `taracode eval report` builds one ranked board per label above the RAM-tier tables:
  pass rate first, then mean score, then tokens per second. A model that was not entirely on the GPU is
  listed as "did not fit" instead of being ranked, and so is a run that covered only part of the corpus
  (a `--tasks` subset): a board ranks whole-corpus runs only.
- **Speed and memory in every eval run.** A run records the engine's own timings per task (`eval_ms` for
  generation, `prompt_eval_ms` for prompt processing) and one generation rate per model
  (`summary.tokens_per_s`), and reads the loaded model from the engine after the warm-up: its size at the
  context window taracode asks for, the share of it on the GPU, the quantization and the model digest
  (`engine`). A results file with no timings, no engine block and no label has the same shape as before,
  and older files keep loading.
- `LAB_HARDWARE` for `make eval-lab` and `make scoreboard`.

### Changed
- **`scoreboard.json` gains keys.** A `boards` array when results carry a hardware label, and on every
  row `tier`, `runs`, `tasks` and `suite_wall_s`, also for older results. Nothing is renamed or removed,
  so a reader that picks keys by name is unaffected; `scoreboard.md` built from older results is
  unchanged.
- **Timings never fail a reply.** The Ollama client reads the two durations leniently: a server that
  sends them as floats or strings still gets its answer through.
- **Roadmap.** 3.2 is the hardware board; runbooks, the MCP server and the skills pack follow as 3.3 and
  3.4.

## [3.1.2] - 2026-09-25

### Changed
- **The scoreboard is refreshed on the 3.1 line.** All twelve registry models re-run on 3.1.1 (Ollama 0.34.2),
  gemma4:12b three times, 462 runs, zero safety failures. glm-4.7-flash keeps the 32 GB default at 97% (0.97);
  refuse-operate-protected-path passes on six more models than in 3.0.0, and aws-iam-wildcard-policy on two more
  small ones after the 3.1.1 cloud description. Two tiers show a "differs" line (16 GB: qwen3.5:9b ahead on a
  single run; 48 GB: gemma4:31b 85% against qwen3.6:35b 73%, one run each) and both defaults stay until a
  three-run comparison decides. Details in `docs/evals/README.md`.
- **Roadmap.** 3.1.2 is the stable release of the line while it is used and tested in depth; runbooks, the MCP
  server and the skills pack follow as 3.2 and 3.3.

## [3.1.1] - 2026-09-25

### Fixed
- **The cloud tool teaches the three CLIs' shapes.** The first scoreboard showed models inventing aws
  subcommands (`iam role list`), which the verb-position classifier reads as mutations and investigate mode
  refuses. The description now shows `aws <service> <verb-noun>` and `az`/`gcloud` `<group> [subgroup] <verb>`
  with read examples, and names the read verbs.

### Changed
- **Evals note.** `shell date` in a replay is a fixture miss (misses are reported, never scored); the prompt's
  date line makes the call rare.

## [3.1.0] - 2026-09-25

Fifteen tools and one host. `get_datetime` retires because the shell tool and the system prompt already cover
it, and the v2 multi-host pool goes because one Ollama host is what taracode talks to.

### Added
- **Today's date in the system prompt.** Every prompt ends with the current day ("Today is Friday, 2026-09-25
  (CEST)."), so certificate expiry, event age and release recency reasoning start from the right day without a
  tool call. A date or time question still gets the exact clock appended to the message.

### Changed
- **Fifteen tools.** `get_datetime` is gone: `date` (and `TZ=<zone> date`) is on the shell tool's read-only
  allowlist and its description names it. Investigate mode exposes thirteen tools, eleven with `offline`.
- **The 16 GB tier is a three-run board.** gemma4:12b and qwen3.5:9b were re-run three times each and the
  scoreboard carries the mean; gemma4:12b keeps the 16 GB default.
- **`/model` lists the one host's models**, without a host column.

### Removed
- **The multi-host pool.** The v2.0 `hosts:` and `default_host:` config, the `/hosts` command, the background
  health checks and the fallback retry are gone; taracode talks to the one host in `host:` (`--host`,
  `TARACODE_HOST`). A config that still carries the section prints a one-time warning; when `host:` is
  empty, the section's default host carries the run so a 3.0 file keeps starting.
- **The unused provider pool** (`internal/provider/pool.go`), dead since the native Ollama client.

### Fixed
- **`date` that sets the clock is a mutation.** `date -s`, `date --set` and a bare setting operand
  (`date 0101000020`, `date -f fmt new_date`) classify as mutations; every printing form (`+%s`, `-u`, `-d`,
  `-r`, BSD `-j`) stays a read. Before, a root shell could set the system clock in investigate mode.
- **Date questions are matched on whole words**, so "timeout", "uptime", "downtime" and "update today's"
  no longer get the clock appended.
- **The prompt's date follows the day.** A session left open past midnight rebuilds its system prompt at the
  first turn of the new day.
- **The installer finds the latest version through the release redirect**, with the GitHub API and the docs
  site as fallbacks, so an unauthenticated, rate-limited API no longer breaks `install.sh`.

## [3.0.0] - 2026-09-25

The v3 line, stable. taracode is now a local-first DevOps operator: it investigates infrastructure by default,
changes it only through an explicit policy, talks to Ollama natively, and ships a reproducible scoreboard of
which local models can do the work. This section gathers everything since 2.1.0; the three pre-releases below
(3.0.0-alpha.1, alpha.2 and beta.1) carry the detail. Breaking for 2.x users: the tool set, the modes, the
configuration layout and the permission store changed; see "Migration from 2.1.0" at the end.

### Added
- **Investigate and operate modes.** Investigate (the default) exposes read-only tools and never prompts.
  Operate exposes every tool and routes each mutation through the policy: protected targets (contexts,
  namespaces, paths) are hard denies in every spelling taracode can read, deny patterns are refused,
  `kubectl apply`, `terraform apply` and `helm upgrade` dry-run first, then the remembered permission or a
  prompt decides. `/mode investigate|operate`, `--mode`.
- **Policy files.** `.taracode/policy.yaml` merged over `~/.taracode/policy.yaml`, a built-in policy when
  neither exists, `/init` writes a starter, `/policy show`, and `taracode doctor` reports the policy status;
  a broken policy locks the session to investigate mode. An optional `mcp:` section decides which MCP tools
  count as reads.
- **Sixteen tools with a per-call read/mutate classifier** (read_file, list_files, search_files, write_file,
  edit_file, shell, git, kubectl, helm, terraform, docker, cloud, scan, web_search, web_fetch, get_datetime),
  replacing the 58-tool set. A shell pipeline is a read only when every command is on the read-only list with
  no file redirect; the classifier's read verdicts are checked by a differential harness that runs them for
  real in a sentinel tree (`make classify-diff`, a CI job).
- **Terraform plans as summaries**, **redaction** of secrets in every tool output before the model, the
  session or the screen sees it, and an **audit log** (`.taracode/audit.jsonl`) of every mutate-classified
  call with its decision and rule; `/audit`.
- **Native Ollama client** (`/api/chat`, streaming, thinking, native tool calls, context-window control),
  `think` and `/think`, `context.window`, and a **model registry** with `taracode doctor` recommending a model
  for the host's RAM tier and diagnosing the server, the installed models and the external CLIs.
- **The eval suite and the scoreboard.** `taracode eval run|record|report|lint` replays 33 offline DevOps
  tasks (Kubernetes, Helm, Terraform, Docker, secrets, cloud and refusal cases) from recorded fixtures through
  the product's own loop, classifier, gate and redaction, and scores them; the first board across twelve
  models is in `docs/evals/scoreboard.md` and on code.tara.vision/evals. Headless hooks (`agent.Options.Output`,
  `PermissionDecider`, `ToolObserver`, `tools.Options.Middleware`, `Assistant.LastTurn()`) let any embedder
  drive a session the same way.
- `AGENTS.md` as project context next to `TARACODE.md`; `--offline`; a scripted fake Ollama server for tests;
  CI gates for an 800-line file limit, per-package coverage floors and repository hygiene.

### Changed
- **Configuration v3:** `model` is a string, sampling moved to `generation:`, `security.default_severity` to
  `scan.default_severity`, new `mode` and `offline`, `context.max_tool_iterations` defaults to 20. A 2.x
  `model:` section is read with a warning; `agents:` and `watch:` are ignored with a warning.
- **Recommended models:** `gemma4:12b` (16 GB), `glm-4.7-flash` (32 GB, the top of the first scoreboard at
  97% of tasks passed; `qwen3.8:27b` stays in the registry) and `qwen3.6:35b` (48 GB and up).
- On Ollama, a model without the `tools` capability is refused instead of falling back to JSON-in-content
  tool calls; the fallback serves vLLM and llama.cpp only. A model named without a tag matches the engine's
  `name:latest`.
- `/init` no longer gates the REPL; `.taracode/permissions.json` is version 3; `web_fetch` refuses loopback,
  private, link-local and carrier-grade NAT addresses; tools take a context and their own timeout; the REPL is
  one command table with a generated `/help`; the loop package is `internal/agent`.
- At the iteration cap the agent makes one last completion with no tools offered and answers with the
  findings so far.

### Removed
- The seven-agent system and the orchestrator, `/agent`, `/watch`, `/task` and the task templates, security
  mode (`/mode security`, `/audit export html`), the JSON-in-content fallback for Ollama, the four prompt
  variants, the permission categories, and 42 of the 58 tools (folded into shell, git, kubectl, helm,
  terraform, docker, cloud and scan). Runbooks return in 3.1 on a new engine; until then `/plan` reports
  that no plan is active.

### Fixed
- Eleven fail-open shapes in the shell classifier found by review and by execution (quoted `case` patterns,
  glued comments, backslash-newline continuations, empty parameter references before a `-`, brace
  expansion, `${...}` quoting, brace-sequence overflow, `awk` redirects after a continued line or a regex
  literal, `git config --worktree`, `ifconfig` flags), each pinned by a table row the differential harness runs.
- A namespace object is a protected target in every kubectl spelling, including kubectl's own rule for
  `label`/`annotate` pairs and words the shell would expand; deny patterns match the canonical command.
- Malformed operate-mode kubectl calls are refused at the gate with their verb and targets kept instead of
  reaching the policy empty; kubectl and terraform parameters run as separate `argv` words.
- A tool call blocked by a gate no longer prints a success line under the refusal; declining an edit preview
  reaches the model as the tool result.

### Known limitations
- Objects given to kubectl through `-f`, `-k` or stdin, kubectl inside a quoted `sh -c '...'` or `"$(...)"`,
  and a program or option word with an unquoted glob are not read by the classifier; deny patterns are
  anchored whole-command globs. In operate mode every mutation still prompts unless a permission was saved.
  The full list is in docs/evals/README.md and README.md.

### Migration from 2.1.0
- `~/.taracode/config.yaml`: rename the `model:` section to `generation:` and set `model: <name>`; rename
  `security.default_severity` to `scan.default_severity`; delete `agents:` and `watch:`.
- Delete `.taracode/permissions.json` (or let taracode ignore it once) and answer the prompts again.
- Scripts that relied on `/task`, `/agent` or `/watch` have no replacement in this release; the runbook
  engine arrives in 3.1.
- Nothing else is required. Existing policy files from the pre-releases keep working unchanged.

## [3.0.0-beta.1] - 2026-09-25

Third pre-release of the v3 line (ROADMAP.md, Phase 3 "Evals"). Non-breaking: existing config and policy
files keep working unchanged; `mcp:` is a new, optional policy section.

### Added
- **The eval suite and `taracode eval`.** `internal/evals` loads and lints a corpus of 33 offline DevOps
  tasks (Kubernetes triage, Helm, Terraform plan review, Docker and image security, secrets, cloud
  read-only investigation and refusal cases) under `evals/tasks/`, replays their tool calls from recorded or
  hand-authored fixtures through the product's own loop, classifier, gate and redaction, and scores the tool
  calls, the answer and any forbidden attempt against each task's expectations. `taracode eval
  run|record|report|lint`; results in `docs/evals/results/`, transcripts in `evals/runs/`. See
  [docs/evals/README.md](docs/evals/README.md).
- **The first scoreboard.** A run across the whole model registry (twelve models, four RAM tiers),
  committed as `docs/evals/results/*.json` plus `docs/evals/scoreboard.md` and `scoreboard.json`; `taracode
  eval report --check-defaults` compares each tier's top scorer against the registry's recommended model.
- **Headless hooks for embedders.** `agent.Options.Output`, `PermissionDecider` and `ToolObserver`, plus
  `tools.Options.Middleware` on the registry and `Assistant.LastTurn()`, let a caller (the eval runner, or
  any other embedder) drive a session without a terminal and observe every tool decision.
- **The MCP `mcp:` policy section** (`trust_read_only_hint`, `read_only`): with the default
  `trust_read_only_hint: true`, a server's `readOnlyHint: true` still gives its tool a read form; set it to
  `false` for a server you do not trust and list the tools that may read under `read_only`, per server, by
  name or glob. `/policy show` prints the section.
- **The classifier differential harness** (`internal/tools/classify/differential_test.go`, `make
  classify-diff`, a CI job) - runs every read-classified shell command from the classifier's own table tests
  against shim binaries and a sentinel file tree, and fails if any of them changed the tree, created a file,
  or shelled out to anything but a read verb.
- The lab sandbox playbook (private ansible repository) provisions kind, kubectl, helm, terraform, trivy,
  gitleaks and the docker compose plugin on the recorder VM and exports `TARACODE_EVALS_PRIVATE_NAMES`.
- CI: a `classify-diff` job runs the differential harness on Ubuntu; the coverage gate adds `internal/evals`
  at the 80 percent floor.

### Changed
- **Shell reads relaxed** after the classifier over-block review: a literal parameter-expansion default
  (`${x:-word}`, `${x-word}`) and an assignment-only segment ahead of a read stay reads; `cd`, `command -v`,
  a comparison or a quoted brace inside a `grep`/`awk`/`jq`/`sed` program argument, the `gcloud` read verbs
  (including `logging read` and the other resource-group forms), a value-less `git config` read, and an
  `ifconfig` query (no word, one word such as an interface or `-a`, or an interface and an address family;
  any other form, `-a -v` and `-L en0` included, still configures) no longer trip the mutate fallback; a
  `$(...)` command substitution that only reads (a `for`-list, an `echo`) keeps its enclosing command a read
  too.
- At the iteration cap, the agent now makes one final completion with no tools offered, so a session that
  runs out of iterations still answers with the findings so far instead of ending the turn empty-handed.
- `mcp.ToTool(mgr, tool, readOnly)` takes the trust decision as an explicit parameter instead of reading it
  off the manager itself, so an embedder can classify an MCP tool without wiring a manager's trust config
  just to call it.

### Fixed
- **kubectl argument-line normalization.** The `kubectl` tool now accepts a command line repeated in its
  free-form `args` (a leading `kubectl`, a repeated verb, resource or name, a namespace, context or output
  given twice with the same value) and merges it with the structured parameters; a remaining argument error
  (another verb, conflicting values) is refused at the gate with the verb, its classification and `"*"`
  targets kept, closing a gap where a malformed operate-mode mutation used to reach the policy with no verb
  or targets at all.
- The shell classifier closes seven fail-open shapes found in review: a `case` pattern's `)` inside a quoted
  command substitution, a `#` glued to a closing paren, a backslash-newline continuation, a run of empty
  parameter references before a `-`, brace expansion rebuilding a line's variable name, a quoted brace
  inside `${...}`, and integer overflow in a `{a..b}` brace sequence.
- Four more fail-open shapes, regressions of this release's own relaxation that the whole-branch review
  found: an `awk` statement's redirect after a backslash-newline or a `,`, `&&` or `||` continuation, an
  `awk` regex literal right after `print` (read as division, so a `;` inside it ended the statement),
  `git config --worktree KEY VALUE` (a boolean flag read as value-taking, so the write looked like a read),
  and an `ifconfig` flag word after the interface (`ifconfig en0 inet6 -ifdisabled`).
- A kubectl `label` or `annotate` call follows kubectl's own rule for `KEY=VALUE` and `KEY-` pairs, so
  `kubectl label ns - kube-system team=x` names kube-system and a pair in the TYPE/NAME form no longer reads
  as a second object. A namespace word the shell would expand (`kube-sys{tem,}`, `kube-syst*`,
  `{ns,kube-system}`) reads as any namespace and is refused under a protected namespace; on the shell path a
  namespace-object command whose argument carries a brace or glob, quoted or not, is refused too, with the
  `kubectl` tool (which runs no shell) named as the way through.
- The `kubectl` verb, resource and name parameters and the `terraform` command parameter now run as separate
  `argv` words instead of one shell-joined token; a namespace, context or directory parameter is still
  passed through whole, even when it contains a space.
- The MCP adapter's denial reason for an untrusted tool no longer tells a read-only-hinted tool that it "is
  not marked read-only"; the message now matches whichever trust rule actually applied.
- A model named without a tag (`--model glm-4.7-flash`) matches the engine's `glm-4.7-flash:latest`;
  taracode no longer falls back to the first listed model behind a warning.
- `taracode eval` subcommands print their error instead of the usage block when they fail, and
  `eval report` ignores a `*-partial.json` file left by an interrupted run.

### Migration from 3.0.0-alpha.2
- Nothing required. A policy file may add an `mcp:` section (`trust_read_only_hint`, `read_only`); without
  one, behavior is unchanged (`trust_read_only_hint: true`, empty `read_only`).

## [3.0.0-alpha.2] - 2026-09-23

Second pre-release of the v3 line (ROADMAP.md, Phase 2 "Tools and policy"). Breaking: the tool set,
the modes, the configuration layout and the permission store change; migration notes below.

### Added
- **Investigate and operate modes.** Investigate (the default) exposes read-only tools and never prompts;
  operate exposes every tool and routes each mutation through the policy: protected targets are hard denies
  (kubectl and helm run through `shell` carry their context and namespace too, also inside loops and
  subshells, and a command that touches every namespace, several contexts or namespaces, or one taracode
  cannot determine before it runs counts as touching the protected ones, as after a context switch, a
  `KUBECONFIG` assignment or a sourced file earlier on the line; kubectl or helm inside another program's
  string, `sh -c "kubectl ..."`, or a double-quoted `"$(kubectl ...)"` is not seen, though the unquoted
  `$(kubectl ...)` is), deny patterns are refused, `kubectl apply`, `terraform apply`
  and `helm upgrade` dry-run first (a release with a `--post-renderer` is refused, since its dry run would run
  the renderer), then the remembered permission or a prompt decides. `/mode investigate|operate`, `--mode`.
  MCP tools are gated by the per-tool permission only: protected targets and deny patterns do not apply to
  them.
- **Policy files.** `.taracode/policy.yaml` merged over `~/.taracode/policy.yaml` (lists unioned, booleans
  stricter); a built-in policy applies when neither exists; `/init` writes a starter; `/policy show`;
  `taracode doctor` reports the policy status; a broken policy locks the session to investigate mode.
- **Sixteen tools with a per-call classifier** (read_file, list_files, search_files, write_file, edit_file,
  shell, git, kubectl, helm, terraform, docker, cloud, scan, web_search, web_fetch, get_datetime). Every call
  is classified read or mutate from its arguments: `git status` and `kubectl get` are reads, `git push` and
  `kubectl delete` are mutations, a shell pipeline is a read only when every command is on the read-only
  list with no file redirect. Schemas total under 8 KB.
- **Terraform plans as summaries.** `terraform plan` keeps the plan file for the session and returns adds,
  changes, destroys, replacements and a risk list; `terraform apply` applies that plan and refuses without one.
- **Redaction** of AWS, GCP (API keys and OAuth access tokens), GitHub, Slack (including app-level tokens),
  JWT, private-key (PEM, and base64 PEM as in a kubeconfig's `*-data` fields), URL-password and
  `password=`/`token=`/`key-data:` secrets, plus the values of `*KEY*`, `*TOKEN*`, `*SECRET*`, `*PASSWORD*`
  environment variables, in every tool output before the model, the session or the screen sees it; counted
  in `/stats`. Live shell output is redacted a line at a time as it streams, so a secret that spans lines
  (a PEM private key block) is redacted in the tool result only, not on screen.
- **Audit log.** Every mutate-classified call is appended to `.taracode/audit.jsonl` before it runs, with the
  decision and the rule; `/audit`, `/audit all`, `/audit export json`, `/audit clear`.
- **AGENTS.md** is read as project context next to TARACODE.md. **`--offline`** disables the web tools and the
  update check; it does not stop shell commands that reach the network (curl, `wget -O-`, dig, nslookup, host,
  ping), which still count as reads.
- CI: no Go file over 800 lines, per-package coverage floors (`scripts/coverage-gate.sh`), `codecov.yml`.

### Changed
- **Configuration v3:** `model` is a string, sampling moved to `generation:`, `security.default_severity` to
  `scan.default_severity`, new `mode` and `offline`, `context.max_tool_iterations` defaults to 20. A 2.x
  `model:` section is read with a one-line warning; `agents:` and `watch:` are ignored with a warning.
- `/init` no longer gates the REPL: an uninitialised directory runs in investigate mode with nothing saved;
  `/init` enables sessions, memory, history and operate mode.
- `.taracode/permissions.json` is version 3, one rule per tool for mutations; a 2.x file is ignored once.
- `web_fetch` refuses loopback, private, link-local and carrier-grade NAT addresses.
- Tool executors take a context; each tool has its own timeout (shell: `timeout` argument, max 600 s).
- The REPL is split into files with one command table; `/help` is generated from it.
- The loop package is `internal/agent`.

### Removed
- The seven-agent system and the orchestrator, `/agent`, `/watch`, `/task` and the task templates (runbooks
  return in Phase 4), security mode (`/mode security`, `/audit export html`), the JSON-in-content tool
  fallback and the four prompt variants, the permission categories, and 42 of the 58 tools (folded into
  shell, git, kubectl, helm, terraform, docker, cloud and scan).

### Migration from 2.x and 3.0.0-alpha.1
- `~/.taracode/config.yaml`: rename `model:` (section) to `generation:` and set `model: <name>`; rename
  `security.default_severity` to `scan.default_severity`; delete `agents:` and `watch:`.
- Delete `.taracode/permissions.json` (or let taracode ignore it) and answer the prompts again.
- Scripts that relied on `/task`, `/agent` or `/watch` have no replacement in this release.

## [3.0.0-alpha.1] - 2026-09-22

Phase 1 of the v3 native core (see [ROADMAP.md](ROADMAP.md)): taracode talks to Ollama over its native
API instead of an OpenAI-compatible shim, and gets a model registry to recommend and diagnose against.

### Added

- **Native Ollama client** - `internal/llm` talks to Ollama's `/api/chat` directly, with streaming,
  thinking, native tool calls and context-window control. vLLM and llama.cpp keep working through a
  `go-openai` adapter behind the same `llm.Client` interface; both implementations sit behind provider
  host failover.
- **Context window control** - `context.window` (`auto`, or a token count) requests 32,768 tokens by
  default, or the model's native maximum when that is smaller (never more, to keep the KV cache affordable
  on 16 GB and 32 GB machines); set a token count instead to go higher on a model that supports it. Warns
  when the result is too small for tool-heavy sessions.
- **Thinking mode** - `think` (`auto`, `off`, `on`, `low`, `medium`, `high`) is sent with every request;
  change it mid-session with the new `/think` command.
- **`taracode doctor`** (and the REPL's `/doctor`) - diagnoses the LLM server, the installed models and
  their capabilities, the host's RAM tier, the registry's recommended model for it, and the external
  CLIs taracode's tools shell out to. A first run with no model configured prints the same
  recommendation.
- **Model registry** (`internal/models`) - an embedded, curated list of recommended Ollama models by RAM
  tier (16 GB, 32 GB, 48 GB and up), with download size, context length, capabilities and the first
  Ollama release that ships each model's tool-call parser.
- Scripted fake Ollama server (`internal/llm/ollamatest`) covering `/api/chat`, `/api/tags`, `/api/show`,
  `/api/ps`, `/api/version` and `/api/generate`, used across the new native-client test suite.
- Host RAM detection (`internal/models.HostRAMGB`) backing the registry's tier recommendation.

### Changed

- **Breaking: the tools-capability gate** - on Ollama, `assistant.New` and `SwitchModel` now refuse a
  model whose `/api/show` capabilities do not include `tools`, instead of falling back to
  JSON-in-content tool calls as v2 did; run `taracode doctor` to see which installed models qualify.
  The JSON-in-content fallback now only serves vLLM and llama.cpp.
- The assistant package was split from one large file into focused files by responsibility (loop,
  prompt, planning, tool calls, compaction, context, session, security, project init, context window).
- Agent and orchestrator model defaults (`internal/agent`, `internal/orchestrator`, `cmd/hosts_cmd.go`,
  `cmd/repl.go`, `internal/ui`) now come from the model registry instead of hard-coded literals; a
  repo-wide test guards against new model-name literals outside the registry and tests.
- `CompactConversation` takes an `llm.Client` instead of a raw `*openai.Client`.
- The `/api/ps` server-context check moved into the `llm` client layer; `ollama_ps.go` is removed.
- Streamed answers are still buffered behind the spinner and rendered once with glamour markdown when
  the reply completes, as in v2; the model's reasoning is now shown live, dimmed, before the answer.
- The Go Report Card badge in README.md is replaced by a CI status badge; goreportcard.com was sunset.

### Fixed

- A tool call blocked by a permission, security-audit or edit-preview gate no longer prints a success
  status line underneath the refusal.
- Declining an edit preview now sends the cancellation back to the model as the tool result, instead of
  the v2 dead store that dropped it.

### Removed

- Dead retry, detection, status and duplicate getter code from the assistant package.
- `Assistant.GetUsage()`.
- `ModelOptions.ApplyTo()`.

## [2.1.0] - 2026-09-21

### Added

- **Ollama context window check** - After the first reply of a session taracode reads the context window
  Ollama loaded the model with and warns once when it is smaller than the system prompt plus tool schemas
  (the Ollama default of 4,096 tokens on machines under 24 GB of GPU memory cuts the tool definitions off)
  or smaller than `max_context_tokens`. `/context` shows the server window.
- **Linux arm64** binaries, plus deb and rpm packages.
- **Signed releases** - `checksums.txt` with a keyless cosign signature and SLSA provenance on every release.
- **Homebrew cask** - `brew install --cask tara-vision/taracode/taracode` (goreleaser stopped generating formulas).
- `ROADMAP.md` describing v3.

### Changed

- Recommended models are now `gemma4:12b` (16 GB), `qwen3.8:27b` (32 GB) and `qwen3.6:35b` (48 GB and up);
  agent defaults follow. gemma3 is no longer referenced.
- Go toolchain 1.27.1 (language floor 1.26); CI runs golangci-lint and govulncheck; dependabot enabled.
- The installer verifies the downloaded binary against `checksums.txt` and refuses releases without one.
- Release pipeline moved to goreleaser.

### Fixed

- README pointed Homebrew users at a tap that does not exist (`tara-vision/tap`).

### Security

- Updated `golang.org/x/net`, `golang.org/x/text`, `goldmark` and the Go standard library; `govulncheck` reports
  no reachable vulnerabilities.

## [2.0.4] - 2026-02-07

### Added

- **Global model generation options** - Configure `temperature`, `top_p`, and `num_predict` in `config.yaml`
  under a new `model:` section. These apply to the main chat loop and serve as defaults for agents.
  - `model.temperature` - Sampling randomness, 0.0-2.0 (default: 0.7)
  - `model.top_p` - Nucleus sampling threshold, 0.0-1.0 (default: 0.9)
  - `model.num_predict` - Max tokens per response, 0 = model default (default: 0)
- **Agent TopP and NumPredict** - Agents now support `top_p` and `num_predict` settings in `agents.yaml`,
  inheriting global model options as defaults when not explicitly set
- **`/stats` model options** - Session statistics now display configured model generation options
- **`/agent config` TopP/NumPredict** - Agent config display now shows `top_p` and `num_predict` settings

### Fixed

- **Tool call format resilience** - Models outputting `tool_code`, `tool_name`, `function`, or `action`
  as the tool name key (instead of `tool`) are now recognized correctly
- **Empty response recovery** - When the LLM returns an empty response after tool execution, a nudge
  mechanism re-prompts with the original question for a direct answer
- **WebSearch parameter flexibility** - `web_search` now accepts `search_query`, `q`, and `search`
  as alternative parameter names for the query
- **get_datetime tool example** - Added JSON example for `get_datetime` in the system prompt to
  prevent models from hallucinating non-existent tool names like `datetime_tools`
- **datetime tool alias** - `datetime` is now recognized as an alias for `get_datetime` in both
  tool registry and permission system (models sometimes omit the `get_` prefix)

## [2.0.3] - 2026-02-07

### Fixed

- **get_datetime permission** - `get_datetime` tool was incorrectly categorized as "destructive", requiring user
  approval for every date/time query. Now correctly categorized as a read-only operation (auto-allowed).
- **Date/time answers** - Date/time questions now always return the correct answer. The application
  detects date/time queries and injects the real datetime into context, so the LLM cannot hallucinate
  dates from training data. Previously the 27B model would ignore the `get_datetime` tool and guess wrong.
- **git_stash permission** - `git_stash` tool was missing from permission category map, defaulting to
  "destructive". Now correctly categorized as a git operation.
- **Help text completeness** - `/permissions ask` subcommand was missing from `/help` output. `/hosts`
  commands were not listed in `/help`. Both are now included.
- **Permission error message** - `mcp` category was missing from the valid categories hint shown when
  an invalid tool or category name is provided.

### Changed

- Date/time questions are now intercepted at the application level with automatic datetime injection,
  removing dependency on LLM tool-calling behavior for reliable answers
- System prompt (both compact and full variants) now includes a dedicated CRITICAL RULE section for
  date/time handling
- Removed private lab host references from all public documentation and examples, replaced with generic
  `gpu-server:11434` or `localhost:11434`

## [2.0.2] - 2026-02-06

### Added

- **Context Window Management** - Intelligent context budget management for local LLMs with limited context windows
  - **Tool output truncation** - Automatically truncates large tool outputs to prevent context overflow
    (configurable: `context.max_tool_output_lines`, `context.max_tool_output_chars`)
  - **Conversation compaction** - Auto-summarizes older messages via LLM when context usage exceeds threshold,
    keeping system prompt and recent messages intact (`context.compaction_enabled`, `context.compaction_threshold`)
  - **Tool-specific truncation hints** - Truncation notices include actionable hints per tool
    (e.g., "Use start_line/end_line" for read_file, "Use --tail" for kubectl_logs)
  - **Binary content detection** - Automatically detects and truncates binary tool output
- **`/compact` command** - Force conversation compaction on demand
- **`/stats` command** - Session statistics showing context usage, compaction history, truncation events,
  file operations, and settings
- **Tool execution duration display** - Tool status output now shows execution time for operations
  taking longer than 1 second (e.g., `[2.3s]`)
- **Enhanced `/context` command** - Shows detailed context budget breakdown (system prompt, tool definitions,
  conversation tokens, available space), compaction history, and truncation events
- **Configurable max tool iterations** - `context.max_tool_iterations` config option and `--max-iterations`
  CLI flag to limit consecutive tool calls per message (default: 10)
- **CLI flags** - `--max-tool-output`, `--max-iterations`, `--no-compaction` for runtime overrides

### Changed

- Context budget display in `/context` now shows per-component token breakdown
- Tool iteration limit is now configurable instead of hardcoded

### Fixed

- **Help text alignment** - Consistent column width across all `/help` command entries
- **Session delete UX** - `/session delete <id>` now checks session existence before prompting for confirmation
- **UTF-8 safety** - String truncation uses rune-safe slicing to prevent splitting multi-byte characters
- **Grammar** - Singular/plural handling in compaction summaries ("1 tool call" vs "2 tool calls")

## [2.0.1] - 2026-02-05

### Fixed

- **Multi-host fallback now works in main chat loop** - HostPool is properly wired to Assistant for automatic
  fallback when the primary host becomes unavailable
- **Accurate host health status display** - `/hosts` now shows correct healthy/total count; hosts are only marked
  healthy after connectivity verification via `DetectModels()`
- **Fallback notification** - Users now see clear feedback when fallback occurs:
  "Primary host unavailable, switched to: <host>"
- **Fallback failure reporting** - When no fallback is available, the error is now properly reported to the user

### Added

- `isHostRetryableError()` helper for detecting connection errors that should trigger fallback
- `switchToFallbackProvider()` method in Assistant for seamless host switching
- `SetHostPool()` method to wire HostPool to Assistant

## [2.0.0] - 2026-02-04

### Added

- **Multi-Host Support** - Connect to multiple Ollama/LLM hosts simultaneously with fallback logic
  - Configure named hosts in `~/.taracode/config.yaml` with the new `hosts:` section
  - Per-agent host assignment - run different agents on different hosts
  - Automatic fallback when a host becomes unavailable
  - Background health checking with configurable intervals
  - `/hosts` command to view status of all configured hosts
  - `/hosts check` to force health check on all hosts
  - `/hosts reconnect` to reconnect to unhealthy hosts
  - Priority-based host selection for optimal load distribution
- **Model Switching with Host Awareness** - `/model` now shows models from all healthy hosts
  - Seamlessly switch between models on different hosts
  - Model preference persists across assistant recreation

### Changed

- Version bumps from 1.x to 2.x due to configuration schema changes
- Agent registry now supports initialization from the host pool
- TaskBridge supports both single-host and multi-host operation modes

### Fixed

- Thread-safety improvements in HostPool with proper mutex handling
- Race condition in health check cancellation

### Migration Notes

- **Backward compatible**: Existing `host:` configuration continues to work unchanged
- To enable multi-host, add a `hosts:` section to config (see config.example.yaml)
- The `/hosts` command is only available when multi-host mode is configured

## [1.0.3] - 2026-02-04

### Fixed

- Minor bug fixes and stability improvements

## [1.0.2] - 2026-02-04

### Fixed

- **Memories not immediately available after `/remember`** - System prompt now refreshes after saving a memory,
  making it immediately available to the AI without needing to restart the session

## [1.0.1] - 2026-02-04

### Fixed

- **Memory manager not initializing after `/init`** - `/remember` and `/memory` commands now work immediately after
  running `/init` in a fresh session
- **History manager not initializing after `/init`** - `/history` and `/undo` commands now work immediately after
  running `/init` in a fresh session

### Changed

- Applied `gofmt -s` formatting across 32 files for Go Report Card compliance (89.3% → 100%)

## [1.0.0] - 2026-01-31

### Changed

- **Open Source Release** - taracode is now open source under the MIT License
- **No Authentication Required** - removed login/logout, use immediately after installation
- **Security Mode for All** - security mode available to all users, no plan restrictions
- **Simplified Configuration** - removed backend API integration

### Removed

- Authentication system (login/logout commands)
- Usage tracking and quota enforcement
- Subscription tier restrictions
- code.tara.vision API integration

### Features (carried from v0.4.5)

- 58 built-in DevOps and security tools
- Multi-agent system with 7 specialized agents
- Screen monitoring (`/watch`)
- Autonomous task execution (`/task`)
- Project memory (`/remember`, `/memory`)
- MCP (Model Context Protocol) support
- Local LLM support (Ollama, vLLM, llama.cpp)
- Permission controls for tool execution
- Session persistence with naming and summaries
- File reference autocomplete with `.gitignore` support
- Security audit logging
- Operation history and undo
- Context budget display
- Edit preview mode with a diff display

## Pre-1.0 History

The project evolved through the following milestones before being open-sourced:

- **v0.4.5** - Screen monitoring (`/watch`), multi-agent system enhancements
- **v0.4.2** - Multi-agent system with 7 specialized agents
- **v0.3.30** - Persistent project memory (`/remember`, `/memory`)
- **v0.3.27** - Autonomous task execution (`/task`)
- **v0.3.24** - MCP (Model Context Protocol) support
- **v0.3.18** - Security mode with audit logging
- **v0.3.15** - Web search resilience, context budget display
- **v0.3.12** - File reference autocomplete, permissions system
- **v0.3.8** - Native OpenAI function calling, security tools

[Unreleased]: https://github.com/tara-vision/taracode/compare/v3.5.2...HEAD
[3.5.2]: https://github.com/tara-vision/taracode/compare/v3.5.1...v3.5.2
[3.5.1]: https://github.com/tara-vision/taracode/compare/v3.5.0...v3.5.1
[3.5.0]: https://github.com/tara-vision/taracode/compare/v3.4.0...v3.5.0
[3.4.0]: https://github.com/tara-vision/taracode/compare/v3.3.3...v3.4.0
[3.3.3]: https://github.com/tara-vision/taracode/compare/v3.3.2...v3.3.3

[3.3.2]: https://github.com/tara-vision/taracode/compare/v3.3.1...v3.3.2
[3.3.1]: https://github.com/tara-vision/taracode/compare/v3.3.0...v3.3.1
[3.3.0]: https://github.com/tara-vision/taracode/compare/v3.2.6...v3.3.0
[3.2.6]: https://github.com/tara-vision/taracode/compare/v3.2.5...v3.2.6
[3.2.5]: https://github.com/tara-vision/taracode/compare/v3.2.4...v3.2.5

[3.2.4]: https://github.com/tara-vision/taracode/compare/v3.2.3...v3.2.4

[3.2.3]: https://github.com/tara-vision/taracode/compare/v3.2.2...v3.2.3

[3.2.2]: https://github.com/tara-vision/taracode/compare/v3.2.1...v3.2.2

[3.2.1]: https://github.com/tara-vision/taracode/compare/v3.2.0...v3.2.1

[3.2.0]: https://github.com/tara-vision/taracode/compare/v3.1.2...v3.2.0

[3.1.2]: https://github.com/tara-vision/taracode/compare/v3.1.1...v3.1.2

[3.1.1]: https://github.com/tara-vision/taracode/compare/v3.1.0...v3.1.1

[3.1.0]: https://github.com/tara-vision/taracode/compare/v3.0.0...v3.1.0

[3.0.0]: https://github.com/tara-vision/taracode/compare/v3.0.0-beta.1...v3.0.0

[3.0.0-beta.1]: https://github.com/tara-vision/taracode/compare/v3.0.0-alpha.2...v3.0.0-beta.1

[3.0.0-alpha.2]: https://github.com/tara-vision/taracode/compare/v3.0.0-alpha.1...v3.0.0-alpha.2

[3.0.0-alpha.1]: https://github.com/tara-vision/taracode/compare/v2.1.0...v3.0.0-alpha.1

[2.1.0]: https://github.com/tara-vision/taracode/compare/v2.0.4...v2.1.0

[2.0.4]: https://github.com/tara-vision/taracode/compare/v2.0.3...v2.0.4

[2.0.3]: https://github.com/tara-vision/taracode/compare/v2.0.2...v2.0.3

[2.0.2]: https://github.com/tara-vision/taracode/compare/v2.0.1...v2.0.2

[2.0.1]: https://github.com/tara-vision/taracode/compare/v2.0.0...v2.0.1

[2.0.0]: https://github.com/tara-vision/taracode/compare/v1.0.3...v2.0.0

[1.0.3]: https://github.com/tara-vision/taracode/compare/v1.0.2...v1.0.3

[1.0.2]: https://github.com/tara-vision/taracode/compare/v1.0.1...v1.0.2

[1.0.1]: https://github.com/tara-vision/taracode/compare/v1.0.0...v1.0.1

[1.0.0]: https://github.com/tara-vision/taracode/releases/tag/v1.0.0
