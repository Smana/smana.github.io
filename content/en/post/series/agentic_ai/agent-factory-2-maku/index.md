+++
author = "Smaine Kahlouch"
title = "`Agent Factory`: Maku, the conductor"
date = "2026-11-21"
summary = "One prompt, and the factory handles everything up to the PR. We follow a real demo to explore Maku: its components, the room, workflows, and merge policies."
featured = false
codeMaxLines = 30
usePageBundles = true
toc = true
series = ["Agentic AI"]
tags = ["ai", "kubernetes", "security", "platform-engineering"]
thumbnail = "thumbnail.jpg"
+++

{{% notice info "Agent Factory series 🏭" %}}
1. [Overview: agents and humans, one crew](/post/series/agentic_ai/agent-factory-1-overview/)
2. **Maku, the conductor** (you are here)
3. Workflows and merge policies (coming up)
4. The harness: a sandbox for every agent (coming up)
5. Observing and keeping a fleet of agents in check (coming up)
6. Agent to agent: RunLore hands its fixes to the factory (coming up)
{{% /notice %}}

Running an agent in a pod has become fairly common—just look at the talks at recent conferences (especially KubeCon NA). Running a **software factory for a team** is another story: you have to coordinate several agents, keep budgets in check, isolate every run, decide what ships to production… and above all make sure the whole thing stays **user-friendly**. If handing off a task means leaving your usual tools, nobody will bother.

That's the job of **[Maku](https://maku.build/)**, the heart of the Agent Factory. The [first post](/post/series/agentic_ai/agent-factory-1-overview/) only touched on it—time to open it up.

This time, I'm skipping the architecture diagram up front. Before diving in, here's a **90-second overview of Maku**:

<center>
<video width="1200" controls playsinline preload="metadata" poster="https://maku.build/media/maku-overview-poster.jpg" style="max-width: 100%; height: auto; aspect-ratio: 16 / 9; border-radius: 6px; background: #070b22;">
  <source src="https://maku.build/media/maku-overview.mp4" type="video/mp4">
  Your browser does not support video playback.
</video>
</center>
<center><i>Maku <code>v0.68.0</code> in 90 seconds: from a single issue or a multi-repo project to reviewed, controlled PRs (with narration and burned-in English captions).</i></center>
<br>

Next, let's start with a dead-simple example: **I have a change to make, and I hand it to the factory from my coding agent**. We'll watch what happens, then look at the components involved. 🚀

## 🎯 Goals

* 🎬 Follow a **real task**, from prompt to merge
* 🏗️ Understand what happens under the hood: **Maku's components**, the **room**, and **multi-repo Projects**
* 🚪 Explore the other ways in: **Slack** and **GitHub**
* 🔄 Get a first look at **workflows**, **upkeep routines**, and **merge policies** (the next post is dedicated to them)

## 🎬 Handing off a task without leaving the terminal

<center>
<video width="1200" controls autoplay loop muted playsinline>
  <source src="maku-demo.mp4" type="video/mp4">
  Your browser does not support video playback.
</video>
</center>
<center><i>A more recent run, seen from its room, and the interactive room live on <a href="https://maku.build/demo/">maku.build/demo</a>.</i></center>
<br>

Some context: I'm working on [airef.ogenki.io](https://airef.ogenki.io/) and along the way, I spot a mistake in the configuration reference—the Slack app's budget shows the wrong values.

The fix is tiny, well-scoped, and easy to verify: exactly the kind of task I hand to Maku so I can get on with something else. Without leaving my OpenCode session, I delegate:

```text
/maku handoff the config reference has the wrong Slack app budget; fix it to dailyUSD 5, maxCostUSD 2
```

Here's what happens next:

1. 📝 **Maku's planner drafts the issue.** From that single sentence, it puts together a draft (what's wrong, what's expected, and the acceptance criteria) that I can tweak before approving it.

