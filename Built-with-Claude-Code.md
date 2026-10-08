Two portfolios, both designed by me and built working side by side with Claude. Less like typing a prompt, more like having a fast engineer next to me who never got tired of "can we move that 2 pixels over."

## A portfolio you can talk to

**[chat.miguelclavel.com](https://chat.miguelclavel.com/?utm_source=github&utm_medium=wiki)**

AI is changing the way people look for things. We don't want to dig through pages anymore, we just ask a question and expect an answer right away. So why should a portfolio be any different?

This one is inspired by Claude's interface. Instead of scrolling through projects, visitors interact with my experience:

- **Chat or talk with it.** Type or say a question about my background, resume, projects and experience. Every answer comes from my own resume and case studies, so it never makes things up about me.
- **Paste a job description.** It goes through my projects and experience to find the most relevant work for that role, so it's easier to see how the work connects without digging through everything.
- **Quick or detailed.** A straight to the point overview, or a longer version for anyone who wants the design decisions and process.
- **Light and dark mode.**
- **A feedback loop.** When someone asks something it can't answer yet, the question gets recorded. Every week I review those questions, write new answers, and the chat gets better over time. Real questions become tests, so an answer that works keeps working.

Visitor logging is kept small on purpose: no IP addresses, contact details are removed, and nothing a visitor types is saved unless they send it as a question.

**How it's made:** designed in Claude Design, built with Claude Code, running on Cloudflare Workers with a D1 database for the question log. More in [chat-portfolio](https://github.com/miguelclavel/chat-portfolio).

## miguelclavel.com, rebuilt

**[miguelclavel.com](https://miguelclavel.com/?utm_source=github&utm_medium=wiki)**

Everyone says a portfolio is about the work you show. Three things broke on mine that had nothing to do with the work, and any one of them would have meant nobody saw it.

1. **My host ran out of build credits in the middle of launch week.** Every deploy came back skipped. So we moved the whole site to a new host in an afternoon, domain and all.
2. **The first deploy on the new host uploaded everything in the folder, git history included.** Anyone could have read every version of the site. I caught it, changed the deploy so it only copies the site itself, and checked the old address gives you nothing now.
3. **A caching rule I thought was helping froze my own code in people's browsers for a year.** I'd ship a fix and it never reached anyone who had already visited.

None of that is design work. All of it decides whether the design work ever gets seen. We polish the case studies and treat the rest as someone else's job, right up until the rest is what's standing between the work and the person you made it for.

The site is one long scroll: my name, the work, the background, the tools I actually use, and a small game at the bottom for anyone who gets that far. The small interactions on it are written up, with their prompts, in [[Interaction Prompts]] and [interaction-recipes](https://github.com/miguelclavel/interaction-recipes). The site itself: [miguelclavel.com repo](https://github.com/miguelclavel/miguelclavel.com).
