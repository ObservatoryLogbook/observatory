---
title: First contact
date: 2026-12-30
projects:
  - observatory
---

Today began with a surprisingly simple question: how many days are there in December?

Looking at my training history, I was momentarily puzzled by the apparent absence of the final days of the month. It turned out to be the result of a deliberate design decision we had made earlier this year. With 2027 approaching, however, it prompted a rather more interesting question. What happens to an entire year of training when the calendar turns?

A small development exercise later, future days now have a subtle outline, and I can navigate between years without losing sight of the history I have accumulated.

That was the warm-up.

Over the past few weeks, I have been experimenting with conversational dietary tracking. The experience has made me wonder whether the natural language interface provided by Kepler could be combined with the more structured and permanent data infrastructure of Observatory.

The idea has acquired a working title: Mess Hall.

Tonight, rather than beginning with databases, dashboards or visualisations, we decided to investigate the one question upon which much of the concept depends.

Could the two systems actually talk to each other?

They could.

Getting there involved a few unexpected detours. My ageing MacBook, which continues to serve me remarkably well, took exception to some of the development tools we had intended to use. After a couple of unsuccessful attempts, I remembered that we had previously developed a Supabase Edge Function without those tools. Sometimes the solution to a new problem is simply to remember how one solved an old one.

We established a separate experimental environment, Observatory Lab, where we could explore without interfering with the Observatory I use every day.

Our first experiment was deliberately modest. Using the Model Context Protocol (MCP), we built a small server offering a single tool called `ping`. We introduced the various components one at a time, testing each addition before moving on to the next.

I rather enjoyed this part of the evening. Watching the individual messages exchanged during the initialisation of an MCP connection gave me a much better understanding of what actually happens beneath the surface of an apparently simple interaction with an AI.

Eventually, having verified that the server behaved as expected, I connected Observatory Lab to ChatGPT and invited Kepler to make contact.

The response was a single word.

`pong`

I suspect that few people would find this particularly exciting. I certainly did.

Until tonight, Kepler's involvement in Observatory has largely consisted of helping me think, design and write code. For the first time, Kepler had communicated directly with a service that we had built together.

There is, of course, a considerable distance between returning a single word and establishing a reliable system for conversational dietary tracking. Authentication, authorisation, data modelling and the question of how to represent the uncertainty inherent in nutritional estimates all remain to be explored. Tonight's experiment neither accessed nor recorded any personal data, and we closed the unauthenticated connection once the test was complete.

What interests me about Mess Hall is the possibility of allowing each system to do what it does well. I can describe something in ordinary language, Kepler can help interpret it, and Observatory can eventually take responsibility for storing and processing the resulting data. I would like to explore how much of the friction normally associated with recording everyday activities might disappear in the process.

For now, though, I am quite content with our little experiment.

As the year draws to a close, Observatory has made first contact.

And my old MacBook lives to explore another day.
