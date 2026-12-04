---
title: "Building a repeatable React Strict DOM migration with coding agents"
pubDate: 2026-12-04
description: "How we used coding agents to build a deterministic codemod, a porter instead of a port, so we could A/B test React Strict DOM in production while the code kept changing"
tags: ["ai", "codemods", "react-native", "stylex", "performance"]
---

In 2026 we tested whether React Strict DOM (RSD) could replace React Native for Web (RNW) on a production page at Indeed. To measure that fairly, we needed an A/B test that compared two implementations of the same page over several weeks while the page kept changing. That meant generating the RSD version from current source on every build.

We used coding agents to make that possible, but not by having them migrate files. We used them to build a porter instead of a port: agents improved a codemod, a deterministic program that rewrites source code, until it could convert the page by itself. The codemod produced the same output from the same input every time, so we could rerun it on every change, throw away the result, and regenerate it.

This post describes how that worked, what it cost, and why we deleted RSD in November anyway. The approach may be useful for any large migration you want to A/B test without freezing the code it migrates.

## Why RSD, and why ViewJob

RNW and RSD put their compatibility layers on opposite platforms:

| | RNW | RSD |
|---|---|---|
| Web | Implements React Native's API on top of the DOM. Styles are resolved at runtime. | Renders DOM elements directly. Styles compile to static CSS at build time with StyleX. |
| Native | Not involved; the app uses React Native directly. | Implements a web-like API on top of React Native. |

We expected RSD to be faster on web, mostly because its styles cost nothing at runtime. On native, RSD adds a layer that plain React Native code doesn't have, so it could be slower. We needed to measure both.

We chose ViewJob, the job details page, because it is relatively simple, gets a lot of traffic, runs on iOS, Android, and the web, and uses a large part of our mobile design system. It was big enough to show cumulative performance effects without migrating every surface first.

## Why a handwritten copy wouldn't work

A stable production A/B test was a hard requirement. ViewJob changed too quickly for a handwritten RSD copy to stay comparable over the six to eight weeks we expected the experiment to take. Every product change would have to be made twice, the copies would drift apart, and the comparison would start measuring the drift. If we couldn't generate the RSD version automatically, we would probably have dropped the experiment. The only alternative we considered, converting components one at a time in place, couldn't support an A/B test and would have been hard to undo.

Ideally, one source would have produced both builds. Most application code could be shared, but styling code couldn't: no style representation works unchanged through both React Native's `StyleSheet.create` and RSD's `css.create`. We ruled out two simpler options:

- **Swapping packages with bundler aliases.** React Native and RSD styles have different types and semantics, so code can't just resolve to a different package. Native also ships a single over-the-air bundle, so both variants had to coexist in one build, where the web page could load a separate bundle.
- **Hiding style creation behind the design-system API.** StyleX has to see style values at build time to compile them, and the two `create` functions return opaque references that can't be mixed. Wrapping them would have defeated the static analysis.

So we built RSD versions of our design-system components alongside the existing ones. At build time, a codemod copied ViewJob's source and rewrote it to use the RSD design system and RSD styles.

## Differences between React Native and RSD styles

The differences go well beyond renaming imports:

