---
title: "Looking back at 2026"
date: 2026-12-29T12:00:00Z
---

I finished up at Douglas College in December, a little over two and a half years after I started. I spent part of the month walking colleagues through some of the automation I’d built so they could look after it once I’d left.

## Before the first click

A good part of that automation was for testing. I built a platform in Java and Spring Boot that ran Playwright tests against Ellucian Banner, including overnight when there was nobody around to watch. It kept the screenshots, logs and history from each run, and I added AI-generated summaries of the failures so we’d know where to start looking.

Sometimes it took longer to get everything ready for a test than it did to write it. I’d sit down with someone to go over the steps I wanted to automate, and before we’d even got to the first click, we’d be talking about what another department had to do for a record to show up on that screen. I learned a lot about how the college worked in those conversations.

Some of the automation was much smaller. I keep coming back to a little utility I built for a colleague who needed to look up an identifier using an email address. We already had a query that did exactly that. The utility let them enter the address and get the answer without having to open a database client and run the query themselves. I wonder how many times I’ve thought I’d solved a problem because I had a query I could run.

## Keeping applications open

In November, an outage meant we needed a temporary way to keep applications open. An online form let us collect them, but it left the admissions team with a spreadsheet full of information to enter into the student information system.

The college already had a way to import applications from XML files, so I wrote a Python script that took the responses from the spreadsheet and produced the files the import expected. That saved someone from having to type in everything the applicants had just typed in. Put like that, it sounds simple, but there were a lot of moving parts between the form and the student information system. Getting them to line up took plenty of conversations with the people who had a stake in the process. The form and the script were temporary, but everything after them was a process the team already knew.

Our team was selected for the President’s Team Excellence Award for that work. I’m particularly grateful to the colleagues who helped me understand what needed to happen to each application after someone clicked Submit.

## Monday mornings

My wife works in hotel sales. When a contractor brings in a crew from out of town, somebody has to find them a place to stay. By the time that person starts calling hotels for quotes, they may already have a shortlist. I wondered how much of a head start my wife could get by keeping an eye on the building permits that municipalities publish.

That became [Group Scout](https://alvindcastro.github.io/groupscout-blog/blog/origin-story/). A permit might tell us who the contractor was. Whether the crew was coming from out of town and needed rooms was another question. My wife could open the original permit on her phone from the [Monday morning Slack digest](https://alvindcastro.github.io/groupscout-blog/blog/the-slack-digest/) and decide whom to call.

In the spring I was trying to figure out what would make a lead worth sending her. By December I was working on what to tell her when there was nothing to send. An empty list could mean Group Scout had checked all the sources and found nothing worth following up on. It could also mean a page was unreadable or the scoring had failed, and the message looked the same either way. I [changed the report](https://github.com/alvindcastro/groupscout/commit/168d385df6ef9cb8775c43d1e338bfeff72b7536) so she could tell which kind of morning she was having.

## Checking the answers

Group Scout isn’t the only side project where I’ve been tinkering with AI. I’ve also been [tracing a coding agent on my desktop](https://alvindcastro.github.io/blog/notes-on-instrumenting-a-local-coding-agent/) to see where the time was going, and writing evals for a couple of my own apps. One is [a demo that answers student questions](https://github.com/alvindcastro/askoc-mvp) using made-up records. The test questions spell out where an answer should come from, what the app should do next and whether a person should take over. If a transcript is stuck because of a financial hold, the app should open a case for staff and leave the payment reminder alone.

Group Scout has its own set, including a made-up permit with someone’s phone number and email address on it. Neither one should end up in the lead. By default these evals don’t call a live model, so they mostly tell me whether the code around the model is doing its job. Whether the model itself would get a real permit right is a separate question, and it’s one I’d like to spend more time on.

## Looking ahead to 2027

In January I’ll be joining Adaptive Technical as an AI and Automation Developer. This year the automation was mostly at work and a lot of the AI tinkering was at home, so it’s convenient to find them both in the same job title.

I’ve been using AI to help me write software for a while now, and it’s become much easier to get a working version of an idea together. I’m still working out how many of those ideas I’d like to be maintaining a year from now. Git can tell you when I committed a change, right down to the second. If you’d like to know why I made it, we’re both hoping I wrote a decent commit message.

Back in March, I [wrote about wanting to keep a record of my decisions](https://alvindcastro.github.io/blog/notes-on-building-small-useful-systems/) while I could still remember what else I’d considered. Going by the dates on this blog, you’d think I’d had a busy spring and taken the rest of the year off. My goal for 2027 is to publish a post here once a month. I could probably put together a little application to keep track of that. I’m going to try a calendar first.
