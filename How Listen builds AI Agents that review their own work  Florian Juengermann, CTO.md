---
title: "How Listen builds AI Agents that review their own work | Florian Juengermann, CTO"
source: "https://www.youtube.com/watch?v=YTTH-0XXEBE"
author:
  - "[[LangChain]]"
published: 2026-04-23
created: 2026-05-28
description: "Florian Juengermann is the co-founder and CTO of Listen, an AI startup that turns qualitative research across hundreds of interviews, surveys, and focus groups into structured, traceable insights. Lis"
tags:
  - "clippings"
---
![](https://www.youtube.com/watch?v=YTTH-0XXEBE)

Florian Juengermann is the co-founder and CTO of Listen, an AI startup that turns qualitative research across hundreds of interviews, surveys, and focus groups into structured, traceable insights. Listen's agents analyze responses at scale, and Florian has rearchitected the system multiple times to get there. In this conversation, he walks through the virtual table architecture at the core of their Research Agent, how small models run map-reduce classification across thousands of open-ended responses, and the self-reviewing feedback subagent that catches errors during long async runs.  
  
We also discuss:  
• The three agents inside Listen's platform  
• How Listen rearchitected from a simple RAG bot to a multi-agent system multiple times  
• Why the PowerPoint subagent was completely rebuilt using Claude's code SDK  
• Contextual prompt engineering as an alternative to skills  
• How Listen keeps report numbers live as new interview responses come in  
• When to trigger the long-running agent vs. showing early results  
• What Florian looks for when hiring agent engineers  
  
References:  
• Anthropic: https://www.anthropic.com/  
• ChatGPT: https://chatgpt.com/  
• Claude: https://claude.ai/  
• Claude Code SDK: https://docs.anthropic.com/en/docs/claude-code/sdk  
• E2B: https://e2b.dev/  
• Emotional Intelligence: https://listenlabs.ai/features/emotional-intelligence  
• GPT Mini: https://openai.com/index/gpt-4o-mini-advancing-cost-efficient-intelligence/  
• Haiku: https://www.anthropic.com/claude/haiku  
• Listen: https://listenlabs.ai/  
• OpenAI: https://openai.com/  
• Pandas: https://pandas.pydata.org/  
• Postgres: https://www.postgresql.org/  
• Python: https://www.python.org/  
• Research Agent: https://listenlabs.ai/features/research-agent  
• Render: https://render.com/  
• Zoom: https://zoom.us/  
  
Where to find Florian:  
• LinkedIn: https://www.linkedin.com/in/juengermann/  
• Twitter/X: https://x.com/florian\_jue  
  
Where to find Harrison:  
• LinkedIn: https://www.linkedin.com/in/harrison-chase-961287118/  
• Twitter/X: https://x.com/hwchase17  
  
Where to find LangChain:  
• Website: http://langchain.com  
• Docs: https://docs.langchain.com/  
  
Send feedback or questions to maxagency@langchain.dev  
  
Timestamps:  
00:00 Introduction  
01:25 The three agents inside Listen's platform  
03:15 Live chat vs. long async runs, and how Listen tunes for each  
05:33 Under the hood of the Research Agent  
06:37 Listen's virtual table architecture  
07:34 How small models classify thousands of open-ended responses  
10:05 Running code in a sandbox: how E2B fits in  
11:52 Why Listen rebuilt the PowerPoint subagent from scratch  
14:11 Contextual prompt engineering instead of skills  
16:32 The feedback subagent that reviews its own reports  
18:14 How Listen runs evals in production  
19:47 Unexpected ways users push the agent to its limits  
21:42 How many times Listen has rearchitected, and why  
24:59 Trace observability: depth over breadth  
26:10 Lessons from running Claude Code SDK inside E2B  
27:42 Memory: what's solved and what isn't  
29:10 The Composer agent UX: co-editing a document with AI  
35:50 How Listen keeps report numbers live as new responses come in  
43:47 What Listen looks for when hiring agent engineers

## Transcript

### Introduction

**0:00** · We've been struggling with this for a bit where we used to have our own hard-coded pipeline and we completely rethought it. Today I'm talking to Florian Yungman, co-founder and CTO of Listen. They're known for their agents that can analyze hundreds of interviews, surveys, and focus group feedback to pull out the signal from the noise. Right now in the main agent, it's not directly file structure. We think of it more as a table. So the table is every row is a response and every column is kind of like a question or a feature that we extract. And then the agent can basically create new columns. Florian describes how their agent works to put structure to interview responses and gather implicit signal from mediarich user conversations. We have been relying more on contextual prompt engineering.

**0:35** · There's one feature we have which is emotional understanding based on the video and the audio and not just the text. We also go deep into their approach on quality control for the end report the agent writes and their eval system to ensure accuracy.

**0:52** · Basically, we have this sub agent which is this reviewer agent that just knows what a good report looks like. So that's what we run it using in the asynchronous um runner and then in the live runner we use it as an evaluation system.

**1:03** · Listen has figured out how to run agents at scale solving some tricky problems on breaking up tasks so that they can be massively parallelized. We have this hardcoded workflow if you call this tool once we spawn those 500 agents and then we aggregate it in a very specific way and then it returns it. Welcome to Max Agency the podcast that goes deep into how the best agents are being built by builders like you. Matt, listen. You guys actually have a bunch of agents that make up your platform. Would you mind talking about the different agents you have and what they do and how the user interacts and sees them? So, I think our platform is pretty broad. There's a lot of use cases and everything is now agent first.

### The three agents inside Listen's platform

**1:34** · The first step is you actually create your product. You create your study. There we have this agent that is you know this interactive creation agent that you know we call composer and it really works with a artifact on the side. I can modify this but it's really like human and AI interacting in the same documents. There's some very interesting challenges there. What's the artifact on the side?

**1:59** · So the artifact is your discussion guide which will kind of be those are the questions we will ask in the interview.

**2:05** · And this then actually goes as an input to the next agent that actually does the interview. So this is the the eye that has a conversation with our interviewe and goes back and forth. And you'll do this with like thousands of candidates or so. Yeah. So not not necessarily candidates, it's more users or customers uh we'll talk to talk to hundreds or thousands in parallel. And yeah, this agent it's a little bit less interesting from like a you know agents building perspective because it doesn't have as many tools. It's more like a regular conversation but it's also like multimodal. It has like image input and you can do screen sharing and those kind of things. Is it voice as well or Exactly. So that's voice based as well.

**2:42** · Yeah. So, so that's the second agent and then the third big step is on the analysis side and that's I think where we spend most of our time so far is building this what we call research agent and that's really like imagine you have you've done you know 500 interviews now and those exist like you have the transcripts you have the videos but now you want to explore the data you have questions about it can ask um and this research agent is really powerful it can create everything from you know charts it can you know obviously summarize things it can even like cut video clips for you it can even now create powerpoint point slide decks in your own company template and that's I think where we spend most of our time so far. Okay, so let's let's focus on that agent.

### Live chat vs. long async runs, and how Listen tunes for each

**3:15** · So how do people interact with this? Do they chat with it? Is there some big background job that runs off after all of these and how many interviews are there? You said 500. Is that a typical amount? Do you see hundreds of thousands? Yeah, so interaction it's both. Um it is

**3:33** · the you we do run like one analysis run uh up front and that can take like 30 minutes like we we use the same agent architecture for that as for the live interaction chat there's some different parameters where you want to optimize for latency versus um you know just quality what are those different parameters yeah I mean sometimes we use different models so for some like live calls we use like faster smaller models or we tune thinking um parameters so you know in the live run we have like minimal thinking whereas in the long run we have um medium or even more thinking.

**4:02** · And then there's some there's some things of like if you have more than 500, you have like thousands of interviews, you you can't always look at all of the interviews live because you know rate limits and and so on. Even if you spawn a lot of sub agent, there's some limits to that versus in the asynchronous workflow, you can actually look at most of them. So then we're doing some things like maybe we just subsample some and we show you some results earlier. So there's some slight differences, but the same architecture um the same kind of agent tools overall for both of those tasks. And for the asynchronous run, like how do you decide what to kick it off with? Will the user set that ahead of time or is that a standard template that you guys have that you run? You know, we know kind of what works best.

**4:42** · So there's a there's a standard template to it, but it's also something you can customize on your kind of organization level. So if you have a specific format, if you have specific background information, you can input that before and then it will take that into account. I mean, I think there's like different outputs. Sometimes you want to have like a long written document. Sometimes you want to have like multiple documents or multiple sections for maybe you have something that's multi uh in like a study that's run in multi-country and you want to have like a comparison between those countries. You can specify that up front and we can have a tailored report to you. But again, if you don't have what you need, you can also just chat with uh with it after. And how do you specify that up front?

**5:12** · Is that in natural language or are there some boxes to check? It's all natural language. It's all natural language. So you write basically a paragraph of hey, I want a detailed research report. There should be one for each country. Yeah, exactly. And the AI is really good at understanding. I mean, we used to have some some more rigid things, but I think we've all it's all gone to natural language now.

### Under the hood of the Research Agent

**5:35** · Okay. So, what does this agent look like under the hood? What is it doing? And if there's differences between the live and and the more longunning one, maybe let's focus on the longunning one specifically, but it sounds like they're pretty similar.

**5:46** · Yeah. No. Um, overall they're pretty similar. I mean, how does agent work underneath? um to actually build our own harness which are something we can talk about and it basically has access to these you know the main level is the transcripts of these 500 conversations and then the goal is to you know really make that understandable and it has you

**6:05** · know a bunch of different tools we're in this interesting domain where it's not infeasible to look at all of these individual interviews again at least with like cheap LM we're not in like the millions of conversations where that's infeasible so we have some tools that can do like a you know more recursive of summarization or even a classification of like okay if you want to know how many interviews mention this specific thing we can actually look have a small model you know GPT mini or haiku or something similar actually look at all the interviews classify it and you

**6:35** · actually get robust quantitative data out of these like very open-end conversations so how are these files or how are these interviews presented to the LLM to the agent are they presented as files are they presented as variables in some programmatic environment yeah So we've been iterating a little bit on that and we're you know constantly thinking about if you should change it to more file structure. Right now in the main agent it's it's not directly file structure. It's more we think of it more as a table. So the table is every row is a respon is a is a response and every column is kind of like a question or a feature that we extract and then the agent can basically create new columns.

### Listen's virtual table architecture

**7:10** · So you can say something like you know what is the user sentiment towards this specific topic and then please it could be like an open-ended like a summary of this the user sentiment or it could be a categorical value like you know positive negative neutral and then it will basically add this column into this you know table and you know fill in the values for each one of them and then you can use things like Python or things like you know like to to chart the data basically based on that. Super interesting. And so and and when it fills in the values for each row, it kicks off basically a small sub agent or a small L. Are those is small LLM, small sub agent? Are those the same things?

### How small models classify thousands of open-ended responses

**7:41** · Yeah, you could call it a sub aent, but it's really like a very constrained agent. It doesn't really have, you know, room to decide what to do. It just does like a classification call. So that's one of the tools that have is basically like this. You can think of it more as like a map reduce um call and it's something that that we've hardcoded um as one of the one of the tools. Yeah. So you can call it sub agent or you can call it just LM. So it's got this table. It's got a row for each of the transcripts, each of the interviews. It creates different columns. You mentioned like Python or plotting things like does it also have access to code? Can it write code?

**8:15** · So by so by default we give it some um let's say you call this you know this classification tool like with the sentiment, right? And by default this tool actually returns a statistic on you know out of the 500 uh interviews you did 325 were positive you know 100 were you know it returns some default values that you can then use and give an give the answer most of the time that's actually enough or you can use that you know we have some you know sophisticated uh way of creating charts based on columns. So you can say please create a column a chart based on this column or a chart based on this column segmented by this column.

**8:45** · So we have some like logic to create charts and visualizations out of the box, but then obviously there's like an like a long tale of unlimited things people would want to do. And that's where the Python really comes into play. So it can also write custom Python code and it's a little bit, you know, it takes more iteration. it it will not look as nice because it's not in our UI but it can do more sophisticated you know statistical analysis create very custom chart types that maybe we don't support in our platform and then compute either compute values or even create specific charts that we then return and show to the user like a m metplot lip or something like that.

**9:21** · What percent of queries do you find need this more open-ended longtail kind of like just raw Python?

**9:32** · When we see it using a lot of Python, it's sometimes worth to give us give it a specialized tool to do that task. So I think the numbers been going up and down. The longunning default reports, it actually doesn't use Python that often maybe in like 20% of the times. So you would think it's maybe not as important but actually it is super important even if still 20% of the time because we have this dynamic engine as well which is I have a specific question and the given tools don't support that so I fall back to Python and actually run the own analysis and and that's very powerful.

**10:02** · So even if it's not in the majority of cases it's very powerful to have it so you can drill down if you want to.

### Running code in a sandbox: how E2B fits in

**10:07** · So if you're writing this code does this code run in a sandbox? How are how are you guys managing that?

**10:12** · Yeah so this code runs in a sandbox. for using um E2B for for execution executing that code. There's some challenges on kind of making sure we get all the data because it's not tons of data, but it's still like a decent amount of data to, you know, spin up the sandbox, load the data fast enough, especially in the live uh live view. So, we do some like pre-warming and like setting up the sandbox ahead of time, those kind of things. So, you have the sandbox separate from the agent. So, the agent's kind of like running doing its own stuff. It's got this table like thing which is Yeah.

**10:42** · actually is that a real table under the hood like is it it's purely like a representation. So I think the agent we we tell the agent that's a table but you know in in our database it's actually laid out differently but you can kind of synthesize it as a table and then if it actually runs the python then it gives it basically gets this pandas data frame which is basically this table but it's never stored as like a table like as a CSV file or something it's just stored in our Postgress in a different format. Yeah, we've we've been experimenting with some stuff like virtual file systems and it seems like this is a virtual table basically. And so you've got this agent running, it's got this table like thing and then it calls this this tool and then that spins up a sandbox. So it's not like the agent's always running in the sandbox.

**11:23** · It's got like a sandbox as a tool in this approach. Exactly. So so most of the time it can actually just run in our back end and we don't need the sandbox because it's more hard-coded uh regular tools and then only for for the sec back off we need to go to Python. We also do have some some newer agents or sub agents that are using the sandbox more natively and definitely thinking about where's the feature going. It definitely seems like the feature is going to more you know agents that have it you know are built based on code and run continuously. So it's definitely always something we're um experimenting with. What are some of those newer sub agents? Yeah so one thing um and we actually just posted a blog post about this is the PowerPoint generation.

### Why Listen rebuilt the PowerPoint subagent from scratch

**11:57** · So we've been working on the you know again if you take a step back for our customers often times they the end result is is often like a powerpoint slide that they want to present and PowerPoint is like weird format where it's not you could just create like an HTML like react page that looks like slides and then you can create a PDF out of that and that's great but you can't really edit it like our customers can't they want to have something in PowerPoint.

**12:20** · So we've been struggling with this for a bit where we used to have um our own hardcoded pipeline where we create templates and then we basically have like text replace in this PowerPoint slideex and image replace and and you know find the right templates and and so on. So used to build that pipeline now we completely rethought it as we as we've seen um the agents being able to um use tool calling and especially code code generation to create um PowerPoint. So basically what we have now is this um cloud code agent SDK that runs and writes Python code and can then modify the PowerPoint file and kind of do a lot of iterations in that.

**12:56** · And the way we implemented it so far is it's a sub agent to our main agent. So the main agent decides okay I want to create a slide deck. Uh it should have this content that gives all the data and then the sub agent kind of iterates in the code on the code level with a specific skill of how to how to create a slide and then returns the PowerPoint in the end. And that's this agent that actually runs in the um in another sandbox. It sounds like definitely the sub agent maybe the main agent they can they can create like artifacts in addition to giving like the final response. How how how does that work?

**13:30** · Yeah, I mean artifact in some ways is just you know JSON output of of a specific thing. So if it's like the basic artifact we have is a chart which is again in our virtual table we basically say create a chart like it's just a JSON tool call uh create a chart with you know this column and this column and then we render the chart to the output.

**13:47** · There's some other artifacts you can also create like memos or like you know like basically like a written output that combines charts combines other things. can even create things like you know cut video clips from those interviews together you know based on the transcript it selects these are the some interesting quotes you have some like retrieval pipeline for that and then it it wraps that in a specific tool call and then we create this wheel and it can reference that in the output and then we render the real

### Contextual prompt engineering instead of skills

**14:12** · you mentioned tools and sub aents already do you also use skills is that a concept that that's made its way into these agents yet as you can tell like the really getting into like the longer tale of use cases where we've been struggling with you know the model's getting smarter and the prompts are getting longer and that seems to kind of hold the balance. But if you want to go into the more detailed rare instances where we know this is how it's supposed to supposed to work, but the agent maybe doesn't want to we don't want the agent to reinvent it every time then we're using skill. I think in this specific instance we haven't used skills that much yet.

**14:41** · Um but we have been relying more on contextual prompt engineering I would call it where like if you want to use a specific tool or I guess the two things like we have the sub aents which we rely pretty heavily on and then the contextual um things of like if it's a study that has the specific data structure then we you know include a specific you know how do you

**15:06** · compare concepts in the prompt those kind of things and then we rely on sub agents so for example we don't have the instructions how to create the PowerPoint in the main agent but we call the sub aent and that basically the you know the skill loaded like pre-loaded by default with all the all the context. We have some other agents that where we do use skills a little bit more based on you know what we do and I think the the real opportunity is can you reduce the context can you make it more dynamic but

**15:29** · it also comes with some challenges for the contextual prompt engineering just to make sure I understand so that's basically like you'll look at the study that was run and based on those properties you'll you'll just insert different things into the prompt and so the system prompt isn't really the same system prompt for every every study or every agent it kind of varies a little bit depending on the study yeah exactly I I think the main thing is just if you can cut out like a big chunk or like there's there's one one feature we have which is emotional understanding based on the video and the audio and not

**15:59** · just the text but then sometimes some of our studies don't have video and audio right and then we can remove all of these instructions from the prompt and then just have it less be less confusing. Again there's no magic trick because in in the worst case you have all of the cases in there and you don't save anything. So it doesn't really help you in in that case but often times we see that you know it can help a little bit. How many different tools and how many different sub aents do you guys have for this research agent? It's probably it's more than you would think. It's probably like 15 tools or something like that. And are most of these tools like running something over the table like a classification or or no?

### The feedback subagent that reviews its own reports

**16:34** · There's probably one or two that that run everything across the table. There's maybe one or two different retrieval uh modes. There's maybe one for creating PowerPoints. There's one for creating highlight reels. There's one for outputting a specific chart in a specific way. this one for creating like an other like a different artifact. So I think most of them are either output related or like processing related like either computes new data or create some artifact that you can then use in the um in artifact. And one other thing we also have is this which is pretty interesting is this feedback tool which especially for the longrunning task you can't really do it in the live one but in the long running task it can then self request feedback.

**17:05** · So it's basically we have this sub agent which is this reviewer agent that just has a clear context doesn't have all the complicated instructions on you know not necessarily sees all the history but just has just knows what a good report

**17:24** · looks like and then has it list of criterias like okay it should not have any claims that are not backed up by citations or by data and then it kind of goes through the report and gives feedback and that's actually a loop that you know runs you know you can run it quite often and it will actually catch a lot of things and will things much better. So that's what we run it use in the asynchronous um runner and then in the live runner we use it as an evaluation system.

**17:48** · So basically I mean we have to make some slight adjustments but basically you want to know how many issues does this evaluation agent find in the report and can you you know at least the first step is just at least know how bad it is or what the common issues are and then if you make a change to the problem to the model to the architecture uh or maybe some change you think is not even related you'll see if it actually increases things either on our benchmark set or even in production of like if there's a spike in specific uh problem when will you run this eval over the live things is it like offline evals that you run before production. Are you also running it over production data? And like if so, is that happening at the same time as it's chatting or like at the end of a day you do a big cron job and score a bunch of things?

### How Listen runs evals in production

**18:24** · I mean, I think that's something where we're still optimizing right now. We we just kick that off after after each run in like an asynchronous runner, so it doesn't like block things, but it just gets a valid life. I mean, it's probably some cost optimization we can do on batch inference, but hasn't been the the biggest priority right now. But it's just fast to kind of have internal internal metrics. And we might also move to you know subsampling but it's the cost is not the biggest concern for us right now. I think it's really can we make the product better and yeah it's not the biggest concern right now.

**18:57** · What does make the product better mean to you? Is it just increasing accuracy on the existing things? Is it spreading out to more challenges and more demands? That's something we we also thought about a bit recently because in some ways if you have the signal of these are all the things that are broken obviously you want to fix them and and make progress on those and that's kind of improving the reliability that's very important but sometimes you also want to take a step back and then maybe maybe just optimizing this local minimum and maybe sometimes you actually want to you know change the architecture overall or change the approach overall and then maybe the criteria even change.

**19:27** · This hill climbing is very important because otherwise you ship a product that is aspirationally great but then in practice doesn't work again you can only test it in so many cases yourself and the customers the first customers who tries it will use it in a way that you didn't anticipate. So I think it is very important to to have those eval production. Are there any fun stories of how people were using it in ways that you didn't anticipate when you first launched it or that you're discovering now?

### Unexpected ways users push the agent to its limits

**19:50** · There's a bunch of things people definitely very soon try to like not break it in like a prompt injection way but like really test the limits of like you know can you do like a cluster analysis can you do like can you run like a you know classification model in the python and so on and then you know usually the like the py python leverage um image we have is is limited so it can't do everything and then like it tries to like create code things up from scratch like okay sure let me write like a classification algorithm like myself in my own python

**20:24** · environment because it doesn't have access to those tools and then we're like, okay, maybe we should give it some some more tools so it doesn't have to do those things manually. It's always interesting and it happens much sooner than you than you expect when you're like iterating on these insights from production usage are the most common things you're iterating on like changing the prompt or giving it more tools or updating like the environment that it's running code in like where have you seen the distribution of of things go?

**20:48** · I think obviously the updating the prompt is the lowest lift. The hard part is, you know, if you change the prompt, it hopefully improves the thing that you want to improve it on. Does it then, especially if you like change it to all caps and repeat it three times, does it then mean something else regresses, right? Because there's less attention to the some some other intersections. I think that's that's the hard part.

**21:08** · How do you gain confidence in that right now? Yeah, it's I don't think we have a good solution. Um I think obviously as we deploy it and sometimes we roll it out slowly and see you know other number of issues but I mean we have like a example like test set of like maybe 20 different product we can always run it on we can evaluate we can see at least in that small sample size is anything and that's what we actually manually look through the outputs and see okay it still seems good but it's it's really hard to compare one like five page output versus another fivepage output they're different people would probably argue this one is better some people would argue this one's better like I don't know but at least you will see if something like clearly breaks.

### How many times Listen has rearchitected, and why

**21:42** · How many times, if at all, have you guys like completely rearchitected this agent? It sounds like maybe you're thinking of that now or starting to think of that. I've done it a bunch of times. I mean, over the last two years, I would say, and what's what's like been the main impetus? Is the models just getting better or I don't know, you you hear a great talk from someone at Lingchain maybe or something like that. But no, like what what what's been the impetus foring things?

**22:00** · I mean I think the first iteration was just like before kind of agents really worked like the the first version was just like a simple rack bot which I guess probably most companies start out doing and that's still a primitive that we have but I think both like smaller models getting good enough that you can actually do like look at all the data classify things uh live that's been a change and then the big models getting smart enough that it can

**22:29** · really orchestrate those things um has been the biggest change and I don't think it was like a single thing I think we've been talking about this a lot and it's been a big investment from on our side to rearchitect this and we definitely did a lot of explorations before trying it out and yeah now I mean obviously you know most people are moving towards like a file system u based agent something we we have explored you know a couple months ago and there felt like especially in our

**22:54** · specific use case it wasn't like we kind of still want to have these specific tools is that largely because of like the table that you guys have and the ability to quickly run over all the table is pretty powerful But there are arguments against that especially if like the model companies start to you know post u post train on the specific harness or the specific tool calls. It feels like you're kind of fighting against that movement if you have your own harness.

**23:19** · I think right now all these like coding agent harnesses are pretty bad at like calling sub agents programmatically like they can call them one at a time but what you guys really want it sounds like is to basically call it 500 times and have that always happen. And this is similar to some of the stuff in like the recursive language model paper, but I don't think any of we're thinking a lot about this. How can we take those ideas and put them into like these coding agent harnesses and there's some stuff we're thinking about, but I don't think we or anyone has really nailed that. Yeah, exactly. I mean, you know, obviously the way we do it is we don't actually the model doesn't actually call it 500 times. So, it just calls it once and then we have this hard-coded workflow. If you call this tool once, we spawn those 500 agents and then we aggregate it in a very specific way and then it returns it.

**23:53** · Can it like call it over a subset of rows? Could it pass in some like filter criteria to filter things? Exactly. So that's that's one of the use cases. And maybe also coming back to your question about what have we changed like it's it's prompt changes but then something like often times it would have to filter and what it used to do is run it on everything and then write the Python script to filter out instead of giving the aggregate results over all of the data it will just with Python filter out the aggregates of those. We're like, okay, this seems a little bit, you know, cumbersome. Like, let's add the specific additional fields in the tool call of like filter column, right? And you said this column equals this field. It's a filter.

**24:27** · It works in like 90% of the filter cases. There might still be some advanced filters based on like combination of columns. It might need to write a Python script on, but that helps a lot. So, that's one of the other things that we obviously see as we as we deploy those. And that's but that's really something you have to look at traces yourself. You have to have good observability. You have to really go deep and see what did it do? Does it actually make sense? Sometimes even look at the reasoning traces of the model like why did it call this thing and then see oh I I wish I had this tool more or less and you're like okay maybe I should give it that tool. What is trace analysis trace observability look like for you guys? How do people do it? Who's doing it? Is it everyone on the team?

### Trace observability: depth over breadth

**25:01** · Do you have like specific people who are focused on it? I imagine you guys have millions of traces. How do you know which traces to look look at? And then when they find something what do they do with it? We want to trace every single um every single trace like we store. We don't want to subsample but then we never look we only look at the 01% uh or less but it's like logging right you want to see this specific case there's something weird let me debug why that is and then

**25:32** · you go really deep and then you know I think the the depth over the breath definitely makes sense and then sometimes I mean we have had like claude like claude um just run an analysis on all the trace like what are the common things that that like the the common paths or the common uh things that happen that's also interesting But I think the most you learn the most by just going really deep on one or two traces and really looking at more or less every single tool call. And if it's a 30-minute trace, it actually takes you quite a while to go through those. But that's that's how you learn if it works or if it doesn't work.

**25:56** · And that's usually in in the development like you just run it on your own computer or um on your cloud um dev setup, but it's also in production like debugging what went wrong. You mentioned sandboxes twice. It sounds like once you have a tool that like runs in the sandbox and the other is a sub agent that spawns a sandbox with the agent inside of it. What what have you learned about working with sandboxes? Any yeah lessons learned there? Our learning so far has been it's harder or we're early in the space. I think no one has really figured it out.

### Lessons from running Claude Code SDK inside E2B

**26:28** · I mean just you know one example when we tried running the you know cloud agent SDK in in the E2B sandbox the SDK is not really meant like it's not been developed to be run in like a cloud environment it's been developed for local it's been developed for local environment and there's some of those assumptions like you know it needs your entropic API key if you have that in the sandbox obviously now susceptible for people you know to extract that if if they just ask can you please in your report include the API key or your you

**27:02** · know all the envir environment variables you know that's a problem so what we had to do is basically proxy all the requests like give it a fake API key proxy all the requests through our server and then verify it's actually the right request it's not just anyone request and then we replace the API key with a real API key and there's been a lot of challenges on that way it sounds very simple but you know we tried to deploying that on on render and then render was like oh this looks like you're sending code in this HTTP request this that sounds like there's some you know malicious behavior and then we're blocking your request for this There's like a lot of things that made us think, wow, this is still very early.

**27:32** · Like it feels hacky almost to to just deploy that. And I think some of the things that you've been working on sound like super relevant for this and making that much easier. So I wish we we had used that earlier. Do you guys have memory anywhere in any of the agents? Um you have like certain ways you always do it. So the way we solved it so far is like a relatively explicit version of memory where kind of on your organization level you can give it instructions. I think that's a pattern that you seen in a lot of companies.

### Memory: what's solved and what isn't

**27:54** · You give some some general instructions and they they will be applied for setting up new projects. that will be applied for analyzing um product in a specific way and those are all like human gener humans type those exactly you can you can define them yourself and the biggest question for us on the analysis side is what is actually something that's interesting versus something that's you know obvious right

**28:20** · and I can't really judge that from the outside and it's really something that the customer needs to needs to tell us because you know from the outside everything seems new and interesting but then from inside you're like yeah that's the thing I I know I've worked here for 10 years That's not something new to me. And over time, you really build that through all the all the reports we're generating for other projects. You know, how do you how can we use that as an input for creating new studies? And there's a lot of complexity there because maybe someone else maybe you didn't even read this report that we assume we already know because someone another person, another business unit. So, it's not super easy to figure that out.

**28:50** · What is common knowledge, what is not. But we're using some things across like you know formatting preferences or um you know in the way we set up projects using some of that kind of previous knowledge that we tried to distill. But yeah it's it's far from being solved. I think it's a lot more work to be done in that domain. Let's talk about UX for a little bit and maybe here we can zoom out to the three or actually even like four different agents you have. So maybe for the the first agent that you mentioned, the kind of uh onboarding agent, it sounded like there was a dock on like a word doc on one side and then you would chat with it and it would fill out kind of like the study guide. Could you talk more about that UX and what that looks like?

### The Composer agent UX: co-editing a document with AI

**29:33** · Yeah, exactly. We've been iterating u a lot on that. I think the the first version you you think of this is you just prompt an LM to write your discussion guide, your document, right? And then you do that and you realize it never gets it right 100%. not not to blame the model. I think the model's great, but just like you give it one sentence, you expect it to write like a whole page out of it. Like that's probably not going to work. So there needs to be some interaction. And then basically the second version we built is can we just have the AI can you just chat with it, right? And you can can it make modifications to that, right? And then you have the two basic principles that that you have to decide between.

**30:09** · It's like either the LM rewrites your entire document and that works for shorter documents or it works if you're actually making sub like changes like can you change the tone or something like that or do you say like we have some kind of edit functionality that is either string replaces or you have some IDs that you replace only specific IDs which usually works better but sometimes can also be confusing if you're making a lot of changes. You stack them. You said like ID number two is now ID number three and then you insert a new element here and then all like it's also not perfect but that's kind of the approach that that that we picked. Can we just make because our documents pretty long can we just make targeted changes and so on. That's pretty cool.

**30:39** · And then you realize like sometimes chatting with it is not the fastest way to to to modify things. Sometimes you just want to delete that and then telling the please delete question number three feels a little bit cumbersome or sometimes you just want to reformulate it yourself. So you do you would want to have a way of also manually modifying it and you know OpenAI and Tropic like they have some version of that. I don't think the UX is like supernatural and they've also iterated a lot on those. I've seen like they rolled back some of the changes I did and so on. I think we have a pretty good solution now where you're both working on the same edit history. So you can actually undo undo changes and you have kind of have this change log.

**31:13** · You can compare things and you can manually make changes and then you can also make changes with the with the chat and it kind of knows about the changes you made. So it doesn't undo the changes immediately. And how does it know about those changes?

**31:29** · Are those inserted? How are Yeah. How how does it know about those? Basically the way it works is every change we make is um formatted as an edit operation. So you see a log of all the edit operations. So then it knows okay you just modify this question because the main problem is you can't always have like this is the old approach like this is the old document this is the new document or somehow you need to modify the div.

**31:45** · So we kind of formalize that in like an edit operations way and then the model knows okay if you just touch that or if in the history do you see like you haven't touched that and you probably don't want to rewrite that cuz those are passed like so like if I I I'm chatting with it it gets a document I go into the document edit something and then I chat with it again like that edit is passed in like prior to my message in some way it's the same like the LM writes out edit edit operations and the human edits also edit operations that kind of fit into the same kind of message history. Um, yeah.

**32:15** · So, that's the approach that worked pretty well for us. Cool. So, that's the onboarding agent. Then there's the interviewer agent and that sounds like you've got voice there.

**32:28** · It's multimodal. It's more just like a chatbot style thing. Anything interesting there that you guys have been playing with? The interface like the voice interface is still still not quite solved. And we've seen even like OpenAI like the TTBT apps been going back and forth, right? They used to have this like blue bubble that was speaking and now they their voice modes actually you see the text and it writes out text as well.

**32:50** · That's kind of the approach that we have been taking for a while as well because you can actually read text faster than you can you can listen to it and sometimes can actually be annoying. You're like you know I wanted 2x speed or something. Um but then sometimes speed is too fast and actually want to go back. So I don't think it's fully solved yet. And same time for our use case we really don't want to interrupt people in almost all cases. We just want to we listen company right? We want to listen to the customers. We don't want to interrupt them. Even if they may be saying something that's, you know, rambling or maybe going slightly off tangent, often times there's a reason for that. And in only very rare case, we actually want to interrupt.

**33:21** · So even if I take a break for a second to think about something, actually don't want the AI to jump in. And are you guys using kind of like the the speechto text, text to speech sandwich or using the real time APIs? Right now we we're mainly using the you know speech to text text to speech uh pipeline just because it's so important to have the smartest models and often times these real-time services and last time we evaluated them at least I think the models are now getting pretty good but at least when we evaluated them they were like one or two tiers you know faster and dumber than they you know top tier OPOS and and so on models that it

**33:59** · is so important to ask like it sounds very simple to just have a conversation then asking the right questions I mean guess that's what you're doing today. It is actually pretty hot hot task. Um and that's why we don't want to compromise on that and and rather compromise a little bit on the um you know real time aspect of it. Yeah, you you've got the fast and dumb interviewer here today. So um I feel like most people, myself included, have largely stayed in kind of just like the text domain of agents. When you think about adding on voice, like how much extra work is that? Is it easy? Is it hard? It depends. Um I think the hard part is not necessarily the AI.

**34:35** · I think it's more like you know we're collecting for us it's it's the interview runs on like millions of people's devices right and the more modalities you have the harder it becomes from like a compatibility perspective and kind of you see all kinds of issues on like somehow the microphone stopped working or you know how like everyone used to have like trouble with like Zoom like microphone not getting recognized and those kind of things. So we see all of that across the the globe right globally. So I think those are more the challenges with the multimodality for us than like on the AI side. I think the AI models are getting pretty good. I think there's still some challenges on you know transcription.

**35:11** · you'd think that it's a solved problem and you know models are getting pretty good but there's still something like you release a new product uh tomorrow the transcription model doesn't know about you know that name and it probably uses some other name and you know the only way we could you know solve that for now is actually having an LM that has a context on the interview and maybe even knows some of the terms that might come up correct the transcription model basically on the fly just to give this additional like smartness that the transcription model itself can't can't is so those are some of the challenges

**35:42** · and there's obviously like traditional things of like now we're storing like you know thousands of hours of video data I need to you know do that but those are more like traditional infrastructure problems and then going on to UX of the final research agent in in the two different modes it has so when it's running kind of like long in the background how long does that take and do you kick one off how do you kick one off does it happen like automatically after all 500 interviews are done yeah that's that's a big that's a big challenge so again it runs for like 30 minutes and so on. So the cost is like you know significant. It's nothing crazy and you know we're usually like a higher priced uh offering.

### How Listen keeps report numbers live as new responses come in

**36:14** · So it's not the biggest concern but you don't want to rekick it like after every time there's a new response or someone updates and you know we have 500 responses. At the same time we do want to show you results early, right? You get the first 10 responses that that's a magical moment and that might happen like 30 minutes after you launch the study or to get your first 10 people to respond which is very magical. So we do want to give you something.

**36:37** · Um the way we do it right now is we run it at a at certain thresholds of of interviews. we do like a full analysis and kind of rethink all the hypothesis and you know if the data has changed from 10 to 20 or from 20 to 100 interviews we actually want to completely rerun this and that's one part but then now you have you run it after 100 interviews and now then 100 and first comes in 100 seconds comes in like you don't want to rerun everything but at the same time you have we have like numbers in in our report right we have percentages we have charts and all these kind of things and those things we constructed in a way that we can actually replace those things.

**37:09** · So the LM never outputs those numbers. It only outputs placeholders and then we can run all the classifications, all the Python code again um but keep the core uh thing the same. Um so this way we always our numbers are always verifiable and updated. So you can always click on them, you can see the data that's backed up and there's a new response coming in or you remove from response because you know maybe you don't like them or it's like low quality. Uh those things will update immediately. Obviously there's there's like a limit to that.

**37:38** · If you say like if in the text it says like you know this is definitely the best idea because 80% of people liked it and then more and more responses come in and suddenly it's no longer 80% it's only 20%. then actually the you know qualitative takeaways change so that you

**37:53** · do need to run it occasionally but yeah that's one of the one of the things we we work with and you know at the end you you usually in our use case you usually say okay now I'm done um or you haven't seen any new responses for two days and then we run like a full new analysis but I think the real-time component I really believe in this you know delayed gratification like the faster you get your results like the more uh the better the user experience is so we really want to do that interesting and then for the and then for the real time kind of like asking if if you ask questions, how does that work? Cuz I imagine it's doing a bunch of tool calling under the hood. Do do you surface those to the user? Do you hide those? Like how how transparent are you about the agents work that it's doing? Right now, we do show um like an abstracted version.

**38:28** · We don't like our customers don't really care about what happens under the hood too much, but they do want to see something's happening and maybe things are like, okay, I'm actually now looking at all the responses again and this why it might take a while and we have a loading state. Those kind of things. The more tricky thing there is what happens if it now starts writing Python code right because in in some way if you ask it a

**38:54** · complicated question it says you know the answer is 42 you're like okay I guess usually all of our findings are very uh traceable like you can as I said you can click on the numbers you can see the breakdown you can even down go down to the individual level of this is everyone we classified and why we did it and can really kind of explore the data with a python that's no longer the case

**39:14** · and at the same time you know no one wants to read Python and in our case our customers will probably also not understand the Python so can we make it can we build the confidence that it's the right answer and obviously there's always been there's always assumption assumptions going into that the instructions are never one like completely clear so you know basically we're currently summarizing exactly his assumptions we're taking when we're executing Python uh in like a

**39:40** · little box that you can expand and if you want to look at that but we don't show you the the raw Python script which yeah it's something we're we're thinking about it's it's kind of the middle ground it's not perfect but it gives you some confidence that what it does is actually right and how are you how are you summarizing is that another LLM call that's like looking at the trace so far and generating exactly so after the Python code is run it will first we show it's a message a message is like you know running Python I don't think we're actually saying that anymore we're saying like running some computations or something and then after

**40:10** · it's written the script and while it's executing the script we actually summarize it um to have that text And that's more it's less for like the status of what it's doing right now. And it's more for you know where this has come from. Then we go deeper and look at look at where it comes from. When you guys are running like these sub agents or small LMS over the 500 documents, what if the documents are like really big or really massive? Do you do any chunking there and like further kind of like subsetting the text and and chunking into three things and then running a small LM over all three things or do you always just treat it as as one big thing? Yeah. So there's multiple layers. Our interviews are what we call semistructured. So we have a rough idea of what people are talking about.

**40:45** · So there's there's different sections that you know in this section we'll talk about you know this concept and this section we talk about this concept or we talking about different ideas and so we basically the interviews are annotated that way and we can filter to a specific relevant section. So that helps and that filter would be part of the filter that you pass into like the the main agent would decide you know for this question we don't need to look at the entire interview we just need to look at their background information or something like that and then we just cut it to that section. It's not perfect, right? Sometimes people might say like, "Oh, by the way, I forgot."

**41:15** · Like the very different setting of like, "Oh, I actually forgot. Um, I changed my mind." Whatever. Again, not perfect, but I think that's that's a pretty reasonable assumption. We do use some chunking and some retrieval for if you ask a question like, "Oh, did anyone mention something like this?" Or, "Can you find clips where people talk about this specific topic?" Then, of course, in theory, you could run this, you know, map reduce function call over all of them. But in practice, it's usually faster, especially if you're going to like the thousands and tens of thousands interviews to use a retrieval like a semantic search on chunking.

**41:50** · We do some hierarchical summarizations as well for this extraction step because sometimes if you imagine doing like a thousand, you know, summaries on individual interviews, that's still a thousand times maybe 200 tokens, that's still a lot of text. So then we actually using like another layer to summarize that. Has your use of retrieval changed over time? So it has changed a lot. We're still using retrieval. Again like the first version of the research agent we built like two years ago, it was just a rack just a semantic search. And then the second thing we added was can we add some robust filters?

**42:20** · Can we just if you ask can we just filter for man like we extract metadata we filter based on that. That was the first version. The second version we like okay we saw all the problems and we completely moved away from retrieval. We were only doing these like smalls looking at everything.

**42:38** · We didn't have any retrieval pipeline there at all. But then we realized for some cases again especially if you're scaling to larger samples that's still useful and sometimes faster and in some cases it's better but it's definitely less critical than it used to be. But even if it's not that critical it still means we embed everything and you know the cost is not um not prohibitive. So we just do that and especially if you're if you're you know we're working towards a platform where you can search through all of your findings not not scope to a specific project but kind of over time and then of course the data you know becomes much like a much larger corpus and and I think retrieval will continue to be important.

**43:09** · I know the coding in the coding world you know people now just use you know keyword search or grab. Have you implemented that over your trans? We haven't really implemented that. But I think the the main thing is in code I guess you have symbols that are like typed like strongly typed and you can actually search for exactly that string in like a natural conversation it's much harder if you want to think if you if you want to retrieve all cases where people were frustrated that's maybe a semantic search but it's like really hard to sure you can search for list of adject adjectives that people might have used but it's it's really hard. So in our use case we've been sticking with the regular uh retrieval.

**43:43** · On a completely different note, what what does the team that does all this agent engineering look like for you guys?

### What Listen looks for when hiring agent engineers

**43:55** · It's engineers. Uh right now, we're relatively small team, but one thing I look for in in hiring engineers is kind of this product sense because I think well there's maybe like two types of engineers that do well in this this world. I think there's one that is like really good at building large scale systems and I have seen that have a good taste and maybe that's something that adams at least right now can't do super well. And then the other the other side is these you know product engineers that really you know understand the customer iterate fast and you know try out things.

**44:24** · I think it's super hard to whiteboard this is how the agents going to work and you know these are going to be the problems and this is how it's work. you have you need some part of that you need to have some some idea of where you want to go but then you need to try out things how reliable is it and you need to adapt and for that I think it's very important that the engineer itself is the one that that is evaluating that is talking to the customer and and and hearing how it's

**44:48** · going looking at the logs and the traces themselves you mentioned previously is someone else looking at the logs no it's actually the person that that built the system that's looking at the logs and trying to understand does the model do what I want it to do and I don't really believe in people But just prompt like just write the prompt because again it's a very nuance nuance thing of yeah if you change the prompt then you also need to change the tools and then all the tools need to understand you know some of part of the infrastructure and and so on. So I think this end to end ownership is how we've been building the product and I think that's where I think it's going to stay the same even as we grow kind of the team.

**45:17** · Do you have any non-engineers contributing to the agent whether that's a product person or a design or some subject matter expert? I don't know. Not directly. So I think the problem I see is it's relatively easy to change something like the prompt. They're like, "Oh yeah, just add the sentence to the prompt, you know, and people definitely want to do that." But then from my perspective, I'm like, "Okay, sure, it's easy to change it, but what about the validation? Who's actually going to take the blame? And if it if it breaks, who's actually going to fix it?"

**45:48** · Um, right right now like the number of PRs we have in our our organization has exploded. Like it's so easy to write code and everybody's like oh can I go get into the code and and write code but you know I don't want the engineers to just be the ones that you know review code and improve changes and then later on the ones that fixing it. I think that's that's a little bit of the problem that I see and we're obviously working closely with you know customerf facing u people and getting feedback but then it's typically the engineer that will consolidate with that with all the other requirements and and try to improve that and then get feedback from them again.

**46:18** · Do you care if people joining the the agent engineering team or the team that works on that do they have to have previous kind of like AI or agent experience or is that something that hey if you're like a good software engineer I think you can pick this up on the fly.

**46:36** · I changed my mind a little bit on that. Um maybe like a year ago I was like we just want very smart people and if they haven't worked with AI I think that's that's fine. They can learn that. Now I think we're at the time where like it's a bit strange if you've never worked with AI. It's been like three and a half years. Exactly. Right. or like or even if you haven't worked on your job because like for whatever reason your company you know you're not doing it like you should at least be intellectually interested and curious about how does it work behind the scenes and build something on the side or kind of at least know what is cloud doing if I'm asking it to kind of build my PowerPoint like how does it actually build that so I think if you

**47:10** · don't at least have that level of experience I think yeah it's no longer it's no longer fit yeah I think I'm kind of the same way I also updated some beliefs in that way I like this. It's great. Awesome. Thank you for that. Thanks for listening to Max Agency. If you liked this episode, leave a review and subscribe. Send feedback or questions to Max Agency langchain.dev. We want to hear from you.