---
title: The most dramatic time in mathematics
subtitle: What happens when a field that prides itself on understanding complex problems no longer understands what is going on?
link_preview: What happens when a field that prides itself on understanding complex problems no longer understands what is going on?
post_date: 2026-12-04
modified_date:
tags:
  - math
  - ai
  - reflections
audio_file:
audio_description:
comments: true
hidden: false
comment_hints:
---
{: style="max-width: 22rem"}
> Computers are useless.  
> They can only give you answers.
> {: .large}
> 
> ---Pablo Picasso
> {: .attribution}

{% floating title="The [Riemann Hypothesis](https://en.wikipedia.org/wiki/Riemann_hypothesis)" text="is one of the seven [Millennium Prize Problems](https://www.claymath.org/millennium-problems/), a set of difficult, impactful problems across the field of mathematics, each with a $1,000,000 reward." anchor="top" %}

On Friday, November 20, two mathematicians [published separate proofs](https://theconversation.com/the-sacred-object-in-mathematics-the-riemann-hypothesis-ai-and-a-proof-no-human-can-read-297276)[^1] for one of the most significant problems in mathematics, the Riemann Hypothesis. First was Levent Alpöge who uploaded a machine-readable, AI-assisted proof for it.[^2] In response, Alessandro Masullo posted his incomplete, non-AI-assisted proof that he had been working on for nearly 12 years.[^3] Masullo originally intended to continue working on strengthening his proof for at least another year, but released his on the same day to gather feedback from other mathematicians “\[in] light of the current climate.” Many details are still unclear, beyond that Alpöge’s machine-readable proof has been [validated](https://leanprover-community.github.io/blog/posts/riemann-hypothesis/) but not fully understood by other mathematicians. The [Clay Institute is also unsure](https://www.bbc.com/news/articles/c6wy0pe2g1jdo) whether Alpöge qualifies for having solved a Millennium Problem.

{% endfloating %}

This has shaken up the mathematics community, which is still recovering from [similar shocks](https://www.newscientist.com/article/2593249-hannah-fry-how-openai-has-caused-an-existential-crisis-in-mathematics/) [over the past few months](https://www.science.org/content/article/mathematicians-issue-warning-ai-rapidly-gains-ground). For example, in early September, Tristan Buckmaster and the same Levent Alpöge [claimed to have solved](https://en.wikipedia.org/wiki/Navier%E2%80%93Stokes_priority_controversy) another million-dollar Millennium Problem, the [Navier-Stokes question](https://en.wikipedia.org/wiki/Navier%E2%80%93Stokes_existence_and_smoothness). In early October, [OpenAI released 722 papers](https://en.wikipedia.org/wiki/OpenAI_bulk_release_of_mathematical_papers) claiming to have solved a large swath of math problems. And while writing this post, Anthropic and OpenAI [both claimed](https://www.heise.de/en/news/Math-race-Anthropic-and-OpenAI-offer-near-simultaneous-proofs-of-VP-VNP-11536759.html) to have confirmed the [Valiant conjecture](https://en.wikipedia.org/wiki/VP_vs._VNP_problem), which is related to another Millennium Problem called the [P ≠ NP problem](https://en.wikipedia.org/wiki/P_vs._NP).

I am not a mathematician, so I will not attempt to explain any of the math involved in all these papers. But I do find a few things worth pointing out:

1. Alpöge is a mathematician working for [Anthropic](https://en.wikipedia.org/wiki/Anthropic). His proof for the Riemann Hypothesis was published one day after the Anthropic <abbr title="Initial public offering">IPO</abbr>, a coincidence (read: *decision*) he [describes himself](https://alpo.ge/remark.pdf) as “horrible” and so important that he discussed it with [Dario Amodei](https://en.wikipedia.org/wiki/Dario_Amodei), CEO of Anthropic.
2. Alpöge released his proof without a human-readable version, or without attempting to fully understand the machine-readable version, which goes against how the field of mathematics has operated up until recently.
3. [OpenAI published their own proof of Navier-Stokes](https://www.science.org/content/article/how-ai-math-breakthrough-ignited-controversy) before Buckmaster and Alpöge managed to, with the latter two claiming that OpenAI plagiarized their work. OpenAI used 10,000 AI agents to solve the problem, costing millions of dollars. (Again, the prize for solving any Millennium Problem is just $1 million.)
4. Anthropic and OpenAI are competitors.
5. And a few other notes about Alpöge that are only somewhat relevant.[^11]

At the risk of leaving you hanging, I'll just leave these points here so this blog post doesn't get too long.

## does it have to be this way?

> Claude and I have had a great time together with such breadth in recent months, but this time Claude far outpaced me near the finish line. No, Claude flew, and danced, and sparkled near that finish line.
> {: .large}
> 
> ---[Levent Alpöge](https://en.wikipedia.org/wiki/Levent_Alp%C3%B6ge), mathematician[^2]
> {: .attribution}

I see two main phenomena going on simultaneously:

1. Alpöge and similar unorthodox mathematicians are intent on leveraging access to exclusive AI models to solve as many important math problems as possible, as quickly as possible, without dwelling to understand the solutions or present them in a traditional format.
2. Anthropic and OpenAI are attempting to solve as many math problems as possible, as quickly as possible, both as a test of their automated AI systems, and as a way of competing for media attention. As a side effect, they can verify the accuracy of their systems as mathematicians volunteer to clean up the mess.

My take on Alpöge is that he is someone who strives for great accomplishment, and is clearly fascinated by these AI models for being able to surpass human reasoning capabilities. He appears so excited to discover new solutions that he appears oblivious or indifferent to the wider effects he himself is having on mathematics. Or perhaps he sees himself as being at the forefront of a new era of mathematics. One where machines are able to manipulate symbols and abstract ideas more effectively than humans. One where solved problems are more important than the process of solving problems.

<details markdown="1">
<summary>No roses to smell here.</summary>
I find that the problem-solving worldview is what leads to many people hyping up generative AI—as a tool, it enables a product-focused mindset where you can now make things that you couldn’t before. It allows you to skip the tedious parts of the creative process[^4] and place most of the focus on the result. In other words, it lets you to get right to the destination and skip the journey.
</details>

Moving fast and breaking things was not always part of OpenAI’s philosophy. I remember discovering GPT-2 during my masters, back when I was studying natural language processing. I didn’t have a GPU, so I ran GPT-2 slowly on my dying laptop that would sometimes bluescreen on me. I remember being awed by its potential as I read the [release](https://openai.com/index/better-language-models/) and waited half an hour for its semi-natural response to finish generating. OpenAI had released GPT-2 in stages over time, to [monitor for societal impacts](https://openai.com/index/language-model-safety-and-misuse/)[^13] over concerns of misuse. We’ve come a long way from those careful days.

On Anthropic’s side, front and centre on [their website](https://www.anthropic.com/) they claim to produce “*AI research and products that put safety at the frontier. AI will have a vast impact on the world. Anthropic is a public benefit corporation dedicated to securing its benefits and mitigating its risks.*” It appears that the newly-created rifts in the mathematical community do not qualify as risks, but rather as the price of change.

None of these groups are pausing to consider the secondary impacts that these rapid publications are having on the wider community of mathematics. Any one could instead slow down and focus on collaborating with the mathematical community if they so choose. But competition seems to be the primary consideration in mind for these groups, I fear.

> The incentives of these AI companies and these random people using AI tools are now not aligned with the traditional incentives of the mathematical community. At least one of us has to change.
> {: .large}
> 
> —[Terence Tao](https://en.wikipedia.org/wiki/Terence_Tao), mathematician[^5]
> {: .attribution}

A large number of mathematicians have brought up concerns about skipping the *understanding* part of the process of solving problems in mathematics. Over 8,500 academics have endorsed [A Severe Misalignment in Mathematics](https://terrytao.wordpress.com/2026/09/11/a-severe-misalignment-of-ai-in-mathematics/), an open letter which gives voice to these concerns. The [debate over understanding vs. discovering solutions](https://www.dpmms.cam.ac.uk/~wtg10/2cultures.pdf) is not new by any means, but what underpins the letter are fears that racing to use AI systems to solve as many problems as possible will lead to:

- Reduced ability to train and educate the next generation of mathematicians, as problems are solved by AI, instead of given to students to learn from and ask new questions in the process.
- Reductions in understanding and foresight, as mass-produced solutions “*could destroy fertile ground instead of breathing life into new ideas.*”

The letter does not call for a full stop of AI, but rather asks that as “*AI changes the way work is done, we do not lose sight of what that work was meant to achieve in the first place.*” Up until this year, publishing a proof without a full understanding was virtually unheard of. You could say that the primary exceptions were [brute-forced solutions](https://en.wikipedia.org/wiki/Proof_by_exhaustion), an approach where all possible situations are tested and verified. This [inelegant](https://en.wikipedia.org/wiki/Proof_by_exhaustion) approach can’t always be used, since it requires that the set of all possible situations is finite instead of infinite. Yet I do see AI being used as a form of intelligent brute-forcing in the context of mathematics.

## how ai was used to solve these problems

I’ve personally seen how generative AI, and specifically <abbr title="Large language models">LLMs</abbr>, have gotten very good at producing code in the last year or two. A large part of that has to do with how they’re trained. You might have heard that LLMs are trained on a huge corpus of text, essentially whatever is publicly available on the internet. That training is augmented further by a process called [reinforcement learning from human feedback](https://en.wikipedia.org/wiki/Reinforcement_learning_from_human_feedback) (RLHF), which allows data annotators to teach LLMs which outputs are preferred over others. This helps align LLMs with societal values, cultural norms and legal requirements.

This is great and all, but what if I said that you could automate this process even more by removing the human annotators? *But how can you automate teaching a machine societal values?* Well, that part can’t really be automated, since societal values are collectively defined by people in society. But what about values that are self-defining? Now you’re getting somewhere.

Building on the idea of RLHF is an even newer technique called [reinforcement learning from verifiable rewards](https://rlvrbook.com/) (RLVR). This removes the need for the human annotator, and replaces it with an automated check that says if the output is correct or not. This works with generating code and software very well, since code can be checked for correctness and apps checked for bugs. Good code gets a ✅ and bad code gets an ❌. Do this billions or trillions of times and you've created Claude Code, OpenAI Codex, and countless [vibecoded](https://en.wikipedia.org/wiki/Vibe_coding) apps.

[Lean](https://lean-lang.org/) is a relatively new programming language and proof assistant for mathematics. It allows users to define mathematical statements and prove them in code. So now that we have LLMs trained with RLVR, that means we also have incredibly powerful AI systems that can manipulate math statements in code.[^6]

## looking elsewhere to understand the future of mathematics

> My job is to understand the world of mathematics and the universe of numbers. If Claude helps us along the way, I won't be that disappointed, provided I can understand it at some stage. \[...] I'm prepared to accept that the Hubble Space Telescope does a better job than my eyes, and I just look at the pictures it produces in wonderment.
> {: .large}
> 
> —[Jon Keating](https://en.wikipedia.org/wiki/Jonathan_Keating), mathematician & physicist[^7]
> {: .attribution}

White-collar jobs have been trying to “integrate AI” into their processes for the last few years. For most jobs, it’s still unclear what that means beyond chatting with LLMs. But for software engineers, now that we have Claude Code, the profession has largely rid itself of the need to write code by hand. Programming is dead, while [software engineering continues](https://www.computerweekly.com/opinion/Software-engineering-is-dead-long-live-software-engineering). Certainly, there are still many programmers who don’t like the idea of machines writing code on their own. But most code going forward will probably be machine-generated, with few exceptions for where robustness is absolutely necessary, or where artisanal, handwritten code is still valued.[^8] More widely, many people and companies are still figuring out how to use AI properly—I’ve heard and continue to hear horror stories where everyone sends AI-generated chat messages to each other and AI slop proliferates the workplace.[^9]

The art world is still reeling from AI, with the West prioritizing values that emphasize bespoke human intent and meaning over mass production.[^10] Lots of people have an aversion to AI-generated voices, art, music and writing, especially if presented as one’s own. Why would I spend time reading a story that someone spent no time in making? Art is meant to be a meaningful human process. I can see a world where more artists ethically adopt AI into their processes to enhance creativity, instead of rejecting it over what are certainly [justified](https://www.reuters.com/business/media-telecom/voice-actors-push-back-ai-threatens-dubbing-industry-2025-07-30/) [fears](https://www.cbc.ca/news/entertainment/tilly-norwood-ai-movie-misaligned-9.7259707), but I don’t see that happening anytime soon. The threats of devaluation and replacement are too real.

Personally, I run into lots of garish AI-generated art, especially at restaurants where it's replaced generic clip art. In fact, I was recently at the movies with friends watching *Godzilla Minus Zero* + *You Can See Everything* (highly recommended), and during the pre-roll I watched a superhero trailer that I mistook for a satire because of a) the confusing plot, b) poor acting, and c) excessive AI-generated CGI. I was disappointed to discover that it was actually a [weird ad for a gold-buying jeweller](https://torontolife.com/city/olivers-jewellery-ai-ad/). It really doesn't help that the people who are making AI-generated art don't generally have good taste.

I’ve also seen comparisons of the Riemann moment to when [Deep Blue](https://www.ibm.com/history/deep-blue) defeated Garry Kasparov, then-reigning world chess champion, back in 1997. Or when [AlphaGo](https://deepmind.google/research/alphago/) defeated Lee Sedol in 2016, one of the best Go players in the world. Both times, the human champions expressed confidence that machines wouldn’t be able to beat them. Both times, [raw computing power](http://www.incompleteideas.net/IncIdeas/BitterLesson.html) managed to surpass human ability.

I think that the field of mathematics will adapt to using AI in their problem-solving processes, whether willingly or not. AI has already proven itself in being able to manipulate complex mathematical concepts far more adeptly than human minds can.[^12] The [open letter](https://mathandai.org/) I mentioned above doesn't call for an end to AI, but instead urges that people and organizations be more considerate about how they use AI. And Riemann being proved so suddenly may be shocking, but I don't think the cause for shock is the proof itself---rather,  the *way* that it was solved has huge ramifications on the field of math.

I feel for mathematicians. As a tech worker, I've experienced how software engineering has been going through shocks of its own, from mass layoffs to the proliferation of AI agents upending the process of development. But I believe there is still room for human achievement, expression and creativity amidst all this change. I believe in the resilience of people to find a way to survive and ultimately thrive. And the world will continue as yet another field is transformed by technology.

{% include figure.html src="/content/images/2026-11-26-lcamtuf-riemann.jpeg" alt="@lcamtuf: \"People here are still in denial about how huge the Riemann hypothesis bombshell is. I guess you had to be there in 1995 to know how deeply the proof of Fermat's Last Theorem reshaped the society\" / @patriarchetype: \"It was already assumed to be true, too, even though nobody knew why. Now with the proof it is still thought to be true, but this time nobody knows why. Truly a new frontier has been opened and things will never be the same.\"" caption="*from [Twitter](https://x.com/patriarchetype/status/2126114177806946371?a=t6sUa3wkBOevKe6DTmc&s=20) via [Reddit](https://www.reddit.com/r/mathmemes/comments/1y70rk5/nothing_has_been_the_same_since_fermat/)*" %}

---

## further reading

- [A beginning for mathematics](https://www.daniellitt.com/blog/2026/9/13/a-beginning-for-mathematics/) by Daniel Litt
- [The Bitter Lesson](http://www.incompleteideas.net/IncIdeas/BitterLesson.html) by Rich Sutton
- [The end of the age of heroes](https://www.noahpinion.blog/p/the-end-of-the-age-of-heroes) by Noah Smith
- [Math 2.0: Talking to mathematician Terence Tao about AI and the foundations of mathematics](https://lareviewofbooks.org/article/terence-tao-six-math-essentials-ai-machine-learning/) by Julien Crockett
- [Responsible Release of AI-Generated Mathematics](https://agmai.org/general-sep29/) by the Institute for Advanced Study's Advisory Group on Mathematics and Artificial Intelligence
- [The Two Cultures of Mathematics](https://www.dpmms.cam.ac.uk/~wtg10/2cultures.pdf) by Timothy Gowers
- [Why I didn’t sign the Fields medallists’ letter](https://gowers.wordpress.com/2026/09/17/why-i-didnt-sign-the-fields-medallists-letter/) by Timothy Gowers


[^1]: Note that I will use the term *proof* despite the fact that neither has been fully peer-reviewed.

[^2]: See: [https://alpo.ge/remark.pdf](https://alpo.ge/remark.pdf)

[^3]: See: [https://sites.google.com/view/tmotp/original-post](https://sites.google.com/view/tmotp/original-post)

[^4]: I mean the “create”-ive process widely, whether it requires creativity or just creation.

[^5]: Source: [No More Heroes - Terence Tao Talks to Numberphile About AI](https://youtube.com/watch?v=bAnwMdfcMVw)

[^6]: Funny how the best [symbolic AI systems](https://en.wikipedia.org/wiki/Symbolic_artificial_intelligence) might turn out to be LLMs, after decades of stalled research in that vein. But I suppose LLMs have turned out to be quite good at a number of tasks they weren’t originally designed for.

[^7]: Source: [How did they crack the Riemann Hypothesis? - Numberphile](https://youtu.be/PjGlt3y-Nco)

[^8]: Disclaimer: The code for this website is largely AI-generated. Meanwhile, the content of my blog posts are human-created by me. For me, the journey is writing prose, not code. See the [colophon](/colophon) for more details.

[^9]: For the coders out there, I recommend [my friend Jenny’s post](https://oblique.security/blog/how-oblique-handles-code-review-etiquette/) on what guidelines to set on AI in software development.

[^10]: Meanwhile in China, [public opinion on AI is more neutral](https://www.theguardian.com/commentisfree/2026/nov/30/europe-america-ai-destroy-world-china-adapting) than negative. See also: [ChinAI #331: Chinese Public Perceptions and Usage of AI (2025 survey)](https://chinai.substack.com/p/chinai-331-chinese-public-perceptions).

[^11]: - Alpöge initially claimed that his unreleased human-readable proof for the Riemann Hypothesis was on the order of 250,000 pages. However, he later clarified in a [tweet](https://x.com/__alpoge__/status/2124987173439209561) that “250,000+ pages was a joke guys!, I find big number extremely hilarious.”
	    
	- Alpöge’s [website says](https://alpo.ge/) to “note that the last solo paper of mine to be published in a journal is from the year i finished undergrad. that is certainly deliberate, though it hurt my career. i decided they must be defeated when i was a kid.” I don't know what this means but I find it slightly concerning.

[^12]: Word on the street is that AI has already cracked [RSA](https://passwork.pro/blog/what-is-rsa-encryption/), which would have earth-shattering ramifications for password encryption everywhere. But personally, I don't believe that has happened.

[^13]: In the linked article, it's interesting they point out that "\[*in*] *our [Charter⁠](https://openai.com/charter/), published in 2018, we say that we* '*are concerned about late-stage AGI development becoming a competitive race without time for adequate safety precautions.*'" I think they've become the thing they feared most.
