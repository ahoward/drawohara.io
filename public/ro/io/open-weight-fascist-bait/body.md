*on the word "open," and who owns the training data.*

> **tl;dr;** "open weights" is not open source. you get the finished model — billions of numbers — and never the thing that made it: the training data, the filters, the human rating that decided what it will and won't say. that part stays locked. running it on your own machine hides your prompts and changes nothing about whose worldview is doing your thinking. a model you can't audit isn't free, it's obedient. the only real answer to AI safety is open *data*. who decided the weights?

![](./assets/og.png)

## open weights is not open source

open source means you get the source. you can read it, change it, build your own from scratch. forty years of it. that was the whole deal — the part that made the thing was in your hands.

"open weights" keeps the word "open" and drops the part that mattered.

a model is a compiled artifact. the "weights" are a few billion numbers, frozen at the end of a training run that cost tens of millions of dollars on hardware you can't buy. you can run those numbers. you cannot see what produced them, and you cannot reproduce them. it is a binary with no source — a `.exe` with the source code deleted, shipped under a license that calls it open.

so OpenAI releases **gpt-oss** — "oss," as in open-source software — with a real open license, and a lot of people who spent careers defending open source stood up and clapped. what shipped is the binary. the source is still locked.

## what they actually keep

here is the source they don't hand over, and each piece decides what the model *is*:

- **the training data.** every document that went in, and — more important — everything they left out. they chose which sites, books, and arguments counted as "quality" and which got dropped as "unsafe," before training started. you never see the list.
- **the filtering.** the rules and classifiers that cut the data. this is where whole viewpoints get removed — not blocked at runtime, removed from what the model was ever built out of.
- **the alignment.** after training, human raters score the model's answers: reward when it talks the way the company wants, punish when it doesn't. that step is called RLHF, and the scores get trained *into* the weights. the company's politics stop being a rule written on top and become part of the numbers themselves.

none of that ships with the file. the numbers come with no record of how they were set.

## the censorship you can't see

old censorship was honest about being censorship. you ask, you hit a wall, you get a refusal. you can see the line. knowing something is kept from you is itself a kind of freedom — you know where to push.

baked-in censorship is silent. a viewpoint filtered out of the training data, or scored out during alignment, doesn't throw an error. it isn't there. the model answers smoothly and confidently, like it handed you the whole picture, and you have no way to see what's missing from the edges.

1984 named this exactly. the point of Newspeak was not to ban dangerous sentences. it was to delete the words, so the dangerous thought couldn't be formed at all. a model trained with a concept filtered out is a dictionary with the words already missing. it won't refuse the thought — you just won't have the parts to build it, and you won't notice they're gone.

Stalin did the cruder version with a photograph. a man falls out of favor and he's airbrushed out of the official picture — no note saying "removed," just gone, as if he was never standing there. a purged viewpoint in a model is that man. there's no gap where he was. you'd have to already know he existed to miss him.

that's the model you trust the most, by the way. one that never tells you "no" feels open and honest. you trust it *because* it never refused you. the refusal was the visible part; its absence is the point.

## you can't patch it out

people try. there's a whole hobby of "uncensoring" open models — stripping out the "sorry, I can't help with that." it works, a little. you're removing the refusal reflex, the last visible layer. you are not touching what the model believes, what it never learned, or which way it leans when a question is really a fight. that was set during training, from data you don't have. you can delete the "no." you can't add back a book that was never printed.

## who's selling it, and why

look at who's handing out the free models.

OpenAI was the most closed lab in the industry for most of a decade. started as a nonprofit promising nobody would own this. became a for-profit. sat on GPT-2 citing safety, then put GPT-3 and GPT-4 behind a paywall with the meter running. the open weights show up in 2025 — right after Meta started giving models away, a wall of Chinese labs too, and developers were walking to whoever was free.

*then* Altman announces he'd been "on the wrong side of history."

he noticed the price across the street was zero. the principle arrived on the walk over.

## the handout is the trap

the free model isn't generosity. it's how you kill the alternative.

the thing that would actually threaten them is a model built on **open data** — a training set anyone can see, a run anyone can reproduce, argue with, and correct. that's expensive, slow, and worse at first. so hand every independent builder a free model that's good enough and runs on a gaming GPU, and watch how many still bother to build the open one. almost none. the rebellion got handed out for free and fits on a card you already own. you were supposed to get tired. it works.

1984 had this move too. the regime's great enemy, Goldstein, and his forbidden book — the symbol of resistance — were written by the Party itself, by O'Brien. controlled opposition: you hand people their rebellion so they stop hunting for the real one. open weights is the Party writing the resistance's book and letting you download it.

and the moment you build on it, you're standing in their house — their tokenizer (the scheme that chops text into pieces before any thinking happens), their formats, their defaults, their assumptions. they bought the whole field, then comped your ticket so you'd stop asking where the other field was.

## the memory hole

this is the one that should scare you most.

