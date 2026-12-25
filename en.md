# How to ACTUALLY Master Antigravity (Full Course — Illustrated English Edition)

> 🌐 **Language**: [README](./README.md) | [🇨🇳 中文版](./zh.md) | **🇺🇸 English** | [🌐 Bilingual](./bilingual.md)

> **Original Video**: Machina ([`@EXM7777`](https://x.com/EXM7777)) · [Original X Post](https://x.com/exm7777/status/2135770336826146830) · Duration: 16:32  
> **Note**: This article is a proofread transcript with screenshots compiled from the original video for easier reading. All rights belong to the original author.

---

## Intro & What We're Building

**[00:00]** Google has been cooking recently with updates to Antigravity, Gemini 4 Neon, Nano Banana 3, and their own decision model. But most people are still just scratching the surface with quick prompts before they go back to Claude or ChatGPT. And this really wastes like 90% of what this stack can actually do.

![Antigravity model picker: Gemini 4 Neon, Carbon, Hydrogen & Orchestrator](./images/01-hero-models.jpg)
*Antigravity model picker: Gemini 4 Neon, Carbon, Hydrogen & Orchestrator*

**[00:19]** Because when you wire these tools together properly, you can truly build anything you want. Think about it, you get access to a coding model, an image model, a video model, and all of the Google Suite for Google Maps, Google Doc, and everything that they have.

**[00:34]** No other AI lab can compete when it comes to access to all of this tooling. In this video, we're going to build a system that leverages the full Google Suite. The agent that we're about to build can scan a whole region like New York City to find the best restaurants, bars, and hotels to build a cold outreach system.

**[00:52]** We'll use Nano Banana and Veo 3.1 with Gemini 4 Neon to rebuild their website with good images and video. I'm going to walk you through every single piece of that setup, and I'll give you the exact method engineers at Google are using to build with Gemini. We'll cover the best model routing technique, how to write your own AGENTS.md file, five skills I've built, how to use the decision model, some commands like /swarm, Nano Banana 3, and a lot more.

**[01:18]** Everything I'm about to show you is detailed with all the links and prompts inside a free guide available in the description below. So just relax and enjoy, I've got everything covered. And if you find this valuable, feel free to drop a sub to the channel, hit like, and comment with any question you have.

**[01:33]** I always read and reply to everyone.

## Why Antigravity & T3 Code (The Harness)

**[01:35]** Now, let's get into it. First, you probably have a question, why are we running this inside Antigravity instead of just opening the Gemini website in your browser? Well, it comes down to one thing, the harness. Think of it like cooking. Let's say Gemini is your chef, and using it inside the website chat is like having that chef standing in an empty room with a microwave.

**[01:55]** But using it inside Antigravity is giving that exact same chef a full restaurant kitchen. It can do things like read your folders, open a browser, run commands, check its own work, and fix its own mistake. All of that while using the same model underneath. You can either download the Antigravity app by Google.

**[02:13]** I personally hate it. I think the design is terrible. It's clunky. It's not responsive. So I highly recommend doing the other technique, which is installing T3 Code. So this is an open source, let's say, interface for AI agents that allows you to just connect any provider that you have, like Claude, ChatGPT, and Google, and use your AI agents, just like if you'll be using Claude Code, but you can have any model inside here.

![T3 Code homepage: open-source control plane for coding agents](./images/02-t3-code-home.jpg)
*T3 Code homepage: open-source control plane for coding agents*

**[02:36]** It also has some extra orchestration features and access to different machines in the cloud and all this good stuff. But I guess it deserves a particular video on this topic. So if you want to see that video, just let me know and I'll work on it. One thing I suggest you to do is to go into the settings, go to provider, and you can connect here your Antigravity.

![T3 Code Settings → Providers: connecting Codex, Claude, and Antigravity](./images/03-t3-code-providers.jpg)
*T3 Code Settings → Providers: connecting Codex, Claude, and Antigravity*

**[02:53]** It's using the official Antigravity agy CLI. So you don't have any risk by going against Google terms of service. Once you have that connected, you have access to all the latest Google models.

## Model Routing: Gemini 4 Neon, Carbon, Hydrogen & Orchestrator

**[03:05]** As you can see, Gemini 4 Neon, Carbon, and Hydrogen. One thing that might be confusing for you, as you can see, you have a different version of the models. You have Gemini 4 Neon and Orchestrator Neon. So let me explain to you the difference. This base model, Gemini 4 Neon, uses Gemini 4 Neon for every single task.

![Gemini 4 & Orchestrator model routing menu with Thinking Level selector](./images/04-model-routing.jpg)
*Gemini 4 & Orchestrator model routing menu with Thinking Level selector*

**[03:22]** It just goes and do the work. It can spawn sub-agents. It can even call on other harnesses like Claude Code or Codex, but that's it. Whereas Orchestrator uses Neon to plan and make the hard calls, and then it hands the small tasks like reading files, touching folders, making basic edits, over to Hydrogen to save some usage.

**[03:41]** Speaking of usage, you have different options when it comes to individual plan with Gemini. I'll suggest to start with Google AI Pro, since Gemini 4 Neon is very efficient. It's not going to eat all of your usage in one single prompt, but definitely if you want to unlock what I consider to be unlimited usage with Gemini, go for the AI Ultra plan.

![Google AI individual subscription plans (Google AI Pro vs AI Ultra)](./images/05-google-ai-plans.jpg)
*Google AI individual subscription plans (Google AI Pro vs AI Ultra)*

**[04:01]** I barely ever just use my full usage. It's pretty much unlimited at this point. Also, Google just allowed more providers to use their subscription and all of that. For example, you can now use it in OpenCode, but it's still a bit blurry whether it's authorized or what are your limits and the usage.

**[04:17]** So I'll suggest to stick to Antigravity inside T3 Code is the safest way and the most efficient way to run it. Now back to our model, which one will I suggest you to use? Well, I always stick to Gemini 4 Neon, and I like to call on Claude Code for a specific task, but Gemini 4 Neon in high for making your plans and just brainstorming and coming up with complex ideas.

**[04:37]** And whenever you want to execute, do the code or write something or whatever task, go on with Medium. It is more than enough for 99% of your work. Trust me on this one. But in the future, let's say Gemini 5 Neon happens to be a lot more expensive, but at the same time, they improve Carbon and Hydrogen.

**[04:53]** It could be a good idea to use the Orchestrator to kind of manage better your usage limit.

## Delegating Outside Antigravity (Decision 2, Claude Opus 5.5, Claude Fable 5.2)

**[04:58]** For three specific tasks, I like to delegate outside of Antigravity. The first one is to get access to Gemini Decisions API, and I'll show you what it does and how it works in a moment. Then I like to do all of my designs with Claude Opus because it clearly has that superior taste with UI and UX in general.

**[05:15]** And last, I like to call on Claude Fable because it's such a strong model to find gaps and issues in big plans. I always find ways to improve my plans that I come up with Gemini. I'm going to give you a few tips

![Delegating outside Antigravity: Gemini Decision 2, Claude Opus 5.5, and Claude Fable 5.2](./images/06-outside-antigravity.jpg)
*Delegating outside Antigravity: Gemini Decision 2, Claude Opus 5.5, and Claude Fable 5.2*

## AGENTS.md & 5 Focused Skills

**[05:28]** to get the best out of this model and out of Antigravity in general. I think one of the biggest mistakes people make with AI agents is coming up with a AGENTS.md file that is way too long. If you're dumping every prompt and instructions into one file, like the AGENTS.md, it's really like bad for your agent's memory and just the way it behaves.

**[05:48]** It's making it dumber and overall just more expensive. You want to keep that AGENTS.md file under, let's say, 50, 60 lines maximum. You want your code to do the work of providing the knowledge for the model. If your code is structured and documented and you do it using the workflow I'm going to show you, there's no reason that your model will struggle with context.

**[06:10]** You only want to put four things in it, which is where your folder lives, how to verify the code, which model handles which job, like your whole safety rules that you don't want to ever bypass. And then everything in detail goes into focus skills inside your .agents/skills folder that only load when the agent is needed for that specific job.

![Short AGENTS.md paired with 5 focused skills](./images/07-five-skills.jpg)
*Short AGENTS.md paired with 5 focused skills*

**[06:29]** For this entire system that we've built, where we're going to source lead, then classify them, then build different media images and videos, then build websites, and finally go through an outreach sequence, we build one skill per phase. So it's five skills. The first one called Scout Venues, it pulls the businesses from Google Maps and audit their site live.

![First skill: `scout-venues` (pulling NYC venues and auditing live sites)](./images/08-scout-venues.jpg)
*First skill: `scout-venues` (pulling NYC venues and auditing live sites)*

**[06:48]** The second one just scores all the leads and cuts the bad fit. So it's using the decision model. The third one just generate any media, so videos and images. And then we have a skill to redesign the website. And the last one, which is trained on highly efficient scripts for emails or Instagram DMs or whatever channel we're going to send the messages.

**[07:09]** And whenever I'm building a large project

## Matt Pocock & Emil Kowalski Skills

**[07:11]** or actually whenever I'm building something, I always use the plugin from Matt Pocock. It's a method that is proven to work that starts with a grilling session. This is where the model is going to ask you questions about what you want to build and how you want to build it, what's your vision.

![Matt Pocock's repository: Skills For Real Engineers](./images/09-matt-pocock-skills.jpg)
*Matt Pocock's repository: Skills For Real Engineers*

**[07:26]** It comes up with a specs document. And then it turns this documentation into tickets that you can launch sub-agents or other sessions to execute and just build this ticket. So that is the main methodology that I always use because it's just so efficient, it's well-organized and it really helps the models to get things done.

**[07:45]** All you need to do is to go on the GitHub and copy-paste the install command or just send a GitHub link to your AI agent. And then you can run their specific skill that they have to set up the whole environment inside your project. So Gemini is able by himself to find what skill to use at what moment of the project.

**[08:03]** And then I also add this GitHub called Skills for Designers and Engineers, which is built by someone with very high taste. It just adds an extra layer of good animations and overall just super polished UI.

![Emil Kowalski's repository: Skills For Designers and Engineers](./images/10-emil-skills.jpg)
*Emil Kowalski's repository: Skills For Designers and Engineers*

## Live System Demo & Layer 1: Apify Maps MCP / Google Maps API

**[08:15]** Before we build the first layer of our system, let me show you what it actually looks like in practice. So whenever I start the scan of the area that I want to target for my leads, he's going to find all of these places using the Apify MCP. And he's going to look at their website.

![Live demo dashboard (Atlas): NYC 3D map, 8 hot leads, Nano Banana 3 studio photos & live site audit](./images/11-atlas-3d-map.jpg)
*Live demo dashboard (Atlas): NYC 3D map, 8 hot leads, Nano Banana 3 studio photos & live site audit*

**[08:32]** He's going to recreate some specific components that might be missing. He's going to fix some broken pages. He's going to generate the images for the menu or for the website. He's also going to make some specific video if needed. He's going to take care of all of that just in an instant thanks to the decision model and how fast the image and video models are from Google.

**[08:50]** Our first layer starts on a schedule. So let's say every Monday at 8. He's going to trigger the lead discovery phase where we're going to leverage Apify Maps MCP. You can go on Apify, create an account, and you're going to get some free requests. So you can try the system by doing that.

![Apify MCP Server homepage and setup prompt](./images/12-apify-mcp.jpg)
*Apify MCP Server homepage and setup prompt*

**[09:07]** And then all you have to do is copy the setup prompt for their MCP and you send that to Antigravity. We can use their Google Maps scraper which allows us to get the business names, websites, emails, and phone numbers to build our prospect list. But Google also introduced a Google Maps API.

**[09:24]** We can use things like text search, nearby search, geocoding API, Routes API, address validation API, and autocomplete. We can get pictures from places. So it's a really complete API. I suggest you also give it a try if you can get access to it.

![Google Maps Platform docs: Places API, Routes API, and Place Photos](./images/13-google-maps-api.jpg)
*Google Maps Platform docs: Places API, Routes API, and Place Photos*

## Live Site Audit: Ardia Browser CLI vs Firecrawl Local

**[09:37]** Once we get all of these venues, as here we get 36 venues, we're going to capture and check at their live website and make an audit of what's their situation. You pretty much have two options to do that. I think the easiest one is going through your browser. So most people use Google Chrome.

**[09:52]** I'm personally tired of Google Chrome and how it works with AI agents. I recently discovered this browser called Ardia. And it was really built in the way that it looks like Dia or Arc if you use this browser in the past. But it's highly optimized for AI agents.

![Ardia browser homepage: Arc sidebar + Dia look, built on Chromium for AI agents](./images/14-ardia-browser.jpg)
*Ardia browser homepage: Arc sidebar + Dia look, built on Chromium for AI agents*

**[10:09]** As you can see, it has this CLI called ardia browse. And when we compare it to Aside, which is also a very good AI browser or OpenCode Browse, it wins on pretty much every single benchmark. Like it's faster, it uses less CPU than Dia. The cold launch is much faster.

![`ardia browse` CLI vs Aside / OpenCode Browse and Cold Launch benchmarks](./images/15-ardia-benchmarks.jpg)
*`ardia browse` CLI vs Aside / OpenCode Browse and Cold Launch benchmarks*

**[10:25]** Like you can see on every single metric, it's really good. And it's also recommended by some really nice people. It's free. So give it a try. It's the browser I'm currently using as I'm recording the video. I think it just works well. There's no reason not to try it.

**[10:37]** The other option that you have is Firecrawl. So this is a paid service at first, but they also launched Firecrawl Local. This allows you to use their tech without going in the cloud, just going local on your machine. So this is the other way to do that, to inspect the website, to go and get access to all the forms and really go deep into the website.

![Firecrawl / Firecrawl Local GitHub repository and endpoints](./images/16-firecrawl.jpg)
*Firecrawl / Firecrawl Local GitHub repository and endpoints*

**[10:57]** Sometimes I prefer to use Ardia because I can check the tabs by myself in the process. Let's say I want to have a quick check on some workflow. I can look at it happening in real time and it also allows the agent to control my browser while I'm using it. It's not going to switch tabs in front of me.

**[11:12]** It can do it in another tab without having me involved in the process. So that's really good. To install Firecrawl, you can just go ahead and send the GitHub to your agent and ask it to set up the local version of Firecrawl. And for Ardia, you can just tell your agent to use the Ardia CLI that you're going to turn on in your accessibility settings.

**[11:31]** That's pretty much it. And if you want to always use Ardia as your browser, just add it to your global AGENTS.md file and Antigravity and Gemini are going to remember that it is your choice.

## Gemini Decision Model Explained

**[11:42]** Now, let me explain to you what is Gemini Decision 1 and what it actually does because I see people on X and Insta asking what it's actually for like in the everyday workflow. Well, a normal AI like Claude or ChatGPT is going to write text. So it's great for building, for writing, for code, but it can be slow and pricey for sorting data.

**[12:05]** Whereas decision models, they have pretty much zero output tokens. They cannot write. They can only give you a score on specific questions that you ask. So you can send it any input like a website, an email, or a screenshot and ask a question like yes or no or give me a score from 1 to 10.

**[12:21]** And most of the time in under a second, it comes back with the output. So for example, look at what it's doing right here. We feed it like some spots in New York City across different criteria. It could be a menu that is outdated, some bad looking mobile websites, some missing online booking or weak photos.

![Gemini Decision scoring panel: 216 checks, 0 output tokens, 619ms avg latency](./images/17-decision-model-panel.jpg)
*Gemini Decision scoring panel: 216 checks, 0 output tokens, 619ms avg latency*

**[12:40]** And it goes and checks like 220 criteria in under a second. What it does is going to help me cut like 28, 30 bad fits for my lead process. So our expensive models like Gemini 4 Neon are going to only focus on the ones that matter to build. I like to see it as the nitro for an AI workflow.

**[13:01]** In the case where you have a file database with 10,000 lines, even if you used a very fast flash model, it would be insanely slow to come up with an analysis of different criteria in an instant. So if we just plug the decision model, we allow ourselves to just speed up the process for almost no cost.

**[13:19]** I'm not telling you to use this model for every single project, but whenever you're dealing with a huge amount of data, it might be a good idea just to ask Gemini whether the decision model will be an upgrade to the system.

## Parallel Execution with /swarm, Nano Banana 3 & Cross-Model Delegation

**[13:32]** Once we have all of our winners, the restaurants where we have the most potential when it comes to outreach and rebuilding the website or the menu, whatever, we're going to use a really cool feature from Antigravity. It's called /swarm and it's a skill that is going to spawn isolated workers in parallel.

![Full System Flow: Decision-2 triage into parallel `/swarm Hero Workers`](./images/18-workflow-swarm.jpg)
*Full System Flow: Decision-2 triage into parallel `/swarm Hero Workers`*

**[13:49]** This is obviously something that is inside Claude Code and other harnesses for a while now, but it's cool that Google finally has it. So basically, it can go ahead and spawn as many sub-agents as you need, work on a common goal and just have things go much faster.

**[14:05]** And whenever you have like a workflow that is really dialed in where you have good SOPs and good references, you can try to go on a smaller model than Gemini 4 Neon because it's going to make the whole thing much faster. At the next step, we're going to leverage like the multimodal aspect of the Google environment where Nano Banana 3, if you saw the last video, is so good at understanding scenes and making just simple edits or rendering hyper-realistic images.

**[14:31]** And then we can use T3 Code delegation or orchestration feature to have Gemini 4 Neon drive a session inside Claude Code with Opus 5.5, let's say in Medium, plus the skills that I've mentioned earlier in the video to actually redesign the website and rebuild it.

![Using T3 Code delegation to drive Claude Opus 5.5 for bespoke site & menu redesign](./images/19-t3-delegation-opus.jpg)
*Using T3 Code delegation to drive Claude Opus 5.5 for bespoke site & menu redesign*

**[14:47]** With whatever harness you're using, try to always spawn sessions from another provider. If you're using Claude, try to compete with ChatGPT. It's going to elevate the overall level of your outputs because yes, models have similar levels of intelligence, we can say, but there are very different ways of thinking.

**[15:04]** If tomorrow you have like Gemini 4 Neon, look at a code base designed by Muse model is going to have a complete different vision on how it would have built this project. So always try to compare different models on one single task. And then for the last step,

![Cross-model review example: codebase built by Muse reviewed by Gemini 4 Neon](./images/20-muse-vs-neon.jpg)
*Cross-model review example: codebase built by Muse reviewed by Gemini 4 Neon*

## Cold Outreach & Wrap-Up

**[15:21]** I also gave you a skill to write some decent cold outreach scripts, but you can go ahead and reach out on a lot of platforms. It's pretty easy to connect some emails or different social media to Antigravity. And you can send by email the small video, whenever you've built for that restaurant, you can just send it over and see the reaction.

**[15:41]** If you rebuild the website, you can also send it and really like build that strong system to just send a lot of volume across different channels. And you can see a difference between the base website versus what we rebuilt. It has these good videos and good looking website.

![Before vs. after comparison: Nano Banana 3 studio photos & redesigned site vs. original live capture](./images/21-before-after.jpg)
*Before vs. after comparison: Nano Banana 3 studio photos & redesigned site vs. original live capture*

**[15:54]** Anyway, I think we covered a lot of the aspects of working with Antigravity and trying to leverage Nano Banana, Veo, Decision API and using different models, calling on other harnesses. Like we have a very complete setup which can take you very far. What was built today is a very basic system when you look at it already.

**[16:11]** But I just wanted to show you how you can use all of these skills and everything that comes with Antigravity. And everything that we've seen today, you can apply to Claude Code, Codex or any harnesses that you have. If you have any question about Antigravity or Gemini or whatever about AI, leave it in the comment.

**[16:26]** I'll reply to everyone. Make sure you grab all the skills and prompts inside the description and I'll see you for the next video.

---

> 🌐 **Language**: [README](./README.md) | [🇨🇳 中文版](./zh.md) | **🇺🇸 English** | [🌐 Bilingual](./bilingual.md)
