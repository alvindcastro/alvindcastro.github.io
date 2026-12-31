---
title: "Looking back at 2026"
date: 2026-12-29T12:00:00Z
---

In December, I finished up at the college where I’d worked for a little over two and a half years. I spent part of my last month walking colleagues through some of the automation I’d built so they could look after it once I’d left.

## Before the first click

A good part of that automation was for testing. I built a platform in Java and Spring Boot that ran Playwright tests against Ellucian Banner, including overnight when there was nobody around to watch. It kept the screenshots, logs and history from each run, and I added AI-generated summaries of the failures so we’d know where to start looking.

Sometimes it took longer to get everything ready for a test than it did to write it. I’d sit down with someone to go over the steps I wanted to automate, and before we’d even got to the first click, we’d be talking about what another department had to do for a record to show up on that screen. I learned a lot about how the college worked in those conversations.

Some of the automation was much smaller. I keep coming back to a little utility I built for a colleague who regularly needed to look something up. We already had a database query that did the job, but running it required tools they didn’t normally use. The utility gave them a simpler way to get the answer themselves. I wonder how many times I’ve thought I’d solved a problem because I had a query I could run.

## Keeping applications open

One of the more memorable projects this year involved helping maintain continuity in student admissions. We needed a temporary way to collect applications and get them into an existing admissions process without creating a considerable amount of manual work for the team.

I worked on a small automation in Python that helped bridge the gap. Writing the code was only part of the job. Getting it to fit into the existing process took plenty of conversations with colleagues who understood what needed to happen to each application.

Our team received an award for that work. I’m particularly grateful to the colleagues who helped me understand the admissions process and worked with me to get the solution in place.

## Monday mornings

My wife works in hotel sales. When a contractor brings in a crew from out of town, somebody has to find them a place to stay. By the time that person starts calling hotels for quotes, they may already have a shortlist. I wondered how much of a head start my wife could get by keeping an eye on publicly available building permits.

That became [Group Scout](https://alvindcastro.github.io/groupscout-blog/blog/origin-story/), a personal project I’ve been working on outside of work. A permit might tell us who the contractor was. Whether the crew was coming from out of town and needed rooms was another question. My wife could open the original permit on her phone from the [Monday morning Slack digest](https://alvindcastro.github.io/groupscout-blog/blog/the-slack-digest/) and decide whom to call.

In the spring I was trying to figure out what would make a lead worth sending her. By December I was working on what to tell her when there was nothing to send. An empty list could mean Group Scout had checked all the sources and found nothing worth following up on. It could also mean a page was unreadable or the scoring had failed, and the message looked the same either way. I [changed the report](https://github.com/alvindcastro/groupscout/commit/5b34239e69c186ebc7091b89d2af22a2273b12cb) so she could tell which kind of morning she was having.

## Checking the answers

Group Scout isn’t the only place I’ve been tinkering with AI. I’ve also been [tracing a coding agent on my desktop](https://alvindcastro.github.io/blog/notes-on-instrumenting-a-local-coding-agent/) to see where the time was going, and I built a small pilot using retrieval-augmented generation (RAG) to answer questions about technical documentation. When someone asked it something, it searched the documents first and passed the closest matches to the model along with the question. The model was told to answer from those passages and to say so if they didn’t cover it. The answer came back with its sources, so anyone who wanted to could go and read the original.

Telling a model to do that doesn’t mean it will, which is why I’ve been writing evals for my own projects. The ones for Group Scout include a made-up permit with someone’s phone number and email address on it. Neither one should end up in the lead. By default these evals don’t call a live model, so they mostly tell me whether the code around the model is doing its job. Whether the model itself would get a real permit right is a separate question, and it’s one I’d like to spend more time on.

I came back to the question of what a missing record means in Municipal IQ, a little Go project I started to learn how a city might test a change of financial systems. In one of the examples, a parent pays $125 for swimming lessons. The payment shows up in the old system’s records and disappears from the new one. Since I made up the transactions, I had the unfair advantage of knowing which row I’d left out.

One of the deliberately bad summaries in the eval recommends refunding the parent. All the files tell us is that the payment is missing from that batch. It might turn up in the next one. The checker rejects the refund instruction, and it’ll also reject an otherwise correct draft if I change $125 to $125.01. So far I’ve been able to supply all the wrong answers I need without calling a model.

## Looking ahead to 2027

Come January, I’ll be starting a new job in AI and automation. I’ve already been mixing the two, whether that was summarizing test failures at the college or scoring hotel leads at home. I’m looking forward to working with clients across different industries and getting a better understanding of how they decide which problems are worth automating.

I’ve been using AI to help me write software for a while now, and it’s become much easier to get a working version of an idea together. I’m still working out how many of those ideas I’d like to be maintaining a year from now. Git can tell you when I committed a change, right down to the second. If you’d like to know why I made it, we’re both hoping I wrote a decent commit message.

Back in March, I [wrote about wanting to keep a record of my decisions](https://alvindcastro.github.io/blog/notes-on-building-small-useful-systems/) while I could still remember what else I’d considered. Going by the dates on this blog, you’d think I’d had a busy spring and taken the rest of the year off. My goal for 2027 is to publish a post here once a month. I could probably put together a little application to keep track of that. I’m going to try a calendar first.