2. ✅ **I confirm.** A confirmation form pops up—one my coding agent can't submit on my behalf—showing the issue, the workflow (`standard`), and the max budget ($5.10). I confirm: [issue #479](https://github.com/Smana/ai-native-ref/issues/479) is created under my GitHub account, the task starts, and I go back to my work.

3. 🤖 **An agent gets to work.** Somewhere on the cluster, it fixes the page, runs the repository's checks (6 out of 6), then opens [PR #480](https://github.com/Smana/ai-native-ref/pull/480): one line changed in one file.

4. 👀 **Another agent reviews.** It starts from scratch without seeing the first agent's reasoning, reruns the checks, and gives its verdict: `approve`. If it had requested changes (`changes`), the implementer would have picked the PR back up to address the feedback—the reviewer isn't allowed to push code.

5. 🔔 **I get pinged.** I didn't watch any of it—my coding agent was tracking the task in the background, and the room tells me what it needs from me:

   ```text
   Needs you · 1
   Approve the pull request
   a maintainer approves PR #480: approve the head you read on the PR page, […]; the merger merges that head
   Why: it would auto-merge, and the merge gate is in shadow
   ```

6. 🎉 **I approve, it's merged.** I read the diff, CI is green, I click **Approve**. Thirty seconds later, the PR is merged and the issue closed.

On my end: one sentence in the terminal, one form, one line to review, and one click. Twelve minutes end to end, for $0.14.

Setting this up takes a single command:

```bash
# On my machine, once per coding agent
maku setup opencode      # or claude, codex, gemini, cursor, copilot
```

It opens the SSO login, registers the `maku` MCP (Model Context Protocol) server, and—for Claude Code and OpenCode—also adds the `/maku` command:

* `/maku handoff <description>`: the one we just saw
* `/maku task [#issue]`: where the task stands, what it needs from me, how much it has cost
* `/maku inbox`: all my tasks waiting on a human
* `/maku cancel <task>`: stop a task, or drop it along with its PR and branch

{{% notice info "Prerequisites" %}}
`maku setup` connects to a factory that's **already deployed**: it asks for the URL of its rooms. No cluster yet? `task demo` spins everything up on a laptop (see [below](#-running-it-yourself)).
{{% /notice %}}

## 🔍 Behind the scenes

One sentence, one issue, two agents, a verdict, a merge: who did what? Time to look under the hood.

Maku follows the **Kubernetes operator** pattern: everything is declared in CRDs (Custom Resource Definitions—`Task`, `Room`, `Project`, `AgentRun`, `MergePolicy`…) that a handful of Go controllers reconcile continuously. So a task is a Kubernetes resource like any other—you can run `kubectl get tasks`, and I love that! 😄

{{< img src="maku-components.png" alt="Maku's components: four ways in (coding agent, Web UI, Slack, GitHub), the control plane in agent-system with maku-broker, maku-slack, maku-factory, maku-run-controller and external maku-bridge, the Agent Substrate sandbox (gVisor or microVM) of each run with zero secrets inside running maku-harness/opencode/codex and atenet-egress, and maku-gateway as the only way out to the models and MCP tools" width="1300" link="true" caption="Four ways in, one control plane, one Agent Substrate sandbox per run — zero secrets inside the sandbox." >}}
<br>

Let's replay the demo, one component at a time:

* 📓 **`maku-broker`**, the memory. Its planner drafted the issue from my prompt via the MCP server connected to my coding agent. It also keeps each **room**'s log in PostgreSQL and serves the Web UI.

* 💬 **`maku-slack`**, the Slack bridge. It listens for `@factory` mentions, runs the same planning flow in a thread, and posts concise status updates.

* 🏭 **`maku-factory`**, the dispatcher. It picked up my issue, created the `Task`, chose the workflow and the budget, started the agents, then applied the **merge gate** at the end. It also serves an mTLS gRPC **`CredentialProvider`** that mints short-lived GitHub tokens on demand so no secret ever gets mounted inside the sandbox.