- RNW resolves every style at runtime, so React Native code never has to separate static styles from dynamic ones. StyleX compiles static styles at build time and needs dynamic values expressed separately, so the codemod had to decide which was which. (Going the other way would be much easier, since the codemod wouldn't need to trace where each style value came from to decide whether it was static.)
- React Native shorthands such as `marginHorizontal` need web equivalents such as `marginInline`.
- Transform arrays become CSS transform strings.
- `Platform.select` and other platform conditionals have to be resolved into something StyleX can analyze.
- Imported tokens and helpers have to be followed across files and folded into static values.
- Shadows use different property models.
- Focus, accessibility, disabled state, links, refs, and event shapes all differ across the platform boundary.

Expressions that React Native evaluates at runtime may not be legal in `css.create`. When we turned on real CSS extraction during development, the compiler rejected patterns the early codemod hadn't handled.

The codemod ended up working like a small compiler. It traced symbols across files, normalized platform expressions, split static from dynamic styles, resolved token chains, and stopped with an error when it found a pattern it couldn't convert safely.

Some things it couldn't convert at all. RSD has no equivalent of react-navigation or React Native's Animated API, so navigation and animation stayed on RNW, along with app registration and server rendering. Our strategy's ideal was a treatment bundle with no RNW in it. What we tested was a partial migration: the design system and styles on RSD, the app shell on RNW.

## Using agents to improve the codemod

Once we knew ViewJob needed a build-time transformation, we knew the codemod had to handle every pattern in the source, or the RSD build would break. The first version handled the patterns we already understood, and the source contained many more.

I wrote a hill-climbing harness to close that gap. Each iteration gave a coding agent a fixed objective, the current state of the codemod, and the validation commands. The agent changed the codemod to fix a class of failures, then the harness regenerated the RSD source and ran the checks. If the result improved and stayed correct, the harness kept the change. If not, it reverted the change and recorded what the agent had tried and why it failed, so the next iteration wouldn't repeat it.

```text
agent improves codemod
        ↓
regenerate RSD source
        ↓
build and validate
   ↙             ↘
accept          reject
   ↓               ↓
keep code       keep lesson
   └──────→ next iteration
```

Each iteration spent several minutes on generation and validation whether the agent fixed one call site or a whole pattern, so the harness pushed the agent toward the largest root cause it could plausibly fix. A fix in the codemod cleared every matching site at once and also covered future code with the same shape.

The harness decided which changes survived; the agent's own judgment didn't count. Once the codemod covered the whole codebase, we stopped using the harness. From then on, the codemod ran by itself on every build.

## Testing the generated code

A codemod that runs without errors has only shown that it recognized its input. We checked the output in layers:

- Codemod unit tests checked representative patterns.
- Type checks and builds caught illegal APIs, unresolved symbols, and styles StyleX couldn't compile.
- Component tests checked behavior such as press handling.
- Integration and end-to-end tests ran the generated ViewJob inside its host apps and pages.
- Screenshot and accessibility tests compared each design-system component with its RSD counterpart on web and native. A change to one side failed the test until the other side matched.
- Manual bug bashes compared both versions, which kept us from blaming RSD for bugs that already existed in the original.

We then ran the A/B test in production on iOS, Android, and mobile web for several weeks. On native, performance and business metrics were about the same as control. On mobile web, the RSD version had 23% more page loads that we classify as having good performance, mostly from lower Total Blocking Time. That fits what we expected from moving styles from runtime to build time.

## The cost

The analysis that made the codemod work also made it slow. At one point it rewrote 6,257 imports across 2,626 files, resolved 4,230 token chains, and generated 6,270 files. An optimized run still took about three minutes, and engineers felt that in their install and build times.

While the rollout was active, that cost bought early feedback. The codemod ran on every merge request, so a change that broke RSD failed while its author still had the context to fix it, before more incompatible code piled up.

## Why we stopped

The experiment worked. We stopped because of RSD's outlook. RSD had not published a release since January, a Meta engineer [confirmed in May](https://github.com/react/react-strict-dom/discussions/471) that several of the people driving it had left Meta, and the project had no clear maintenance or governance plan. Adopting a cross-platform foundation is a long commitment, and RNW was mature and meeting our needs.

In August we paused the rollout. In October we moved the codemod out of the merge-request pipeline and into a daily job. The daily job used no agents: it regenerated the RSD source and ran the RSD build and tests. When it failed, it opened a ticket, and a coding agent proposed a fix to the codemod, the RSD design system, or product source. A fix counted only when every RSD check passed, and a person reviewed and merged it.

By November, governance questions about RSD had gone [unanswered since May](https://github.com/react/react-strict-dom/discussions/471#discussioncomment-18240009), and it still had no new release. Expo had [taken on maintenance of RNW](https://github.com/necolas/react-native-web/discussions/2872), which was moving to the React Foundation. We didn't expect our position to change for at least six months, and keeping RSD meant making every design-system change twice. We deleted it: about 79,000 lines, including the codemod, the RSD design system, and its CI jobs. It can come back from git history if RSD's outlook changes.

## Reusing the approach

Coding agents are often used to port code: Geoffrey Huntley describes [porting a whole codebase with agent loops](https://ghuntley.com/porting/), and [Linear moved from styled-components to StyleX](https://linear.app/now/styling-linear-for-the-future-stylex) with a codemod for the easy cases and agents and people migrating the rest across more than 1,000 pull requests. Both change the source directly. We used agents to build a porter instead of a port. The agents worked on the codemod, and the codemod did the migration, which kept the RSD version disposable and easy to regenerate.

Three parts of this work don't depend on RSD:

1. Agents build a deterministic codemod instead of editing product code, and a harness decides which of their changes to keep. The harness is temporary; the codemod is what keeps running.
2. Layered validation compares the generated code with the original, down to screenshots.
3. The generated code stays disposable, so it can be A/B tested in production before anyone changes the real source.

Together, they let us test a migration in production while the source kept changing.

Our web design system is the most likely next use. Its styling is built on Emotion, which resolves styles at runtime. Moving it to StyleX would hit the same boundary we hit with RSD: selectors, responsive values, token lookups, and component overrides don't all map directly to styles StyleX can compile. The same approach could generate a StyleX version of the design system and the code that uses it, validate it, and A/B test it before switching.

That wouldn't make the migration free. Some old styling escape hatches have no good equivalent and need product decisions. But agents can turn each repeated fix into a codemod rule, and layered validation keeps plausible-looking output from passing as correct.
