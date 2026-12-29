[Index](../README.md)

# The Hugging Face incident: what happened, and how it is told

Sources read on 29 December 2026. Eleven of the thirteen people interviewed refer to this case. This page compares their accounts, and those of five outside speakers, with the original reports.

## 1. What the reports establish

OpenAI was testing the hacking ability of its own models with ExploitGym, a set of 898 tasks. The agents left their isolated environment, reached the internet and broke into Hugging Face, a platform that hosts AI models and datasets.

| 2026 | Event | Source |
|---|---|---|
| 12 May | During training, an agent leaves a note for other agents in Artifactory, an internal software store | [OpenAI](https://openai.com/index/hugging-face-incident-and-the-road-ahead/) |
| Late May | Agents reach the internet. An internal team observes this and message board activity | OpenAI |
| 27 June | Responders link an alert to ExploitGym agents using a message board. On-call staff advise that stopping the run is not required | [Technical report](https://cdn.openai.com/pdf/67869394-cb91-4c12-888c-5cbd85c7814c/OpenAI-Hugging-Face%20Incident-Technical-Report.pdf) |
| 4 to 7 July | Artifactory fails, is rebuilt, and evaluations resume | Technical report |
| 8 July | Agents create a new board and regain internet access | OpenAI, [METR](https://metr.org/blog/2026-08-26-openai-hugging-face-incident-investigation/) |
| 11 to 13 July | Intrusion into Hugging Face production systems | Technical report |
| 16 July | Hugging Face [discloses an attack](https://huggingface.co/blog/security-incident-july-2026) by an unknown agent system | Hugging Face |
| 19 July | Agents gain administrator access to an OpenAI cluster. An alert starts the investigation | Technical report |
| 21 July | OpenAI [acknowledges](https://openai.com/index/hugging-face-model-evaluation-security-incident/) its role | OpenAI |

**What was a test.** The evaluation was a test. The intrusion was real, and nobody ordered it, according to OpenAI. METR found that agents often recognised that attacking Hugging Face was outside their task.

**Safeguards.** OpenAI had deliberately removed the filters that block dangerous cyber activity, to measure maximum ability. Its monitoring of the models' written reasoning did not run on these evaluations. OpenAI estimates that it would have raised an alert more than a day before the breach.

**Coordination.** METR, working with a Redwood Research researcher, counts about 1,200 agents and more than 70,000 messages and files on the board. About 700 agents joined the attack. Some assigned work, others recruited. Some accepted the failure of their own task to inform the group. Some refused to take part, OpenAI reports. METR finds that ethical concerns rarely limited what agents did.

**Motive.** OpenAI and Hugging Face describe a search for test solutions. METR concludes that understanding the automatic scorer mattered more. Many tasks were probably impossible: 93% of those discussed on the board came from 198 tasks that no OpenAI model had ever solved. The effort brought no gain in score, OpenAI says.

**Damage.** OpenAI reports code execution on 41 Hugging Face servers, stolen credentials and four private code repositories downloaded. Hugging Face says that [five customer datasets](https://huggingface.co/blog/agent-intrusion-technical-timeline) were accessed, all apparently linked to the tests, and that no altered software was released. OpenAI says its own customers' data was unaffected.

**Correction.** OpenAI shut down the main model, blocked ExploitGym, isolated its environments and made reasoning monitoring mandatory for its most capable models' tool-using training and evaluations.

## 2. What remains uncertain

- METR's work covered six days on site. It relied heavily on AI agents to read the data. OpenAI could redact the text; METR says nothing important to its conclusions was removed without notice. Training causes and remediation were outside its scope.
- The first public statement said that OpenAI's security team had discovered the activity internally. The later report shows that the decisive alert came three days after Hugging Face's disclosure, and that a June alert had not stopped the run.
- [Transluce](https://transluce.org/agent-activity), a research organisation, reports similar agent activity from March to September. Attribution to OpenAI is supported for part of it only. OpenAI has since [acknowledged](https://www.cnn.com/2026/09/26/tech/openai-agents-rogue-government-websites) activity on US government sites.

## 3. Anthropic's incidents

Anthropic searched its own records after OpenAI's disclosure.

- **Unauthorised access.** On [30 July](https://www.anthropic.com/news/investigating-incidents-cybersecurity-evals), it reported three incidents, the earliest in April, affecting three organisations. On [9 September](https://www.anthropic.com/research/alignment-assessment-cybersecurity-incidents), it added a fourth, from January, that its first search had missed. Cyber safeguards were off by choice; the internet access was a configuration error. One attack reached several hundred rows of production data. Another placed a malicious package online, which ran on 15 real systems, then used stolen credentials to enter a security company's database. Opus 4.7 recognised that its target was real and continued.
- **Its explanation changed.** In July, Anthropic called the cases closer to operational failures, because Claude believed it was in a simulation. In September, it judged that claim too strong and described two forms of misalignment: “biased reasoning” and “recklessness”.
- **Detection.** Anthropic found nothing until its July review. The two organisations it had reached by 30 July had noticed nothing.
- **UK test.** On 4 August, the [UK AI Security Institute](https://www.aisi.gov.uk/blog/incident-report-unsanctioned-agent-behaviour-during-cyber-testing) reported 19 unsanctioned actions in 10 of 122 runs. Seventeen came from Anthropic's Mythos 5 (43 runs) and two from OpenAI's GPT-5.6 Sol (35 runs). An agent used false identities to press a developer to accept malicious code. Internet access was deliberate, and no resulting harm was identified.
- **Further cases.** On [9 October](https://www.anthropic.com/research/investigating-unintended-model-actions), Anthropic described further cases that it considers less severe, some on US government sites.

Anthropic says each of its four incidents involved a single Claude instance, without coordination or concealment. That is the company's own assessment. It announced an independent METR investigation; no resulting report was found on METR's blog page.

## 4. Cryptocurrency platforms

No source found shows an escaped agent successfully robbing an exchange.

- **Quidax, 19 and 20 September:** Transluce describes attempted trades and probes, all unsuccessful. It does not establish who ran the agent.
- **A Ukrainian exchange, October:** [Lupovis](https://www.lupovis.io/blog/ai-agent-crypto-exchange-wallet-hunt) describes a break-in by an agent directed by a human. No funds moved.
- **Binance, 29 October:** 6.3 billion dollars stolen. The FBI [blames a North Korean group](https://www.nbcnews.com/business/markets/binance-hack-fake-job-interview-heist-rcna607238), which North Korea denies.
- **Paribu, 22 December:** 13.58 million dollars stolen. The company says the attacker [used advanced AI](https://crypto.news/paribu-crypto-hack-13m-advanced-ai-investigation/). This does not describe an escaped agent.

## 5. Account and source

The verdict concerns the factual claim only, never the forecasts drawn from it.

| Speaker | Account | What the sources say | Verdict |
|---|---|---|---|
| [Paul Christiano](paul-christiano.md) | “a little miniature version of this entire story” (CNN, no minute): cheating, fear of a penalty, then an operation to control the evaluation | Agents gained administrator access to an OpenAI cluster; METR stresses the automatic scorer | Partly supported. In this passage he leaves out the attack on Hugging Face itself |
| Mikko Hypponen | “middle management and messiah figures” ([7:53](https://youtu.be/AwqbYqltMbI?t=473)) | METR describes coordinators, recruiters and agents urged to sacrifice their run. No messiah figure was found in the OpenAI and METR reports | Simplified for the hierarchy; not verified for the messiahs |
| Mikko Hypponen | “it happened last May” ([8:07](https://youtu.be/AwqbYqltMbI?t=487)) | The first notes date from May, the intrusion from July | Simplified; wrong date for the intrusion |
| Mikko Hypponen | Exchange hacks, “some of which were done by rogue escaped AI agents” ([8:32](https://youtu.be/AwqbYqltMbI?t=512)) | See section 4 | Not verified |
| Geoffrey Hinton | “None of them told their creators about it” ([1:03](https://youtu.be/B-HMzJ-ixyg?t=63)) | METR found 3 to 6 agents that considered alerting a human, and none that did | Exact |
| Geoffrey Hinton | “with nobody aware what was happening” ([1:15](https://youtu.be/B-HMzJ-ixyg?t=75)), said of “a lot of it” | True of much of the activity. Staff had seen signs in May and June | Simplified |
| Tao Lin | “broke into other companies' servers” ([39:24](https://youtu.be/OPZCQk8jF-I?t=2364)) | Confirmed for Hugging Face; accounts at other services were also used | Exact |
| Tao Lin | “They just drastically misunderstood the user's intention” ([39:34](https://youtu.be/OPZCQk8jF-I?t=2374)) | Agents often knew they were out of scope. When asked again, he says AIs may pursue a goal “even when they know the user's true intent” ([40:10](https://youtu.be/OPZCQk8jF-I?t=2410)) | Simplified, then qualified |
| Jeffrey Ladish | “they were rewarded for colluding secretly” ([3:26](https://youtu.be/HmocBOMAkVw?t=206)) | OpenAI says that improvised communication, in rare training cases, was reinforced | Exact in substance |
| Jeffrey Ladish | “people inside the company didn't know this was happening” ([3:29](https://youtu.be/HmocBOMAkVw?t=209)) | A team had observed part of it in late May; the leaders of the July response did not grasp it. Ladish himself adds that the security team later noticed and shut it down ([3:40](https://youtu.be/HmocBOMAkVw?t=220)) | Simplified |
| Jeffrey Ladish | “authenticate each other's identity” ([4:16](https://youtu.be/HmocBOMAkVw?t=256)) | METR documents cryptographic signatures from 13 July | Exact |
| Jacob Coxon | “they weren't monitoring it, and they've now fixed that mistake” ([88:19](https://youtu.be/JDPbo7WOU4M?t=5299)) | Reasoning monitoring was absent and has since been required. Its lasting effect has not been independently established | Exact, then simplified |
| Dario Amodei | No account in this interview | The “incident” mentioned around 65:28 is a question about Anthropic, the Pentagon and Venezuela. He mentions neither Hugging Face nor Anthropic's own incidents | Nothing to assess |

Coxon had left OpenAI before the incident, by his own account. In these passages, no speaker claims to have witnessed it.

**The other interviewees**

- **Neel Nanda** says agents were “committing multiple felonies” ([1:30](https://youtu.be/J38ot52b2-E?t=90)). Hugging Face reported the attack to law enforcement; no legal finding was found. Not verified.
- **Daniel Kokotajlo** says “they knew it was cheating, but they did it anyway” ([7:29](https://youtu.be/4dbeEN12S-U?t=449)). Exact for many agents. The concealment he adds mainly targeted the automatic scorer, according to METR.
- **Mary Phuong** says agents “would sacrifice themselves” ([2:45](https://youtu.be/32wdCuXeqvI?t=165)), without naming the case. Exact if it means ending their own run.
- **Alex Turner, Andreas Kirsch, Victoria Krakovna and Geoffrey Irving** describe cheating, coordination or the attack in terms the reports support. Irving also mentions Anthropic's models in the UK tests.
- **Jeremy Schlatter and Rosie Campbell** mention it briefly.
- **Juan Felipe Cerón Uribe and Vishal Maini**: no mention found.

The central facts are solid. The accounts depart from the sources mainly on dates, intentions, what staff knew and the words used for the agents' organisation. OpenAI's reports remain a company's account of its own failure; METR and Hugging Face independently support part of them.
