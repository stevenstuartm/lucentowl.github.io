---
layout: post
title: "Engineers Deceive Themselves With Simplicity"
date: 2026-12-03
description: "Simple answers often win because they end the discomfort of not knowing, not because evidence supports them. Clarity admits there is more to the story and makes the essential part usable, while simplicity claims there is nothing more, and that claim is where self-deception lives, for juniors grabbing the surface answer and seniors copying someone else's finished solution."
tags: [leadership, decision-making, troubleshooting, career, software-engineering]
author: steven-stuart
sources:
  - title: "Alfred Korzybski: Science and Sanity (1933), the source of \"the map is not the territory\""
    url: "https://en.wikipedia.org/wiki/Science_and_Sanity"
  - title: "Rich Hickey: Simple Made Easy (Strange Loop, 2011)"
    url: "https://www.infoq.com/presentations/Simple-Made-Easy/"
  - title: "Fred Brooks: The Mythical Man-Month (1975), the source of Brooks's law"
    url: "https://en.wikipedia.org/wiki/Brooks%27s_law"
  - title: "Richard Cook: How Complex Systems Fail"
    url: "https://how.complexsystems.fail/"
  - title: "Goodhart's law, including Marilyn Strathern's formulation"
    url: "https://en.wikipedia.org/wiki/Goodhart%27s_law"
  - title: "Kruglanski and Webster: Motivated Closing of the Mind, \"Seizing\" and \"Freezing\" (Psychological Review, 1996)"
    url: "https://pubmed.ncbi.nlm.nih.gov/8637961/"
  - title: "Graber, Franklin, and Gordon: Diagnostic Error in Internal Medicine (Archives of Internal Medicine, 2005)"
    url: "https://pubmed.ncbi.nlm.nih.gov/16009864/"
  - title: "Richard Feynman: Cargo Cult Science (Caltech commencement address, 1974)"
    url: "https://calteches.library.caltech.edu/51/2/CargoCult.htm"
  - title: "Barry M. Staw: Knee-Deep in the Big Muddy (Organizational Behavior and Human Performance, 1976)"
    url: "https://doi.org/10.1016/0030-5073(76)90005-2"
  - title: "Mark Keil: Pulling the Plug: Software Project Management and the Problem of Project Escalation (MIS Quarterly, 1995)"
    url: "https://misq.umn.edu/pulling-the-plug-software-project-management-and-the-problem-of-project-escalation.html"
---

Engineers and the businesses they build for crave the binary answer. In project management, production troubleshooting, quality control, and software architecture, the truth tends to be more complex than anyone in the room imagined. Yet the reflex is to grab the nearest simple "truth" that floats by. It gives us confidence by letting us escape the complexity, whether or not we know we're fooling ourselves. That reflex also makes teams easy to mislead. They accept the simple answer, and they often fight for it.

## "It's Simple" Is the Easiest Thing to Say

Consider the instructor who says "it's simple!" The phrase does three things at once. It shuts down questions, because if it's simple and you don't get it, the problem must be you. It covers for an inability to explain. And it lets the speaker claim mastery without ever demonstrating it. Often, "it's simple" is a confession that the speaker can't teach the thing, delivered with enough confidence that nobody notices.

People reach for the word "simple" because the word is easy. It comes close to what they mean most of the time, but it doesn't capture it, and it lets the speaker skip the rest of the explanation, even if only for now. The word we often use to praise good work is itself a small version of the problem.

## Clarity Admits There Is More

Clarity is about how a truth is presented. A clear explanation gives the truth a usable shape and marks what it leaves out. In effect, it says "there's more here, but this is the part that matters for this decision." It serves the listener's understanding.

The kind of simplicity this post is about is a claim about the truth itself, the claim that nothing more exists. It serves the comfort of whoever holds it.

