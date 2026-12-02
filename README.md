<p align="center"><img src="logo.svg" width="96" alt="Grim Reader wax seal logo"></p>

<h1 align="center">Grim Reader</h1>
<p align="center"><b>Scary letters, explained.</b><br>Kiroween 2026 · Costume Contest category · by Sun Jin and Ritish</p>

<p align="center"><a href="https://grimreader.vercel.app/"><b>Try the live demo →</b></a> · <a href="https://youtu.be/XNvmpHbcIJs"><b>Watch the demo video →</b></a></p>

<p align="center"><a href="https://youtu.be/XNvmpHbcIJs"><img src="https://img.youtube.com/vi/XNvmpHbcIJs/maxresdefault.jpg" width="720" alt="Grim Reader demo video: a debt letter decoded on a phone, then how we built it with Kiro"></a></p>

> **Judges, start here:** open the demo and press **30-Second Tour**. It loads a sample letter and walks you through every feature. No sign-up, nothing to install.

## Inspiration
Official letters are written in formal or legal language and they are often frightening. Tax notices, unpaid bills, town council arrears, fines and debt letters pile up unopened because people don't understand them or are scared of what they say. Deadlines pass and small problems become late fees, disconnections or court cases. Scammers copy the same letters to steal money.

The people hit hardest are older people, migrant workers and expats reading letters in an unfamiliar system or language, young adults getting their first bills and caregivers handling letters for a parent. We wanted to turn the scariest thing in the mailbox into a short, calm to-do list.

## What It Does
1. **Drop It.** Take a photo of the letter, upload a PDF, Word or text file (up to 3 pages) or paste the text.
2. **Decode It.** The Grim Reader explains it in plain words in one of 9 languages, with a clear headline like "Act Within 4 Days" and the deadline, amount and scam risk.
3. **Banish It.** Follow a short checklist, send the ready-made reply and set a reminder. When every step is done the letter is banished to your Graveyard.

| Feature | What it means for the reader |
| --- | --- |
| **Plain-language verdict** | A one-line headline, a short summary and a spirit that shows urgency: Friendly Ghost, Restless Spirit, Poltergeist or Imposter! The whole screen glows green, amber, red or purple to match |
| **Deadline first** | The headline says how many days you have, and the deadline tile shows the days left in the urgency colour with the date underneath |
| **Do This First** | The next step, always on top, synced with the full checklist |
| **Where It Says This** | Tap the deadline or amount to see the exact sentence in the letter, so you never have to just trust the AI |
| **Scary Words, Decoded** | Jargon like "arrears" or "S&CC" explained from the Explain Terms button, with the sentence where it appears |
| **Scam detection** | Likely scams open with a banner listing why the message looks fake, and the verdict says "Don't pay or click anything" |
| **Safety checks** | Every answer passes rule checks before you see it: real dates, sensible urgency, legal and scam flags |
| **Reply, Ask, Get Help** | An editable reply that never admits fault, follow-up questions in your language and links to free help from real people for serious letters |
| **Share with family** | WhatsApp, Telegram, email, text or copy from one Share button, with ID and account numbers hidden automatically |
| **Read Aloud** | The verdict read aloud with the best voice on your device, highlighting each sentence |
| **Reminders** | A reminder card beside the checklist adds the deadline to Google Calendar |
| **Graveyard** | Every letter you've handled as a tombstone, most urgent first, R.I.P. once banished. Saved only in your browser, with ID and account numbers removed from the stored letter |
| **Built for everyone** | Fits one screen on desktop. On phones each tab scrolls inside the card while the tabs stay in reach. Large text, large tap targets, keyboard and screen reader support, reduced-motion support |

## Why Costume Contest
Grim Reader wears its spooky costume for a reason. The spirits show how urgent a letter is at a glance, the scam banner leads with a clear warning, and Banish It and the Graveyard turn a scary chore into something you finish. The reaper, wax seal and envelope are hand-made SVG and every sound is made in the browser. Under the costume the app stays calm, readable and accessible, so the headline and next step are always plain.

