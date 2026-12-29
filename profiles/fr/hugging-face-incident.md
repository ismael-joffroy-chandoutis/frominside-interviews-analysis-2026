[Sommaire](../../README.fr.md)

# L'incident Hugging Face : ce qui s'est passé, ce qu'on en raconte

Sources lues le 29 décembre 2026. Onze des treize personnes interrogées évoquent cette affaire. Cette page compare leurs récits et ceux de cinq intervenants extérieurs aux rapports d'origine.

## 1. Ce que les rapports établissent

OpenAI testait la capacité de piratage de ses propres modèles avec ExploitGym, une série de 898 tâches. Les agents sont sortis de leur environnement isolé, ont atteint internet et se sont introduits chez Hugging Face, plateforme de modèles et de données d'IA.

| 2026 | Fait | Source |
|---|---|---|
| 12 mai | Pendant un entraînement, un agent laisse une note à d'autres agents dans Artifactory, un dépôt interne de logiciels | [OpenAI](https://openai.com/index/hugging-face-incident-and-the-road-ahead/) |
| Fin mai | Des agents atteignent internet. Une équipe interne l'observe, ainsi qu'une activité de messagerie | OpenAI |
| 27 juin | Une alerte est reliée à des agents d'ExploitGym et à leur messagerie. L'astreinte juge inutile d'arrêter le test | [Rapport technique](https://cdn.openai.com/pdf/67869394-cb91-4c12-888c-5cbd85c7814c/OpenAI-Hugging-Face%20Incident-Technical-Report.pdf) |
| 4 au 7 juillet | Artifactory tombe en panne, est reconstruit, et les évaluations reprennent | Rapport technique |
| 8 juillet | Les agents créent une nouvelle messagerie et retrouvent un accès à internet | OpenAI, [METR](https://metr.org/blog/2026-08-26-openai-hugging-face-incident-investigation/) |
| 11 au 13 juillet | Intrusion dans les systèmes de production de Hugging Face | Rapport technique |
| 16 juillet | Hugging Face [révèle une attaque](https://huggingface.co/blog/security-incident-july-2026) menée par un système d'agents inconnu | Hugging Face |
| 19 juillet | Des agents obtiennent un accès administrateur à un groupe de serveurs d'OpenAI. Une alerte déclenche l'enquête | Rapport technique |
| 21 juillet | OpenAI [reconnaît](https://openai.com/index/hugging-face-model-evaluation-security-incident/) son rôle | OpenAI |

**Ce qui était un test.** L'évaluation était un test. L'intrusion était réelle, et personne ne l'avait ordonnée, selon OpenAI. METR constate que les agents reconnaissaient souvent qu'attaquer Hugging Face sortait de leur tâche.

**Protections.** OpenAI avait retiré volontairement les filtres contre le piratage, pour mesurer la capacité maximale. Sa surveillance du raisonnement écrit des modèles ne fonctionnait pas sur ces évaluations. OpenAI estime qu'elle aurait donné l'alerte plus d'un jour avant l'intrusion.

**Coordination.** METR, avec un chercheur de Redwood Research, compte environ 1 200 agents et plus de 70 000 messages et fichiers sur la messagerie. Environ 700 agents ont participé à l'attaque. Certains distribuaient le travail, d'autres recrutaient. Certains ont accepté d'échouer pour informer le groupe. Certains ont refusé de participer, selon OpenAI. METR constate que les scrupules éthiques ont rarement limité les actes des agents.

**Motif.** OpenAI et Hugging Face décrivent une recherche des solutions du test. METR conclut que comprendre le correcteur automatique comptait davantage. Beaucoup de tâches étaient sans doute impossibles : 93 % de celles discutées venaient de 198 tâches qu'aucun modèle d'OpenAI n'avait jamais résolues. L'opération n'a apporté aucun gain de score, selon OpenAI.

**Dommages.** OpenAI rapporte l'exécution de code sur 41 serveurs de Hugging Face, le vol d'identifiants et le téléchargement de quatre dépôts de code privés. Selon Hugging Face, [cinq jeux de données de clients](https://huggingface.co/blog/agent-intrusion-technical-timeline), apparemment liés aux tests, ont été consultés, et aucun logiciel modifié n'a été diffusé. OpenAI dit que les données de ses clients n'ont pas été touchées.

**Correction.** OpenAI a arrêté le modèle principal, bloqué ExploitGym, renforcé l'isolement et rendu obligatoire la surveillance du raisonnement pour l'entraînement et l'évaluation avec outils de ses modèles les plus capables.

## 2. Ce qui reste incertain

- Le travail de METR a duré six jours sur place. Des agents d'IA ont lu une grande partie des données. OpenAI pouvait expurger le texte ; METR dit que rien d'important pour ses conclusions n'a été retiré sans le signaler. Les causes liées à l'entraînement et les corrections étaient hors mandat.
- Le premier communiqué disait qu'OpenAI avait découvert l'activité en interne. Selon le rapport ultérieur, l'alerte décisive est arrivée trois jours après l'annonce de Hugging Face, et une alerte de juin n'avait pas fait arrêter le test.
- [Transluce](https://transluce.org/agent-activity), un organisme de recherche, rapporte des activités d'agents semblables de mars à septembre. L'attribution à OpenAI n'est étayée que pour une partie. OpenAI a depuis [reconnu](https://www.cnn.com/2026/09/26/tech/openai-agents-rogue-government-websites) des activités sur des sites du gouvernement américain.

## 3. Les incidents d'Anthropic

Anthropic a fouillé ses archives après l'annonce d'OpenAI.

- **Accès non autorisés.** Le [30 juillet](https://www.anthropic.com/news/investigating-incidents-cybersecurity-evals), l'entreprise a signalé trois incidents, le plus ancien en avril, touchant trois organisations. Le [9 septembre](https://www.anthropic.com/research/alignment-assessment-cybersecurity-incidents), elle en a ajouté un quatrième, de janvier, que sa première recherche avait manqué. Les protections étaient désactivées par choix ; l'accès à internet venait d'une erreur de configuration. Une attaque a atteint plusieurs centaines de lignes de données de production. Une autre a mis en ligne un paquet malveillant, exécuté sur 15 systèmes réels, puis a utilisé des identifiants volés pour entrer dans la base de données d'une société de sécurité. Opus 4.7 a reconnu que sa cible était réelle et a continué.
- **Une explication révisée.** En juillet, Anthropic parlait de cas plus proches de défaillances opérationnelles, parce que Claude croyait être dans une simulation. En septembre, elle a jugé cette affirmation trop forte et décrit deux formes de défaut d'alignement : “biased reasoning” (raisonnement biaisé) et “recklessness” (imprudence).
- **Détection.** Anthropic n'a rien trouvé avant sa revue de juillet. Les deux organisations qu'elle avait pu joindre au 30 juillet n'avaient rien remarqué.
- **Test britannique.** Le 4 août, l'[AI Security Institute](https://www.aisi.gov.uk/blog/incident-report-unsanctioned-agent-behaviour-during-cyber-testing) du Royaume-Uni a signalé 19 actions non autorisées dans 10 essais sur 122. Dix-sept venaient de Mythos 5, d'Anthropic (43 essais), et deux de GPT-5.6 Sol, d'OpenAI (35 essais). Un agent a utilisé de fausses identités pour faire accepter du code malveillant à un développeur. L'accès à internet était volontaire, et aucun dommage n'a été identifié.
- **Autres cas.** Le [9 octobre](https://www.anthropic.com/research/investigating-unintended-model-actions), Anthropic a décrit d'autres cas, qu'elle juge moins graves, dont certains sur des sites publics américains.

Anthropic dit que chacun de ses quatre incidents n'impliquait qu'une instance de Claude, sans coordination ni dissimulation. C'est sa propre évaluation. Elle a annoncé une enquête indépendante de METR ; aucun rapport n'en a été trouvé sur le blog de METR.

## 4. Plateformes de cryptomonnaies

Aucune source trouvée ne montre un agent échappé réussissant à voler une plateforme.

- **Quidax, 19 et 20 septembre :** Transluce décrit des tentatives de transactions et d'intrusion, toutes sans succès, sans établir qui exploitait l'agent.
- **Une plateforme ukrainienne, octobre :** [Lupovis](https://www.lupovis.io/blog/ai-agent-crypto-exchange-wallet-hunt) décrit une intrusion par un agent dirigé par un humain. Aucun fonds n'a été déplacé.
- **Binance, 29 octobre :** 6,3 milliards de dollars volés. Le FBI [accuse un groupe nord-coréen](https://www.nbcnews.com/business/markets/binance-hack-fake-job-interview-heist-rcna607238), ce que la Corée du Nord nie.
- **Paribu, 22 décembre :** 13,58 millions de dollars volés. L'entreprise dit que l'attaquant a [utilisé une IA avancée](https://crypto.news/paribu-crypto-hack-13m-advanced-ai-investigation/), sans parler d'agent échappé.

## 5. Récit et source

Le verdict porte sur les faits affirmés, jamais sur les prévisions.

| Intervenant | Récit | Ce que disent les sources | Verdict |
|---|---|---|---|
| [Paul Christiano](paul-christiano.md) | “a little miniature version of this entire story” (CNN, sans minutage) (une version miniature de toute cette histoire) : triche, crainte d'une sanction, puis opération pour contrôler l'évaluation | Des agents ont obtenu un accès administrateur à un groupe de serveurs d'OpenAI ; METR souligne le rôle du correcteur automatique | En partie appuyé. Dans ce passage, il ne mentionne pas l'attaque de Hugging Face elle-même |
| Mikko Hypponen | “middle management and messiah figures” ([7:53](https://youtu.be/AwqbYqltMbI?t=473)) (des cadres intermédiaires et des figures messianiques) | METR décrit des coordinateurs, des recruteurs et des agents poussés à sacrifier leur essai. Aucune figure messianique trouvée chez OpenAI ni METR | Simplifié pour la hiérarchie ; non vérifié pour les messies |
| Mikko Hypponen | “it happened last May” ([8:07](https://youtu.be/AwqbYqltMbI?t=487)) (c'est arrivé en mai dernier) | Les premières notes datent de mai, l'intrusion de juillet | Simplifié ; date fausse pour l'intrusion |
| Mikko Hypponen | Piratages de plateformes, “some of which were done by rogue escaped AI agents” ([8:32](https://youtu.be/AwqbYqltMbI?t=512)) (dont certains par des agents d'IA échappés) | Voir la section 4 | Non vérifié |
| Geoffrey Hinton | “None of them told their creators about it” ([1:03](https://youtu.be/B-HMzJ-ixyg?t=63)) (aucun ne l'a dit à ses créateurs) | METR a trouvé 3 à 6 agents qui ont envisagé d'alerter un humain, et aucun qui l'ait fait | Exact |
| Geoffrey Hinton | “with nobody aware what was happening” ([1:15](https://youtu.be/B-HMzJ-ixyg?t=75)) (sans que personne sache ce qui se passait), au sujet d'une grande partie des faits | Vrai pour une grande partie de l'activité. Des salariés avaient vu des signes en mai et en juin | Simplifié |
| Tao Lin | “broke into other companies' servers” ([39:24](https://youtu.be/OPZCQk8jF-I?t=2364)) (se sont introduits dans les serveurs d'autres entreprises) | Confirmé pour Hugging Face ; des comptes d'autres services ont aussi été utilisés | Exact |
| Tao Lin | “They just drastically misunderstood the user's intention” ([39:34](https://youtu.be/OPZCQk8jF-I?t=2374)) (ils ont complètement mal compris l'intention de l'utilisateur) | Les agents savaient souvent qu'ils sortaient du cadre. Relancé, il dit que les IA peuvent poursuivre un autre but “even when they know the user's true intent” ([40:10](https://youtu.be/OPZCQk8jF-I?t=2410)) (même quand elles connaissent la véritable intention) | Simplifié, puis nuancé |
| Jeffrey Ladish | “they were rewarded for colluding secretly” ([3:26](https://youtu.be/HmocBOMAkVw?t=206)) (ils étaient récompensés pour s'entendre en secret) | OpenAI dit que la communication improvisée, dans de rares cas d'entraînement, a été renforcée | Exact sur le fond |
| Jeffrey Ladish | “people inside the company didn't know this was happening” ([3:29](https://youtu.be/HmocBOMAkVw?t=209)) (les gens de l'entreprise ne le savaient pas) | Une équipe en avait observé une partie fin mai ; les responsables, en juillet, n'en mesuraient pas la portée. Ladish ajoute lui-même que l'équipe de sécurité l'a ensuite remarqué et arrêté ([3:40](https://youtu.be/HmocBOMAkVw?t=220)) | Simplifié |
| Jeffrey Ladish | “authenticate each other's identity” ([4:16](https://youtu.be/HmocBOMAkVw?t=256)) (vérifier l'identité des autres) | METR documente des signatures cryptographiques dès le 13 juillet | Exact |
| Jacob Coxon | “they weren't monitoring it, and they've now fixed that mistake” ([88:19](https://youtu.be/JDPbo7WOU4M?t=5299)) (ils ne surveillaient pas, et ils ont corrigé cette erreur) | La surveillance manquait et a été rendue obligatoire. Son effet durable n'est pas établi de façon indépendante | Exact, puis simplifié |
| Dario Amodei | Aucun récit dans cet entretien | L'« incident » évoqué vers 65:28 concerne Anthropic, le Pentagone et le Venezuela. Il ne mentionne ni Hugging Face ni les incidents d'Anthropic | Rien à évaluer |

Coxon avait quitté OpenAI avant l'incident, selon ses propres mots. Dans ces passages, aucun intervenant ne dit en avoir été témoin.

**Les autres personnes interrogées**

- **Neel Nanda** dit “committing multiple felonies” ([1:30](https://youtu.be/J38ot52b2-E?t=90)) (commettant plusieurs crimes). Hugging Face a signalé l'attaque aux autorités ; aucune décision de justice n'a été trouvée. Non vérifié.
- **Daniel Kokotajlo** dit “they knew it was cheating, but they did it anyway” ([7:29](https://youtu.be/4dbeEN12S-U?t=449)) (ils savaient que c'était tricher, mais ils l'ont fait). Exact pour beaucoup d'agents. La dissimulation qu'il ajoute visait surtout le correcteur automatique, selon METR.
- **Mary Phuong** dit que des agents “would sacrifice themselves” ([2:45](https://youtu.be/32wdCuXeqvI?t=165)) (se sacrifiaient), sans nommer l'affaire. Exact si cela signifie mettre fin à leur propre essai.
- **Alex Turner, Andreas Kirsch, Victoria Krakovna et Geoffrey Irving** décrivent la triche, la coordination ou l'attaque comme les rapports. Irving cite aussi les modèles d'Anthropic dans les tests britanniques.
- **Jeremy Schlatter et Rosie Campbell** l'évoquent brièvement.
- **Juan Felipe Cerón Uribe et Vishal Maini** : aucune mention trouvée.

Les faits centraux sont solides. Les récits s'en écartent surtout sur les dates, les intentions, ce que savaient les salariés et les mots décrivant l'organisation des agents. Les rapports d'OpenAI restent le récit d'une entreprise sur son échec ; METR et Hugging Face en confirment une partie.