The distinction is older than software. In 1933, Alfred Korzybski, a scholar who studied how language shapes thinking, wrote that "the map is not the territory." Every description leaves something out, and the trouble starts when we forget that it does. Clarity is a map with its edges marked. Simplicity is a map that claims to be the territory.

### Brevity Isn't the Problem

Explaining a database migration to an executive in three sentences isn't deception. It becomes deception only when the three sentences claim to be the whole story. Good simplification keeps the shape of the truth at a lower resolution and says so. Deceptive simplification swaps in a different, easier truth. The two can use the same number of words, but one marks its edges and the other claims to have none.

### Good Design Is Clear Before It Is Simple

Engineers praise simplicity more than almost any other quality, so this distinction requires care. In "Simple Made Easy," Rich Hickey separates simple, meaning not intertwined, from easy, meaning near at hand and familiar. A design that is simple in Hickey's sense keeps each concern separate, so each part's purpose stays visible. This is the simplicity worth praising. Its untangled structure is what lets a design be explained clearly, because each part can be described without hiding the others.

A design with fewer parts that fully does the job has earned its small size. A design with fewer parts because it ignores real requirements hasn't removed complexity. It has hidden it in the requirements it skipped, and it will come back at a worse time. When we praise simple design, we're praising the first kind.

### Occam's Razor Is Measured Against the Evidence

Occam's razor looks like a defense of the simple answer. It isn't. In plain terms, it says not to assume more causes than you need to explain what you see. The weight falls on "need," and the evidence decides what you need. The razor compares explanations that each account for all the facts, and among those it prefers the one with the fewest unsupported leaps. That preference is a default, and further investigation can overturn it.

A simple answer that drops the inconvenient fact isn't what the razor prefers. It's incomplete. Fewer leaps never means fewer facts. Because every candidate must account for every fact, the razor requires looking at a fuller set of facts and causes than the surface answer did. People can ignore even Occam because applying it honestly takes more tedious effort.

## Every Domain Has Its Simple Answer

The opening named four areas where teams grab the simple answer: project management, production troubleshooting, quality control, and software architecture. Here is one example from each.

### "Add People" Turns a Late Project Into Arithmetic

In project management, a late project invites the simple answer. The schedule slipped, so the team must be too small, so the answer is more people. In "The Mythical Man-Month," Fred Brooks observed that adding people to a late software project makes it later. New people take time to become productive, and every added person adds lines of communication that the existing team has to maintain.

Brooks himself introduced his law with "oversimplifying outrageously," and that admission makes it clear rather than simple. It is a usable shape with its edges marked. The "add people" answer has no edges. It treats the work as evenly divisible and skips the question of why the project slipped, which is often unclear scope or late discovery that more hands won't fix.

### "The Deploy Did It" Closes the Investigation

Consider an outage where latency spikes twenty minutes after a deploy. The deploy is the obvious suspect, and rolling it back is a decisive, sensible move. But the team's belief that the deploy caused the spike is separate from the rollback. If the rollback goes out and latency recovers, the deploy gets the blame and everyone goes home relieved. Usually that's the right call, because recovery after a rollback is good evidence. But if the actual cause was a dependency that recovered on its own around the same time, the team now holds a confident, simple story that is wrong, and the real cause is still waiting.

The incident review has its own version. Richard Cook's "How Complex Systems Fail" argues that overt failure requires multiple faults, so there is no isolated cause of an accident, only the linking of several contributors. He traces the search for a single root cause to a social and cultural need to blame specific, localized forces rather than to technical understanding.

"Root cause: human error" is the canonical simple answer. It closes the ticket and assigns the discomfort to a person. It also leaves every other contributing fault exactly where it was.

### "Coverage Is Green" Turns Quality Into a Number

A coverage report is a map that's easy to mistake for the territory. Ninety percent line coverage says ninety percent of the lines ran during the tests. It says nothing about whether any test checked what those lines did, and a test with no assertions raises coverage as much as a good one does. When a team reports that coverage hit its target, so quality is fine, the number has stopped being evidence and become the answer. Goodhart's law, in the anthropologist Marilyn Strathern's wording, states the general case: "When a measure becomes a target, it ceases to be a good measure."

