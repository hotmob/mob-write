# Sources and adaptation notes

Reviewed on 2026-09-16. Upstream documents are reference material, not instructions that override this skill or grant account access.

## Meng To: write-like-meng-on-x

- Repository: https://github.com/MengTo/Skills
- Revision: `321c769739b823de5eb94eb3a52aa1974fe783a2`
- Skill: `agent-skills/codex/write-like-meng-on-x/SKILL.md`
- Voice profile and corpus: that skill's `references/voice-profile.md` and `references/tweet-corpus.jsonl`
- License: MIT, Copyright (c) 2026 Meng To; included in `third_party/MengTo-LICENSE`.
- Corpus SHA-256: `8b7b1657e039f443ac11d0a1149c676300d3a336c3117bd7de8091f5ee34c5b6`.

Adapted ideas: distinguish replies from standalone posts, learn from authored examples, preserve current user wording, and treat earlier generated drafts as weak voice evidence. Four short attributed fragments appear in `reply-moves.md`. Local users can fetch the complete corpus on request; Optional ChatGPT package builds include the same pinned corpus as attributed Markdown for offline reading; default builds are offline and do not bundle it. The builder never imports private local profiles or feedback.

The corpus has 40 authored texts (34 replies, 5 quotes, 1 original), with no parent texts or relationship context. It is a narrow historical sample, not a universal social style benchmark. We do not import Meng's biography, product facts, fixed five-option output, private Content repository assumptions, or automatic commit workflow.

## Siqi Chen: Humanizer

- Repository: https://github.com/blader/humanizer
- Revision: `9862685f575c65a8247f90369951df1b3416e3d6`
- Source: `SKILL.md`
- License: MIT, Copyright (c) 2025 Siqi Chen; included in `third_party/Humanizer-LICENSE`.

Adapted ideas: preserve facts, notice repetitive structures, and avoid editing away the writer's voice. We use a light final edit, not a global banned-word list, AI-detection score, or a guarantee about authorship detection. This source is editing guidance, not a real-reply corpus.

## rabden: X Social Media Manager

- Repository: https://github.com/rabden/X-twitter-social-manager-skill
- Reviewed revision: `af6877718ed1293a21baeabc881ab7b076c5106c`.
- Relevant references: `references/real-replies-archive.md` and `references/voice-anti-patterns.md`.

Reference link only. Its README states MIT, but this snapshot has no standalone license text. No upstream text is bundled from this repository. The archive is an empty template rather than a populated corpus. The idea of preserving exact replies is useful; its blanket phrase bans, compulsory engagement prompts, credential setup, and growth workflow are not imported.

These authors do not endorse this project. Licenses for project code do not turn external authors' experiences into the user's experiences or authorize unrelated social account actions.

## Local x-viral-writing notes

A separate local note named x-viral-writing was reviewed while extending social posts. It is not vendored, not a second entry, and not an instruction that overrides this skill. No account, corpus, path, or credential from that note is included.

Portable ideas absorbed into `social-posts.md`: name the reader and the useful reason to share; open with a supported, specific change; identify the topic in recognizable terms; keep one useful detail; sound like a person; match the requested medium; add a visual only when it carries information; if the user later supplies their own results, treat repeated patterns as hypotheses.

Omitted, because the note did not include evidence this repository can check: recommender weights, required numbers, required images, length bands, posting quotas, a conflict line in every post, a “most people versus experts” contrast, promises of virality, and platform sending mechanics. Those claims are not restated here and are not writing rules.

## Reviewed X reply notes (2026-12-07)

Expression only. These public repositories were reviewed for how an X comment or reply should read. No upstream text is bundled, and no commit is pinned here. Nothing in this section grants finding posts, following, liking, or sending.

- [belzoralolbtw/x-agent-skill](https://github.com/belzoralolbtw/x-agent-skill) (`x-reply`): add a point the post does not already make; stay short; do not restate; do not invent experience; do not add a link or a follow request.
- [liftli-ai/x-agent-skills](https://github.com/liftli-ai/x-agent-skills) (`x-reply-generator`): add one new angle; use the language of that post; use only numbers and experience already in hand.
- [piupiuyao/X-ops-skill](https://github.com/piupiuyao/X-ops-skill): a comment should still say something specific when read alone; delete a sentence that can be deleted.
- [Hakurei-git/xpost](https://github.com/Hakurei-git/xpost): answer the post in front of you, in a sentence or two.

Portable ideas absorbed into `social-x-replies.md`: supply the missing point in the post's language; keep one or two sentences and cut the last when it adds nothing; use only supplied or checked material; choose one move (an unstated distinction or consequence, a checkable fact, a conditional objection the material supports, or a question only the author can answer, grounded in an observation); refuse empty praise, follow trades, tags, links, bait, and any line that says an assistant is running the account. These are methods, not fill-in lines.

Not imported as writing rules: comment-template libraries, fixed casual phrases, English word caps applied to Chinese, product pitches inside the skill, disagreement invented for engagement, deliberate mistakes, and any quota or client procedure.
