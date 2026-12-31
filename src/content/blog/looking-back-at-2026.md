---
title: "Looking back at 2026 and ahead to 2027"
date: 2026-12-30T20:00:00Z
---

One of my colleagues at the college needed to look something up fairly often. We already had a database query that gave them the answer, but running it meant learning to use a few tools they didn’t otherwise need.

I built a little utility so they could get the answer themselves. I’ve been wondering how many times over the years I’ve considered a problem solved because I could get the answer on my machine.

## Looking back at 2026

I finished up at the college in December after a little over two and a half years. I spent part of my last month walking colleagues through some of the software I’d built, including a test automation platform written in Java using Spring Boot and Playwright.

The tests ran against Ellucian Banner overnight. If something failed, we had screenshots and logs to go through in the morning, along with a history of previous runs. I eventually added AI-generated summaries to give us an idea of where to start looking.

I learned a surprising amount about how the college worked just getting those tests ready to run. I’d sit down with someone to go over what they did on a particular screen and we’d end up talking about what someone in another department had to do for a record to appear there in the first place.

I had quite a few of those conversations with colleagues in admissions when we needed a temporary way to keep applications open. We could collect the information through an online form, but that still left someone with a spreadsheet full of applications to enter into the student information system.

Fortunately, the college already had a way to import applications. I wrote a Python script to put the form responses into the format the importer expected. Our team received an award for that work, and I’m particularly grateful to the colleagues who helped me understand what had to happen to each application after someone clicked Submit.

At home, I built [Group Scout](https://alvindcastro.github.io/groupscout-blog/blog/origin-story/) to help my wife find hotel sales leads in publicly available building permits. The idea was to give her a chance to get in touch with contractors bringing in crews from out of town before they’d settled on a place to stay.

By December I was working on what to send her on a Monday morning when I had no leads. An empty list could mean we’d checked all the sources and found nothing worth a call. It could also mean we’d had trouble reading a page or scoring the leads. I [changed the report](https://github.com/alvindcastro/groupscout/commit/5b34239e69c186ebc7091b89d2af22a2273b12cb) so she could tell the difference.

I ran into another version of that problem in Municipal IQ, a little Go project I started to see how a city might test a change of financial systems. In my test data, a parent pays $125 for swimming lessons. The payment shows up in the old system but is missing from the batch I’m checking in the new one. One of the deliberately bad summaries I wrote recommends a refund. For all we know from those files, the payment could be in the next batch.

I also built a small pilot using retrieval-augmented generation (RAG) to answer questions about technical documentation. When someone asked it something, it searched the documents first and passed the closest matches to the model along with the question. The model was told to answer from those passages and to say so if they didn’t cover it. The answer came back with its sources, so anyone who wanted to could go and read the original.

Telling a model to do that doesn’t mean it will, which is why I’ve been writing evals for my own projects. The ones for Municipal IQ reject that refund, and they’ll also reject an otherwise correct draft if I change $125 to $125.01. The ones for Group Scout include a made-up permit with someone’s phone number and email address on it. Neither one should end up in the lead. By default these evals don’t call a live model, so they mostly tell me whether the code around the model is doing its job. Whether the model itself would get a real permit right is a separate question, and it’s one I’d like to spend more time on.

## Looking ahead to 2027

In January I’ll be starting a new job in AI and automation, working with clients across different industries. I’ve been thinking about what I’d have quoted for that little database utility if my colleague had been a prospective client.

I could probably estimate how long it would take me to build. I’d have a much harder time working out what it was worth to them. For a start, I’d want to know what happened while they waited for the answer. Could they get on with something else? Was there someone sitting across the desk waiting for it as well?

I’d like to move towards solution architecture, and I’m looking forward to seeing how those early conversations turn into a proposal. By December I hope to have a few systems in production and a chance to go back to the people using them to find out how much work we actually saved them.

I’ve been using coding agents for a while now. I’ve been [tracing one on my desktop](https://alvindcastro.github.io/blog/notes-on-instrumenting-a-local-coding-agent/) to see where the time was going, and I’m still working out how much time I’d be willing to take off an estimate on their account. Say we quote a fixed price for an integration and allow five days for it. If a coding agent helps me deliver it in three, we’ve done quite well out of it. What happens to the price of the next job once everybody quoting on it can do it in three days?

That might put the work within reach of a business that’s been making do with a particularly awkward spreadsheet for years. It might also mean a company can get through next year’s work without filling a vacancy. I’m less convinced than I used to be that seniority offers much protection, given how often I already ask an agent to help me investigate a problem or review a change.

One thing I’ll have to watch is how well I know my way around the systems I’m responsible for. I learned a good deal about the older ones by doing the very work I’m now quite happy to hand over to an agent.

At home, I could quite happily spend another year adding municipalities to Group Scout without finding out whether a hotel would pay for it. I’d like to sit down with a few people in hotel sales and go through a sample of the [Monday morning digest](https://alvindcastro.github.io/groupscout-blog/blog/the-slack-digest/) with them. I’m curious which contractors they already know, whom they’d call and how much digging they’d still have to do before picking up the phone.

I’ve set myself the goal of publishing something here once a month in 2027. I’ve already written about how I put together the list of leads my wife gets on Monday morning. I’d quite like to write about what became of those leads by Friday.