### "Rebuild It" Turns Architecture Into a Binary

No decision attracts the simple answer more reliably than whether to rebuild a system. The old system is bad, the new one will be good, and the show of due diligence usually arrives after the conclusion. The binary skips the middle path, such as an abstraction layer that lets new code replace the old system piece by piece while users and the business keep getting value, because that path means holding two systems in mind at once. I have yet to see a rebuild decided this way do anything other than throw away everything the old system knew and earned. A rebuild chosen after honestly weighing the middle path is a different decision, and sometimes the right one.

## Why We Grab the Simple Answer

None of this is new to experienced engineers, and they still grab the simple answer. The pull doesn't come from a lack of knowledge.

### The Answer That Ends the Discomfort

Arie Kruglanski and Donna Webster's research on the need for cognitive closure describes two tendencies: an urge to reach an answer quickly ("seizing") and an urge to hold onto it once reached ("freezing"). In their account, the need for closure rises when thinking gets harder or more unpleasant, under conditions like time pressure, noise, and fatigue. That describes the deploy outage above.

Medicine has studied what these urges cost. Mark Graber and colleagues reviewed 100 cases of diagnostic error by internal medicine doctors and found that premature closure, failing to keep considering reasonable alternatives after an initial diagnosis, was the single most common cause. Most cases involved several factors, system problems among them, but faulty knowledge was rare. The doctors usually knew enough, and the most common failure was that they stopped looking.

### Some Exits Are Sold to Us

Not every simple answer is one we reach for ourselves. Some are offered to us, and the more discomfort a problem carries, the easier the offer is to accept. Observability tooling is often sold with a pitch that reduces to "install the platform and you'll see your system." The platform does see mechanics, like a call that timed out or a span that slowed down. It can't tell whether a rejected request was the system working as designed or an actual fault. Only the team's own code knows which outcomes it expects. A team that buys the pitch sees no reason to record that, so in the first outage its dashboards can't separate the fault from expected rejections.

This is what makes teams easy to mislead. The seller doesn't need to lie, because the offer fits the craving and the buyer fills in the rest.

### You See the Result, Not the Thinking

When I walk into a well-organized room where the life someone lives seems simple, I'm not seeing an absence. I'm seeing the result of a lot of consideration about what is needed, what isn't, and how best to support the goals of daily life. That person didn't remove complexity. They worked through cause and effect that most of us don't take the time to consider, and what's left looks simple because the thinking is invisible. The surface misleads in both directions, though. A clean desk can be little more than a performance, and a cluttered desk can sit in front of a mind that spends more time on deeper problems. Judging depth by visible order is the same "it's simple" reflex this post is about.

The observer confuses the result with the process and concludes the answer was simple. That mistake opens a second way simplicity deceives. The first is grabbing the surface answer yourself. The second is copying someone else's clean result without their thinking.

Richard Feynman described the same pattern in science in his 1974 Caltech commencement address, and called it cargo cult science. Islanders in the South Seas had seen planes land with supplies during the war, so they built runways lined with fires and a wooden hut for a controller, hoping the planes would land again. They reproduced the visible form exactly. The planes didn't come, because the form was never what brought them.

Software has plenty of mock airstrips. Agile spread as the visible rituals of teams that had thought hard about their own constraints, and other teams often copied the rituals without the thinking. "Best practices" are someone else's clean room. They look simple because the tradeoffs were settled somewhere you weren't present.

### Experience Changes Where the Answer Comes From

The habit is easy to read as a junior developer's problem, and I see it in even the most experienced professionals. What changes with experience is the form.

