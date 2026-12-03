---
layout: post
title: "Engineers Deceive Themselves With Simplicity"
date: 2026-12-03
description: "Simple answers often win because they end the discomfort of not knowing, not because evidence supports them. Clarity admits there is more to the story and makes the essential part usable, while simplicity claims there is nothing more, and that claim is where self-deception lives, for juniors grabbing the surface answer and seniors copying someone else's finished one."
tags: [leadership, decision-making, troubleshooting, career, software-engineering]
author: steven-stuart
sources:
  - title: "Alfred Korzybski: Science and Sanity (1933), the source of \"the map is not the territory\""
    url: "https://en.wikipedia.org/wiki/Science_and_Sanity"
  - title: "Rich Hickey: Simple Made Easy (Strange Loop, 2011)"
    url: "https://www.infoq.com/presentations/Simple-Made-Easy/"
  - title: "Kruglanski and Webster: Motivated Closing of the Mind, \"Seizing\" and \"Freezing\" (Psychological Review, 1996)"
    url: "https://pubmed.ncbi.nlm.nih.gov/8637961/"
  - title: "Graber, Franklin, and Gordon: Diagnostic Error in Internal Medicine (Archives of Internal Medicine, 2005)"
    url: "https://pubmed.ncbi.nlm.nih.gov/16009864/"
  - title: "Richard Cook: How Complex Systems Fail"
    url: "https://how.complexsystems.fail/"
  - title: "Richard Feynman: Cargo Cult Science (Caltech commencement address, 1974)"
    url: "https://calteches.library.caltech.edu/51/2/CargoCult.htm"
---

Before writing anything for this post, the phrase I started with in my mind was "deception is simplicity." It's a bad way to state the point, but I still like it for how it convicts me to view myself honestly. When I chose a personal brand and professional focus, I had to decide what I valued more, and I chose clarity above anything. Oddly enough, I've spent a while since then working out why.

People crave the binary answer. In business logic, troubleshooting, technical tradeoffs, cost and value analysis, risk assessment, and architecture, the truth tends to be more complex than anyone in the room imagined. Yet the reflex is to grab the nearest simple "truth" that floats by, because it gives us confidence by letting us escape the complexity, whether or not we know we're fooling ourselves. Anyone who wants to deceive us is best served by simplicity. People accept it, and they often fight for it.

## "It's Simple" Is the Easiest Thing to Say

Consider the instructor who says "it's simple!" The phrase does three things at once. It shuts down questions, because if it's simple and you don't get it, the problem must be you. It covers for an inability to explain. And it claims mastery while skipping the work of showing it. Often, "it's simple" is a confession that the speaker can't teach the thing, delivered with enough confidence that nobody notices.

People reach for the word "simple" because the word is easy. It roughly conveys the point most of the time, but it fails to capture what they mean, and something is being avoided even when it's only avoided for now. The word we often use to praise good work is itself a small version of the problem.

## Clarity Admits There Is More

Clarity is about how a truth is presented. A clear explanation gives a usable shape and marks what it leaves out: "there's more here, but this is the part that matters for this decision." It serves the listener's understanding.

Simplicity, the kind this post is about, is a claim about the truth itself, that nothing more exists. It serves the comfort of whoever holds it. Clarity is a map with its edges marked. Simplicity is a map that claims to be the territory, the confusion Alfred Korzybski warned against when he wrote that the map is not the territory.

The test between them is whether the answer admits there's more to the story, even if it postpones it.

### Simplifying for an Audience Is Clarity

Explaining a database migration to an executive in three sentences isn't deception. It becomes deception only when the three sentences claim to be the whole story. Good simplification keeps the shape of the truth at a lower resolution and says so. Deceptive simplification swaps in a different, easier truth. The two can use the same number of words, and they come from different intentions.

### Good Design Is Clear Before It Is Simple

Engineers praise simplicity more than almost any other quality, so this distinction needs care. In "Simple Made Easy," Rich Hickey separates simple, meaning not intertwined, from easy, meaning near at hand and familiar. A design that is simple in Hickey's sense keeps each concern separate, so each part's purpose stays visible. That is clarity under another name.

A design with fewer parts that fully does the job has earned its small size. A design with fewer parts because it ignores real requirements hasn't removed complexity. It has hidden it in the requirements it skipped, and the complexity will come back later at a worse time. When we praise simple design, we're praising the first kind. The second kind only looks the same.

## Occam's Razor Is Measured Against the Evidence

Occam's razor looks like a defense of the simple answer. It isn't. The usual statement says not to multiply entities beyond necessity, and the operative words are "beyond necessity." Necessity is set by the evidence. The razor compares explanations that each account for all the facts, and among those it prefers the one with the fewest unsupported leaps, as the default until further investigation says otherwise.

A simple answer that drops the inconvenient fact isn't parsimonious. It's incomplete. Occam doesn't avoid complexity. It requires looking at a fuller set of facts and causes than the surface answer did, and that digging is exactly what the surface answer lets us skip. People ignore even Occam because applying it honestly takes work.

## Why We Accept the Simple Answer

None of this is new to experienced engineers, and they still grab the simple answer. The pull doesn't come from a lack of knowledge.

### The Answer That Ends the Discomfort

Arie Kruglanski and Donna Webster's research on the need for cognitive closure describes two tendencies: an urge to reach an answer quickly ("seizing") and an urge to hold onto it once reached ("freezing"). In their account, the need for closure rises when thinking gets harder or more unpleasant, under conditions like time pressure, noise, and fatigue. That describes a production outage.

