---
title: "Slow Travel, Measured: 74% Want Local Recommendations, My Blog Got 15 Human Reads"
description: "The trend reports say 74% of travelers want recommendations from locals and 73% seek authentic local experiences with their children. I ran my own traffic splitter on 30 days of Umami events: 560 pageviews, 114 human, 446 machines. Nine travel posts collected 15 human reads."
pubDate: 2026-12-24
updatedDate: 2026-12-24
tags: ["slow travel", "analytics", "umami", "digital nomad", "remote work"]
draft: false
image:
  url: /images/slow-travel-own-data-what-my-server-says-hero.jpg
  alt: "A terminal window showing a traffic split into human and machine pageviews next to a map of Europe"
---

On the morning of 24 December 2026, a few minutes after 09:00 CET, I ran a script on the Oracle VPS that hosts nexusremotehub.com. It logged into the Umami instance on localhost:5300, pulled every event the site recorded between 24 November and 24 December, and split them into two piles: requests that carried a referrer, a Polish IP address or a phone or Mac user agent, and requests that carried none of those. The dashboard reports 560 pageviews for the window. Exactly 114 of them passed my human filter. The other 446 did not, which is 79% machine traffic.

I ran that probe because slow travel is the trend with the most confident numbers attached to it this winter, and I wanted to know what a trend like that is worth to a blog with 50 live posts and nine unpublished shells. Hilton's 2025 trends research says 74% of travelers want recommendations from locals; a December 2025 BBC Travel roundup of the trends that will define 2026 quotes the same research saying 60% of Brits would drive to a destination to save money; 73% of travelers with children say they seek authentic local experiences. Against those percentages my own window contains one number that matters: across the nine travel-adjacent articles on this blog, human readers generated 15 views in the whole month.

## The numbers slow travel is sold with

The strongest documents behind the slow-travel narrative are not vibes. The SLOWDOWN project's report on slow tourism, published on the EU transition-pathways site in April 2025, examines slow tourism trends and practices across Europe and is framed as input for regional policy, not as a prediction. That is the difference between a trend with a paper trail and a trend with a hashtag, and it is why I took this one seriously enough to measure.

Hilton's 2025 research supplies the consumer side: 74% of travelers want recommendations from locals, and 73% of global travelers with children say they often seek out authentic local experiences. BBC Travel's list of seven travel trends for 2026 adds a harder figure from the same research — 60% of Brits say they will drive to a destination to save money — and WGSN's Future Consumer work notes that 40% of Gen Z report feeling almost always stressed, which is where the restorative, stay-longer pitch comes from.

Read them side by side and one number behaves differently from the rest. The 74% and the 73% measure stated preference: what people say they want from a trip. The 40% measures a mood. Only the 60% measures a decision with a cost attached, made by someone comparing a flight price with a tank of petrol. Intent and stress are the raw material of trend reporting; a cost decision is the raw material of search queries, and I can see queries in my logs.

## What my server recorded: 560 pageviews, 114 humans

The splitter script is the only way to get that view, because the dashboard number alone is misleading. Of 560 requests in the window, 114 came with a referrer, a Polish IP or a phone or Mac user agent, and 446 came with none of those: headless browsers on datacenter addresses that land mostly on the index pages. Fifty of the 114 human views came from Poland, 26 from the United States, 19 from Singapore, 8 from China and 6 from Japan. Only nine arrivals out of the 114 carried any external referrer at all — Google 4, DuckDuckGo 3, Bing 1, and one from web.telegram.org.

That last figure is the one that recalibrates everything I think about this site. A blog with 50 published articles received nine referred human visits in 30 days, and the four pages that absorbed most of the remaining human traffic are not articles: the homepage with 29 views, the blog index with 27, the contact page with 5 and the about page with 3. People land on the front door, scan, and either leave or click one thing. Whatever the trend reports say about traveler behavior, my site's version of that behavior fits in 114 requests, and I would rather design around 114 than around 74%.

I want to name the weakness in my own method before anyone else does, because a sloppy definition produces confident nonsense. Treating a Polish IP address as human means I count my own visits from a laptop in Poland. Treating a mobile user agent as human means a headless browser wearing a costume also gets in. So 114 is a ceiling, not a floor, and the true number of strangers reading anything on this domain in December was lower. The only reason I keep this filter is that overcounting readers is the safer error for a decision about what to publish.

## Nine travel posts, fifteen human reads

On article pages the ranking is blunt. The 183-day tax-residency piece collected 4 human views, the 47-item packing list 3, the digital nomad banking article 2, and six other travel-adjacent posts — the gear guide, the older packing list, the eSIM piece, the insurance guide, the visas guide and the remote-work taxes article — collected one each. That is 15 human views spread over nine articles about travel, against 7 for a devlog about choosing Phaser 3 over Godot and 5 for an audit of this blog's own publishing pipeline.

There is also an accidental piece of evidence about the phrase itself. "Slow travel" appears on this entire blog exactly once, as a heading in the tax-residency article: a scenario about a 90-day hopper who spends three months each in Thailand, Vietnam, Malaysia and Indonesia and keeps no apartment anywhere. That is the only form in which my readers have demonstrated any interest in slow travel — as a rule question about days and tax residency, not as a lifestyle.

Which is where the 60% of Brits driving to save money turns out to be the most useful number of the set. The questions people arrive with are cost and rule questions: how many days before residency bites, what goes in a bag for a month, what a bank charges abroad. Nobody arrives with an intention to feel local. The 74% who want recommendations from locals and the 73% with children seeking authentic experiences did not type anything that led them to a Polish blog with 50 posts.

## What I will write about slow travel, and what I will not

I will not write the guide. Not because the trend is fake — the SLOWDOWN report exists and the survey numbers are consistent across years — but because the two audiences do not touch. The 73% with children and the 40% of Gen Z reporting chronic stress describe a travel consumer who books a longer stay with a kitchen. My reader, on the evidence of a month of logs, is 44% Polish, arrives nine times a month from anywhere, and reads devlogs about game engines and post-mortems about email funnels. Writing a slow-travel guide for this site would produce an article read mainly by the 446 machines in my own data, which is the definition of publishing into a void.

What slow travel does buy me is a rule for future topics. A lifestyle trend enters this blog only when it hardens into a constraint with a number: how many days you can stay before tax residency changes, what a month of long-stay accommodation costs against a monthly rent, which connection breaks when you stop moving every two weeks. Those are the articles my own readership has already rewarded — the tax-residency piece is the top travel read of the month at 4 views — and they are exactly the opposite of what a trends piece would write.

The change I am making on the measurement side is smaller and more permanent. From now on I judge the blog by human-only views per article, 114 for this window, not by the panel figure of 560, and I will rerun the splitter at the end of January to see whether the number moved. The dashboard will keep flattering me with pageviews; the splitter is the only instrument here that does not.

The slow travel story is real where the EU policy document and the survey numbers say it is real: people intend to stay longer and they say they want local recommendations. But a report describes people who intend, and a server log describes people who arrived. In my own window those are 74% and 15 views across nine posts, and if I write for the first number I will spend the week writing for crawlers. I would rather write for the 114, even when it is 44% me.
