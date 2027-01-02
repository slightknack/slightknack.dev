+++
title = "Predicting the technology of 2027, five years later"
date = 2027-01-04
# draft = true

[extra]
artbit = "1_portable.png"
+++

Five years ago today, on January 4th, 2022, I wrote a piece titled:

<div class=boxed>

**[Predicting the technology of 2027](@/blog/2027.md):** What's is not common today that I think will be really common 5 years from now?

</div>

In 2022, I made six predictions about technologies I was interested in. Today, I'll address each prediction one-by-one and compare it to what actually happened:

1. [AI and programming](#copilot-co)
2. [Code editing](#structured-tooling)
3. [Algebraic effects in programming languages](#effects)
4. [Type checking and theorem proving](#gradual-typing)
5. [Machine learning and reinforcement learning](#machine-reinforcement-learning)
6. [Games and rendering](#games-raytracing-vr)


# Copilot & co.

I wrote my predictions before ChatGPT was released on November 30, 2022. I think there were some AI code completion tools, like Kite and Tabnine and GitHub Copilot. Cursor wouldn't launch until over a year later, in March 2023. In January 2022 I wrote (emphasis added):

<div class=boxed>

First things first, although I strongly dislike (and don't use) copilot, **I think that AI-based code completion tools will become more and more common to the point of being indispensable.** [...] 

</div>

This, for better or worse, has certainly come to pass. In the past five years, we've seen Cursor, Claude Code, Codex, [Pi](https://earendil.com/posts/pi-1-0/), OpenCode, [Delta](https://zed.dev/blog/introducing-delta), and a ream of other harnesses come to dominate the way the vast majority of the way code is written. 

My dislike for these tools as they were released largely had to do with the low code quality and the problem of not understanding whether the slop was correct. In practice, it took longer to generate and review the code than it would just to write it.

Around say Opus 4.5 or so, I think the cost calculus started tilting in the other direction. I've learned a lot about how to maintain the quality of code I don't write, and to develop an understanding of the system as I build it with AI tools. I've moved towards authoring code primarily through writing specifications, invariants, tests, examples, and visual designs, while using AI tools to do the implementation work. <span class=aside>I believe that the tools we use to write code in 5 years will be unrecognizable. Something like a live, responsive, generated UI, with collaboration and many editing modalities for humans, on top of a system that manages many threads of work while updating the code and deploying it continuously.</span>

<div class=boxed>

Recent advances in large language models reduce the attention complexity from `n²` to `n`, which means we'll be seeing larger attention windows, and hence more concise code generation. 

</div>

In January of 2022, leading models had attention windows of 2,048 tokens. It wouldn't be until November that ChatGPT would push 4,096. Now, the industry standard seems to be about one million tokens, almost 500× longer. Models have improved drastically at code generation.

While I was, in 2022, referring to architectures like the [Linformer](https://arxiv.org/abs/2006.04768) and [Performer](https://arxiv.org/abs/2009.14794), which never really took off, subsequent innovations <span class=aside>like [Flash Attention](https://arxiv.org/abs/2205.14135), Kimi Delta Attention ([KDA](https://arxiv.org/abs/2510.26692)), DeepSeek Sparse Attention ([DSA](https://arxiv.org/abs/2512.02556)), Multi-Head Latent Attention ([MLA](https://arxiv.org/abs/2405.04434)), and other tricks internal to the labs</span> have drastically reduced both the computational- and memory-cost of running large-context models. I believe there's still plenty of space to develop very-long context models (billions to trillions of tokens) and/or models that learn continuously.

<div class=boxed>

Additionally, work from Google on query-based models (models that have an external database) will be put to use, allowing for correct attribution as to where the model is generating its completion from, more up-to-date completions (model doesn't have to be retrained, only database has to be updated), and more specific completions (using current codebase as database).

</div>

Query-based models never really took off, at least architecturally. That being said, models these days do support querying the code, through tools to read, write, run, and programmatically transform code. There is also a move towards tooling that exposes compiler internals, dating back to at least [Unison](https://www.unison-lang.org/) or [Roslyn for C#](https://github.com/dotnet/roslyn), so the codebase can truly be queried like a database.

Correct attribution wasn't really solved. LLMs are huge text-mixing machines, and are horrible, at least as currently designed, at citing their sources or understanding the provenance of their internal representations. I think this is more a limitation of the zeitgeist of how labs train models, rather than any fundamental technological constraint. <span class=aside>E.g. outputs with attribution in midtraining, alongside citation or epistemic certainty environments in post-training, could drastically improve performance here. The incentives to actually attribute sources are tricky because of copyright and legal liability, however, so I don't expect this to change anytime soon.</span>

# Structured Tooling

<div class=boxed>

With the rise of JetBrains, Tree-Sitter, and languages like Unison, I believe **we'll see more structured tooling; instead of modifying text, we'll be working on entire ASTs.** editors already do this to some degree, with completion, automatic bracket insertion, and indentation preservation, but **I think tools for automatic semantic refactoring will become more prevalent.** For this to happen I estimate that either a new plugin, editor, or LSP will be developed with support for all major languages.

</div>

As explained in the last section, there's been a move away from traditional code editors. There's also been a lot of innovation in the space! I wrote this before I worked at [Zed](https://zed.dev), and I think that Zed certainly fits the bill of a new editor since 2022 that supports more structured tooling, with shortcuts to [semantically navigate code](https://zed.dev/docs/finding-navigating#call-hierarchy) and apply semantic LSP commands. There are also tools like [Difftastic](https://difftastic.wilfred.me.uk/) that show diffs semantically, using tree-sitter, and there exist other tools that can merge semantic diffs.

The editor that now exists today closest to the vision I had when writing this prediction is [Hazel](https://hazel.org/), which allows you to edit a (potentially incomplete) program AST using keyboard navigation. The author has published some cool experimental demos, like dragging a selected expression out of a function to factor out a new function. <span class=aside>When I say that humans will edit code with live UIs and multimodal inputs, this is what I hope for: view the code however makes understanding it or modifying it easiest (be that code, a diagram, natural language, etc.), edit the code with natural gestures in that form factor (editor commands, selecting and dragging, prosaic feedback, etc.), build and share your own UIs and workflows for this. A lot of programs might not even be written: Imagine, e.g. an AI system driving underlying APIs and data models with user input from a live generated UI on top.</span>

I hope we eventually see a bend back from "chatbox-driven development". Writing code in a chatbox is like writing code at the repl, you're incrementally building up this big ball of mud from feedback. I think we'll eventually see tools to help wrangle this complexity and "lay everything out flat" before you, the codebase a projection of design decisions and invariants to an optimized implementation with proofs.

# Effects

<div class=boxed>

Language-wise, there are some exciting features I see coming soon to a Language Near You™. **The first one being a move towards algebraic effects for effect modeling.** It turns out that a lot of language features—like control flow, concurrency, async/await, yielding, exceptions, etc.—can be modeled in terms of effects. There's a lot of potential here, and I think that either through libraries or (hopefully) language-level support, they'll become more prevalent.

</div>

I think Algebraic effects have certainly hit the mainstream. Most new languages I see cropping up online seem to include some sort of effect system. Other languages, like Rust, have proposals to include [effect-like primitives](https://blog.rust-lang.org/inside-rust/2022/07/27/keyword-generics.html), or explain the semantics of existing primitives in terms of an [underlying implicit effect system](https://blog.yoshuawuyts.com/extending-rusts-effect-system/).

I think with the prevalence of supply-chain attacks, etc., there's been a general increased awareness of language security (langsec). I'd like to be able to import a library, and ensure that it has fixed limits on how much memory it uses, what system resources it can access (if any), and guarantees progress (e.g. no blocking calls or panics). I believe these sorts of guarantees will become indispensable.

# Gradual Typing

<div class=boxed>

Noting the rise of TypeScript, I think **we'll also see the move towards languages that allow people to specify correctness in their programs over time.** Functions can be written purely dynamically, like python, but over time type annotations can be added until you end up with strongly-typed programs a la Haskell. 

</div>

We have broadly moved towards languages that allow people to specify the correctness of their programs. In the past 5 years, we've seen the development of high-quality type systems for languages that were originally dynamic, notably Python and Elixir. There hasn't been much movement in the other direction, though (like adding dynamic types to Rust).

<div class=boxed>

Once a program is fully typed, **there may be additional tools to prove the correctness of parts of a program.** I don't think this will be mainstream, but I think within 5 years tools like this will become more common and more ergonomic than they are today.

</div>

This has certainly taken off and hit the mainstream, or at least mainstream awareness. People talk about writing all software in [Lean](https://lean-lang.org/), there are [formal semantics](https://github.com/AeneasVerif/aeneas) and [verification tools](https://github.com/verus-lang/verus) for Rust and many other languages. Other languages, like [Dafny](https://dafny.org/) and [TLA+](https://lamport.azurewebsites.net/tla/tla.html) are becoming more popular as well.

I think we're almost at the point where we can start with an informal description in English, and "gradually cast the system in stone" until we have a formally-correct and rock-solid core. <span class=aside>A long time ago, I wrote an essay called "Gradually casting systems in stone" which remains unpublished. The core argument of the essay is that, if there's a line between "informal description" and "formally correct code" we're eventually going to see the whole line get fleshed out, even though existing languages cover a narrow segment of that line. This is certainly true. In the direction of informal description, we've seen the rise of language models and tools that turn english into code. In the direction of formally correct code, we've seen the maturation of theorem provers like Lean and [Rocq](https://rocq-prover.org/) (née Coq), along with frameworks for existing languages like Rust, as discussed above.</span>

# Machine/Reinforcement Learning

<div class=boxed>

Aside from languages and tooling, I'd like to make some predictions within the field of ML. **I predict we'll see the creation of a language model that achieves above-human-expert performance on a number of text-based tasks.** Some will say AI has passed human intelligence, others will say it's only expert in a narrow context. Either way, they're both forgetting that 'AI' will always be whatever humans *can* do that machines can *not* do yet. 

</div>

Models certainly perform above the performance of human experts in some domains, c.f. Riemann Hypothesis. Certainly true that the goalposts have continued to move. If you showed my 2022 self 6.3 Astra, he'd certainly say artificial general intelligence had arrived, at least for knowledge work.

In 2022, I specified text-based tasks, because I didn't think that robotics and other "real-world" tasks would be solved to the same extent, as there's much less data and the end-to-end training loop is slower.

<div class=boxed>

I also think we'll see the rise of **more accurate and less data-intensive RL techniques that rely on attention-based trajectory prediction rather than PPO-like policy optimization.** TL;DR is that we'll become better at training models on tasks with low data availability for general optimization. 

</div>

In 2022, I was basing my prediction off the [Decision Transformer](https://arxiv.org/abs/2106.01345) and [Trajectory Transformer](https://arxiv.org/abs/2106.02039) papers, circa June 2021. 

Applying PPO to transformers certainly revolutionized the ability of models to accomplish complex, multi-step tasks. I've since learned a *lot* about how this works. With the benefit of hindsight, my prediction is a little unclear and I'm not quite sure what I was thinking. The current RL approaches *apply* PPO-like policy approaches to attention-based trajectories. In that sense, I provided a false dichotomy.

Have we become better at training models on tasks with low data availability? It depends. In some sense, models have become more data efficient, but the cost of that extra juice is extra (computational) squeeze. <span class=aside>[GRPO](https://arxiv.org/abs/2402.03300) assigns a single scalar to each rollout at the end of an episode, whereas traditional RL assigns a reward per step. Collecting rollouts is very expensive, so in that sense, GRPO is very computationally inefficient. But in terms of the information provided by the reward signal, complex behaviours are elicited in RL postraining with very little "additional data", compared to classical RL. [In that sense, most frontier models are trained with very few bits of reward signal](https://www.beren.io/2026-07-26-How-Can-LLM-RL-Work-Despite-Information-Theoretic-Inefficiency/). Some people argue that language models can train on very little reward signal because they develop better feature representations during pre-training. I'm not sure.</span>

<div class=boxed>

Sadly, I think ML is moving away from open-source, and I think that most production models will be released as a blogpost + API instead of paper + code.

</div>

Sadly this is true for frontier models and frontier research. For readers from 2022: OpenAI and its EA spinoff, Anthropic, have limited the AI research their models can help with, and Anthropic has admitted their public-facing models may subversively sabotage user codebases if asked to perform advanced AI research.

Luckily, there has also been a lot of work in open source AI! By some estimates, the open-source models are only ~11 months behind frontier models on tasks we measure. We'll see if this trend holds, or whether there exists some intelligence level after which firms are incentivized to restrict access.

# Games, Raytracing, VR

<div class=boxed>

With respect to games and graphics, real-time raytracing will become the norm. Aside from the increase in realism in games, as photorealism becomes more realistic, we'll also see the move towards selective and stylistic games that use raytracing and PBR techniques to strongly enforce a non-PBR-like style. Real-time style transfer at high-resolutions may play an important role in this.

</div>

Yeah, technology has continued to advance. There are some really beautiful games these days. Notably, many Nintendo titles use PBR techniques to render stylized scenes (Oddessy, Tears of the Kingdom, Mario Kart World). One cool article to read is [Teardown Frame Teardown](https://acko.net/blog/teardown-frame-teardown/). Teardown is a voxel-based physics game with photo-based rendering (PBR). I'm not really up-to-date here, as I don't own or play video games anymore<span class=aside>except when back at home and hanging out with my younger brother</span>.

<div class=boxed>

Oculus outsold XBox this year, which means that VR will become a lot bigger; your favorite VR game probably hasn't been created yet. I generally dislike VR, but the technology is becoming a lot better. I just pray that the zuckerbergian dystopian metaverse doesn't come to fruition and is usurped by a wider open-source protocol.

</div>

VR hasn't really taken off. I think people just find a normal laptop and keyboard to work fine for most work, and prefer meeting in person to hang out with their friends when possible. People also don't like the intrusive privacy implications of AR glasses, which require cameras recording all the time to work. I don't own a VR headset, and I never intend to. I also think people are sick and tired of AI and the Internet and the last thing they want is to be more plugged in to the matrix.

---

# Conclusion

That's a wrap! I think I was pretty spot-on with the general direction of technical development, though I did not foresee the exact technical details. For example, if you told me that most software in 2027 would be developed by chatting with AI, or just letting the AI work on the software autonomously, I'd laugh. I guess what I learned is that, while technology tends towards the ideal solution given what is physically possible, economics and distribution can have a big impact on the intermediate path taken to reach that point. Since innovation is path dependent, some technologies end up foundational not because they should be, but because they were developed first.

Sometime this week, I plan to write a piece titled, "Predicting the technology of 2032", making this something of a tradition, I suppose. I'll try to cover more areas of technology, and make more specific predictions.

One last thing to add, these predictions are what I expect to happen, not what I want to happen. I think there are lots of second-order consequences that can have positive and negative externalities. It's more important to work on what will only happen *because* of your effort, than to work on what everyone thinks will happen *regardless* of your effort.

Happy New Year! Here's to a great 2027!

Ever cautiously optimistic,  
Isaac