Medicine has studied what this costs. Mark Graber and colleagues reviewed 100 cases of diagnostic error by internists and found that premature closure, failing to keep considering reasonable alternatives after an initial diagnosis, was the single most common cause. Most cases involved several factors, system problems among them, but faulty knowledge was rare. The doctors usually knew enough, and the most common failure was that they stopped looking.

Consider an outage where latency spikes twenty minutes after a deploy. The deploy is the obvious suspect, and rolling it back is a decisive, sensible move. But the team's belief that the deploy caused the spike is a separate thing from the rollback. If the rollback goes out and latency recovers, the deploy gets the blame and everyone goes home relieved. If the actual cause was a dependency that recovered on its own around the same time, the team now holds a confident, simple story that is wrong, and the real cause is still waiting.

### "Root Cause" Is the Answer Reviews Want

The incident review has its own version. Richard Cook's "How Complex Systems Fail" argues that overt failure requires multiple faults, so there is no isolated cause of an accident, only the linking of several contributors. He traces the search for a single root cause to a social and cultural need to blame specific, localized forces rather than to technical understanding.

"Root cause: human error" is the canonical simple answer. It closes the ticket and assigns the discomfort to a person. It also leaves every other contributing fault exactly where it was.

## You See the Result, Not the Thinking

When I walk into a well-organized room where the life someone lives seems simple, I'm not seeing an absence. I'm seeing the result of a lot of consideration about what is needed, what isn't, and how best to support the goals of daily life. That person didn't remove complexity. They worked through cause and effect that most of us don't take the time to consider, and what's left looks simple because the thinking is invisible.

The observer confuses the result with the process and concludes the answer was simple. That mistake opens a second way simplicity deceives. The first is grabbing the surface answer yourself. The second is copying someone else's clean result without their thinking.

Richard Feynman described the same pattern in science in his 1974 Caltech commencement address, and called it cargo cult science. Islanders in the South Seas had seen planes land with supplies during the war, so they built runways lined with fires and a wooden hut for a controller, hoping the planes would land again. They reproduced the visible form exactly. The planes didn't come, because the form was never what brought them.

Software has plenty of mock airstrips. Agile spread as the visible rituals of teams that had thought hard about their own constraints, and other teams often copied the rituals without the thinking. "Best practices" are someone else's clean room. They look simple because the tradeoffs were settled somewhere you weren't present. Reference architectures can sometimes keep the boxes and drop the reasons each box exists.

The surface misleads in both directions. A clean desk can be a performance, and a cluttered desk can sit in front of a mind that spends more time on deeper problems. Judging depth by visible order is the same reflex this post is about.

### Experience Changes Where the Answer Comes From

The habit is easy to read as a junior developer's problem, and I see it in even the most experienced professionals. What changes with experience is the form.

A junior developer tends to grab the surface answer, like the first plausible cause or the first fix a search turns up. A senior engineer tends to grab the cookie-cutter solution, hard won by someone else, or by their own past self in a different context. "It worked at my last company" is a clean room copied from memory. Experience doesn't cure the reflex. It stocks a bigger library of finished answers to copy from.

The senior's version is more dangerous. It looks like judgment and carries authority, so people defend it harder and questioning it costs more.

## Focus Sets Things Aside, Simplicity Deletes Them

Being practical and decisive within today's constraints has nothing to do with simplicity. Decisiveness is choosing among options you can see, with the constraints you can see, and accepting that you'll act before you know everything.

Focus sets things aside on purpose, and it knows what it set aside. "Out of scope for now" keeps those causes on the map, where they can be picked up again when they matter. Focus is clarity applied to attention.

Simplicity turns "out of scope" into "not real." The causes get deleted instead of postponed.

The pressure to be productive pushes focus toward simplicity, because carrying the deferred list is tiring and deleting it feels like progress. It often produces the opposite. The deleted causes come back as the outage, the rework, or the plan that kept going after it stopped making sense, and by then nobody remembers they were ever on the list. In the outage above, the decisive move and the focused belief would have been "rolled back, cause unconfirmed." The simple belief was "the deploy did it."

Memory is the wrong place to keep that list. Written down, as an open item on the incident or a line in the decision record, it survives without anyone having to carry it. The record needs more than the conclusion, though. Yesterday's clear decision becomes today's simple answer once its reasons are forgotten, and "we chose X" hardens into "X is right." Write down what the decision rested on, so that when the circumstances or the available options change, the decision can be reopened instead of defended.

## Four Questions for the Answer You're Holding

The simple answer and the clear one can sound identical, and the obvious answer is often the right one. These questions don't reject it. They check whether it was earned. Ask them at a set point, such as before an answer goes into the incident record or the decision log, so the check doesn't wait on someone feeling doubt:

- **Does it account for the inconvenient observation?** If one fact doesn't fit, the answer is incomplete, however confident everyone is.
- **Can you say what would prove it wrong?** An answer with no way to fail isn't an explanation. It's a resting place.
- **Did it arrive before the investigation or after it?** The simple answer often shows up first and then recruits evidence.
- **Is its main appeal that everyone can stop looking?** If the strongest thing about an answer is how good it feels to have one, that feeling is the warning.

## The Easiest Person to Fool

Feynman's first principle in that same address was that "you must not fool yourself," and he added that "you are the easiest person to fool." Simplicity is how we do it. We don't need anyone to build an elaborate lie for us. We only need someone to offer an exit from the complexity, and we'll defend that exit ourselves.

This may be the divide that matters most between people who lead technical work well and people who don't, and it doesn't follow seniority. The people who resist grabbing the simple answer deceive themselves less easily, and they lead others better through technical decisions and production outages. They aren't immune to the pull, and they don't rely on catching it in the moment. They decide with what they can see, write down what each decision rests on and what it set aside, reopen it when that changes, and check an answer before they defend it. They choose clarity, which admits there is more and still lets them act.
