---
title: "Digital Nomad Boom: What 1,344 Pageviews on My Own Blog Actually Show"
description: "MBO Partners counts 18.5 million American digital nomads. I pulled 90 days of raw Umami events from my own server: 1,344 pageviews, 765 of them machines, and 116 human views spread across 39 articles."
pubDate: 2026-12-03
updatedDate: 2026-12-03
tags: ["digital nomad", "analytics", "umami", "remote work", "data"]
draft: false
image:
  url: /images/2026-12-03-digital-nomad-boom-my-own-analytics-hero.jpg
  alt: "An analytics dashboard on a laptop next to a terminal window showing pageviews split into human and machine"
---

On Thursday 3 December 2026, a few minutes before 10:00 CET, I ran a script on the Oracle VPS that hosts nexusremotehub.com. It logged into the Umami instance on localhost:5300, pulled every raw event recorded in the previous 90 days and split them into two piles: requests that carried a referrer, a Polish IP or a phone or Mac user agent, and requests that carried none of those. The dashboard figure was 1,344 pageviews. 765 of them behaved like machines.

The other 579 behaved like people, and that number is an upper bound, not a floor, because I count anything from Poland as human and I check my own site from a laptop in Poland. Strip the two index pages and the real audience for the articles in that window is 116 views spread over 39 different posts. My best-performing digital nomad article, the June visas guide, collected 15 human reads in three months.

## The boom, in the numbers everyone quotes

The macro picture says the opposite of my server logs. MBO Partners counted 18.5 million American digital nomads in 2025, roughly 12% of the US workforce and a 153% rise since 2019. Statista puts the 2024 figure above 18 million, up 148% from 2019. Both numbers get recycled weekly, usually underneath a headline about how remote work changed everything.

What those headlines skip is the second derivative. The Polish summary of the same data set notes annual growth of just 2.2%, which is what a category looks like when it stops expanding and starts maturing: the people already living this way keep doing it, and the wave of new entrants that made 153% possible is over. That distinction decides what kind of content is worth writing. A category growing 150% rewards trend pieces, because readers are trying to understand something that is new to them. A category growing 2.2% rewards specifics.

There is also a composition fact worth keeping. More than half of self-employed nomads were business owners in 2023, and around 42% were freelancers or gig workers. That is a market of operators, not tourists, which is exactly the audience a blog like this one claims to serve and rarely reaches.

## What my own panel showed: 465 machines in 30 days

The dashboard on its own is useless for this question, which is why the splitter script exists. In the last 30 days Umami recorded 658 pageviews, of which 193 pass my human filter and 465 do not: 70% machine traffic. Over 90 days the ratio improves to 765 out of 1,344, or 57%, because October carried a Reddit spike that was actually people.

The machine side is not subtle once you break it down by country. The top machine geographies in that window are the United States with 191 views, Singapore with 115, China 85, the Netherlands 41 and Canada 37, most of them on Chrome, and more than half of all machine requests landing on the blog index or the homepage. That is not an audience, it is a crawler with a cloud bill. The 21 machine views on my digital-nomad-2026-trends piece outnumber the 4 human views it received, which says something uncomfortable about which version of the page the internet actually reads.

I want to be precise about the weakness in my own method, because a bad definition produces confident nonsense. The filter treats a Polish IP as human, so it counts my own visits. It counts a phone user agent as human even when that agent is a headless browser wearing a costume. The true number of strangers reading articles is therefore smaller than 116, and the only reason I keep the generous definition is that I would rather overcount readers than make a decision on a number I cannot defend.

## Where the human 579 actually came from

72.9% of the human views came from Poland: 422 out of 579. The next countries are the United States with 70 and Singapore with 35, and those two are partly noise as well, since a mobile user agent in Singapore is not necessarily a Singaporean. The operating systems tell the same story: 380 Linux, 105 Mac OS, 77 Android. Linux is not the signature of a nomad with a MacBook; it is the signature of a developer, which in practice means me and a handful of Polish readers who followed a link.

Only 30 of the 579 human views carried any external referrer at all. Reddit sent 7, Google 5, DuckDuckGo 5, Bing 4 and Vercel 3. Thirty arrivals from outside in 90 days is the entire distribution system of a blog with 47 live posts and 9 withdrawn shells still sitting in the repo. The rest is direct traffic, which is what the browser reports when it strips the source, or when the visitor typed the address after seeing it somewhere offline, or when the visitor is me.

So the honest description of my audience is not "digital nomads aged 25-34", the group that makes up 36% of the survey samples everyone cites. It is a few dozen Polish small-business owners and developers, plus the occasional Reddit reader who arrived for one specific claim and left. If I write for the 18.5 million, I am writing for people with no path to this site. If I write for the 47 who did arrive, every post has a chance of being useful to someone I can name.

## Which nomad posts people read, and which ones only bots read

On article pages the ranking is blunt. The digital nomad visas guide from June 2026 got 15 human views, remote-work-fundamental-shift 9, my cold-email experiment 7, the health insurance guide 6 and the Phaser-versus-Godot devlog 5. Those five pieces account for 42 of the 116 article views. The pieces built on other people's trend data sit below them: the 2026 predictions post has 4.

The pattern under that ranking is not topic-driven, it is source-driven. The articles people finish are the ones where a search query has an answer: which visa, which insurance, what happened when I sent the emails. The articles nobody reads are the ones where the promise is a summary of a category, which is also the easiest kind of post to generate and the hardest to justify. That is 47 posts of evidence pointing at one conclusion, and it took 1,344 pageviews to see it clearly.

The hub pages make the same point from the other direction. /blog collected 250 human views and the homepage 169, together 72% of all human traffic, against 116 spread across 39 articles. People arrive at the index, scan titles and leave. Whatever the blog is for, the front door is doing more work than the rooms, and no amount of trend research changes that.

None of this means the digital nomad trend is fake. 18.5 million people is a real market, and 2.2% annual growth is what a mature market looks like rather than a dying one. It means the trend is not a content strategy. My actual readers are narrower, more Polish and more technical than the category, and the articles they finish are the ones with a file, a number and a decision inside.

Starting with this post I will optimise human-only views per article instead of total pageviews, because a crawler in Singapore has never bought anything and never will. The next three posts are already queued from my own project files: the lead funnel arithmetic, a Card Nomad build log, and one more pass on the traffic splitter. If those land at 15 reads each like the visas guide, that is a real number I can work with. If they land at 1,344, I will know exactly who is reading, and it will not be 18.5 million people.