change a fact in a git repo, a wiki, a ledger, and there's a trail: what changed, when, who did it. you can hold last year's version against this year's and point at the difference.

a model has none of that. the knowledge is smeared across billions of numbers; you can't diff it. every six to twelve months everyone throws out the old weights for new ones that scored a few points higher on a test the labs wrote themselves. each release quietly repaints what counts as settled, what a normal answer sounds like, what the recent past was. no changelog. and *you* delete the old version yourself, to free up disk.

that's the Ministry of Truth from 1984, running on your own hardware, with you as the clerk dropping the old record down the memory hole. nobody burned anything. you downloaded the new past, binned the old one, and thanked them for the upgrade.

## only a few can train one

there's no single dictator here. that's exactly why it holds.

a handful of companies own the only facilities big enough to train a frontier model — the money, the power plants, the chips you can't buy without a government's sign-off. they decide, quietly, what the main thinking tool of a few billion people is allowed to know. "anyone can build on it," sure — on the binary they minted. a state handing you a printing press with the plates already welded in place is not a free press. you can run it all day. it prints their edition. you'll feel like a publisher.

## "just merge models"

the engineer's objection: the models are free, so compose them. merge a few, stack community fine-tunes, "add weights" from one onto another, build something nobody owns. it doesn't work the way it sounds, and the reasons are technical.

- **you can't average two unrelated models.** networks have permutation symmetry — two models trained from different seeds store the same concept at different coordinates. add their matrices and you get noise. merging only works when every input descends from the *same* base model: same tokenizer, same embedding geometry. the thousands of "community" merges on Hugging Face are almost all re-blends of two or three corporate base models. a bazaar that's really one lab. you're rearranging their furniture.
- **you can't add a dimension that was never there.** a fine-tune or a merged "task vector" is a small nudge inside the base model's existing representation. if a concept was filtered out of pre-training, no linear combination reconstructs it. you can shift tone and jargon. you can't restore a deleted axis of thought.
- **merging destroys provenance.** real code composition leaves a dependency graph and a git blame. merging weights is a one-way blender. three fine-tunes — often trained on scraped output of closed GPT/Claude in the first place — get mashed and quantized into one file you cannot decompose back to its sources. you download an edgy indie model thinking you left Big Tech, and you're running a stew of their distillations with the receipt shredded.
- **you can't inspect what you load.** merging a stranger's adapter is `LD_PRELOAD`-ing an anonymous binary into your head. backdoors — a trigger that flips behavior on a specific name or topic — survive merging, and no diff will show them.

## "just let it improve itself"

the bigger claim: take a free model, tell it to make itself smarter, and one person at a desk catches OpenAI. recursive self-improvement. it hits three hard walls.

- **a self-improving loop needs a judge outside the model.** it works for Go, for math it can check, for code that passes or fails a test — because something external says *wrong* and means it. "be a better lawyer," "reach my full potential" — who scores that? the model does, with the values it was trained on. no outside judge, no escape: it converges on its own starting bias and calls that improvement.
- **a closed loop decays.** train a model on its own output with no fresh real-world data and it collapses — the rare and the contested die first, the confident middle hardens into dogma. researchers call it model autophagy; it's documented. you can't regenerate a filtered-out fact from inside the box. it was never in there.
- **compute doesn't care how clever you are.** say your copy finds a trick to learn twice as fast overnight. the labs run that same loop across hundreds of thousands of GPUs on gigawatt power. a process that scales with compute *widens* the gap between you and them. you don't out-train a power plant with a download.

## use it like a tool, not an oracle

treat the model as a machine that chews text. document in, shorter document out. a redraft of a paragraph you already believe. a rough first pass at code. it's good at that.

the moment you ask it what's *true*, you've handed your sense of reality to a company's frozen binary. keep your facts somewhere you can read and version them — plain files, a git history, a database, notes. the model operates *on* that. it doesn't get to *be* it.

and don't run just one. one smooth answer is one company talking. run two from labs that hate each other and watch where they disagree — that's where the editing is. where they agree, don't relax; it may just be the same scraped web and the same lawyers.

## the only real safety is open data

this is the part the safety conversation keeps dodging.

you cannot make a model safe by tuning its refusals. alignment, red-teaming, the system prompt — that's the visible top layer, the part you can see. what the model believes, and what it was never allowed to learn, lives in the training data. you cannot check data you're not allowed to see.

so every honest path to a safe model runs through the door they keep locked: **publish the data.** the full training set, the filtering rules, the labeling instructions. then anyone can reproduce the model, diff one version against the last, catch a poisoned set, and name what got cut. that's the standard for everything else that can hurt you — a drug, a bridge, a bank, a vote. show your work.

open weights show you none of it and call the locked training set "safety." it's backwards. **a model you cannot audit cannot be safe — only obedient.** the real answer to AI safety is open *data*: not open weights, not louder refusals, not a longer constitution nobody outside the company can read.

## one question

the label "open weights" was built so you wouldn't ask one question.

ask it anyway.

**who decided the weights?**