## How We Built It
- A static web app: `index.html` (markup), `style.css` (styles), `app.js` (behaviour) and `icons.js` (icon data). No framework and no build step, so it loads fast on old phones.
- The AI reading step sends the letter and a strict JSON prompt to Claude through the Anthropic API, using `@ai-sdk/anthropic` and the Vercel AI SDK. Every answer then goes through our own rule checks (`applyChecks` in `lib/checks.js`) before it is shown.
- Two small Vercel Functions in `api/` (`read.js` and `ask.js`) call the model, so the API key stays on the server. They store nothing and never log letter text.
- Pure logic such as the rule checks and redaction lives in `lib/checks.js`, shared by the browser and Node, and is covered by 28 Node tests, including fast-check property tests.
- Illustrations (the reaper, envelope and wax seal) are hand-made inline SVG. Icons are from Lucide. Sound effects are generated in the browser with the Web Audio API.
- A layout routine (`fit()`) tightens spacing step by step so the results fit one screen on desktop. On phones each tab scrolls inside the card.
- Hosted on Vercel.

## How We Used Kiro
Everything that reads real letters was built in the Kiro IDE. The `.kiro` folder in this repo holds the spec, steering, hooks and MCP settings.

- **Spec.** The `read-your-own-letters` spec has 5 requirements and 24 EARS acceptance criteria, a design doc and 6 tasks. Kiro ran each task through its spec-task-execution sub-agent and we committed after every task, so the git history matches the spec.
- **Steering.** `product.md`, `structure.md` and `tech.md` in `.kiro/steering` load into every session with our product rules ("never trust the AI blindly", "store nothing on a server"), plain-language voice, file map and tech stack.
- **Hooks.** "Review copy, privacy and fit" checks every save of the app and API files against steering. "Run safety-check tests" runs `npm test` on every save of the checks or tests and fixes the code, never the test.
- **Property tests.** fast-check tests throw thousands of random AI replies and private-data strings at the safety checks. They found 4 real bugs: impossible dates accepted, `needs_human` staying "yes", a 20-digit account number leaking when sharing and a crash on an odd deadline. We fixed all 4.
- **MCP.** The Playwright MCP server (`.kiro/settings/mcp.json`) gives Kiro a headless Chrome at phone size, which it used to check the live site's layout.

The full story with commits is in our Kiro write-up on Devpost.

## Challenges
- **Trust.** People shouldn't have to take an AI's word for a legal deadline. "Where It Says This" shows the original sentence, and the rule checks catch impossible dates or missing scam warnings.
- **Fitting everything on one screen.** We first tried to fit every screen with no scrolling, using `fit()` to tighten spacing step by step. On phones we then chose larger readable text instead, so each tab scrolls inside the card while the tabs stay in reach. On desktop the results still fit one screen.
- **Sharing safely.** A letter shared with family can leak account numbers, so sharing hides personal details automatically. A live test showed the filter also hiding a dispute email on the reader's own screen, so now it only runs on what you share.

## What We Learned
Plain language is a design problem as much as a writing one. The biggest improvements came from removing things: one headline, one next step, one tap to see the proof.

## What's Next
Translated headlines and buttons to match the 9 languages, Scam Radar on the public site (how often a scam was reported this week) and testing with the people it's for: older readers, migrant workers and caregivers.

## Works Now
- All 3 sample letters and every screen, with no AI call needed.
- **Reading your own photos and pasted text.** Photos, PDF, Word and text files and pasted text are read by Claude and checked by our rules.
- **Ask the Grim Reader.** Follow-up questions about your letter, answered in your language.
- 30-second tour, intro and Graveyard (saved only in your browser).
- Share menu, Copy and the Google Calendar link.
- Read Aloud, Show in Letter and Explain Terms.

### Rate limit
To protect the demo budget each person can read 10 letters per 10 minutes. The limit is kept in server memory, so it is best effort and can reset when the server restarts. Ask has its own limit of 10 questions per 10 minutes. Over the limit, the app asks you to wait and try again.

## Run It Locally
Install dependencies, pull the environment variables from Vercel and start the dev server:

```bash
npm install
vercel env pull .env.local
vercel dev
```

`.env.local` needs `ANTHROPIC_API_KEY` and `LETTER_MODEL` (an Anthropic model id such as `claude-sonnet-5-5`). The sample letters work without them.

Run the tests:

```bash
npm test
```

To deploy on Vercel: import the repo, set Framework Preset to **Other**, leave Build Command and Output Directory empty, add `ANTHROPIC_API_KEY` and `LETTER_MODEL` as environment variables and deploy.

## Team
- **Sun Jin**, Developer · [gohsunjin.vercel.app](https://gohsunjin.vercel.app/)
- **Ritish**, Developer · [LinkedIn](https://www.linkedin.com/in/prabhakaran-ritish-45286921a/)

## Disclaimer
Grim Reader explains letters in plain language. It is not legal or financial advice. Sample letters and company names are fictional.
