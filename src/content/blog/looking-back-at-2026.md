---
title: "Looking back at 2026"
date: 2026-12-29T12:00:00Z
---

I finished up at Douglas College on December 23, a little over two and a half years after I started. I spent part of the month walking colleagues through some of the software I’d built so they could look after it once I’d left.

Git can tell you when I committed a change, right down to the second. If you’d like to know why I made it, we’re both hoping I wrote a decent commit message.

Back in March, I [wrote about wanting to keep a record of those decisions](https://alvindcastro.github.io/blog/notes-on-building-small-useful-systems/) while I could still remember what else I’d considered. Going by the dates on this blog, you’d think I’d had a busy spring and taken the rest of the year off.

## Before the first click

For most of my time at Douglas, the walkthroughs went the other way. I’d sit down with someone to go over the steps in a test I wanted to automate in Ellucian Banner. Before we’d even got to the first click, we’d be talking about what someone in another department had to do for a record to show up on that screen.

Sometimes it took longer to get everything ready for a test than it did to write it. I learned a lot about how the college worked in those conversations.

I keep coming back to a little utility I built for a colleague who needed to look up an identifier using an email address. We already had a query that did exactly that. The utility let them enter the address and get the answer without having to open a database client and run the query themselves.

I wonder how many times I’ve thought I’d solved a problem because I had a query I could run.

In November, an outage meant we needed a temporary way to keep applications open. We could collect applications through an online form. That still left the admissions team with a spreadsheet full of information to enter into the student information system.

The college already had a way to import applications from XML files. My part was to write a Python script that took the responses from the spreadsheet and produced the files our existing process expected. That saved someone from having to type in everything the applicants had just typed in.

Our team was selected for the President’s Team Excellence Award for that work. I’m particularly grateful to the colleagues who helped me understand what needed to happen to each application after someone clicked Submit.

## Monday mornings

My wife works in hotel sales. When a contractor brings in a crew from out of town, somebody has to find them a place to stay. By the time that person starts calling hotels for quotes, they may already have a shortlist. I wondered how much of a head start my wife could get by keeping an eye on the building permits that municipalities publish.

That became [Group Scout](https://alvindcastro.github.io/groupscout-blog/blog/origin-story/). A permit might tell us who the contractor was. Whether the crew was coming from out of town and needed rooms was another question. My wife could open the original permit on her phone from the [Monday morning Slack digest](https://alvindcastro.github.io/groupscout-blog/blog/the-slack-digest/) and decide whom to call.

In the spring I was trying to figure out what would make a lead worth sending her. By December I was working on what to tell her when there was nothing to send.

An empty list could mean Group Scout had checked all the sources and found nothing worth following up on. It could also mean it couldn’t read a page or had trouble scoring the leads. I [changed the report](https://github.com/alvindcastro/groupscout/commit/168d385df6ef9cb8775c43d1e338bfeff72b7536) so she could tell which kind of morning she was having.

At Douglas I’d spent a fair bit of time making it easier for someone to work out what had happened to a test that ran overnight. Apparently I’d gone home and given myself much the same job.

## Looking ahead to 2027

I’ll be joining Adaptive Technical on January 4 as an AI and Automation Developer. I’ve been using AI to help me write software for a while now. One thing I found myself thinking about more often this year was how I was going to review all the code I was asking it to write.

I can ask a coding agent to check its own work, too. What interests me is how easily we can both miss the same thing. I’ve [written about how that could happen with a program that says hello](https://alvindcastro.github.io/blog/notes-on-instrumenting-a-local-coding-agent/).

I seem to have developed a habit of turning fairly ordinary inconveniences into software projects. My wife needed a way to find potential hotel clients, I wanted to keep track of my workouts, and at one point I decided it would be useful to [turn a text file into a narrated video](https://alvindcastro.github.io/blog/notes-on-script-to-video/).

I’ve been thinking about how much easier it’s become to get a working version of an idea together. I’m still working out how many of those ideas I’d like to be maintaining a year from now.

My goal for 2027 is to publish a post here once a month. I could probably put together a little application to keep track of that. I’m going to try a calendar first.
