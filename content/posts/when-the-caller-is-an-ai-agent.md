---
title: "When the Caller Is an AI Agent"
date: 2026-11-24T07:00:00-08:00
description: "Google's Gemini now phones businesses for its users, free, in six countries, and phones already hold the line for their owners. Reps mostly hang up. What is actually calling, what each kind wants, why the phone can't verify an agent's authority, how a rep's answer can end up on Maps, and a one-page policy for contact centers."
tags: [voice-agents, contact-centers, ai-agents, google-duplex, customer-service]
ShowToc: true
TocOpen: false
---

On November 17, Google said it had added phone calls to Tasks in Gemini and was deploying it "free of charge for hundreds of millions of people across the U.S., Japan, Korea, Canada, Australia, and India" [[1]](#ref-1). Josh Woodward's own example describes how Gemini "found the nearest shops on Google Maps and called both at once", waited through the hold music and then booked the service appointment "in less than five minutes" [[1]](#ref-1).

Earlier this month a thread on r/callcentres about phones that wait on hold for their owners featured this line that has 60 upvotes [[7]](#ref-7):

> "Hi, I'm an automated service from Google, and-"
>
> Nope. I'm hanging up on you.

I get both sides of this. The person asking Gemini to make the car appointment wants it made. The representative has a queue, a handle-time metric and a well-founded sense that a voice that starts by saying it's automated is wasting their time. Both those viewpoints can't hold for long, and for now, the representative is winning because, in most contact centers, nobody's written any policies.

My short answer for anyone who operates a contact center or front desk: most robotic callers are fulfilling a real human's errand, so deal with the call based on its request, not the caller. Answer questions as you would for anyone. Accept bookings as you would for anyone. Keep anything account-related for the account owner. Put this policy in writing, because without one, your employees will reach for the hangup.

## Three machines that call you now

"An AI called" covers three distinct concepts, each of which will need its own treatment.

| Who is on the line | What you hear first | What it wants | Is a person waiting? |
|---|---|---|---|
| The caller's own phone (Apple Hold Assist, Google Hold for Me) | A notice that the caller is being brought back | To hand the call back to its owner | Yes, the caller is on the way [[5]](#ref-5) [[6]](#ref-6) |
| An agent on a customer's errand (Gemini, which uses Google's Duplex) | Google's says it is "an automated system calling from Google"; others vary | A booking, a wait time, a price, whether something is in stock or open | The customer is waiting for the result, not on the call [[1]](#ref-1) [[2]](#ref-2) [[3]](#ref-3) |
| An agent collecting facts about your business | Google's opens with the same disclosure; other companies' openings mostly aren't published | Your hours, your prices, whether you take new patients | No [[3]](#ref-3) [[4]](#ref-4) |

Row one isn't even an agent. Apple's iOS 26 Hold Assist will keep "your spot in line while you wait for a live agent", and then "the Phone app rings you to return to the call and lets the agent know that you'll be there shortly" [[5]](#ref-5). Google's Hold for Me will wait on hold for you and let you know when a representative is available. It operates on Pixel 3 and later in Australia, Canada, Japan, the UK and the US, but the person calling must enable it for each phone call [[6]](#ref-6). A warning on Google's own help page reads that the feature "may not detect when the representative returns to the call in every situation" [[6]](#ref-6). The models that run Hold for Me came out of Google Research's original Duplex work that is used today to make Gemini's calls [[2]](#ref-2), which might be why reps on Reddit have been lumping both into one category.

Row two is the new one. According to Google's Duplex post, what a business should expect from a Gemini call includes: "Every call opens by clearly disclosing that it's an AI agent" from "an automated system calling from Google". A company can reject these calls by turning off the call feature in its Business Profile settings, or by telling the caller "Please stop calling my business" [[2]](#ref-2). As Woodward explains: "Gemini won't give out my payment or private account info unless I say so" [[1]](#ref-1). A help page for businesses notes that Google places calls on behalf of a customer to schedule appointments, check restaurant wait times and verify price and availability, and adds that "These calls are monitored and recorded for quality assurance" and that Google "limits the number of calls for the same info and avoids calling during late night or early morning hours" [[3]](#ref-3). There is no mention of the Gemini app in that page, and the Duplex post states the new system can take a free-text request and "adapt when a receptionist suggests another slot" [[2]](#ref-2), so I would guess there will be additional requests made via it.

Row three has been here for years. Google already calls businesses to verify their hours of operation and services listed [[3]](#ref-3), and startups now do the same to build their own maps [[4]](#ref-4).

## What businesses are doing so far

My best figures come from one test. A startup called Voygr, making a Google Maps competitor, had its agent dial SF businesses during Tech Week in early October with a single query, such as how much the lowest-priced haircut costs at a salon or if a dentist accepts new patients. Across 848 calls "about 1 in 3 respondents stayed on the phone after hearing that they were speaking with an AI agent. And 1 in 25 of those businesses already had their own AI agent answering calls", The San Francisco Standard reports [[4]](#ref-4). The types of businesses most likely to stay connected were vet and dental practices, places where a person usually answers the phone, while dry cleaners and bars were most likely to disconnect [[4]](#ref-4).

That article also includes a human perspective on the experience. One employee at an electric bike store receives one or two calls a week from agents. The first one identified itself as "an assistant, calling on behalf of my client," and he wishes agents to state what company created the bots. The chief operating officer of a three-location restaurant chain told the Standard that, to the best of her knowledge, none of the agents has ever managed to make a reservation with her company. "The agents often get stuck at the payment phase of the reservation, try to book at the last minute, are repetitive, and fail to understand responses from humans," the Standard reports. She fears the calls will tie employees to the phones [[4]](#ref-4).

The two Reddit threads in /r/callcentres are phone reps chatting, so we get their words, but not actual data [[7]](#ref-7) [[8]](#ref-8). Still, several themes recur. The hold-assist callers get hung up on. One rep wonders if anyone has been penalized for doing so, since their center is using a "ghost call script." Another says that their employer "has yet to set a procedure for it" so they'll keep doing it until they do [[7]](#ref-7). The other thread has a rep note that callers using hold-assist get re-verified even after having done so, due to "AI security concerns", and that it "automatically takes more time." Another rep notes that a company they call now asks AI agents to press 1 [[8]](#ref-8). Finally, one rep specializing in handling complaints says they prefer that the caller remain with hold-assist rather than hang up and escalate to an ombudsman [[7]](#ref-7).

On the web, companies seem to be a step ahead. Plaid has released Agent Detection, which analyzes "thousands of signals across devices, behavior, automation patterns, and network activity" to determine whether a session is a human user or an agent, and which provider's [[11]](#ref-11). Several banks have updated their terms of service. A Citibank representative told TechCrunch that "customers who choose to grant account access to third-party AI agents are responsible for activities conducted through those agents." PNC and Citizens have moved the same way [[12]](#ref-12). There are numerous companies that already have statements on how they treat AI agents in their applications and websites. But I found considerably fewer on the phone.

## Why the hang-up costs more than it saves

With hold assist, hang-up means dropping someone who has already waited in your queue. The original poster in the first thread describes customers putting it on "for the 10 seconds it takes to connect the call to us, then they take 20-30 seconds to answer" [[7]](#ref-7). This is one rep's estimate, but it seems plausible, and 20 seconds of dead air is a very long time in a phone conversation. In my previous voice essay, I quoted Stivers et al.'s observation that people answer yes/no questions after an average delay of 208 milliseconds, across 10 languages ([Where the Text Goes in a Voice Agent](/posts/2026-11-10-where-the-text-goes-in-a-voice-agent/)). The Google Duplex team expresses it similarly: "Pause half a second too long, and it sounds like the call dropped" [[2]](#ref-2). This rep's impulse is completely reasonable, which is why we need a policy about hang-up rather than hoping they can will themselves to stay on the line. The dropped caller calls back, waits in your queue again, and begins the new call irritated.

With an errand agent, hang-up usually means losing the booking. In Woodward's example, Gemini calls two car dealerships simultaneously and books "the shop that accepts appointments vs. walk-ins only" [[1]](#ref-1). If one of them hangs up, the other one gets the booking, and the customer never knows the first shop was considered. To the business, it seems like the nuisance call was ended, but in reality it was the customer's booking that went away.

There may also be a more lasting cost. Google assigns a call to a business "based on the historical context of past conversations (e.g., knowing a specific vendor doesn't take reservations for large groups over the weekend) to predict whether a task will work" [[2]](#ref-2). Google doesn't explain how hang-ups count toward that history, and I won't speculate. But I wouldn't assume it's treated as zero cost.

## The phone verifies a number, not an errand

This is what contact centers often underestimate. On the web, agents are starting to have a verifiable identity. In OpenAI's seller guide, they instruct sellers to "recognize signed requests using Web Bot Auth" so that genuine agents are not accidentally blocked [[10]](#ref-10). Plaid analyzes behavioral and network signals to detect agents, calling this "the first step" and noting that a way for consumers to approve specific actions is forthcoming [[11]](#ref-11).

On the phone, there is very little. Carriers are required by the FCC to deploy STIR/SHAKEN, allowing the recipient carrier to "verify that a call is in fact from the number displayed on caller ID", and only on the IP segments of the network [[9]](#ref-9). That only confirms that the call is coming from a certain phone number, not whether it's a bot, or who sent it, or what the end user has consented to. Any knowledge you have about an agent caller is based on what it says, and "an automated system calling from Google" is a phrase anyone can say. Google provides business owners with guidance on how to recognize phishing attempts [[3]](#ref-3), and tells businesses that Google "will never ask for payment, credit card information, or account passwords" on its calls.

Thus, you're dealing with an unverified third party. Contact centers generally have protocols for handling such interactions, such as a spouse inquiring about a joint account or an assistant scheduling for their executive. Apply that same protocol here. Per Woodward, Gemini doesn't disclose his payment or personal account information "unless I say so," [[1]](#ref-1) so an agent might show up with a client's information, and over the phone you're unable to confirm whether that client authorized the agent. The banks dealt with the web version of that by placing the onus on the customer for what the agent does [[12]](#ref-12). Contact centers cannot apply this method mid-call, but they can regulate the actions of their own representatives based on the single statement made by the caller.

The verification process detailed in the Reddit thread highlights the consequences of conflating these scenarios. The verification requirement is placed on the user who has already authenticated and merely utilized a phone function for hold, whereas a genuine agent calling to inquire about the same account would be subject to the rep's judgment at that moment. Establish beforehand what actions a caller in each category is permitted to take.

Two agents on a single call necessitate similar thinking. A video of two voice agents "switching to beeps" after identifying each other as artificial intelligence circulated in February 2025. It was GibberLink, a prototype developed during a hackathon, and as per its documentation, "Both agents are prompted to switch to ggwave data-over-sound protocol when they identify other side as AI, and keep speaking in english otherwise" [[13]](#ref-13). They engaged in the switching because they were instructed to do so. When a voice agent answers your business's phone, the manner in which it handles agent callers is also a choice you must make.

## What you say can end up on Maps

For anyone who ever answers a business phone, there's one part of Google's Duplex announcement that warrants closer examination. In the section titled "One conversation, many insights," Google states that "Details gathered on one call can answer many later questions, so a business isn't asked the same thing over and over" and that "Google Maps can show details that Duplex gathers about businesses, like happy hour specials, patio seating, pet-friendliness, a parking tip or even a weekly trivia night" [[2]](#ref-2). As Google notes, "business information sourced from Duplex's phone calls had been shown in Search and Maps over one trillion times, as we shared in 2023." [[2]](#ref-2)

Here's how that works, according to the help page. Any updates made to a Business Profile based on these phone calls will be reviewed and labeled as Pending; "The review might take up to 5 business days." If your profile is verified, Google might make an update on your behalf, send you an email when they do, and allow you to modify or delete the update. [[3]](#ref-3) If a customer asks for pricing or a quote and you provide one, "the customer receives an email or SMS text that includes your business's product details or service quote" [[3]](#ref-3).

This means that a quick response by a staff member to an automated call is essentially a public declaration rather than a private exchange. "Yeah, we do walk-ins on Saturdays" can now be posted on your profile and forwarded to a customer's inbox. The fix is mundane: give whoever answers the same short sheet of answers for the facts customers check (hours, walk-in policy, price ranges, what you do and don't book), and look at your Business Profile after a week of agent calls.

There are multiple controls beyond a single master switch. The help page outlines three distinct options under the heading "Google automated calls and text messages": "Bookings and inquiries from customers," "Keep your profile up to date," and "Post to your profile on your behalf" [[3]](#ref-3). Businesses can continue to field their customers' requests while preventing Google from publishing for them. Turning off the feature entirely won't prevent all calls: "After opting out, you may still occasionally get manual calls from Google to confirm your business information." [[3]](#ref-3)

## Give agents a better door than the phone

Google is very clear on this. The Duplex post explains that voice is the channel agents use "whenever structured digital channels like online APIs or booking forms don't exist" [[2]](#ref-2). The support article offers two solutions for not getting phone calls. "If your business works with online booking providers, Google may book through the partner or by calling your business directly." And "If you've already shared your in-store product details via Google Merchant Center, Google will use that information and will not call your business to ask about inventory" [[3]](#ref-3).

The number of agent calls you get depends in part on whether your business's data is already stored in a format an agent can access. Woodward applies the same logic to websites: "For decades, bots were blocked by default because most were malicious. Personal assistants require a more nuanced approach" [[1]](#ref-1). For your contact center, the least expensive agent call is the one that never gets placed because the booking form or the inventory list had already provided all the information.

## A one-page policy

Here's what I'd write on my contact center's internal wiki this week if I was running one, before reps keep settling it one hang-up at a time.

1. When a call opens with an announcement that the caller will receive a notification, pause. Wait long enough for a person to get back to the phone and write it into the ghost-call script.
2. When a disclosed AI agent asks a question, respond with the standard script. If you would provide the same information to any other caller, do so here.
3. Accept a booking request from an agent as you would from any caller. If they fail to provide some critical detail, tell them precisely which piece of information is missing so that it can be passed on to their end-user.
4. Treat an agent that inquires about a specific account as an unverified third party. All account information, payments and modifications should go to the actual owner of the account via your standard authentication process.
5. Decide the opt-out settings deliberately, once, at the level of whoever owns the phone channel. These are three individual toggles, so be sure you understand what each setting controls before deactivating any of them.
6. If you have an online booking or inventory system, ensure that AI agents can find it. Agents shouldn't have to place a phone call to get basic information.
7. Track calls that begin with an automated disclosure or hold-assist notification. Nobody has published how many of these a contact center gets, and you'll want your own number before you staff for it or block it.

If your own voice agent answers incoming calls, it should follow similar guidelines. Train it to identify when a hold-assist notice plays, and pause its own script instead. It should answer questions about the product or service in the same way it would for regular users, and not accept account changes from callers that haven't been authenticated.

## What we don't know yet

We don't have any published data on how many agent calls contact centers receive. The 848 calls made by Voygr were a test in one city, during a short period, asking one simple question [[4]](#ref-4). Everything else I've been able to find is anecdotal.

What Google won't say is how a hang-up or opting out changes its prediction of "whether a task will work" at that location [[2]](#ref-2).

No one has published guidance on how a contact center can verify that a customer instructed an agent to reveal their account information. Banks have dealt with the web equivalent using terms of service [[12]](#ref-12). There's nothing in what I read for the phone that does for agents what Web Bot Auth does for web requests [[10]](#ref-10). Google says "we believe open, verifiable standards will benefit everyone," but that refers to websites [[1]](#ref-1) and I'd like to see it said about phone calls.

Until then, the burden falls on those who write the call-handling policies. Assume the machine on the line is running someone's errand, and remember that the only evidence it has of who sent it is a single sentence.

## References

[1] Josh Woodward. ["Put Gemini to work for you."](https://blog.google/innovation-and-ai/products/gemini-app/tasks-in-gemini-free-new-features/) Google, November 17, 2026.
{#ref-1}

[2] Yossi Matias, Yaniv Leviathan and Janet Zhou. ["How Google Duplex evolved to also call businesses for you in Gemini."](https://research.google/blog/how-google-duplex-evolved-to-also-call-businesses-for-you-in-gemini/) Google Research, November 20, 2026.
{#ref-2}

[3] Google Business Profile Help. ["About automated calls and texts from Google to your business."](https://support.google.com/business/answer/7690269) Read November 24, 2026.
{#ref-3}

[4] Jessica Blough. ["Press 1 if you're a robot: AI agents keep calling local businesses."](https://sfstandard.com/2026/10/29/ai-agents-calling-local-businesses/) The San Francisco Standard, October 29, 2026.
{#ref-4}

[5] Apple. ["All New Features, iOS 26."](https://www.apple.com/os/pdf/All_New_Features_iOS_26_Sept_2025.pdf) September 2025 (Hold Assist).
{#ref-5}

[6] Google Phone app Help. ["Use Hold for Me."](https://support.google.com/phoneapp/answer/10071878) Read November 24, 2026.
{#ref-6}

[7] r/callcentres. ["I hate hold assist and will hang up if you use it."](https://www.reddit.com/r/callcentres/comments/1xmrjmu/i_hate_hold_assist_and_will_hang_up_if_you_use_it/) Reddit thread, read November 24, 2026.
{#ref-7}

[8] r/callcentres. ["Instant Hang up."](https://www.reddit.com/r/callcentres/comments/1xw56zf/instant_hang_up/) Reddit thread, read November 24, 2026.
{#ref-8}

[9] Federal Communications Commission. ["Combating Spoofed Robocalls with Caller ID Authentication."](https://www.fcc.gov/call-authentication) Read November 24, 2026.
{#ref-9}

[10] OpenAI. ["Introducing ChatGPT Wallet."](https://openai.com/index/introducing-chatgpt-wallet) November 13, 2026.
{#ref-10}

[11] Pedro Sanzovo. ["Introducing Agent Detection: building trust in the age of agentic finance."](https://plaid.com/blog/agent-detection-agentic-finance/) Plaid, November 16, 2026.
{#ref-11}

[12] Tim Fernholz. ["More banks say customers using AI agents are on their own, even if they get hacked."](https://techcrunch.com/2026/11/18/more-banks-says-customers-using-ai-agents-are-on-their-own-even-if-they-get-hacked/) TechCrunch, November 18, 2026.
{#ref-12}

[13] Anton Pidkuiko and Boris Starkov. ["GibberLink."](https://github.com/PennyroyalTea/gibberlink) GitHub README, read November 24, 2026.
{#ref-13}
