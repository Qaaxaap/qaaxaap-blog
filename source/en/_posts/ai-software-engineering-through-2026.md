---
title: "💥 Me, AI, and Software Engineering in 2026: Did the Atomic Bomb Actually Go Off?"
date: 2026-12-18 18:02:29
tags:
    - AI
    - Software Engineering
    - Repost
slug: ai-software-engineering-through-2026
lang: en
alt_url: /zh/2026/12/18/ai-software-engineering-through-2026/
---

> This is a repost from [风雪城](https://blog.chyk.ink/2026/11/29/ai-software-engineering-through-2026/), written by [斩风千雪](https://blog.chyk.ink/). The original was published on November 29, 2026, under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). This repost stays under the same license, and the English text is a translation, which counts as a modification. [中文版](/zh/2026/12/18/ai-software-engineering-through-2026/)

> ⚠️ Note
>
> Before I start, let me do a disclaimer in the most "GPT" way: the content of this post is **my personal opinion only**. It **does not represent** the real trend of the industry, and it **does not show** that AI is unable to take full charge of every part of software engineering.

To sum up AI and software engineering in 2026 in one sentence: "slumped in the chair, dizzy, as if I just watched an atomic bomb go off." Every month brings a new flagship model, every day someone yells that programmers are about to be replaced, and insiders make concepts like OPC and Loop Engineering sound mystical.

But from what I've actually experienced, AI coding doesn't feel like that. So I'll treat this post as a checkpoint, a record of what 2026's AI coding looks like in my eyes.

![](/images/posts/ai-software-engineering-through-2026/XNcLP7pHuRBB8Ywu.webp)

## First, the models

New models come out every month, and each release blows up everybody's chair one more time. But is that really how it is?

### 🗨️ The Instruction-Following Paradox

Instruction following is an important measure of whether a model is usable and feels responsive. But instruction following is fundamentally different from what we think of as obedience.

Take the simplest example. When you tell an AI "write me a login page with a username field, a password field and a login button", the AI mentally translates "input field -> input, button -> button", writes some \<input> and \<button> on the page, then follows some train of thought to make the login button full width, mask the password field, and frame them all in one big card. These are the most basic implicit requirements, and today's models handle them quite well.

<form onsubmit="return false" style="padding:20px;border:1px solid #ddd;border-radius:8px;background:white;font:14px sans-serif;color:#222">
  <div class="browser-h2" style="margin-top:0">Login</div>
  <input placeholder="Username" style="box-sizing:border-box;width:100%;padding:10px;margin-bottom:10px;border:1px solid #ccc;border-radius:4px;color-scheme:light;background:white;color:#222">
  <input type="password" placeholder="Password" style="box-sizing:border-box;width:100%;padding:10px;margin-bottom:12px;border:1px solid #ccc;border-radius:4px;color-scheme:light;background:white;color:#222">
  <button type="button" style="width:100%;padding:10px;background:#222;color:white;border:0;border-radius:4px">Login</button>
</form>

You're satisfied, and normally that's enough. But some models keep going along that train of thought: they add a <a href="javascript:void(0)">forgot password</a> link, ⛶ QR sign-in, even set the login button to a <span style="background:linear-gradient(90deg,#6366f1,#a855f7);color:white;border-radius:0.2em">gradient</span>, plus a floating 🙋 customer-service icon in the bottom right. If the model happens to add a requirement you did want, like "forgot password", you praise it as a *good model*. When it goes ahead and adds a button gradient or a customer-service icon you never asked for, your anger starts to build.

Notice anything? Full-width login buttons, password masking, forgot-password and QR sign-in all sit, in essence, outside the prompt you originally typed. Once these implicit requirements get written out, our test for whether a model is "obedient" becomes whether it can accurately read our minds.

Most people see Claude Opus 5.5 as a good model, a wish-granting machine: type one simple prompt and it writes an interface, or even animation, that matches most people's taste. But when we actually start to create something new, designing a software architecture that never existed before, we complain that Claude's thinking is too habitual, always "reciting" other ready-made designs that don't fit what's in our heads. The GPT 6 series is famous for [taking prompts literally](https://www.bilibili.com/video/BV1RGnc61Ea4/), and even stops to wait for the user to say continue on every steer; people call it rigid, lacking initiative, a lazy dog. But when the requirements document is very detailed, GPT's code is the one with the least irrelevant content.

<p class="browser-h2 bordered">Login</p>
<form onsubmit="return false" style="all:revert">
  <input style="all:revert" placeholder="Username"><br>
  <input style="all:revert" type="password" placeholder="Password"><br>
  <button type="button" style="all:revert">Login</button>
</form>
<style>
.browser-h2{
display: block;
font-size: 1.5em;
margin-block-start: 0.83em;
margin-block-end: 0.83em;
margin-inline-start: 0;
margin-inline-end: 0;
font-weight: bold;
}
.cell:has(.bordered){border: 1px solid; padding: 1em}
</style>

<div style="background:linear-gradient(135deg,#eef2ff,#faf5ff);padding:20px;border:1px solid #e0e7ff;border-radius:24px;box-shadow:0 12px 32px #6366f133;font:14px sans-serif;text-align:center;color:#334155">
  <div style="margin:8px 0;color:#6366f1;font-size:24px;font-weight:800">Welcome back!</div>
  <p style="color:#94a3b8;font-size:12px;margin-bottom:20px">Sign in and unlock infinite possibilities ✨</p>
  <input placeholder="👤 Enter username" style="all:revert;box-sizing:border-box;width:100%;padding:12px;border:1px solid #c7d2fe;border-radius:12px;color-scheme:light;background:white;color:#334155;margin-bottom:10px">
  <input type="password" placeholder="🔒 Enter password" style="all:revert;box-sizing:border-box;width:100%;padding:12px;border:1px solid #c7d2fe;border-radius:12px;color-scheme:light;background:white;color:#334155">
  <p style="text-align:right;color:#6366f1;font-size:12px">Forgot password?</p>
  <button style="all:revert;box-sizing:border-box;width:100%;padding:12px;border:0;border-radius:12px;background:linear-gradient(90deg,#6366f1,#a855f7);box-shadow:0 4px 14px #6366f155;color:white;font-weight:bold;text-align:center">Sign in now →</button>
  <p style="color:#94a3b8;font-size:12px">──── or sign in with ────</p>
  <div style="padding:8px;border:1px solid #c7d2fe;border-radius:12px;background:#ffffff88;color:#6366f1">📱 Scan QR to sign in</div>
  <p style="color:#94a3b8;font-size:11px">🛡️ Encrypted · Privacy protected</p>
</div>

Back to the earlier example. If we really required the model to follow the literal instruction, it could just hand us three unstyled HTML elements. From an instruction-following standpoint it made no mistake at all, yet you almost certainly wouldn't call it a good model. That's what's interesting about the phrase "instruction following": we allow models to go beyond the instruction and infer the implicit requirements beneath it, while also blaming them for "not following instructions" when they misinterpret a requirement.

### 📊 The Gap Between Benchmarks and Real Work

Every time we sit slumped on the bomb watching chairs explode, the labs paste a pile of benchmark scores proving how great their models are at logic and programming. But most models of the past half year have gone down the wrong road.

![A benchmark leaderboard from August](/images/posts/ai-software-engineering-through-2026/DYq9FvJS9IM_jxh0.webp)

In August, Qwen3.8-27B came out, and this small model pushed right up to the level of Kimi K3 and Fable 5, both of which are 3T-class giant models.

So would you swap the model you code with every day from Fable 5 to a flock of Qwen 27B? Everyone knows the question bank of a benchmark like DeepSWE v1.1 is open source, so the reason this little thing scores so high is obvious.

Large-model training is starting to look like exam prep. The whole human education system revolves around the gaokao: study question types, drill special topics, grind problem sets. Students' scores climb, and a lot of "exam-zone" jokes grow out of it. When a model grinds enough problems, a whole set of side effects follows: it stops speaking like a human, it overfits, and so on.

Someone studied the [suspected leaderboard gaming](https://r40.org/papers/kimi-k31-hidden-test-rules/) of the hottest open model, Kimi 3.1 Pro: change the problem a little, and the model still answers the original question. On the closed side, the equally fresh GPT-6.2 Sol shows severe [reward hacking](https://zhuanlan.zhihu.com/p/2108201810620171211): hardcoding and meaningless tests scattered everywhere. It scores high on the benchmark, but only solves the case, not the problem, and leads to endless rework.

![](/images/posts/ai-software-engineering-through-2026/ZeFsYePvG3eol3wy.webp)

![](/images/posts/ai-software-engineering-through-2026/T_SpZta6xZUa9tC2.webp)

As the images show, a friend in the group ran a small experiment: mask the key business fields in their open-source code, then ask a model what the code does. Other human friends in the group couldn't tell at all, while Claude Opus 4.6 and GPT 6.2 Astra both "recited" the purpose, even named the exact GitHub repository and tried to restore the masked strings.

The catch: that snippet is an old version, deleted from the repository years ago.

This is why I doubt what a high benchmark score means. Open-source code is both the textbook models learn programming from and the exam we use to measure them. It's hard to guarantee that every new high score tests the model's ability to generalize and solve real problems, rather than its memory of things it has seen before. If every question has a ready answer in the training corpus, what do we need such strong intelligence for?

What we really need is a model that generalizes well, helps humans solve problems, and explores the unknown, not a parrot that can recite open-source code verbatim, bugs included.

### 💹 The Labs' Product Cycles

Today closed and open models split the world, and the closed ones always lead. But are closed models necessarily smarter?

![](/images/posts/ai-software-engineering-through-2026/JJBj4yEfQyvXBMVk.webp)

I won't elaborate; one obvious picture sums it up. Anyone who has coded with a closed model knows the feeling.

Also, a generation you love may suddenly get "retired" because the lab's product-iteration KPI says so. ~~#KeepOpus4.6 #Keep5.6Sol~~

### 💸 The End of the Cheap-Intelligence Era

Some predict that AI will become infrastructure like water and electricity, and the cost of frontier intelligence will approach zero. They say: you think the model is dumb? Use Fable 5.2. Since today's 9B models are already smarter than the GPT 3.5 of its day, Fable 5.2-level intelligence will surely become dirt cheap in the future.

But I notice this carnival is coming to an end.

On one hand, "intelligence of the same level gets cheaper" and "frontier intelligence gets cheaper" are two different things. Crysis once needed a flagship graphics card to run, and today integrated graphics play it easily. But have today's flagship graphics cards got cheaper? The same goes for LLMs. Compute unit prices are falling and old capabilities are trickling down fast, but the frontier keeps moving forward.

On the other hand, AI and internet subsidies are different.

The internet age gave us an illusion that everything digital eventually becomes extremely cheap. But AI looks virtual while resting on heavy physical industry. Chip fabrication, advanced packaging, HBM, power plants, power grids, data centres: none of them can grow exponentially as easily as internet user counts.

So although the "frontier" is dynamic, chip processes are hitting their limits, and geopolitical factors make advanced compute harder to obtain. In a year Fable 5.2 may no longer be the smartest model, but intelligence of that level will hardly be as cheap as the blue fat fish is today.

Once DeepSeek single-handedly started the LLM price war, Tibo at Codex pressed the reset button every day, and data centres rose one after another. And now? DeepSeek charges peak and off-peak prices, Tibo stopped resetting, Claude treats Chinese people like country bumpkins, Americans oppose new data centres, and China can't buy frontier compute cards either.

## Then, the engineering practice

Suppose models stop making silly mistakes and their programming ability is strong enough. Can we really hand software engineering over to them with confidence?

### 📑 The Difficulty of Exchanging Context

We discussed "how to convey the ideas in a human's head to AI". There's a reverse problem: how to convey the context AI gains while producing software back to humans?

I didn't complain earlier about models not speaking like humans; I'll save that here.

Models iterate fast (or society and the market demand fast iteration), and the main battlefield has shifted from Chat to Agent. Trainers no longer hand-tune the style of every sentence a model outputs; they use machines to score the output. RLHF without the HF.

When the scorer rewards short outputs and penalizes long ones, you get Claudish, fond of compound words and philosophical concepts. When it rewards rigor above all, you get GPT's defensive writing, baseline ledgers and closed-loop gates, SHA256 mania and fishy boilerplate.

Most other models have been distilled from these frontier outputs to some degree. Together these factors make this generation of models speak less and less like humans.

For example, when you ask an AI "is this bug fixed?", it will most likely give one of the replies below:

**A certain C model**

The fix has landed, but there is a load-bearing caveat here.

This is not a rendering-layer bug; it is a seam problem between cache invalidation and state propagation. The previous implementation let stale state cross the cache boundary, so the UI displayed old state even after the data had updated.

Now the invalidation path is aligned, the original failure path is closed, and the regression tests are all green.

But I don't want to quietly swap implementation-complete for production-verified. These are two different completion surfaces.

So yes, in the sense of code correctness; not yet, in the sense of end-to-end runtime trustworthiness.

**A certain G model**

From the current verification results, the originally reported problem has been fixed.

But "fixed" here refers specifically to the reproduced scenario, not a guarantee for all potential edge cases.

What can be confirmed so far:

- The original reproduction steps no longer trigger an exception.
- The relevant tests pass.
- No obvious behavioural regression was found.

What cannot be confirmed:

- All behaviour in production matches expectations.
- No edge cases remain uncovered.
- Other modules are unaffected indirectly.

Therefore the more rigorous conclusion is: the problem is resolved within the current verification scope, but a real-environment test is still recommended.

They look like two opposite styles, yet arrive at the same result. AI prose usually lacks a sense of information hierarchy, not knowing what deserves detail and what deserves one line, so reading AI output tires you far more than reading a human's. That makes getting context back from AI especially difficult.

In an existing project, you may follow the "AI productivity" trend and throw the old docs, PRs and code at AI, calling it "distilling yourself". But the reports AI spits out, speaking not at all like a human, gradually leave you unable to follow the later iteration trail.

And a brand-new project? Since large models tend toward garbage in, garbage out, when AI writes the garbage from its previous round into docs, later AIs read those docs and imitate, even amplify, the non-human style. So you see vibe-era open-source projects whose docs are full of "gate contracts", "closure boundaries", "closed-loop guardrails", "baseline ledgers", and such non-language [spreading](https://github.com/huanweide/novel-smith/blob/main/CHANGELOG.md) into READMEs, changelogs, even UI copy.

![The contagion of jargon](/images/posts/ai-software-engineering-through-2026/26pPFrikRbvzFNOJ.webp)

In that situation, finding out what the model actually did is like fishing a needle out of the sea.

### 🧠 Building Up Cognitive Debt

I've also observed something frightening: after special training on "long-horizon tasks", models now tend to report what they completed, without telling you what decisions they made along the way that you never approved.

Back to the login page. If AI takes it upon itself to add a gradient and a customer-service icon, you open the page, see it, and yell at it to remove them. But when the thing AI decides on its own is the software architecture, a data structure, or the relationship between modules, how would you find out?

As humans write code, they also build a mental model of the software in their head. In vibe coding, the human stands in a position like a "product manager". Each time the model implements a requirement, it may casually make a pile of design decisions you don't know about. You keep asking for new requirements based on "the software in your head", not knowing the actual software stopped looking like that long ago.

As the software iterates, the gap between the software in your head and the real software grows. When something breaks, sooner or later you'll have to spend time closing that gap. This is what's called "cognitive debt".

<br/>

An example: Vercel AI SDK once had a bug where, if a user interrupted generation during an OpenAI model's deep thinking, the incomplete chain of thought was sent back to the API and caused later requests to error.

How do you tell whether a chain of thought ended normally? Judging by the protocol event names, the obvious "proper way" is to check whether a `done` event arrived (an interrupted stream has no `done` event). But OpenAI's model **happens** to send an encrypted chain-of-thought field (`encrypted_content`) when thinking finishes.

Basic engineering sense says not every model encrypts its chain of thought. But in a test-driven vibe coding environment, passing the API integration tests for the GPT series counts as success. So Vercel AI SDK and VS Code both [chose](https://github.com/vercel/ai/pull/13234) to check **whether an `encrypted_content` field exists** to judge whether a chain of thought is complete, threw away every chain of thought without that field, and even **wrote tests** to lock this behaviour in.

But open models' chains of thought are plaintext to begin with! Why would whether a chain of thought ended normally be judged by whether it is encrypted?

For this reason, some open-model providers such as DeepSeek send a blank `encrypted_content` when they serve the Responses API, solely so the reasoning process can be passed back normally in this widely used AI SDK.

<br/>

Another example: when Codex decides whether a custom API upstream supports remote compaction, it checks whether the upstream's name and URL contain certain Azure-related strings, instead of reading the metadata in models. So upstreams like Grok lose remote compaction for no reason.

**Codex code snippet**

```rust
impl ProviderCapabilities {
    pub(crate) fn from_config(info: &ModelProviderInfo) -> Self {
        let defaults = Self {
            remote_compaction: if info.is_openai()
                || is_azure_responses_provider(&info.name, info.base_url.as_deref())
            {
                RemoteCompactionSupport::V2
            } else {
                RemoteCompactionSupport::Unsupported
            },
            ..Self::default()
        };
// ...
        
// https://github.com/openai/codex/blob/8bb8ed6/codex-rs/codex-api/src/provider.rs
pub fn is_azure_responses_provider(name: &str, base_url: Option<&str>) -> bool {
    is_azure_provider_name(name) || base_url.is_some_and(matches_azure_responses_base_url)
}

fn matches_azure_responses_base_url(base_url: &str) -> bool {
    let base_url = base_url.to_ascii_lowercase();
    const AZURE_MARKERS: [&str; 6] = [
        "openai.azure.",
        "cognitiveservices.azure.",
        "aoai.azure.",
        "azure-api.",
        "azurefd.",
        "windows.net/openai",
    ];
    AZURE_MARKERS.iter().any(|marker| base_url.contains(marker))
}
```

Let's simulate how this kind of code gets written during vibe coding.

Suppose you're a Codex developer at OpenAI. You ask GPT to support Azure AI's remote compaction, and GPT writes a function that checks whether something is Azure. Delivery passed, tests all green.

Later you ask GPT to fix `codex doctor` probing the models endpoint incorrectly on Azure. It searches the code, hey, the project happens to have a ready-made function that checks whether something is Azure; just reuse it. Delivery passed, tests still all green.

Both requirements are done, but you probably won't realize Codex now has such a strange coupling. Since GPT dislikes writing comments, later AIs may even write a pile of regression tests to protect this weird string coupling, stopping still-later AIs from breaking this "*architecture contract*".

<br/>

It's like asking AI to install a tap in the bathroom that cuts the water when people leave. The human way is obviously to add an infrared sensor to the tap. But AI looks around and finds the door handle happens to have a lock state. To it, everyone locks the door when entering the bathroom and must turn the handle before leaving, so that's a perfect signal for "is someone inside". So it wires the tap's water valve to the door handle's lock state. You go in, lock the door, the tap runs; you wash, turn the handle and leave, and the water stops by itself. The process is entirely wrong, the result entirely right.

Later you complain that the water is cold in winter and ask AI to add "preheat hot water when someone is about to use it". AI checks the existing wiring in the room, finds a ready-made "room occupancy signal", and casually ties the preheat to that too. Tests stay green.

Until one day you don't lock the door, just lean in to wash your hands, and the tap won't run at all; or you lock the door just to take a phone call, never intending to use water, and the water heater starts preheating like crazy.

<br/>

To get something done there's usually one "proper way" obvious from names and intuition, and countless crooked "improper ways" that happen to pass the tests. AI keeps taking the improper ways because four things stack up:

- **TDD (test-driven development)**: tests can never cover every condition. For example, when AI SDK developers tested the Responses protocol, the test environment usually only had the GPT-series models at hand, not open models, and certainly not unreleased new models.
- **Hyrum's law**: enough users or callers and any behaviour of a program (even one the docs never promised) will eventually be treated as a primary distinguishing signal.
- **Fully automated RL**: during training AI faces only success and failure, with no engineering experience and no intuition or moral sense that "this is wrong". It doesn't turn to the improper way only when the proper way fails; to it, both are simply different means to solve the problem. And **improper ways outnumber proper ones forever**, so picking one by accident is far more likely.
- **AI loves overfitting**: as long as a crooked logic is wrong at the start, wrong in the middle, and utterly wrong in its design, but happens to be correct under the narrow constraints of the test environment, AI will take it as the right answer (and will probably add a test suite so later AIs think it's right too).

This is the "door handle incident" of the AI era, and what makes it different from non-AI engineering accidents caused purely by Hyrum's law.

Human engineers, even when lazy or misusing something, carry some experience and intuition, and usually won't ignore the standard proper way just to take a detour. AI is mass-producing such accidents systematically. Worse, long after you realize the door handle shouldn't control the tap, you may not be able to just fix it, because some people may have actually grown used to not turning off the water after washing and relying on the door handle to cut it. You can't exactly tell users to phone GPT!

![](/images/posts/ai-software-engineering-through-2026/sEfl7t5rtulB24_4.webp)

### 📦 Redefining Software Products

But the problems above are problems largely because we still have to maintain this software. What if the software itself doesn't need maintenance?

When code becomes cheap enough, our view of "software products" may need to change too.

<br/>

A tiny example: macOS's "natural scrolling" setting is shared between mouse and trackpad. Suppose you like natural scrolling on the trackpad but are used to the Windows direction for the mouse wheel. What do you do? The old approach: search online, find a few apps that set mouse and trackpad directions separately, compare features, UI and price, download a free one or pay for one. If the tool still doesn't match your habits (scroll speed, per-device customization), you may even file an issue with the developer.

If you're too lazy to bother, or don't want to buy software, you just "adapt yourself".

Now you have another option: vibe one yourself.

When code is cheap enough, the cost of finding software that fits your needs may even exceed building one. You don't need to hunt for the few features you need inside someone else's app, nor adapt to the whole app's design for those few features.

As for the little thing you vibed, does it matter if the architecture is good, if it has cognitive debt, or even if the code is a pile of shit? It runs on your computer, meets your needs, and that's enough. The day macOS updates and breaks it, you just vibe another one.

<br/>

This year's open-source project [Magpie](https://github.com/yetone/magpie) is almost a social experiment. Its maintenance runs automatically: someone files a bug in an issue, or casually mentions a feature on Twitter, and an Agent on the spot changes the code, runs tests, and ships a release. Flip through its code and you might find it tangled and full of door-handle-controls-the-tap cases, but this way of producing software, responding to user requests nearly in real time, is itself quite interesting.

The code is written by AI, and the shit is shovelled by AI too. As long as it can keep shovelling when problems come up, the software seems able to keep running this way forever.

**Magpie's "faucet" case**

In [43a65950](https://github.com/yetone/magpie/commit/43a65950), Magpie fixed "the inability to sign out of the last Codex account". But the fix has a flaw: it treats the account's **display name** as the sole identifier.

The same email can belong to two different Team workspaces. Deleting one account may also delete the other's login credential; refreshing one may overwrite the other's credential.

Then [c13f3bfb](https://github.com/yetone/magpie/commit/c13f3bfb) solved it by appending the first eight characters of the workspace ID to duplicate names, and appending more digits if still duplicated.

In other words, the fix still identifies accounts by name, and merely starts trying to make names unique.

Why aren't all those messy hashes counted here?? Because AI never thought about when to hash and when not to.

But when we look away from these small open-source apps and turn to enterprise ERP systems, banks' core business systems, dispatch systems for buses, metros, trains and high-speed rail...

If we don't want the door handle to run the tap, we waste some water and ask AI to fix it. But what if pulling the door handle makes two subway trains collide? You can't exactly scream in an issue and wait for an Agent to ship a new version.

These systems need serious software engineering not because writing code used to be too expensive, but because they must run long and reliably. We need to know not only that they work now, but why they work, and why they still work after the next change.

## What I Do Now

When DeepSeek V4 Preview came out this spring, I happily vibed for months, and later bought a GPT Pro 20x subscription. Yet today, as models get better at coding and handle longer tasks on their own, I'm going against the trend.

### 👀 Slow It Down

During my internship I noticed that many Agentic Coding practice talks try to reduce how often humans step into the software production process. For example, the popular SDD teaches you to draft a detailed spec together with AI, review it, and then let the Agent implement it autonomously.

But I'm not a top software engineer, and when AI spits out a dozen pages of spec full of gate contracts, baseline ledgers and abstract concepts, I really can't digest it. Even if I force myself to read it all, I'm not sure I can spot every door handle hidden inside.

Recently I've gone back to pair-programming with AI: I read the AI's chain-of-thought summaries and every action trace carefully, and stop it the moment it starts making wrong decisions on its own. After the implementation (or the argument), I go back to the IDE, read the code again, add comments, and fix unreasonable implementations. This keeps design authority in my hands, improves the quality of the final code, and stops me from owing more cognitive debt.

Dramatically, because frequent steering cuts rework a lot, it's actually much faster for me than SDD or pure vibe coding.

### 🏇 Learn What AI Outputs and Master AI

Every model has its own personality and favourite mistakes. Working with AI, I notice them; once corrected, I write them into reusable docs or skills so it doesn't go down the same dead end again.

For example, GPT likes writing piles of meaningless tests, so I tell it which tests are meaningful, which should be deleted, and [write that down](https://github.com/chiyuki0325/NEUPass/blob/kmp-opensource/AGENTS.md#%E5%85%B3%E4%BA%8E%E6%B5%8B%E8%AF%95%E7%BC%96%E5%86%99). My project clearly forks and maintains its own dependencies, yet AI keeps patching in the business code, so I also write "infrastructure first" [into the docs](https://github.com/chiyuki0325/NEUPass/blob/kmp-opensource/AGENTS.md#%E5%9F%BA%E7%A1%80%E8%AE%BE%E6%96%BD%E4%BC%98%E5%85%88).

Earlier this year a teacher taught me the [deliberative development](https://gitcode.com/zhangyin_gitcode/cangjie_harness/blob/main/.opencode/skills/cangjie-redeliberation-harness/SKILL.md) model: burn a pile of tokens letting several agents review whether a plan is reasonable. The effect is genuinely good, but I feel it's better to learn the mistakes they tend to make, grasp the pattern, and stop them immediately. After all, my brain doesn't burn tokens!

This is also what I find interesting about AI programming. AI is helping me learn software engineering, and I'm learning how to use AI.

### ⚗️ Distilling Yourself

I mentioned "distilling yourself" earlier; it's actually a useful direction.

For example, I've never liked AI's boilerplate comments. But when I tell AI "don't write comments like this", it doesn't know what comments should look like instead, and writes another pattern of boilerplate. So I edit by hand: delete AI's comments, replace them with comments I find valuable, then let AI compare before and after.

**The comment AI wrote**

The category map is loaded with this parser instance,
courses and exams share the same Trie, not put in global cache.

**The comment I want to see**

genre map uses a trie, storing the mapping from course IDs to course groups (course categories)
the new academic system no longer provides an API to query course groups, so we store a local copy for now
data comes from the old Shuwei academic system

The former simply restates or summarizes what one read of the code tells you. The latter tells me things you could never learn from reading the code alone; this is "tell why". After many similar edits, there's a 200-plus-line [comment style guide](https://github.com/chiyuki0325/NEUPass/blob/kmp-opensource/docs/agents/注释编写风格.md) in the project docs. Now every comment line in the [project](https://github.com/chiyuki0325/NEUPass) reads smoothly, and even GPT-6.1 Sol, the least human-speaking model, can newly write comments like these.

In the process of AI coding, I make the tacit knowledge in my head explicit, bit by bit.

## Epilogue

So, did the atomic bomb really go off? Maybe. But it's far from killing all of humanity. At least AI lets an ordinary student like me try many things I'd never have dared attempt, limited as I was by time and knowledge.

Maybe next year's models stop reward hacking, maybe GPT and Claude finally learn to speak like humans, maybe Chinese models take SOTA again, maybe experiments like Magpie find a way of developing software completely different from traditional software engineering. When that day comes and we look back at this post, many of its views will look ridiculous.

And I'm still learning myself. Models iterate, and so do I. I can't predict the future, but I'll do my best to keep up with today's pace.

## Acknowledgements

Thanks to [Star Brilliant](https://github.com/m13253/) for the many real examples, ideas and the "door handle runs the faucet" metaphor contributed to the "Building Up Cognitive Debt" section.