* 🚀 **`maku-run-controller`**, the launcher. For each agent, it creates an isolated sandbox through **[Agent Substrate](https://github.com/agent-substrate/substrate)** (the default since `v0.65.0`): **gVisor** for `public` repositories and hardware-virtualized **Kata Containers / Cloud Hypervisor microVMs** for `internal` ones, with default-deny egress (`ActorEgressPolicy`) and short-lived SPIFFE certificates issued via Kubernetes `1.37+` `PodCertificateRequest`. A `pod` mode remains available as a fallback, notably for local demos.

* 🤖 **`maku-harness`**, the agent. It's the image that runs in the sandbox: [OpenHands](https://github.com/OpenHands/OpenHands) by default (or opt-in `maku-opencode` for OpenCode and `maku-codex` for Codex), `gh`, and everything needed to open a PR—with **zero secrets** on disk or in environment variables. GitHub tokens and model JWTs are injected at egress outside the sandbox by `atenet-egress`.

* 🌉 **`maku-bridge`**, the messenger. Deployed **outside the sandbox** in `agent-system` (talking to the harness over `atenet-router` mTLS, with a native sidecar fallback in `pod` mode), it streams the agent's events up to the room and sends my instructions back down (the *steers*—more on those below). The agent itself never holds the room's token.

* 🚪 **`maku-gateway`**, the way out. Under the hood, it's just [agentgateway](https://agentgateway.dev/), configured by Maku. It's the only path to the models and the MCP tools. It verifies each run's identity (injected by `atenet-egress`) and enforces the spending caps—the budget and cost shown in the room come from there.

On the GitHub side, my setup splits permissions across three GitHub Apps:

* **Factory**: manages issues, labels, and comments.
* **Agents**: push branches and open PRs.
* **Merger**: the only one allowed to merge.

## 🎛️ The room: see everything, stay in control

Every task has its **room**—the space where you can follow everything happening on that task. In the demo, a link to it popped up right in my terminal.

{{< img src="room.gif" alt="Trafalgar Law activating his Room sphere in One Piece" width="480" >}}

In *One Piece*, Trafalgar Law's *Room* is a sphere where his power applies—outside it, nothing; inside it, he can inspect anything, take it apart, and put it back together, and nothing dies. A Maku room does the same for a task: everything in it can be seen, everything can be steered, and nothing gets lost.

Why not settle for the pod's logs? Because they disappear as soon as the pod is gone, and they mix up what the agent *says* it's doing with what it *actually* does. The room stays. It is:

* 🔒 **Append-only**: the broker can add and read events, never edit or delete them. When the room closes, the log is sealed.

* 🕵️ **Attributed and scrubbed**: every event carries the verified identity of its author (human, agent, or factory), and secrets are masked by [gitleaks](https://github.com/gitleaks/gitleaks) before anything is written.

* 🎮 **Steerable live**: you can leave an instruction for the next run, redirect the agent mid-flight (that's a *steer*), or approve a request (like a PR approval or a budget bump).

* 👥 **Shared**: a room hosts several humans and agents. Everyone can follow along and chat, but only one *driver* at a time can redirect the agent, and whoever guided a run can't approve its requests.

In the Web UI, the status banner summarizes the room in one line (when the task waits on a human, a **Needs you** card appears right beneath it), alongside the budget spent, the outcome card, and the run rail on the right:

{{< img src="maku-room.png" alt="A finished Maku room on Smana/maku-agent-ready-demo (#42 → PR #44): the top navigation bar (Rooms, Projects, Routines, Repositories), the “Done — merged by hand” banner, the budget spent ($0.19 of $5.10), the merge gate mode (review · unarmed), the Outcome card (4 checks passed, 2 runs, 8 min), collapsible implementer and reviewer rows with tool call counts and cost, the Runs rail on the right (implementer glm-5.4 and reviewer gemini-4-neon), and the one-line box at the bottom to add an instruction for the next run" width="1100" caption="The room from the real run shown in the intro video (#42 → PR #44): outcome, budget, per-agent breakdown, stage rail, and instruction box (try it in the [interactive demo](https://maku.build/demo/))." >}}
<br>

And when several tasks run side by side, the room list groups them by status (putting the ones that need your input at the top, alongside the **Projects**, **Routines**, and **Repositories** views):

{{< img src="maku-rooms.png" alt="The list of Maku rooms with the top navigation bar (Rooms, Projects, Routines, Repositories), the New task button, the Open and Closed tabs, the repository filter and search bar, above rooms grouped into Needs you (3), Running (2), and Waiting (3)" width="1100" link="true" caption="The room list: tasks grouped by status (`Needs you`, `Running`, `Waiting`), repository filters, and the `New task` button." >}}
<br>

### 🗺️ Beyond a single task: multi-repo Projects

When a change spans several repositories under the same GitHub owner, you don't have to babysit a chain of issues by hand. Since `v0.68.0`, a single handoff can create a **Project**—a multi-repository plan with a dedicated approval page, explicit step-by-step blockers, and **Start / Pause / Stop** controls sharing one budget ceiling.

If one repository needs a tagged release from another before moving on (`releases: "v*"`), Maku waits for that release to land and then hands the next step over to an agent automatically.

{{< img src="maku-projects.png" alt="A multi-repository Project detail view in Maku (Smana/maku-agent-ready-demo#53): progress (0 of 2 done, 1 needs you), shared budget spent ($0.06 of $10.20), Pause project button, Approve pull request #55 banner, and ordered steps across maku-agent-ready-demo#54 (Step 1) and image-gallery#99 (Step 2 waiting on Step 1)" width="1100" link="true" caption="A multi-repo Project (`/projects/<id>`): shared budget ceiling, `Pause project` control, and explicit cross-repository dependencies between `maku-agent-ready-demo` and `image-gallery`." >}}
<br>

## 🚪 Other ways in

Starting from my coding agent is my favorite way in, but it's not the only one. You can also kick off tasks from Slack or GitHub (the Web UI we just saw is mainly for following, steering, and approving rooms)—no matter how you start, the flow behind it is identical.

### 💬 From Slack

A quick message in a channel can become a task. Mention `@factory`, in your own words:

```text
@factory the install link in the README still points to the old page, it should target docs/install.md
```

Maku replies in the thread with a plan card:

```text
Plan for Smana/ai-native-ref (revision 1)
docs: the install link in the README is dead
Workflow  [ standard (implementer, reviewer) ▾ ]
Budget    up to $2.00
[ Confirm ]  [ Cancel ]
```

You adjust it by replying in the thread, then a maintainer clicks **Confirm** and off it goes. After that, Slack stays quiet: one message when the task starts, one if it needs you, one when the PR opens, and a one-line recap at the end (PR merged, cost, duration).

In `v0.68.0`, **Team rooms** also connect directly to Slack: `@mention`ing someone pings them in-place in a bound channel, or opens a 1:1 DM thread synced back to the room's Team tab (with a **Mute** button to step out). For private repositories, Maku posts a zero-metadata stub (*Lock 3*, Maku's private-repo chat fence) so no code or private context leaks into Slack. And the redesigned **App Home** groups everything you need to keep an eye on: **Needs**, **Open projects**, and **Open rooms**.

### 🐙 From GitHub

The classic route: write an issue, add the `factory/ready` label, and Maku takes it from there. A few labels let you control what happens next:

| Label | Effect |
| --- | --- |
| `factory/ready` | Hands the issue over to Maku |
| `workflow:careful` | Uses the `careful` workflow for tricky tasks |
| `factory/hold` | Freezes the merge |
| `factory/stop` | Halts the task immediately |

On the issue, Maku reports each step: the current run, the branch, the budget spent, and the link to the room.

## 🔄 Workflows and merge policies, in a nutshell

In the demo, two agents took turns, and the PR waited for me instead of merging on its own. Two mechanisms control that—and **the next post is all about them**.

### 👥 Workflows: who works on the task?

An agent that writes the code and then grades its own work quickly talks itself into believing it's done. So a **workflow** defines which roles take turns on a task:

* **`standard`**, the default workflow and the one from the demo: an **implementer** writes the change and opens the PR, then a **reviewer** goes over it with fresh eyes.
* **`quick`**: the implementer alone, for trivial changes.
* **`careful`**: the `standard` workflow, wrapped with a **scoper** that frames the task upfront (and asks a question if the issue is vague) and a **judge** that checks the acceptance criteria before the review.

To tune workflows without guessing, `v0.68.0` adds a **`/workflows`** page: you can inspect each workflow's stages in execution order with clear model labels, and try out a change with a cost estimate before committing any YAML. Each repository can also pick its own default workflow directly in `.github/maku.yaml`.

{{< img src="maku-workflows.png" alt="Maku's Workflows page (/workflows) showing stages in execution order, model labels, and budget caps for quick (up to $5.10), standard (default in 8 repositories, up to $5.10), careful (up to $13.60), and thorough (up to $13.60), with “if it fails” escalation arrows and “yours” badges marking platform overrides" width="1100" link="true" caption="The `/workflows` page: ordered stage flows, model labels, cost ceilings, fallback escalation, and `yours` badges marking platform-level customizations." >}}
<br>

<center>
<video width="540" autoplay loop muted playsinline>
  <source src="maku-workflows.mp4" type="video/mp4">
  Your browser does not support video playback.
</video>
</center>
<center><i>The workflow picks the roles; the merge gate judges the diff.</i></center>
<br>

{{% notice tip "What about a complex task?" %}}
The factory isn't limited to small fixes. For a new feature, everything hinges on a **well-written issue**: clear specs and verifiable acceptance criteria. With `careful`, the scoper uses them to scope the work, the judge to check the result, and the team follows it all in the same room.
{{% /notice %}}

### 🚦 Merge policies: who gets to merge?

By default, a maintainer merges. In my setup, I turned on the `approveToMerge` option: **my approval of the current commit is enough**, and the *merger* GitHub App does the rest. In the demo, a policy already covered this kind of docs fix, but it's still in `shadow` mode. In `live` mode, it would have auto-merged; here, I still made the final call.

Auto-merging has to be earned. A `MergePolicy` describes a class of low-risk changes (fixing docs, for instance): allowed files, diff size, green CI, and the reviewer's verdict. Maku ships **5 catalog merge policies** out of the box (with `deps-minor` and `observability-rules` added in `v0.68.0`)—each platform picks which ones to enable and can layer in its own custom policies—and every policy moves through stages:

1. **`shadow`**: the policy watches. It records what it *would have* decided, but a human still merges.
2. **`live`**: once it has enough good decisions under its belt, you promote it by changing one line. From then on it merges on its own, with a daily cap.
3. **Back to square one**: at the first incident, a circuit breaker shuts the lane down and hands control back to humans.

{{< img src="maku-repositories.png" alt="Maku's Repositories view listing eight repositories with their live and shadow policy counts, 30-day autonomous and after-approval merges, and the next promotion step, above the platform's active eight-policy catalog (alert-rules, dead-links, deps-minor, deps-patch, docs, docs-links, kb-entries, and tested-fix)" width="1100" link="true" caption="The `Repositories` view (`/policies`): shadow and live merge policies per repository, progress toward promotion, and the active policy catalog on my cluster (combining Maku's built-in policies with `ai-native-ref`'s custom ones like `alert-rules` and `tested-fix`)." >}}
<br>

### 🧹 Upkeep routines and read-only probes

Not every task starts from a human prompt. Maku also ships **11 starter catalog routines** for recurring maintenance (`v0.68.0` adds `ci-optimize`, `tests-coverage-gaps`, `codegen-drift`, and `vuln-triage`), alongside **6 turnkey read-only `actions-findings` probes** that run on GitHub Actions and surface issues without modifying code.

On `Smana/maku`, I dogfood 4 of those probes—on its very first run, `probe-ci-audit.yaml` immediately flagged two uncached CI jobs taking 11–24 minutes on `main`. That's the kind of quiet drift you rarely notice until someone (or a scheduled probe) points at it.

## 🧭 Running it yourself

**Maku stands on its own.** Bring a Kubernetes cluster and a Helm chart, and plug in what you already have—your OIDC provider, PostgreSQL, and CNI. You don't have to adopt my stack at all. And for a first try, `task demo` brings the whole thing up on a laptop in about 15 minutes (in `pod` mode, without Agent Substrate or gVisor, against a public repo, using your own model API key).

In my case, I've split things across three repositories (covered in the [previous post](/post/series/agentic_ai/agent-factory-1-overview/)):

* **[`maku`](https://github.com/Smana/maku)**: the controller and its charts, the part you install.
* **[`ai-native-ref`](https://github.com/Smana/ai-native-ref)**: my factory configuration (budgets, allowed models, policies). It lives in its own repository, **out of the agents' reach**.
* **[`cloud-native-ref`](https://github.com/Smana/cloud-native-ref)**: the cluster that hosts it all.

That's one way to do it, not a requirement.

{{% notice tip "Looking for a partner 🤝" %}}
I've put a lot of time into this project (and quite a few tokens 😅). Next, I'd like to put it to the test in the real world: I'm looking for a **partner company** willing to try it with its teams, on real use cases. If that sounds like you, get in touch!
{{% /notice %}}

## 💭 Final thoughts

At first, all I wanted was a small web interface to launch agents in sandboxes and keep a record of what they did. Then I got hooked, one thing led to another, and it grew into the Agent Factory, with Maku at its heart.

My north star hasn't changed, though: it has to feel **natural for the developer**. Whether you start from Claude Code, OpenCode, a Slack thread, or a GitHub issue, all the security machinery stays backstage, and the human keeps the final say where their judgment matters. The architecture keeps getting leaner along the way, too: `v0.68.0` retired the older `coordination` mechanism in favor of **Projects**—fewer overlapping concepts to explain and maintain.

A few things to keep in mind:

* Conversational planning on private repositories is opt-in (it requires an `internal` planner route and explicit acknowledgement; otherwise file the issue directly or use structured handoff).
* Approve-to-merge is opt-in (off by default).
* For now, I'm the only maintainer using it day to day.
* The cost of a task depends heavily on the model you pick.

In the next post, we'll take a close look at **workflows** and **merge policies**: how the roles hand off to each other, and how a policy earns (or loses) the right to merge on its own.

## 🔖 References

* [`maku`](https://github.com/Smana/maku): the repository · [website and docs](https://maku.build/) · [architecture](https://maku.build/docs/concepts/architecture/) · [installation](https://maku.build/docs/install/) · [laptop quickstart](https://maku.build/docs/get-started/quickstart/) · [user guide](https://maku.build/docs/use/) · [status and roadmap](https://maku.build/docs/status/)
* [Overview video (on maku.build)](https://maku.build/) and [interactive demo: a full recorded run and its room to explore](https://maku.build/demo/)
* [`ai-native-ref`](https://github.com/Smana/ai-native-ref): the reference deployment · [documentation](https://airef.ogenki.io/) · [Maku on Cloud Native Ref](https://airef.ogenki.io/docs/maku-deployment/) · [deployment status](https://airef.ogenki.io/docs/status/)
* [ADR-0057: why `ai-native-ref` has its own repository](https://airef.ogenki.io/docs/decisions/0057-ai-platform-own-repository/)
* [Agent Substrate](https://github.com/agent-substrate/substrate) ([sandboxing in Maku](https://maku.build/docs/concepts/sandboxing/)) · [gVisor](https://gvisor.dev/) · [Kata Containers](https://katacontainers.io/) · [agentgateway](https://agentgateway.dev/) · [OpenHands](https://github.com/OpenHands/OpenHands) · [gitleaks](https://github.com/gitleaks/gitleaks) · [Model Context Protocol](https://modelcontextprotocol.io/)