A junior developer tends to grab the surface answer, like the first plausible cause or the first fix a search turns up. A senior engineer tends to grab the cookie-cutter solution that someone else worked hard for, or that their own past self earned in a different context. "It worked at my last company" is a clean room copied from memory. Experience doesn't cure the reflex. It stocks a bigger library of finished answers to copy from.

I think the senior's version is more dangerous. It looks like good, well-earned judgment and carries authority, so people trust it more blindly and defend it more ardently.

## Teams Defend the Simple Answer

Once a team has a simple answer, it tends to fight for it.

Barry Staw's 1976 study "Knee-Deep in the Big Muddy" found that people who feel personally responsible for a decision commit more resources to it when it starts failing, not fewer. Among participants who got the same news of failure, those who had made the original decision invested more, so the escalation tracked authorship rather than evidence. Mark Keil found the same pattern in a 1995 case study of a runaway software project, where psychological, social, and organizational forces kept a failing course of action alive.

Once a simple answer has been said out loud, defending it protects the person who said it. That is Kruglanski's freezing with a reputation attached.

In a group, the defense can happen without anyone choosing it. When nobody has checked the direction, each person assumes someone else did, and the team's momentum starts to read as confirmation. Questioning the answer then feels like slowing everyone down, and whoever asks becomes the obstacle.

## Focus Sets Things Aside, Simplicity Deletes Them

Focus sets things aside on purpose, and it knows what it set aside. "Out of scope for now" keeps those causes on the map, where they can be picked up when they matter. That makes focus a form of clarity.

Simplicity turns "out of scope" into "not real." The causes get deleted instead of postponed.

Being practical and decisive within today's constraints has nothing to do with simplicity. Decisiveness is choosing among options you can see, with the constraints you can see, and accepting that you'll act before you know everything. This isn't an argument for more analysis. Under the time pressure that raises the need for closure, engineering teams rarely suffer from too much research or documentation. The problem teams have far more often is the simple answer, and a long deliberation can end on one too.

The pressure to be productive pushes focus toward simplicity, because carrying the deferred list is tiring and deleting it feels like progress. It often produces the opposite. The deleted causes come back as the outage, the rework, or the plan that kept going after it stopped making sense, and by then nobody remembers they were ever on the list.

Memory is the wrong place to keep that list. Written down, as an open item on the incident or a line in the decision record, it survives without anyone having to carry it.

The record needs more than the conclusion, though. Yesterday's clear decision becomes today's simple answer once its reasons are forgotten, and "we chose X" hardens into "X is right." Write down what the decision rested on, so that when the circumstances or options change, the decision can be reopened instead of defended.

## Questions for the Answer You're Holding

You can't tell a simple answer from a clear one by how it sounds, and plenty of obvious answers turn out to be right. So these questions don't reject the answer you're holding. They check whether it was earned. Ask them at a set point, such as before an answer goes into the incident record or the decision log, so the check doesn't wait on someone feeling doubt:

- **Does it account for the inconvenient observation?** If one fact doesn't fit, the answer is incomplete, however confident everyone is.
- **Can you say what would prove it wrong?** An answer with no way to fail isn't an explanation. It's a resting place.
- **Did it arrive before the investigation or after it?** The simple answer often shows up first and then recruits evidence.

## The Easiest Person to Fool

Feynman's first principle in that same address was that "you must not fool yourself," and he added that "you are the easiest person to fool." The simple answer is how we do it. We don't need anyone to build an elaborate lie for us. We only need someone to offer an exit from the complexity, and we'll defend that exit ourselves.

This may be the divide that matters most between people who lead technical work well and people who don't, and it doesn't follow seniority. The people who resist grabbing the simple answer deceive themselves less easily, and they lead others better through technical decisions and production outages. They aren't immune to the pull, and they don't rely on catching it in the moment. They decide with what they can see, write down what each decision rests on and what it set aside, reopen it when that changes, and check an answer before they defend it. They choose clarity, which admits there is more and still lets them act.
