# Ankit Das

**Fullstack Generative AI & Agentic AI Engineer**

I founded [LyraShield AI](https://lyrashieldai.com/) to help developers answer a question I run into when shipping AI-written code: **how do you know the fix worked?** I build tools that keep the evidence close enough for someone else to check the answer.

[Portfolio](https://www.ankitdas.site/) · [Résumé (PDF)](https://www.ankitdas.site/ankit-das-resume.pdf) · [LinkedIn](https://www.linkedin.com/in/defiankit/)

## Selected builds

### LyraShield AI

A scanner can flag a bug. Deciding whether it should hold up a release takes more: the finding, the evidence, and what happened when someone retested the fix. LyraShield keeps those three records separate. If the retest can’t settle it, the report says so.

[Explore LyraShield](https://lyrashieldai.com/) · [Read the case study](https://www.ankitdas.site/work/lyrashield) · [Browse the integration code](https://github.com/ecryptoguru/lyrashield-marketplace)

[![LyraShield demo workspace: a high-priority finding is queued for review while the evidence is still marked insufficient.](assets/lyrashield-review.webp)](https://www.ankitdas.site/work/lyrashield)

### Lyrafin AI

What does a neutral market score hide? In the walkthrough below, the average is 48 out of 100, but 13 sectors lean defensive and six lean risk-on. Lyrafin computes its six factors first; the AI explains where the signals agree and where they pull apart.

[Explore Lyrafin](https://www.lyrafinai.com/) · [Watch the narrated walkthrough](https://www.ankitdas.site/work/lyrafin#research-films) · [Read the methodology](https://www.lyrafinai.com/methodology/)

[![Lyrafin research notebook: the sector pulse chapter breaks a neutral average into its underlying market signals.](assets/lyrafin-sector-pulse.webp)](https://www.ankitdas.site/work/lyrafin#research-films)

## Open-source contributions

- **TypeScript** — Submitted a compiler fix for nested CommonJS destructuring that could emit declarations referring to missing names. Verified that a separate project could import and type-check the resulting declarations. [Compiler patch and regression case](https://github.com/microsoft/TypeScript/pull/65720)
- **Builder.io Agent-Native** — Submitted a fix for sign-in and reset pages that blocked pinch zoom, and documented how agents run tools together in a separate PR. [Mobile zoom patch](https://github.com/BuilderIO/agent-native/pull/10050) · [Tool orchestration docs](https://github.com/BuilderIO/agent-native/pull/10051)
- **React Native** — Submitted a renderer fix for misaligned text with top padding, verified on Android and iOS. I also co-authored an Android accessibility services API proposal and tested it with TalkBack on and off. [Text baseline patch](https://github.com/react/react-native/pull/60377) · [Accessibility API proposal](https://github.com/react/react-native/pull/57864)
- **Impeccable** — A heading rendered at 48px in Brave, but the CSS detector reported 400px. I isolated the print-only rule and verified a separate point-conversion bug. The maintainers credited the checks and fixed both. [Reproduction](https://github.com/pbakaus/impeccable/issues/1678#issuecomment-7196902299) · [Maintainer acknowledgment](https://github.com/pbakaus/impeccable/issues/1678#issuecomment-7214237757)
- **Hermes Agent** — Submitted a fix so a session can switch models without saving a global preference that an administrator’s policy will ignore on reload. [CLI and gateway patch](https://github.com/NousResearch/hermes-agent/pull/160455)
- **Newsjack** — Submitted two Go CLI fixes so callers can distinguish “nothing found” from “the search failed.” [Return an empty JSON array](https://github.com/elvisun/newsjack/pull/108) · [Report a blocked Reddit search](https://github.com/elvisun/newsjack/pull/109)
- **Next.js** — Co-authored a lint fix so the internal-link rule recognizes custom page filenames such as `index.page.tsx`. [ESLint patch and router tests](https://github.com/vercel/next.js/pull/96953)

## More work you can inspect

- [FusionChat source](https://github.com/ecryptoguru/fusion-chat) — An embeddable customer chat widget and a separate workspace for the support team.
- [AnkitAI at ETHIndia 2024](https://devfolio.co/projects/ankitai-9875) — A blockchain assistant that won a Coinbase Developer Platform pool prize.
- [FusionwaveFight at ETHIndia 2023](https://ethglobal.com/showcase/fusionwavefight-g1117) — A two-player onchain card game recognized by Arbitrum and Scroll.
