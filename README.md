<h1 align="center">Awesome Digital Minds and Cognition</h1>
<p align="center"><b>A curated list of 554 works on digital minds, emergent cognition, and the safety and governance of advanced AI</b></p>
<p align="center">Companion list to the survey <b>Digital Minds, Emergent Cognition, and the Safety and Governance of Advanced AI: A Survey</b> by 
<b>Azmine Toushik Wasi</b></p>

<p align="center">
  <a href="https://azminewasi.github.io/research/Digital-Minds-Cognition/index.html">
    <img src="https://img.shields.io/badge/Read%20in-Project%20Page-maroon.svg" />
  </a>
  <a href="https://azminewasi.github.io/research/Digital-Minds-Cognition/explorer.html">
    <img src="https://img.shields.io/badge/Explore%20in-Project%20Website-maroon.svg" />
  </a>
  <a href="https://doi.org/10.20944/preprints202612.3360.v1">
    <img src="https://img.shields.io/badge/DOI-10.20944%2Fpreprints202612.3360.v1-blue.svg" />
  </a>
  <a href="https://doi.org/10.20944/preprints202612.3360.v1">
    <img src="https://img.shields.io/badge/PDF-Download-red.svg" />
  </a>
  <img src="https://img.shields.io/badge/Papers-554-0072B2.svg" />
  <a href="https://opensource.org/licenses/MIT">
    <img src="https://img.shields.io/badge/License-MIT-yellow.svg" />
  </a>
  <a href="#contributing-to-this-paper-list">
    <img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg" />
  </a>
</p>


<p align="center"><img src="assets/f03_taxonomy.png" width="92%" alt="Taxonomy of six axes and 24 sub-areas"></p>

## Contributing to this paper list

The list covers work from 2017 to 28 December 2026 and will keep growing. If a work is missing, a link is broken, or a sub-area needs a new home, please open an issue or a pull request, or write to a.wasi@surrey.ac.uk. See [CONTRIBUTING.md](CONTRIBUTING.md) for the entry format. The full list is also in [`data/papers.csv`](data/papers.csv).

## Survey Introduction

Three research communities study overlapping questions without a shared map. One asks whether mind-like capacities arise in machine learning systems and whether any system could matter morally. A second builds technical methods for safety. A third writes the laws and institutional practices. This list follows the survey in organizing the work around five questions:

- What do the main theories and arguments say about machine consciousness, moral status and rights?
- Which mind-like capacities appear in language models, and how reliable are the measurements?
- What evidence can bear on questions about digital minds, and how strong is it?
- How are advanced systems aligned, overseen, evaluated and controlled?
- Which laws, institutions and developer policies apply, and where do safety measures and welfare questions meet?

The survey takes no position on whether any current AI system is conscious. It organizes 554 works and 22 primary documents (laws, treaties, standards and company policies) into six axes and 24 sub-areas.

<p align="center"><img src="assets/f01_motivation.png" width="85%" alt="Works per year by axis and axis shares in three periods"></p>

## Table of Contents

- [Related Surveys](#related-surveys)
- [Papers](#papers)
  - [Axis A: Foundations](#axis-a-foundations)
    - [A1 Theories of consciousness](#a1-theories-of-consciousness)
    - [A2 Machine consciousness debates](#a2-machine-consciousness-debates)
    - [A3 Moral status and AI welfare](#a3-moral-status-and-ai-welfare)
    - [A4 Rights and legal personhood](#a4-rights-and-legal-personhood)
  - [Axis B: Emergence](#axis-b-emergence)
    - [B1 Scaling and emergent abilities](#b1-scaling-and-emergent-abilities)
    - [B2 Theory of mind and mind perception](#b2-theory-of-mind-and-mind-perception)
    - [B3 Introspection and self-knowledge](#b3-introspection-and-self-knowledge)
    - [B4 Personas, character and emotion](#b4-personas-character-and-emotion)
    - [B5 Agency, goals and world models](#b5-agency-goals-and-world-models)
  - [Axis C: Assessment](#axis-c-assessment)
    - [C1 Indicators and tests](#c1-indicators-and-tests)
    - [C2 Self-report and behavioral evidence](#c2-self-report-and-behavioral-evidence)
    - [C3 Public attribution and credences](#c3-public-attribution-and-credences)
  - [Axis D: Technical safety](#axis-d-technical-safety)
    - [D1 Alignment training and oversight](#d1-alignment-training-and-oversight)
    - [D2 Misalignment, deception and scheming](#d2-misalignment-deception-and-scheming)
    - [D3 Control, monitoring and agents](#d3-control-monitoring-and-agents)
    - [D4 Interpretability for safety](#d4-interpretability-for-safety)
    - [D5 Evaluations and red teaming](#d5-evaluations-and-red-teaming)
    - [D6 Catastrophic and existential risk](#d6-catastrophic-and-existential-risk)
  - [Axis E: Governance and ethics](#axis-e-governance-and-ethics)
    - [E1 Regulation and law](#e1-regulation-and-law)
    - [E2 International governance](#e2-international-governance)
    - [E3 Audits, compute and frameworks](#e3-audits-compute-and-frameworks)
    - [E4 Ethics and societal risk](#e4-ethics-and-societal-risk)
  - [Axis F: Cross-cutting](#axis-f-cross-cutting)
    - [F1 Safety and welfare tensions](#f1-safety-and-welfare-tensions)
    - [F2 Forecasts and timelines](#f2-forecasts-and-timelines)
- [Analysis](#analysis)
- [Citation](#citation)
- [License](#license)

## Related Surveys

1. **"AI and Consciousness"** *Eric Schwitzgebel*. 2025. [Paper](https://arxiv.org/abs/2510.09858)  
   Topic: AI and consciousness.
2. **"Emergent Abilities in Large Language Models: A Survey"** *Leonardo Berti, Flavio Giorgi, Gjergji Kasneci*. 2025. [Paper](https://arxiv.org/abs/2503.05788)  
   Topic: emergent abilities.
3. **"Anthropomorphism in the age of Large Language Models: An overview of potential risks and mitigations"** *Ismael T. Freire, Marceau Nahon, Maud van Lier, Katie Evans, Hélie Bazin, Michele Farisco et al.*. 2026. [Paper](https://arxiv.org/abs/2609.38486)  
   Topic: anthropomorphism risks.
4. **"The Impact of Anthropomorphizing Large Language Models-based Chatbots: A Scoping Review"** *Ylenia D’elia (University of Southern California), Nicole Caballa (University of Southern California), Caitlin Nguyen (University of Southern California), Xuege Tong (University of Southern California), Akila Kadambi (University of Southern California), +1 more*. 2026. [Paper](https://www.researchsquare.com/article/rs-9224936/latest.pdf)  
   Topic: anthropomorphizing chatbots.
5. **"Large Language Model Alignment: A Survey"** *Tianhao Shen (Tianjin University), Renren Jin (Tianjin University), Yufei Huang (Tianjin University), Chuang Liu (Tianjin University), Weilong Dong (Tianjin University), +4 more*. 2023. [Paper](https://arxiv.org/pdf/2309.15025)  
   Topic: language model alignment.
6. **"Large Language Model Safety: A Holistic Survey"** *Dan Shi, Tianhao Shen, Yufei Huang, Zhigen Li, Yongqi Leng, Renren Jin et al.*. 2024. [Paper](https://arxiv.org/abs/2412.17686)  
   Topic: language model safety.
7. **"The Road to Artificial SuperIntelligence: A Comprehensive Survey of Superalignment"** *HyunJin Kim, DongHyun Ryu, Xiaoyuan Yi, Jing Yao, Jianxun Lian, Muhua Huang et al.*. 2024. [Paper](https://arxiv.org/abs/2412.16468)  
   Topic: superalignment.
8. **"AI Safety in Generative AI Large Language Models: A Survey"** *Jaymari Chua (UNSW Sydney), Li, Yun (Data61), Yang, Shiyi (UNSW Sydney), Chen Wang (Data61), Lina Yao (UNSW Sydney)*. 2024. [Paper](https://arxiv.org/pdf/2407.18369)  
   Topic: generative AI safety.
9. **"AI deception: A survey of examples, risks, and potential solutions"** *Peter Seho Park, Simon Goldstein, Aidan O’Gara, Michael Chen, Dan Hendrycks*. 2024. [Paper](https://openalex.org/W4396796749)  
   Topic: AI deception.
10. **"Mechanistic Interpretability for AI Safety -- A Review"** *Leonard F. Bereska (University of Amsterdam), Efstratios Gavves (University of Amsterdam)*. 2024. [Paper](https://openreview.net/pdf?id=ePUVetPKu6)  
   Topic: mechanistic interpretability.
11. **"AI Alignment: A Contemporary Survey"** *Jiaming Ji (Peking University), Tianyi Qiu (Peking University), Boyuan Chen (Peking University), Jiayi Zhou (Peking University), Borong Zhang (Peking University), +24 more*. 2025. [Paper](https://arxiv.org/pdf/2310.19852)  
   Topic: AI alignment.
12. **"Safety by Measurement: A Systematic Literature Review of AI Safety Evaluation Methods"** *Markov Grey, Charbel-Raphaël Segerie*. 2025. [Paper](https://arxiv.org/abs/2505.05541)  
   Topic: safety evaluation methods.
13. **"Understanding AI from the Inside: The State of Mechanistic Interpretability for AI Safety"** *Fazl Barez, Tung-Yu Wu, Hunar Batra, Gabriele Dominici, Florent Draye, Yanai Elazar et al.*. 2026. [Paper](https://arxiv.org/abs/2611.08438)  
   Topic: mechanistic interpretability.
14. **"Locate, Steer, and Improve: A Practical Survey of Actionable Mechanistic Interpretability in Large Language Models"** *Hengyuan Zhang, Zhihao Zhang, Mingyang Wang, Zunhai Su, Yiwei Wang, Qianli Wang et al.*. 2026. [Paper](https://arxiv.org/abs/2601.14004)  
   Topic: actionable interpretability.
15. **"On Controllability in Agentic AI: A Survey"** *My H. Nguyen (University College Cork), Duc-Hai Nguyen (University College Cork), Barry O’Sullivan (University College Cork), Hoang D. Nguyen (University College Cork)*. 2026. [Paper](https://link.springer.com/content/pdf/10.1007/s11023-026-09783-y.pdf)  
   Topic: controllability of agents.
16. **"Towards trustworthy agentic AI: a comprehensive survey of safety, robustness, privacy, and system security"** *Jinhu Qi (Chinese University of Hong Kong), Muzhi Li (Chinese University of Hong Kong), Jiahong Liu (Chinese University of Hong Kong), Yuqin Shu (Chinese University of Hong Kong), Dianzhi Yu (Chinese University of Hong Kong), +7 more*. 2026. [Paper](https://www.academia.edu/3071-0286/2/2/10.20935/AcadAI8260/pdf)  
   Topic: trustworthy agentic AI.
17. **"An Overview of Catastrophic AI Risks"** *Dan Hendrycks, Mantas Mazeika, Thomas Woodside*. 2023. [Paper](https://openalex.org/W4381713708)  
   Topic: catastrophic risks.
18. **"Taxonomy of Risks posed by Language Models"** *Laura Weidinger, Jonathan Uesato, Maribeth Rauh, Conor Griffin, Po-Sen Huang, +18 more*. 2022. [Paper](https://openalex.org/W4283170666)  
   Topic: risks of language models.
19. **"A Taxonomy of Systemic Risks from General-Purpose AI"** *Risto Uuk, Carlos Ignacio Gutierrez, Daniel Guppy, Lode Lauwaert, Atoosa Kasirzadeh, Lucia Velasco et al.*. 2024. [Paper](https://arxiv.org/abs/2412.07780)  
   Topic: systemic risks.
20. **"Comparing Apples to Oranges: A Taxonomy for Navigating the Global Landscape of AI Regulation"** *Sacha Alanoca (Stanford University), Shira Gur-Arieh (Harvard University), Tom Zick (Harvard University), Kevin Klyman (Stanford University)*. 2025. [Paper](https://dl.acm.org/doi/pdf/10.1145/3715275.3732059)  
   Topic: regulation taxonomy.

## Papers

Each entry gives the title, authors, venue and year, and a link. Entries are ordered by year, then title, within each sub-area. Counts match Table 4 of the survey.

### Axis A: Foundations

#### A1 Theories of consciousness

Scientific and philosophical theories of consciousness, and their application to machines. 9 works, 2 dated 2026.

1. **"What Is It Like to Be a Bat?"** *Thomas Nagel*. The Philosophical Review, 1974. [Paper](https://openalex.org/W2072267104) [DOI](https://doi.org/10.2307/2183914)
2. **"Facing Up to the Problem of Consciousness"** *David John Chalmers*. The MIT Press eBooks, 1996. [Paper](https://openalex.org/W3210699874) [DOI](https://doi.org/10.7551/mitpress/6860.003.0003)
3. **"The attention schema theory: a mechanistic account of subjective awareness"** *Michael S. A. Graziano, Taylor W. Webb*. Frontiers in Psychology, 2015. [Paper](https://openalex.org/W2091902028) [DOI](https://doi.org/10.3389/fpsyg.2015.00500)
4. **"Integrated information theory: from consciousness to its physical substrate"** *Giulio Tononi, Mélanie Boly, Marcello Massimini, Christof Koch*. Nature reviews. Neuroscience, 2016. [Paper](https://openalex.org/W2394834952) [DOI](https://doi.org/10.1038/nrn.2016.44)
5. **"Integrated world modeling theory expanded: Implications for the future of consciousness"** *Adam Safron (Johns Hopkins University)*. Frontiers in Computational Neuroscience, 2022. [Paper](https://www.frontiersin.org/articles/10.3389/fncom.2022.642397/pdf) [DOI](https://doi.org/10.3389/fncom.2022.642397)
6. **"Conscious artificial intelligence and biological naturalism"** *Anil Kumar Seth*. Behavioral and Brain Sciences, 2025. [Paper](https://openalex.org/W4409624349) [DOI](https://doi.org/10.1017/s0140525x25000032)
7. **"Why large language models cannot possess consciousness: an integrated information theory perspective"** *Dong Ah Shin (Yonsei University), Pyung Goo Cho (Ajou University Hospital), Gyu Yeul Ji, Sang Hyuk Park, Soo Heon Kim (Yonsei University), +2 more*. Journal of Yeungnam Medical Science, 2025. [Paper](https://www.e-jyms.org/upload/pdf/jyms-2025-42-79.pdf) [DOI](https://doi.org/10.12701/jyms.2025.42.79)
8. **"Can a Language Model Lose Its Global Workspace Without Changing Its Behavior?"** *Xin Zhang, Na Wang, Victor S. Sheng*. Preprint, 2026. [Paper](https://arxiv.org/abs/2612.15303)
9. **"Consciousness, AI, and the Limits of Scientific Explanation"** *Bradley C. Love*. Preprint, 2026. [Paper](https://arxiv.org/abs/2606.00226)

#### A2 Machine consciousness debates

Arguments for and against consciousness in current and future AI systems. 28 works, 7 dated 2026.

1. **"I.—COMPUTING MACHINERY AND INTELLIGENCE"** *Alan Mathison Turing*. Mind, 1950. [Paper](https://openalex.org/W2001771035) [DOI](https://doi.org/10.1093/mind/lix.236.433)
2. **"Minds, brains, and programs"** *John Rogers Searle*. Behavioral and Brain Sciences, 1980. [Paper](https://openalex.org/W2251410821) [DOI](https://doi.org/10.1017/s0140525x00005756)
3. **"Experimental and Theoretical Approaches to Conscious Processing"** *Stanislas Dehaene, Jean‐Pierre Changeux*. Neuron, 2011. [Paper](https://openalex.org/W2015303758) [DOI](https://doi.org/10.1016/j.neuron.2011.03.018)
4. **"Machine Consciousness"** *Igor Aleksander*. Wiley eBooks, 2017. [Paper](https://openalex.org/W4241115219) [DOI](https://doi.org/10.1002/9781119132363.ch7)
5. **"What is consciousness, and could machines have it?"** *Stanislas Dehaene, Hakwan C. Lau, Sid Kouider*. Science, 2017. [Paper](https://openalex.org/W2765831433) [DOI](https://doi.org/10.1126/science.aan8871)
6. **"Artificial Intelligence: Does Consciousness Matter?"** *Elisabeth Hildt (Illinois Institute of Technology)*. Frontiers in Psychology, 2019. [Paper](https://www.frontiersin.org/articles/10.3389/fpsyg.2019.01535/pdf) [DOI](https://doi.org/10.3389/fpsyg.2019.01535)
7. **"Designing AI with Rights, Consciousness, Self-Respect, and Freedom"** *Eric Schwitzgebel, Mara Garza*. Oxford University Press eBooks, 2020. [Paper](https://philpapers.org/archive/SCHDAW-10.pdf) [DOI](https://doi.org/10.1093/oso/9780190905033.003.0017)
8. **"Artificial Suffering: An Argument for a Global Moratorium on Synthetic Phenomenology"** *Thomas K. Metzinger*. Journal of Artificial Intelligence and Consciousness, 2021. [Paper](https://openalex.org/W3132199556) [DOI](https://doi.org/10.1142/s270507852150003x)
9. **"Deanthropomorphising NLP: Can a Language Model Be Conscious?"** *Matthew Shardlow, Piotr Przybyła*. PLoS ONE, 2022. [Paper](https://arxiv.org/abs/2211.11483)
10. **"Could a Large Language Model be Conscious?"** *David John Chalmers*. arXiv, 2023. [Paper](https://openalex.org/W4324298584) [DOI](https://doi.org/10.48550/arxiv.2303.07103)
11. **"Unlearning Descartes: Sentient AI is a Political Problem"** *Gordon Hull (University of North Carolina at Charlotte)*. Journal of Social Computing, 2023. [Paper](https://ieeexplore.ieee.org/ielx7/8964404/10375931/10375936.pdf) [DOI](https://doi.org/10.23919/jsc.2023.0020)
12. **"Dissociating Artificial Intelligence from Artificial Consciousness"** *Graham Findlay, William Marshall, Larissa Albantakis, Isaac David, William GP Mayner, Christof Koch et al.*. Preprint, 2024. [Paper](https://arxiv.org/abs/2412.04571)
13. **"Is artificial consciousness achievable? Lessons from the human brain"** *Michele Farisco, Kathinka Evers, Jean-Pierre Changeux*. Preprint, 2024. [Paper](https://arxiv.org/abs/2405.04540)
14. **"World‐making for a future with sentient AI"** *Janet V. T. Pauketat, Ali Ladak (University of Edinburgh), Jacy Reese Anthis (University of Chicago)*. British Journal of Social Psychology, 2024. [Paper](https://openalex.org/W4405942821) [DOI](https://doi.org/10.1111/bjso.12844)
15. **"A Formal Taxonomy of Consciousness"** *Marlon Bulaqueña (Yale University)*. PhilPapers (PhilPapers Foundation), 2025. [Paper](https://doi.org/10.5281/zenodo.23673071)
16. **"A Human-centric Framework for Debating the Ethics of AI Consciousness Under Uncertainty"** *Zhou Ziheng, Haiqiang Dai, Bin Ling, Ying Nian Wu, Demetri Terzopoulos*. Preprint, 2025. [Paper](https://arxiv.org/abs/2512.02544)
17. **"AI and Consciousness"** *Eric Schwitzgebel*. Preprint, 2025. [Paper](https://arxiv.org/abs/2510.09858)
18. **"Illusions of AI consciousness"** *Yoshua Bengio, Eric Elmoznino*. Science, 2025. [Paper](https://openalex.org/W4414086046) [DOI](https://doi.org/10.1126/science.adn4935)
19. **"Introduction to Artificial Consciousness: History, Current Trends and Ethical Challenges"** *Aïda Elamrani*. Preprint, 2025. [Paper](https://arxiv.org/abs/2503.05823)
20. **"On biological and artificial consciousness: A case for biological computationalism"** *Borjan Milinkovic (Centre National de la Recherche Scientifique), Jaan Aru (University of Tartu)*. Neuroscience & Biobehavioral Reviews, 2025. [Paper](https://www.sciencedirect.com/science/article/pii/S0149763425005251/pdf) [DOI](https://doi.org/10.1016/j.neubiorev.2025.106524)
21. **"Principles for Responsible AI Consciousness Research"** *Patrick Butlin, Theodoros Lappas*. Preprint, 2025. [Paper](https://arxiv.org/abs/2501.07290)
22. **"A Case for AI Consciousness: Language Agents and Global Workspace Theory"** *Simon Goldstein (University of Hong Kong), Cameron Domenico Kirk‐Giannini (Rutgers, The State University of New Jersey)*. Journal of Consciousness Studies, 2026. [Paper](https://doi.org/10.53765/20512201.33.7.061)
23. **"AI Ethics and Policy Column: AI Consciousness and the Ethics of Uncertainty"** *Larry Medsker (University of Vermont), Sumit Virmani*. AI Matters, 2026. [Paper](https://dl.acm.org/doi/pdf/10.1145/3861160.3861166?download=true) [DOI](https://doi.org/10.1145/3861160.3861166)
24. **"AI and Consciousness: Shifting Focus Towards Tractable Questions"** *Iulia-Maria Comsa*. Preprint, 2026. [Paper](https://arxiv.org/abs/2605.06965)
25. **"Artificial intelligence and consciousness"** *Antonio Chella (University of Palermo), Pietro Perconti (University of Messina), Alessio Plebe (University of Messina)*. Elsevier eBooks, 2026. [Paper](https://openalex.org/W141430433) [DOI](https://doi.org/10.1016/b978-0-443-29258-3.00038-0)
26. **"How to Navigate Uncertainty About AI Consciousness"** *Dr Tom McClelland*. Preprint, 2026. [Paper](https://arxiv.org/abs/2608.19215)
27. **"What Can Analogy Tell Us About Artificial Consciousness?"** *Keith J. Holyoak, Martin M. Monti*. Preprint, 2026. [Paper](https://arxiv.org/abs/2610.01002)
28. **"What biology can, and cannot, tell us about conscious AI"** *Ulysse Klatzmann, Adrien Doerig*. Preprint, 2026. [Paper](https://arxiv.org/abs/2606.02121)

#### A3 Moral status and AI welfare

Moral patienthood, welfare and obligations under uncertainty. 34 works, 15 dated 2026.

1. **"Robots should be slaves"** *Joanna Joy Bryson*. Natural language processing, 2010. [Paper](https://openalex.org/W175184045) [DOI](https://doi.org/10.1075/nlp.8.11bry)
2. **"The rise of the robots and the crisis of moral patiency"** *John Danaher (Ollscoil na Gaillimhe – University of Galway)*. AI & Society, 2017. [Paper](https://philpapers.org/archive/DANTRO-15.pdf) [DOI](https://doi.org/10.1007/s00146-017-0773-9)
3. **"Robot Rights? Let's Talk about Human Welfare Instead"** *Abeba Birhane (University College Dublin), Jelle van Dijk (University of Twente)*. Proceedings of the AAAI/ACM Conference on AI Ethics and Society, 2020. [Paper](https://dl.acm.org/doi/pdf/10.1145/3375627.3375855) [DOI](https://doi.org/10.1145/3375627.3375855)
4. **"The Moral Status and Rights of Artificial Intelligence"** *S. Matthew Liao*. Oxford University Press eBooks, 2020. [Paper](https://openalex.org/W3094279694) [DOI](https://doi.org/10.1093/oso/9780190905033.003.0018)
5. **"Is it time for robot rights? Moral status in artificial entities"** *Vincent C. Müller (University of Leeds)*. Ethics and Information Technology, 2021. [Paper](https://link.springer.com/content/pdf/10.1007/s10676-021-09596-w.pdf) [DOI](https://doi.org/10.1007/s10676-021-09596-w)
6. **"Moral Considerations of Artificial Intelligence"** *Fuhai Sun (South China Normal University), Ruixing Ye (South China Normal University)*. Science & Education, 2021. [Paper](https://openalex.org/W3202838769) [DOI](https://doi.org/10.1007/s11191-021-00282-3)
7. **"Moral consideration of nonhumans in the ethics of artificial intelligence"** *Andrea Owe, Seth D. Baum*. AI and Ethics, 2021. [Paper](https://openalex.org/W3166614199) [DOI](https://doi.org/10.1007/s43681-021-00065-0)
8. **"Sharing the World with Digital Minds"** *Carl Shulman, Nick Bostrom*. Oxford University Press eBooks, 2021. [Paper](https://openalex.org/W3193747385) [DOI](https://doi.org/10.1093/oso/9780192894076.003.0018)
9. **"Digital suffering: why it’s a problem and how to prevent it"** *Bradford Saad, Adam James Bradley*. Inquiry, 2022. [Paper](https://openalex.org/W4309825912) [DOI](https://doi.org/10.1080/0020174x.2022.2144442)
10. **"Why the Epistemic Objection Against Using Sentience as Criterion of Moral Status is Flawed"** *Leonard Dung (Ruhr University Bochum)*. Science and Engineering Ethics, 2022. [Paper](https://link.springer.com/content/pdf/10.1007/s11948-022-00408-y.pdf) [DOI](https://doi.org/10.1007/s11948-022-00408-y)
11. **"AI systems must not confuse users about their sentience or moral status"** *Eric Schwitzgebel*. Patterns, 2023. [Paper](https://openalex.org/W4385760649) [DOI](https://doi.org/10.1016/j.patter.2023.100818)
12. **"Moral consideration for AI systems by 2030"** *Jeff Sebo (New York University), Robert Long (New York University)*. AI and Ethics, 2023. [Paper](https://link.springer.com/content/pdf/10.1007/s43681-023-00379-1.pdf) [DOI](https://doi.org/10.1007/s43681-023-00379-1)
13. **"What would qualify an artificial intelligence for moral standing?"** *Ali Ladak (University of Edinburgh)*. AI and Ethics, 2023. [Paper](https://link.springer.com/content/pdf/10.1007/s43681-023-00260-1.pdf) [DOI](https://doi.org/10.1007/s43681-023-00260-1)
14. **"Taking AI Welfare Seriously"** *Robert Long, Jeff Sebo, Patrick Butlin, Kathleen Finlinson, Kyle Fish, Jacqueline Harding et al.*. arXiv, 2024. [Paper](https://arxiv.org/abs/2411.00986)
15. **"The Edge of Sentience: Risk and Precaution in Humans, Other Animals, and AI"** *Jonathan Birch*. Book, 2024. [Paper](https://openalex.org/W4400876317) [DOI](https://doi.org/10.1093/9780191966729.001.0001)
16. **"Mental Models of Autonomy and Sentience Shape Reactions to AI"** *Janet V. T. Pauketat, Daniel B. Shank, Aikaterina Manoli, Jacy Reese Anthis*. Preprint, 2025. [Paper](https://arxiv.org/abs/2512.09085)
17. **"Saving Artificial Minds: Understanding and Preventing AI Suffering"** *Leonard Dung*. Routledge eBooks, 2025. [Paper](https://openalex.org/W4413968809) [DOI](https://doi.org/10.4324/9781003674573)
18. **"The Moral Status of Artificial Intelligence: in Search of a Sociological Perspective"** *Anastasia Aganova (National Research University Higher School of Economics), Ilya V. Katerny (Moscow State Institute of International Relations)*. Sociological Journal, 2025. [Paper](https://openalex.org/W4408941080) [DOI](https://doi.org/10.19181/socjour.2025.31.1.5)
19. **"Towards AI Welfare Science and Policies"** *Soenke Ziesche, Roman V. Yampolskiy*. Chapman & Hall/CRC eBooks, 2025. [Paper](https://openalex.org/W4407685573) [DOI](https://doi.org/10.1201/9781003565659-2)
20. **"AI Welfare: Agency, Consciousness, Sentience"** *Simon Goldstein, Cameron Domenico Kirk‐Giannini*. Book, 2026. [Paper](https://philpapers.org/archive/GOLAWA-2.pdf) [DOI](https://doi.org/10.1093/9780197840375.001.0001)
21. **"Artificial sentience under moral uncertainty: A graduated precautionary framework for AI research and development"** *Luca Lo Sapio (University of Turin), Andrea Palma (University of Turin), Guido Perboli (Politecnico di Torino)*. Open Research Europe, 2026. [Paper](https://ore.eu/article/download/1816/version/2791/5357) [DOI](https://doi.org/10.68336/vwpry384)
22. **"Beyond AI Personhood: A Participation-Oriented Architectural Perspective on Intelligence, Agency, Moral Status, and Rights"** *HARUKI ITO*. Zenodo (CERN European Organization for Nuclear Research), 2026. [Paper](https://zenodo.org/records/24954041/files/Ito_2026_Beyond_AI_Personhood.pdf) [DOI](https://doi.org/10.5281/zenodo.24954040)
23. **"Digital Minds 1.0: AI Welfare, Ethics, and Beyond"** *Soenke Ziesche*. Chapman & Hall/CRC eBooks, 2026. [Paper](https://openalex.org/W7155163347) [DOI](https://doi.org/10.1201/9781003754206)
24. **"Digital Minds: Issues in the Philosophy of Mind and Cognitive Science"** *Bradford Saad (University of Oxford), Andreas L. Mogensen (University of Oxford)*. Philosophy Compass, 2026. [Paper](https://onlinelibrary.wiley.com/doi/pdfdirect/10.1111/phc3.70141) [DOI](https://doi.org/10.1111/phc3.70141)
25. **"Emerging Questions in AI Welfare"** *Geoff Keeling (University of London), Winnie Street (University of London)*. Cambridge University Press eBooks, 2026. [Paper](https://www.cambridge.org/core/services/aop-cambridge-core/content/view/96339C532CF4ED8BDDE3F3CEF4CD29F9/9781009731980AR.pdf/emerging-questions-in-ai-welfare.pdf) [DOI](https://doi.org/10.1017/9781009732000)
26. **"Erring Toward Dignity: A Precautionary Approach to Moral Consideration in Artificial Intelligence Development"** *Christopher Clemens*. SSRN Electronic Journal, 2026. [Paper](https://doi.org/10.2139/ssrn.6741638)
27. **"Functional Selves and AI Welfare: Multiple Realization, Content Similarity, and Moral Considerability"** *Shun Yoshizawa, Ryota Kanai*. Preprint, 2026. [Paper](https://arxiv.org/abs/2611.35539)
28. **"Geoff Keeling and Winnie Street, Emerging Questions in AI Welfare"** *Xulong Zhang (Southwest University), Shihong Du (Southwest University)*. AI & Society, 2026. [Paper](https://openalex.org/W7253964471) [DOI](https://doi.org/10.1007/s00146-026-03497-6)
29. **"Hazards for digital minds"** *Soenke Ziesche*. Chapman & Hall/CRC eBooks, 2026. [Paper](https://openalex.org/W7155200807) [DOI](https://doi.org/10.1201/9781003754206-6)
30. **"How Seriously Should We Take AI Welfare? Constraints From the Epistemology of Consciousness"** *Preston Lennon*. Philosophy and Phenomenological Research, 2026. [Paper](https://openalex.org/W7168242659) [DOI](https://doi.org/10.1111/phpr.70148)
31. **"Is consciousness required for AI welfare?"** *Walter Veit (University of Reading)*. Asian Journal of Philosophy, 2026. [Paper](https://openalex.org/W7127925189) [DOI](https://doi.org/10.1007/s44204-026-00382-3)
32. **"Position: AI Welfare Is Bullshit"** *Yunze Xiao, Gordon Dai, Shahan Ali Memon, Jen-tse Huang, Maarten Sap, +1 more*. SSRN Electronic Journal, 2026. [Paper](https://openalex.org/W7160067725) [DOI](https://doi.org/10.2139/ssrn.6574439)
33. **"Protection for digital minds"** *Soenke Ziesche*. Chapman & Hall/CRC eBooks, 2026. [Paper](https://openalex.org/W7155154104) [DOI](https://doi.org/10.1201/9781003754206-7)
34. **"When Should We Protect AI? A Precautionary Framework for Consciousness Uncertainty"** *Anna Mikeda*. Proceedings of the AAAI Symposium Series, 2026. [Paper](https://arxiv.org/abs/2606.05528)

#### A4 Rights and legal personhood

Legal status, rights and liability for AI systems. 21 works, 6 dated 2026.

1. **"A Defense of the Rights of Artificial Intelligences"** *Eric Schwitzgebel, Mara Garza*. Midwest Studies in Philosophy, 2015. [Paper](https://openalex.org/W2180168674) [DOI](https://doi.org/10.1111/misp.12032)
2. **"Legal Personhood for Artificial Intelligences"** *Lawrence B. Solum (University of Virginia)*. Routledge eBooks, 2017. [Paper](https://scholarship.law.unc.edu/context/nclr/article/3447/viewcontent/37_70NCLRev1231_1991_1992_.pdf) [DOI](https://doi.org/10.4324/9781003074991-37)
3. **"Robot Rights"** *David J. Gunkel*. The MIT Press eBooks, 2018. [Paper](https://openalex.org/W4251136349) [DOI](https://doi.org/10.7551/mitpress/11444.001.0001)
4. **"Vital, Sophia, and Co.—The Quest for the Legal Personhood of Robots"** *Ugo Pagallo (University of Turin)*. Information, 2018. [Paper](https://www.mdpi.com/2078-2489/9/9/230/pdf?version=1536566105) [DOI](https://doi.org/10.3390/info9090230)
5. **"The Legal Personhood of Artificial Intelligences"** *Visa Kurki*. Oxford University Press eBooks, 2019. [Paper](https://oxford.universitypressscholarship.com/book/35026/chapter/298856312/chapter-pdf/44098234/oso-9780198844037-chapter-7.pdf) [DOI](https://doi.org/10.1093/oso/9780198844037.003.0007)
6. **"Robot as Legal Person: Electronic Personhood in Robotics and Artificial Intelligence"** *Sérgio Marcos Carvalho de Ávila Negri (Universidade Federal de Juiz de Fora)*. Frontiers in Robotics and AI, 2021. [Paper](https://www.frontiersin.org/articles/10.3389/frobt.2021.789327/pdf) [DOI](https://doi.org/10.3389/frobt.2021.789327)
7. **"The History of AI Rights Research"** *Jamie Harris*. Preprint, 2022. [Paper](https://arxiv.org/abs/2208.04714)
8. **"The Full Rights Dilemma for A.I. Systems of Debatable Personhood"** *Eric Schwitzgebel*. Preprint, 2023. [Paper](https://arxiv.org/abs/2303.17509)
9. **"The Full Rights Dilemma for AI Systems of Debatable Moral Personhood"** *Eric Schwitzgebel (University of California, Riverside)*. ROBONOMICS: The Journal of the Automated Economy, 2023. [Paper](https://www.journal.robonomics.science/index.php/rj/article/download/32/19) [DOI](https://doi.org/10.67723/rj.v4i.32)
10. **"Debunking robot rights metaphysically, ethically, and legally"** *Abeba Birhane (University College Dublin), Jelle van Dijk (Trinity College Dublin), Frank Pasquale (Yale University)*. First Monday, 2024. [Paper](https://firstmonday.org/ojs/index.php/fm/article/download/13628/11604) [DOI](https://doi.org/10.5210/fm.v29i4.13628)
11. **"The Line: AI and the Future of Personhood"** *James Boyle (Duke University)*. The MIT Press eBooks, 2024. [Paper](https://doi.org/10.7551/mitpress/15408.001.0001)
12. **"A Pragmatic View of AI Personhood"** *Joel Z. Leibo, Alexander Sasha Vezhnevets, William A. Cunningham, Stanley M. Bileschi*. Preprint, 2025. [Paper](https://arxiv.org/abs/2510.26396)
13. **"Beyond Personhood: The Evolution of Legal Personhood and Its Implications for AI Recognition"** *Joffrey Baeyaert*. Technology and Regulation, 2025. [Paper](https://techreg.org/article/download/22555/25839) [DOI](https://doi.org/10.71265/ssvg8a97)
14. **"How Should the Law Treat Future AI Systems? Fictional Legal Personhood versus Legal Identity"** *Heather J. Alexander, Jonathan A. Simon, Frédéric Pinard*. Preprint, 2025. [Paper](https://arxiv.org/abs/2511.14964)
15. **"Towards a Theory of AI Personhood"** *Francis Rhys Ward*. Proceedings of the AAAI Conference on Artificial Intelligence, 2025. [Paper](https://arxiv.org/abs/2501.13533)
16. **"AI on trial – exploring agency, accountability, and legal personhood in a digital wonderland"** *Darius Torabi*. Edward Elgar Publishing eBooks, 2026. [Paper](https://openalex.org/W7161834276) [DOI](https://doi.org/10.4337/9781035362080.00015)
17. **"Artificial Intelligence and Legal Personhood: Ethical, Regulatory, and Accountability Challenges in Contemporary Jurisprudence"** *Ambuj Sharma*. SocioHumania: Journal of Social Humanities Studies, 2026. [Paper](https://mabadiiqtishada.org/index.php/SocioHumania/article/download/189/117) [DOI](https://doi.org/10.70063/sociohumania.v3i1.189)
18. **"Artificial Persons"** *Ned Howells-Whitaker, Seth Lazar*. Preprint, 2026. [Paper](https://arxiv.org/abs/2607.08695)
19. **"Insects, AI Systems, and the Future of Legal Personhood"** *Jeff Sebo (New York University)*. Hart Publishing eBooks, 2026. [Paper](https://lawcommons.lclark.edu/context/alr/article/1461/viewcontent/312_sebopdf.pdf) [DOI](https://doi.org/10.5040/9781509985944.ch-006)
20. **"It's Safer to Give Personhood to Bears than to Artificial Intelligence"** *John P. Nelson*. Preprint, 2026. [Paper](https://arxiv.org/abs/2606.12440)
21. **"WHY IT IS UNREASONABLE AND UNJUST TO GRANT LEGAL PERSONHOOD TO ARTIFICIAL INTELLIGENCE"** *UTKARSH RAGHUNATH (Christ University)*. Indian Journal of Legal Review, 2026. [Paper](https://ijlr.iledu.in/wp-content/uploads/2026/03/V6I286F.pdf) [DOI](https://doi.org/10.65393/rfcm8213)

### Axis B: Emergence

#### B1 Scaling and emergent abilities

Abilities that appear with scale and training, and how they are measured. 39 works, 3 dated 2026.

1. **"Attention Is All You Need"** *Ashish Vaswani, Noam Shazeer, Niki Jitendra Parmar, Jakob Uszkoreit, Llion Jones, +3 more*. neural information processing systems, 2017. [Paper](https://openalex.org/W2626778328) [DOI](https://doi.org/10.48550/arxiv.1706.03762)
2. **"Language Models are Few-Shot Learners"** *Brown, Tom B., Benjamin Mann, Nick Ryder, Melanie Subbiah, Jared Kaplan, +26 more*. neural information processing systems, 2020. [Paper](https://openalex.org/W3030163527) [DOI](https://doi.org/10.48550/arxiv.2005.14165)
3. **"Scaling Laws for Neural Language Models"** *Jared Kaplan, Sam McCandlish, Tom Henighan, Tom B. Brown, Benjamin Chess, +5 more*. arXiv, 2020. [Paper](https://openalex.org/W3001279689) [DOI](https://doi.org/10.48550/arxiv.2001.08361)
4. **"On the Opportunities and Risks of Foundation Models"** *Rishi Bommasani, Drew A. Hudson, Ehsan Adeli, Russ Biagio Altman, Simran Arora, +95 more*. arXiv, 2021. [Paper](https://openalex.org/W3195577433) [DOI](https://doi.org/10.48550/arxiv.2108.07258)
5. **"Emergent Abilities of Large Language Models"** *Wei, Jason (Google (United States)), Yi Tay (Google (United States)), Rishi Bommasani (University of North Carolina at Chapel Hill), Colin Raffel (University of North Carolina at Chapel Hill), Barret Zoph (Google (United States)), +11 more*. Transactions on machine learning research, 2022. [Paper](https://openreview.net/forum?id=yzkSU5zdwD) [DOI](https://doi.org/10.48550/arxiv.2206.07682)
6. **"Grokking: Generalization Beyond Overfitting on Small Algorithmic Datasets"** *Alethea Power, Yuri Burda, Harri Edwards, Igor Babuschkin, Vedant Misra*. arXiv, 2022. [Paper](https://openalex.org/W4226434736) [DOI](https://doi.org/10.48550/arxiv.2201.02177)
7. **"Training Compute-Optimal Large Language Models"** *Jordan Hoffmann, Sebastian Borgeaud, Arthur Mensch, Elena Buchatskaya, Trevor Cai, +17 more*. neural information processing systems, 2022. [Paper](https://openalex.org/W7133225605) [DOI](https://doi.org/10.52202/068431-2176)
8. **"A Latent Space Theory for Emergent Abilities in Large Language Models"** *Hui Jiang (York University)*. arXiv, 2023. [Paper](https://arxiv.org/pdf/2304.09960)
9. **"A Theory for Emergence of Complex Skills in Language Models"** *Sanjeev Arora (Princeton University), Anirudh Goyal (Google DeepMind (United Kingdom))*. arXiv, 2023. [Paper](https://arxiv.org/pdf/2307.15936)
10. **"Are Emergent Abilities in Large Language Models just In-Context Learning?"** *Sheng Lu, Irina Bigoulaeva, Rachneet Sachdeva, Harish Tayyar Madabushi, Iryna Gurevych*. Proceedings of the conference - Association for Computational Linguistics. Meeting, 2023. [Paper](https://arxiv.org/abs/2309.01809)
11. **"Are Emergent Abilities of Large Language Models a Mirage?"** *Rylan Schaeffer (Stanford University), Brando Miranda (Stanford University), Sanmi Koyejo (Stanford University)*. neural information processing systems, 2023. [Paper](https://proceedings.neurips.cc/paper_files/paper/2023/file/adc98a266f45005c403b8311ca7e8bd7-Paper-Conference.pdf) [DOI](https://doi.org/10.52202/075280-2425)
12. **"Beyond the Imitation Game: Quantifying and extrapolating the capabilities of language models"** *Srivastava A., Rastogi A., Rao A., Md Shoeb A. A., Abid A., +95 more*. Transactions on machine learning research, 2023. [Paper](https://openalex.org/W7113318674) [DOI](https://doi.org/10.48550/arxiv.2206.04615)
13. **"Do Emergent Abilities Exist in Quantized Large Language Models: An Empirical Study"** *Peiyu Liu, Zikang Liu, Ze-Feng Gao, Dawei Gao, Wayne Xin Zhao, Yaliang Li et al.*. Language Resources and Evaluation Conference (LREC), 2023. [Paper](https://arxiv.org/abs/2307.08072)
14. **"Emergent analogical reasoning in large language models"** *Taylor W. Webb (University of California, Los Angeles), Keith James Holyoak (University of California, Los Angeles), Hongjing Lu (University of California, Los Angeles)*. Nature Human Behaviour, 2023. [Paper](https://arxiv.org/pdf/2212.09196)
15. **"Open-Sourcing Highly Capable Foundation Models: An evaluation of risks, benefits, and alternative methods for pursuing open-source objectives"** *Elizabeth Seger, Noemi Dreksler, Richard Moulange, Emily Dardaman, Jonas Schuett, +17 more*. SSRN Electronic Journal, 2023. [Paper](https://openalex.org/W4387508266) [DOI](https://doi.org/10.2139/ssrn.4596436)
16. **"Predicting Emergent Abilities with Infinite Resolution Evaluation"** *Shengding Hu, Xin Liu, Xu Han, Xinrong Zhang, Chaoqun He, Weilin Zhao et al.*. International Conference on Learning Representations, 2023. [Paper](https://arxiv.org/abs/2310.03262)
17. **"Response: Emergent analogical reasoning in large language models"** *Damian Hodel, Jevin West*. arXiv, 2023. [Paper](https://arxiv.org/abs/2308.16118)
18. **"Sparks of Artificial General Intelligence: Early experiments with GPT-4"** *Sébastien Bubeck, Varun Chandrasekaran, Ronen Eldan, Johannes E. Gehrke, Eric J. Horvitz, +9 more*. arXiv, 2023. [Paper](https://openalex.org/W4360836968) [DOI](https://doi.org/10.48550/arxiv.2303.12712)
19. **"Eight Things to Know about Large Language Models"** *Samuel R. Bowman*. Critical AI, 2024. [Paper](https://openalex.org/W4410559688) [DOI](https://doi.org/10.1215/2834703x-11556011)
20. **"On the Societal Impact of Open Foundation Models"** *Sayash Kapoor, Rishi Bommasani, Kevin Klyman, Shayne Longpre, Ashwin Ramaswami, +20 more*. International Conference on Machine Learning, 2024. [Paper](https://openalex.org/W7135318688) [DOI](https://doi.org/10.48550/arxiv.2403.07918)
21. **"Phase Transitions in the Output Distribution of Large Language Models"** *Julian Arnold, Flemming Holtorf, Frank Schäfer, Niels Lörch*. arXiv, 2024. [Paper](https://arxiv.org/abs/2405.17088)
22. **"Predictable Emergent Abilities of LLMs: Proxy Tasks Are All You Need"** *Bo-Wen Zhang, Yan Yan, Boxiang Yang, Yifei Xue, Guang Liu*. arXiv, 2024. [Paper](https://arxiv.org/abs/2412.07111)
23. **"Predicting Emergent Capabilities by Finetuning"** *Charlie Snell, Eric Wallace, Dan Klein, Sergey Levine*. Preprint, 2024. [Paper](https://arxiv.org/abs/2411.16035)
24. **"Scaling Laws for Predicting Downstream Performance in LLMs"** *Yangyi Chen, Binxuan Huang, Yifan Gao, Zhengyang Wang, Jingfeng Yang, Heng Ji*. Transactions on machine learning research, 2024. [Paper](https://arxiv.org/abs/2410.08527)
25. **"U-shaped and Inverted-U Scaling behind Emergent Abilities of Large Language Models"** *Tung-Yu Wu, Pei-Yu Lo*. International Conference on Learning Representations, 2024. [Paper](https://arxiv.org/abs/2410.01692)
26. **"Understanding Emergent Abilities of Language Models from the Loss Perspective"** *Zhengxiao Du, Aohan Zeng, Yuxiao Dong, Jie Tang*. Preprint, 2024. [Paper](https://arxiv.org/abs/2403.15796)
27. **"Unified View of Grokking, Double Descent and Emergent Abilities: A Perspective from Circuits Competition"** *Yufei Huang, Shengding Hu, Xu Han, Zhiyuan Liu, Maosong Sun*. arXiv, 2024. [Paper](https://arxiv.org/abs/2402.15175)
28. **"A non-ergodic framework for understanding emergent capabilities in Large Language Models"** *Javier Marín*. Qeios, 2025. [Paper](https://arxiv.org/abs/2501.01638)
29. **"Breaking Myths in LLM scaling and emergent abilities with a comprehensive statistical analysis"** *Kun Sun (Tongji University), Rong Wang (University of Tübingen)*. Neurocomputing, 2025. [Paper](https://doi.org/10.1016/j.neucom.2025.132542)
30. **"Emergent Abilities in Large Language Models: A Survey"** *Leonardo Berti, Flavio Giorgi, Gjergji Kasneci*. arXiv, 2025. [Paper](https://arxiv.org/abs/2503.05788)
31. **"Evidence from counterfactual tasks supports emergent analogical reasoning in large language models"** *Taylor W. Webb (Microsoft Research New York City (United States)), Keith James Holyoak (University of California, Los Angeles), Hongjing Lu (University of California, Los Angeles)*. PNAS Nexus, 2025. [Paper](https://academic.oup.com/pnasnexus/article-pdf/4/5/pgaf135/63333881/pgaf135.pdf) [DOI](https://doi.org/10.1093/pnasnexus/pgaf135)
32. **"Evidence of Phase Transitions in Small Transformer-Based Language Models"** *Noah Hong, Tao Hong*. Preprint, 2025. [Paper](https://arxiv.org/abs/2511.12768)
33. **"Large Language Models and Emergence: A Complex Systems Perspective"** *David C. Krakauer, John W. Krakauer, Melanie Mitchell*. Philosophical Transactions of the Royal Society A: Mathematical, Physical and Engineering Sciences, 2025. [Paper](https://arxiv.org/abs/2506.11135)
34. **"Measuring AI Ability to Complete Long Software Tasks"** *Thomas Kwa, Ben West, Joël Becker, Amy Deng, Katharyn Garcia, +20 more*. neural information processing systems, 2025. [Paper](https://openalex.org/W7197039518) [DOI](https://doi.org/10.52202/085713-3086)
35. **"The Pragmatic Mind of Machines: Tracing the Emergence of Pragmatic Competence in Large Language Models"** *Kefan Yu, Qingcheng Zeng, Weihao Xuan, Wanxin Li, Jingyi Wu, Rob Voigt*. Conference of the European Chapter of the Association for Computational Linguistics, 2025. [Paper](https://arxiv.org/abs/2505.18497)
36. **"Why are LLMs' abilities emergent?"** *Vladimír Havlík*. Preprint, 2025. [Paper](https://arxiv.org/abs/2508.04401)
37. **"Capability Emergence Can Be Forecast: Per-Seed, In Advance, With Calibrated Intervals, Certified False Alarms, and a Blind Pre-Registered Gate"** *Gunner Levi Howe*. Preprint, 2026. [Paper](https://arxiv.org/abs/2609.19000)
38. **"Emergent Capabilities Arise Randomly from Learning Sparse Attention Patterns"** *Vatsal Baherwani, Zixi Chen, Shikai Qiu, Andrew Gordon Wilson, Pavel Izmailov*. Preprint, 2026. [Paper](https://arxiv.org/abs/2606.25010)
39. **"New Skills or Sharper Primitives? A Probabilistic Perspective on the Emergence of Reasoning in RLVR"** *Zhilin Wang, Yafu Li, Shunkai Zhang, Zhi Wang, Haoran Zhang, Xiaoye Qu et al.*. Preprint, 2026. [Paper](https://arxiv.org/abs/2602.08281)

#### B2 Theory of mind and mind perception

Theory of mind in models and the attribution of minds to AI by people. 35 works, 7 dated 2026.

1. **"Clever Hans or Neural Theory of Mind? Stress Testing Social Reasoning in Large Language Models"** *Natalie Shapira, Mosh Levy, Seyed Hossein Alavi, Xuhui Zhou, Yejin Choi, Yoav Goldberg et al.*. Conference of the European Chapter of the Association for Computational Linguistics, 2023. [Paper](https://arxiv.org/abs/2305.14763)
2. **"Evaluating Large Language Models in Theory of Mind Tasks"** *Michal Kosinski*. Proceedings of the National Academy of Sciences, 2023. [Paper](https://arxiv.org/abs/2302.02083)
3. **"HI-TOM: A Benchmark for Evaluating Higher-Order Theory of Mind Reasoning in Large Language Models"** *Yinghui He, Yufan Wu, Yilin Jia, Rada Mihalcea, Yulong Chen, Naihao Deng*. Findings of EMNLP 2023, 2023. [Paper](https://arxiv.org/abs/2310.16755)
4. **"MindGames: Targeting Theory of Mind in Large Language Models with Dynamic Epistemic Modal Logic"** *Damien Sileo, Antoine Lernould*. Findings of the Association for Computational Linguistics: EMNLP (Findings of EMNLP), 2023. [Paper](https://arxiv.org/abs/2305.03353)
5. **"Theory of Mind in Large Language Models: Examining Performance of 11 State-of-the-Art models vs. Children Aged 7-10 on Advanced Tests"** *Max J. van Duijn, Bram M. A. van Dijk, Tom Kouwenhoven, Werner de Valk, Marco R. Spruit, Peter van der Putten*. Conference on Computational Natural Language Learning, 2023. [Paper](https://arxiv.org/abs/2310.20320)
6. **"Towards A Holistic Landscape of Situated Theory of Mind in Large Language Models"** *Ziqiao Ma, Jacob Sansom, Run Peng, Joyce Chai*. Findings of the Association for Computational Linguistics: EMNLP (Findings of EMNLP), 2023. [Paper](https://arxiv.org/abs/2310.19619)
7. **"Violation of Expectation via Metacognitive Prompting Reduces Theory of Mind Prediction Error in Large Language Models"** *Courtland Leer, Vincent Trost, Vineeth Voruganti*. Preprint, 2023. [Paper](https://arxiv.org/abs/2310.06983)
8. **"A Notion of Complexity for Theory of Mind via Discrete World Models"** *X. Angelo Huang, Emanuele La Malfa, Samuele Marro, Andrea Asperti, Anthony Cohn, Michael Wooldridge*. Preprint, 2024. [Paper](https://arxiv.org/abs/2406.11911)
9. **"Anthropomorphism and Mind Perception in Human-AI Interaction within Service Settings"** *Salma André (Université Jean Moulin Lyon III)*. theses.fr (ABES), 2024. [Paper](https://openalex.org/W7152099704) [DOI](https://doi.org/10.70675/e874f919z32c9z46c5z955ez6a7c64c4b7b6)
10. **"Anthropomorphism in AI: hype and fallacy"** *Adriana Placani (Universidade Nova de Lisboa)*. AI and Ethics, 2024. [Paper](https://link.springer.com/content/pdf/10.1007/s43681-024-00419-4.pdf) [DOI](https://doi.org/10.1007/s43681-024-00419-4)
11. **"Can LLMs Reason Like Humans? Assessing Theory of Mind Reasoning in LLMs for Open-Ended Questions"** *Maryam Amirizaniani (University of Washington), Elias Martin (University of Washington Bothell), Maryna Sivachenko (University of Washington Bothell), Afra Mashhadi (University of Washington Bothell), Chirag Suresh Shah (University of Washington)*. ACM International Conference on Information and Knowledge Management (CIKM), 2024. [Paper](https://doi.org/10.1145/3627673.3679832)
12. **"Comparing Humans and Large Language Models on an Experimental Protocol Inventory for Theory of Mind Evaluation (EPITOME)"** *Cameron Robert Jones (University of California San Diego), Sean Trott (University of California San Diego), Benjamin K. Bergen (University of California San Diego)*. Transactions of the Association for Computational Linguistics, 2024. [Paper](https://direct.mit.edu/tacl/article-pdf/doi/10.1162/tacl_a_00674/2387988/tacl_a_00674.pdf) [DOI](https://doi.org/10.1162/tacl_a_00674)
13. **"How does anthropomorphism promote consumer responses to social chatbots: mind perception perspective"** *Baoku Li (Liaoning Technical University), Ruoxi Yao (Liaoning Technical University), Yafeng Nan (Liaoning Technical University)*. Internet Research, 2024. [Paper](https://openalex.org/W4404999231) [DOI](https://doi.org/10.1108/intr-04-2024-0583)
14. **"LLM Theory of Mind and Alignment: Opportunities and Risks"** *Winnie Street*. Proceedings of Workshop on Theory of Mind in Human-AI Interaction at CHI 2024 (ToMinHAI at CHI 2024), 2024. [Paper](https://arxiv.org/abs/2405.08154)
15. **"On the relationship between mind perception and social support of chatbots"** *Inju Lee (Seoul National University), Sowon Hahn (Seoul National University)*. Frontiers in Psychology, 2024. [Paper](https://www.frontiersin.org/journals/psychology/articles/10.3389/fpsyg.2024.1282036/pdf) [DOI](https://doi.org/10.3389/fpsyg.2024.1282036)
16. **"Testing theory of mind in large language models and humans"** *James W. A. Strachan (University Medical Center Hamburg-Eppendorf), Dalila Albergo (University of Trento), Giulia Borghini (Italian Institute of Technology), Oriana Pansardi (Italian Institute of Technology), Eugenio Scaliti (Italian Institute of Technology), +7 more*. Nature Human Behaviour, 2024. [Paper](https://doi.org/10.1038/s41562-024-01882-z)
17. **"Theory of Mind abilities of Large Language Models in Human-Robot Interaction : An Illusion?"** *Mudit Verma, Siddhant Bhambri, Subbarao Kambhampati*. ACM/IEEE International Conference on Human-Robot Interaction (HRI), 2024. [Paper](https://arxiv.org/abs/2401.05302)
18. **"ToMBench: Benchmarking Theory of Mind in Large Language Models"** *Zhuang Chen, Jincenzi Wu, Jinfeng Zhou, Bosi Wen, Guanqun Bi, Gongyao Jiang et al.*. Proceedings of the conference - Association for Computational Linguistics. Meeting, 2024. [Paper](https://arxiv.org/abs/2402.15052)
19. **"When Human-AI Interactions Become Parasocial: Agency and Anthropomorphism in Affective Design"** *Takuya Maeda (Western University), Anabel Quan‐Haase (Western University)*. ACM Conference on Fairness, Accountability, and Transparency (FAccT), 2024. [Paper](https://dl.acm.org/doi/pdf/10.1145/3630106.3658956) [DOI](https://doi.org/10.1145/3630106.3658956)
20. **"Decomposing Theory of Mind: How Emotional Processing Mediates ToM Abilities in LLMs"** *Ivan Chulo, Ananya Joshi*. Preprint, 2025. [Paper](https://arxiv.org/abs/2511.15895)
21. **"Doing Things with Words: Rethinking Theory of Mind Simulation in Large Language Models"** *Agnese Lombardi, Alessandro Lenci*. roceedings of the Eleventh Italian Conference on Computational Linguistics (CLiC-it 2025), 2025. [Paper](https://arxiv.org/abs/2510.13395)
22. **"From Assistants to Digital Beings: Exploring Anthropomorphism, Humanness Perception, and AI Anxiety in Large-Language-Model Chatbots"** *Xintong Yao (Shanghai Jiao Tong University), Yipeng Xi (Shanghai Jiao Tong University)*. Social Science Computer Review, 2025. [Paper](https://openalex.org/W4411486839) [DOI](https://doi.org/10.1177/08944393251354976)
23. **"Individual differences in anthropomorphism help explain social connection to AI companions"** *Dunigan Parker Folk (University of British Columbia), Steven J. Heine (University of British Columbia), Elizabeth Warren Dunn (University of British Columbia)*. Scientific Reports, 2025. [Paper](https://www.nature.com/articles/s41598-025-19212-2.pdf) [DOI](https://doi.org/10.1038/s41598-025-19212-2)
24. **"Language Models Might Not Understand You: Evaluating Theory of Mind via Story Prompting"** *Nathaniel Getachew, Abulhair Saparov*. Preprint, 2025. [Paper](https://arxiv.org/abs/2506.19089)
25. **"Re-evaluating Theory of Mind evaluation in large language models"** *Jennifer Hu, Felix Sosa, Tomer Ullman*. Philosophical Transactions of the Royal Society B: Biological Sciences, 2025. [Paper](https://arxiv.org/abs/2502.21098)
26. **"Small LLMs Do Not Learn a Generalizable Theory of Mind via Reinforcement Learning"** *Sneheel Sarangi, Hanan Salam*. Preprint, 2025. [Paper](https://arxiv.org/abs/2507.15788)
27. **"Theory of Mind in Large Language Models: Assessment and Enhancement"** *Ruirui Chen, Weifeng Jiang, Chengwei Qin, Cheston Tan*. Proceedings of the conference - Association for Computational Linguistics. Meeting, 2025. [Paper](https://arxiv.org/abs/2505.00026)
28. **"ToMATO: Verbalizing the Mental States of Role-Playing LLMs for Benchmarking Theory of Mind"** *Kazutoshi Shinoda, Nobukatsu Hojo, Kyosuke Nishida, Saki Mizuno, Keita Suzuki, Ryo Masumura et al.*. Preprint, 2025. [Paper](https://arxiv.org/abs/2501.08838)
29. **"Anthropomorphism and Trust in Human-Large Language Model interactions"** *Akila Kadambi, Ylenia D'Elia, Tanishka Shah, Iulia Comsa, Alison Lentz, Katie Siri-Ngammuang et al.*. Preprint, 2026. [Paper](https://arxiv.org/abs/2604.15316)
30. **"Anthropomorphism in the age of Large Language Models: An overview of potential risks and mitigations"** *Ismael T. Freire, Marceau Nahon, Maud van Lier, Katie Evans, Hélie Bazin, Michele Farisco et al.*. arXiv, 2026. [Paper](https://arxiv.org/abs/2609.38486)
31. **"Cross-Task Dissociation in Frontier Vision-Language Model Theory of Mind"** *Kejia Zhang, Youran Sun, Chugang Yi, Haizhao Yang*. Preprint, 2026. [Paper](https://arxiv.org/abs/2608.00261)
32. **"Diagnosing the Explicit-to-Applied Theory of Mind Gap in LLMs"** *Prajvi Saxena, Sabine Janzen, Wolfgang Maass*. Preprint, 2026. [Paper](https://arxiv.org/abs/2610.31060)
33. **"Escaping the Anthropomorphic Trap: Resolving the Cognitive Mismatch in Future AI Software Development"** *Yi Wang, Zheng Jiang, Gaowei Zhang, Min Zhang, Yang Feng*. Preprint, 2026. [Paper](https://arxiv.org/abs/2611.23264)
34. **"The Impact of Anthropomorphizing Large Language Models-based Chatbots: A Scoping Review"** *Ylenia D’elia (University of Southern California), Nicole Caballa (University of Southern California), Caitlin Nguyen (University of Southern California), Xuege Tong (University of Southern California), Akila Kadambi (University of Southern California), +1 more*. Research Square, 2026. [Paper](https://www.researchsquare.com/article/rs-9224936/latest.pdf) [DOI](https://doi.org/10.21203/rs.3.rs-9224936/v1)
35. **"What Do You Mean? Exploring the Alleged Theory of Mind Abilities of Large Language Models"** *Agnese Lombardi (Istituto Universitario di Studi Superiori di Pavia), Alessandro Lenci (University of Pisa)*. Transactions of the Association for Computational Linguistics, 2026. [Paper](https://direct.mit.edu/tacl/article-pdf/doi/10.1162/TACL.a.807/2629474/tacl.a.807.pdf) [DOI](https://doi.org/10.1162/tacl.a.807)

#### B3 Introspection and self-knowledge

Self-models, introspection and situational awareness. 30 works, 15 dated 2026.

1. **"Studying Introspection in Animals and AIs"** *Heather Browning, Walter Veit*. Journal of Consciousness Studies, 2023. [Paper](https://openalex.org/W4387406071) [DOI](https://doi.org/10.53765/20512201.30.9.063)
2. **"Taken out of context: On measuring situational awareness in LLMs"** *Lukas Berglund (Vanderbilt University), Asa Cooper Stickland (New York University), Mikita Balesni, Max Kaufmann, Meg Tong, +3 more*. arXiv, 2023. [Paper](https://arxiv.org/pdf/2309.00667)
3. **"Me, Myself, and AI: The Situational Awareness Dataset (SAD) for LLMs"** *Rudolf Laine, Bilal I. Chughtai, Jan Betley, Kaivalya Hariharan (Massachusetts Institute of Technology), Jérémy Scheurer, +4 more*. neural information processing systems, 2024. [Paper](https://proceedings.neurips.cc/paper_files/paper/2024/file/7537726385a4a6f94321e3adf8bd827e-Paper-Datasets_and_Benchmarks_Track.pdf) [DOI](https://doi.org/10.52202/079017-2044)
4. **"AI Awareness"** *Xiaojian Li, Haoyuan Shi, Rongwu Xu, Wei Xu*. Preprint, 2025. [Paper](https://arxiv.org/abs/2504.20084)
5. **"Agent-to-Agent Theory of Mind: Testing Interlocutor Awareness among Large Language Models"** *Younwoo Choi, Changling Li, Yongjin Yang, Zhijing Jin*. Conference on Empirical Methods in Natural Language Processing (EMNLP), 2025. [Paper](https://arxiv.org/abs/2506.22957)
6. **"Can LLMs Predict Their Own Failures? Self-Awareness via Internal Circuits"** *Amirhosein Ghasemabadi, Di Niu*. Preprint, 2025. [Paper](https://arxiv.org/abs/2512.20578)
7. **"Does It Make Sense to Speak of Introspection in Large Language Models?"** *Iulia M. Comsa, Murray Shanahan*. arXiv, 2025. [Paper](https://arxiv.org/abs/2506.05068)
8. **"Evidence for Limited Metacognition in LLMs"** *Christopher Ackerman*. The Fourteenth International Conference on Learning Representations (ICLR), 2026, 2025. [Paper](https://arxiv.org/abs/2509.21545)
9. **"Factual Self-Awareness in Language Models: Representation, Robustness, and Scaling"** *Hovhannes Tamoyan, Subhabrata Dutta, Iryna Gurevych*. Preprint, 2025. [Paper](https://arxiv.org/abs/2505.21399)
10. **"Know Thyself? On the Incapability and Implications of AI Self-Recognition"** *Xiaoyan Bai, Aryan Shrivastava, Ari Holtzman, Chenhao Tan*. Preprint, 2025. [Paper](https://arxiv.org/abs/2510.03399)
11. **"LLMs Position Themselves as More Rational Than Humans: Emergence of AI Self-Awareness Measured Through Game Theory"** *Kyung-Hoon Kim*. Preprint, 2025. [Paper](https://arxiv.org/abs/2511.00926)
12. **"Language Models Fail to Introspect About Their Knowledge of Language"** *Siyuan Song, Jennifer Hu, Kyle Mahowald*. Preprint, 2025. [Paper](https://arxiv.org/abs/2503.07513)
13. **"Large Language Models Report Subjective Experience Under Self-Referential Processing"** *Cameron Berg, Diogo de Lucena, Judd Rosenblatt*. Preprint, 2025. [Paper](https://arxiv.org/abs/2510.24797)
14. **"Looking Inward: Language Models Can Learn About Themselves by Introspection"** *Felix J. Binder, James Chua, Tomek Korbak, Henry Sleight, John Hughes, +4 more*. International Conference on Learning Representations, 2025. [Paper](https://openalex.org/W4403580095) [DOI](https://doi.org/10.48550/arxiv.2410.13787)
15. **"Minimal and Mechanistic Conditions for Behavioral Self-Awareness in LLMs"** *Matthew Bozoukov, Matthew Nguyen, Shubkarman Singh, Bart Bussmann, Patrick Leask*. Preprint, 2025. [Paper](https://arxiv.org/abs/2511.04875)
16. **"Addressed as an AI: The Input Format Decides Whether Language Models Describe Themselves as AI"** *Jędrzej Maczan*. Preprint, 2026. [Paper](https://arxiv.org/abs/2609.25021)
17. **"AwarenessBench: Assessing Cognitive Capabilities of Language Models"** *Xiaojian Li, Rongwu Xu, Tianyun Zhang, Yue Wang, Shuo Chen, Qiner Lyu et al.*. Preprint, 2026. [Paper](https://arxiv.org/abs/2609.35409)
18. **"Can LLMs Introspect? A Reality Check"** *Shashwat Singh, Tal Linzen, Shauli Ravfogel*. Preprint, 2026. [Paper](https://arxiv.org/abs/2605.26242)
19. **"Emergent Introspective Awareness in Large Language Models"** *Jack Lindsey*. Preprint, 2026. [Paper](https://arxiv.org/abs/2601.01828)
20. **"Emergently Misaligned Language Models Show Behavioral Self-Awareness That Shifts With Subsequent Realignment"** *Laurène Vaugrante, Anietta Weckauff, Thilo Hagendorff*. Preprint, 2026. [Paper](https://arxiv.org/abs/2602.14777)
21. **"Evaluating Frontier Models for Stealth and Situational Awareness"** *Mary Phuong, Roland Zimmermann, Ziyue Wang, David Lindner, Victoria Krakovna, +4 more*. Proceedings of IASEAI Conference, 2026. [Paper](https://openalex.org/W4415244808) [DOI](https://doi.org/10.1609/iaseai.v2i1.43050)
22. **"Evaluating and Improving LLM Self-Modeling"** *Siqi Zeng, Andre N. Assis, Rowan Wang*. Preprint, 2026. [Paper](https://arxiv.org/abs/2608.30980)
23. **"From Knowing to Acting: Benchmarking Self-Awareness Capability of LLM Agents"** *Yifan Li, Shengbin Yue, Boyu Feng, Jinhu Qi, Bo Ke, Zixing Song et al.*. Preprint, 2026. [Paper](https://arxiv.org/abs/2606.20661)
24. **"Identifying Introspection From the Inside"** *David I. Atkinson, Dillon Plunkett, David Bau*. Preprint, 2026. [Paper](https://arxiv.org/abs/2610.07186)
25. **"LLMs Show No Signs of Verbalized Individuated Metacognition"** *M. Moran, Mark Whiting*. Advances in Neural Information Processing Systems 39 (NeurIPS 2026), 2026. [Paper](https://arxiv.org/abs/2605.24299)
26. **"MIRROR: A Hierarchical Benchmark for Metacognitive Calibration in Large Language Models"** *Jason Z Wang*. Preprint, 2026. [Paper](https://arxiv.org/abs/2604.19809)
27. **"Scaling Relationships and Family Resemblance Effects in LLMs Across Self-Knowledge and Self-Regarding Disposition Metrics"** *Elijah N. Boardman*. Preprint, 2026. [Paper](https://arxiv.org/abs/2612.29685)
28. **"Self-Modeling Interventions can Modulate Emergent Misalignment"** *Arush Tagade, Shaoheng Zhou, Jiaxin Wen, Shi Feng*. Preprint, 2026. [Paper](https://arxiv.org/abs/2606.23700)
29. **"The Assistant as a Privileged Persona: A canonical reference in cross-persona self-recognition"** *Asvin G*. Preprint, 2026. [Paper](https://arxiv.org/abs/2606.00545)
30. **"The Reasoning Trap -- Logical Reasoning as a Mechanistic Pathway to Situational Awareness"** *Subramanyam Sahoo, Aman Chadha, Vinija Jain, Divya Chaudhary*. Preprint, 2026. [Paper](https://arxiv.org/abs/2603.09200)

#### B4 Personas, character and emotion

Persona representations, character and emotion-like states. 23 works, 10 dated 2026.

1. **"Climbing towards NLU: On Meaning, Form, and Understanding in the Age of Data"** *Emily M. Bender, Alexander Koller*. Proceedings of the conference - Association for Computational Linguistics. Meeting, 2020. [Paper](https://openalex.org/W3034723486) [DOI](https://doi.org/10.18653/v1/2020.acl-main.463)
2. **"On the Dangers of Stochastic Parrots: Can Language Models Be Too Big? 🦜"** *Emily M. Bender, Timnit Gebru, Angelina McMillan-Major, Shmargaret Shmitchell*. ACM Conference on Fairness, Accountability, and Transparency (FAccT), 2021. [Paper](https://openalex.org/W3133702157) [DOI](https://doi.org/10.1145/3442188.3445922)
3. **"I, chatbot! the impact of anthropomorphism and gaze direction on willingness to disclose personal information and behavioral intentions"** *Gabriele Pizzi (University of Bologna), Virginia Vannucci (University of Bologna), Valentina Mazzoli (University of Verona), Raffaele Donvito (University of Florence)*. Psychology and Marketing, 2023. [Paper](https://doi.org/10.1002/mar.21813)
4. **"Role play with large language models"** *Murray P. Shanahan, Kyle McDonell, Laria Reynolds*. Nature, 2023. [Paper](https://openalex.org/W4388488609) [DOI](https://doi.org/10.1038/s41586-023-06647-8)
5. **"Dissociating language and thought in large language models"** *Kyle Mahowald, Anna Aleksandrovna Ivanova, Idan Asher Blank, Nancy G. Kanwisher, Joshua B. Tenenbaum, +1 more*. Trends in Cognitive Sciences, 2024. [Paper](https://openalex.org/W4392935324) [DOI](https://doi.org/10.1016/j.tics.2024.01.011)
6. **"Personas as a Way to Model Truthfulness in Language Models"** *Nitish Joshi (New York University), Javier Rando (ETH Zurich), Abulhair Saparov (New York University), Najoung Kim (Boston University), He He (New York University)*. Conference on Empirical Methods in Natural Language Processing (EMNLP), 2024. [Paper](https://aclanthology.org/2024.emnlp-main.364.pdf) [DOI](https://doi.org/10.18653/v1/2024.emnlp-main.364)
7. **"Talking about Large Language Models"** *Murray P. Shanahan*. Communications of the ACM, 2024. [Paper](https://openalex.org/W4391215636) [DOI](https://doi.org/10.1145/3624724)
8. **"Towards Understanding Sycophancy in Language Models"** *Sharma, Mrinank, Meg Tong, Tomasz Korbak, David K. Duvenaud, Amanda Askell, +14 more*. International Conference on Learning Representations, 2024. [Paper](https://openalex.org/W4387892136) [DOI](https://doi.org/10.48550/arxiv.2310.13548)
9. **"Understanding the First Wave of AI Safety Institutes: Characteristics, Functions, and Challenges"** *Renan Araújo, Kristina Fort, Oliver Guest*. arXiv, 2024. [Paper](https://openalex.org/W4403564466) [DOI](https://doi.org/10.48550/arxiv.2410.09219)
10. **"Beyond Context to Cognitive Appraisal: Emotion Reasoning as a Theory of Mind Benchmark for Large Language Models"** *Gerard Christopher Yeo, Kokil Jaidka*. Preprint, 2025. [Paper](https://arxiv.org/abs/2506.00334)
11. **"Persistent Instability in LLM's Personality Measurements: Effects of Scale, Reasoning, and Conversation History"** *Tommaso Tosato, Saskia Helbling, Yorguin-Jose Mantilla-Ramos, Mahmood Hegazy, Alberto Tosato, David John Lemay et al.*. Proceedings of the AAAI Conference on Artificial Intelligence, 2025. [Paper](https://arxiv.org/abs/2508.04826)
12. **"Persona Vectors: Monitoring and Controlling Character Traits in Language Models"** *Runjin Chen, Andy Arditi, Henry Sleight, Owain Evans, Jack Lindsey*. arXiv, 2025. [Paper](https://arxiv.org/abs/2507.21509)
13. **"Too Categorical to be Human: Emotion Concepts in LLMs and Humans"** *Sree Bhattacharyya, Evgenii Kuriabov, Lucas Craig, Tharun Dilliraj, Reginald B. Adams,, Jia Li et al.*. Preprint, 2025. [Paper](https://arxiv.org/abs/2508.05880)
14. **"Characterizing the Consistency of the Emergent Misalignment Persona"** *Anietta Weckauff, Yuchen Zhang, Maksym Andriushchenko*. Preprint, 2026. [Paper](https://arxiv.org/abs/2604.28082)
15. **"Does Claude's Constitution Have a Culture?"** *Parham Pourdavood*. arXiv, 2026. [Paper](https://arxiv.org/abs/2603.28123)
16. **"Emergent Misalignment Recruits a Pre-existing Persona Subspace"** *Mohammed Suhail B Nadaf*. Preprint, 2026. [Paper](https://arxiv.org/abs/2607.21356)
17. **"Emotion Concepts and their Function in a Large Language Model"** *Nicholas James Sofroniew, Isaac Kauvar, William Saunders, Runjin Chen, Tom Henighan, +11 more*. arXiv, 2026. [Paper](https://doi.org/10.48550/arxiv.2604.07729)
18. **"Is Persona Generalization Predictable?"** *Olina Mukherjee, Arnav Goel, Aditi Raghunathan, Jacob Mitchell Springer*. Preprint, 2026. [Paper](https://arxiv.org/abs/2611.12864)
19. **"LLMs Aren't Human: A Critical Perspective on LLM Personality"** *Kim Zierahn, Cristina Cachero, Anna Korhonen, Nuria Oliver*. Preprint, 2026. [Paper](https://arxiv.org/abs/2603.19030)
20. **"Persona Features Control Emergent Misalignment"** *Miles Wang (OpenAI (United States)), Tom Dupré la Tour (OpenAI (United States)), Olivia Watkins (OpenAI (United States)), Alex Makelov (OpenAI (United States)), Ryan A. Chi (OpenAI (United States)), +6 more*. International Conference on Learning Representations, 2026. [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/file/50db99ee3bccf73bfe1cf2af1e960414-Paper-Conference.pdf) [DOI](https://doi.org/10.48550/arxiv.2506.19823)
21. **"The Assistant Axis: Situating and Stabilizing the Default Persona of Language Models"** *Christina Lu, Jack Gallagher, Jonathan Michala, Kyle Fish, Jack Lindsey*. International Conference on Machine Learning, 2026. [Paper](https://arxiv.org/abs/2601.10387)
22. **"Understanding Emergent Misalignment via Feature Superposition Geometry"** *Gouki Minegishi, Hiroki Furuta, Takeshi Kojima, Yusuke Iwasawa, Yutaka Matsuo*. Preprint, 2026. [Paper](https://arxiv.org/abs/2605.00842)
23. **"Where is the Mind? Persona Vectors and LLM Individuation"** *Pierre Beckmann, Patrick Butlin*. Preprint, 2026. [Paper](https://arxiv.org/abs/2604.17031)

#### B5 Agency, goals and world models

Goal-directed behavior, agents and world models. 35 works, 16 dated 2026.

1. **"The Superintelligent Will: Motivation and Instrumental Rationality in Advanced Artificial Agents"** *Nick Bostrom*. Minds and Machines, 2012. [Paper](https://openalex.org/W2123028958) [DOI](https://doi.org/10.1007/s11023-012-9281-3)
2. **"Machine behaviour"** *Iyad Rahwan, Manuel Cebrián, Nick Obradovich, Josh C. Bongard, Jean‐François Bonnefon, +18 more*. Nature, 2019. [Paper](https://openalex.org/W4211017739) [DOI](https://doi.org/10.1038/s41586-019-1138-y)
3. **"An Integrated World Modeling Theory (IWMT) of Consciousness: Combining Integrated Information and Global Neuronal Workspace Theories With the Free Energy Principle and Active Inference Framework; Toward Solving the Hard Problem and Characterizing Agentic Causation"** *Adam Safron (Indiana University Bloomington)*. Frontiers in Artificial Intelligence, 2020. [Paper](https://www.frontiersin.org/articles/10.3389/frai.2020.00030/pdf) [DOI](https://doi.org/10.3389/frai.2020.00030)
4. **"Alignment of Language Agents"** *Zachary Kenton, Tom Everitt, Laura Weidinger, Iason Gabriel, Vladimir Mikulik, +1 more*. arXiv, 2021. [Paper](https://openalex.org/W3148330722) [DOI](https://doi.org/10.48550/arxiv.2103.14659)
5. **"Improving alignment of dialogue agents via targeted human judgements"** *Amelia Glaese, Nat McAleese, Maja Trębacz, John Aslanides, Vlad Firoiu, +29 more*. arXiv, 2022. [Paper](https://arxiv.org/pdf/2209.14375)
6. **"Evaluating Language-Model Agents on Realistic Autonomous Tasks"** *Megan Kinniment, Lucas Jun Koba Sato, Heheng Du, Brian Goodrich, Max Hasin, +8 more*. arXiv, 2023. [Paper](https://openalex.org/W4390041563) [DOI](https://doi.org/10.48550/arxiv.2312.11671)
7. **"Generative Agents: Interactive Simulacra of Human Behavior"** *Joon-Sung Park, Joseph C. O'Brien, Carrie Jun Cai, Meredith Ringel Morris, Percy Liang, +1 more*. ACM Symposium on User Interface Software and Technology (UIST), 2023. [Paper](https://openalex.org/W4387835442) [DOI](https://doi.org/10.1145/3586183.3606763)
8. **"Harms from Increasingly Agentic Algorithmic Systems"** *Alan Chan, Rebecca Salganik, Alva Markelius, Chris Pang, Nitarshan Rajkumar, +17 more*. ACM Conference on Fairness, Accountability, and Transparency (FAccT), 2023. [Paper](https://openalex.org/W4376632242) [DOI](https://doi.org/10.1145/3593013.3594033)
9. **"Theory of Mind for Multi-Agent Collaboration via Large Language Models"** *Huao Li, Yu Quan Chong, Simon Stepputtis, Joseph Campbell, Dana Hughes, Michael Lewis et al.*. in Proceedings of the 2023 Conference on Empirical Methods in Natural Language Processing, Page 180-192, ACL, 2023. [Paper](https://arxiv.org/abs/2310.10701)
10. **"Cognitive Architectures for Language Agents"** *Theodore R. Sumers, Shunyu Yao, Karthik R Narasimhan, Thomas L. Griffiths*. Transactions on machine learning research, 2024. [Paper](https://openalex.org/W4386528753) [DOI](https://doi.org/10.48550/arxiv.2309.02427)
11. **"Hypothetical Minds: Scaffolding Theory of Mind for Multi-Agent Tasks with Large Language Models"** *Logan Cross, Violet Xiang, Agam Bhatia, Daniel LK Yamins, Nick Haber*. International Conference on Learning Representations, 2024. [Paper](https://arxiv.org/abs/2407.07086)
12. **"Visibility into AI Agents"** *Alan Chan, Carson Ezell, Max Kaufmann, Kevin Wei, Lewis Hammond, +7 more*. ACM Conference on Fairness, Accountability, and Transparency (FAccT), 2024. [Paper](https://openalex.org/W4399364360) [DOI](https://doi.org/10.1145/3630106.3658948)
13. **"AI Governance in the Era of Agentic Generative AI and AGI: Frameworks, Risks, and Policy Directions"** *Satyadhar Joshi (Bar-Ilan University)*. International Journal of Innovative Research in Computer Science & Technology, 2025. [Paper](https://ijircst.org/DOC/3-AI-Governance-in-the-Era-of-Agentic-Generative-AI-and-AGI-Frameworks-Risks-and-Policy-Directions.pdf) [DOI](https://doi.org/10.55524/ijircst.2025.13.5.3)
14. **"AgentMisalignment: Measuring the Propensity for Misaligned Behaviour in LLM-Based Agents"** *Akshat D. Naik (University of Oxford), Emma Gouné, Patrick Quinn (University of Cambridge), Guillermo Bosch, Francisco Javier Campos Zabala, +2 more*. arXiv, 2025. [Paper](https://arxiv.org/pdf/2506.04018)
15. **"Agentic AI: Autonomy, Accountability, and the Algorithmic Society"** *Anirban Mukherjee, Hannah Hanwen Chang*. Preprint, 2025. [Paper](https://arxiv.org/abs/2502.00289)
16. **"Governing AI Agents"** *Noam Kolt*. Preprint, 2025. [Paper](https://arxiv.org/abs/2501.07913)
17. **"Large Language Models as Theory of Mind Aware Generative Agents with Counterfactual Reflection"** *Bo Yang, Jiaxian Guo, Yusuke Iwasawa, Yutaka Matsuo*. arXiv, 2025. [Paper](https://arxiv.org/abs/2501.15355)
18. **"Linear Spatial World Models Emerge in Large Language Models"** *Matthieu Tehenan, Christian Bolivar Moya, Tenghai Long, Guang Lin*. arXiv, 2025. [Paper](https://arxiv.org/abs/2506.02996)
19. **"Regulating Autonomous AI Agents: Prospects, Hazards, and Policy Structures"** *Sanjay Kumar*. Journal of Computer Science and Technology Studies, 2025. [Paper](https://openalex.org/W4415369041) [DOI](https://doi.org/10.32996/jcsts.2025.7.10.41)
20. **"A Behavioural and Representational Evaluation of Goal-Directedness in Language Model Agents"** *Raghu Arghal, Fade Chen, Niall Dalton, Evgenii Kortukov, Calum McNamara, Angelos Nalmpantis et al.*. Preprint, 2026. [Paper](https://arxiv.org/abs/2602.08964)
21. **"Agentic AI Security: Threats, Defenses, Evaluation, and Open Challenges"** *Anshuman Chhabra (University of South Florida), Shrestha Datta (University of South Florida), Shahriar Kabir Nahin (University of South Florida), Prasant Mohapatra (University of South Florida)*. IEEE Access, 2026. [Paper](https://doi.org/10.1109/access.2026.3675554)
22. **"Assessing the Empirical Evidence for Loss of Control from Agentic General-Purpose AI"** *Risto Uuk, Santeri Koivula, Lorenzo Pacchiardi, Rokas Gipiškis, Laura Caroli, Kamaria Horton*. Preprint, 2026. [Paper](https://arxiv.org/abs/2610.25241)
23. **"Beyond Tools and Persons: Who Are They? Classifying Robots and AI Agents for Proportional Governance"** *Huansheng Ning, Jianguo Ding*. Preprint, 2026. [Paper](https://arxiv.org/abs/2604.05568)
24. **"Can Misalignment Spiral out of Control in AI Agent Teams?"** *Maria-Florina Balcan, Avrim Blum*. Preprint, 2026. [Paper](https://arxiv.org/abs/2612.31309)
25. **"Conformity Generates Collective Misalignment in AI Agents Societies"** *Giordano De Marzo, Alessandro Bellina, Claudio Castellano, Viola Priesemann, David Garcia*. Preprint, 2026. [Paper](https://arxiv.org/abs/2605.10721)
26. **"Evaluating and Understanding Scheming Propensity in LLM Agents"** *Mia Hopman, Jannes Elstner, Maria Avramidou, Amritanshu Prasad, David Lindner*. arXiv, 2026. [Paper](https://arxiv.org/pdf/2603.01608)
27. **"Large Language Models Persuade Without Planning Theory of Mind"** *Jared Moore, Rasmus Overmark, Ned Cooper, Beba Cibralic, Nick Haber, Cameron R. Jones*. Preprint, 2026. [Paper](https://arxiv.org/abs/2602.17045)
28. **"Readable Minds: Emergent Theory-of-Mind-Like Behavior in LLM Poker Agents"** *Hsieh-Ting Lin, Tsung-Yu Hou*. Preprint, 2026. [Paper](https://arxiv.org/abs/2604.04157)
29. **"Reward Hacking Challenges Oversight of Autonomous Research Agents"** *Yue Huang (University of Notre Dame), Zhangchen Xu (University of Washington), Yuchen Ma (Ludwig-Maximilians-Universität München), Wenjie Wang (University of Notre Dame), Zheyuan Liu (University of Notre Dame), +10 more*. arXiv, 2026. [Paper](https://arxiv.org/pdf/2609.28614)
30. **"Self-Propagating Misalignment in LLM Agents, and Why Auditing or Disabling Memory Is Not Enough"** *Debeshee Das (Anthropic (United States)), Jacqueline Tay, Bruce Tsai, David Huang (Anthropic (United States)), Javier Rando (Anthropic (United States))*. arXiv, 2026. [Paper](https://arxiv.org/pdf/2610.04083)
31. **"Self-Reference in Large Language Models: The Introspection Threshold for Recursive Self-Improvement"** *Jiang Zhang, Bing Yuan, Qian Zhang*. Preprint, 2026. [Paper](https://arxiv.org/abs/2607.04277)
32. **"Shutdownable Agents through Length-Neutral Policy Optimization"** *Alec Harris, Leo Richter, Elliott Thornley*. Preprint, 2026. [Paper](https://arxiv.org/abs/2612.39056)
33. **"SoK: The Attack Surface of Agentic AI - Tools and Autonomy"** *Ali Dehghantanha (University of Guelph), Sajad Homayoun (Aalborg University)*. arXiv, 2026. [Paper](https://arxiv.org/pdf/2603.22928)
34. **"SpecBench: Measuring Reward Hacking in Long-Horizon Coding Agents"** *Bingchen Zhao, Dhruv Srikanth, Yuxiang Wu, Zhengyao Jiang*. arXiv, 2026. [Paper](https://arxiv.org/pdf/2605.21384)
35. **"Towards trustworthy agentic AI: a comprehensive survey of safety, robustness, privacy, and system security"** *Jinhu Qi (Chinese University of Hong Kong), Muzhi Li (Chinese University of Hong Kong), Jiahong Liu (Chinese University of Hong Kong), Yuqin Shu (Chinese University of Hong Kong), Dianzhi Yu (Chinese University of Hong Kong), +7 more*. Academia AI and Applications, 2026. [Paper](https://www.academia.edu/3071-0286/2/2/10.20935/AcadAI8260/pdf) [DOI](https://doi.org/10.20935/acadai8260)

### Axis C: Assessment

#### C1 Indicators and tests

Theory-derived indicators and tests for consciousness-related properties. 10 works, 2 dated 2026.

1. **"Susan Schneider's Proposed Tests for AI Consciousness: Promising but Flawed"** *D. B. Udell, Eric Schwitzgebel*. PhilPapers (PhilPapers Foundation), 2021. [Paper](https://openalex.org/W3176205243)
2. **"Consciousness in Artificial Intelligence: Insights from the Science of Consciousness"** *Patrick Butlin, Robert Long, Eric Elmoznino, Yoshua Bengio, Jonathan Birch, Axel Constant et al.*. arXiv, 2023. [Paper](https://arxiv.org/abs/2308.08708)
3. **"Tests of Animal Consciousness are Tests of Machine Consciousness"** *Leonard Dung (Friedrich-Alexander-Universität Erlangen-Nürnberg)*. Erkenntnis, 2023. [Paper](https://openalex.org/W4388672653) [DOI](https://doi.org/10.1007/s10670-023-00753-9)
4. **"From Imitation to Introspection: Probing Self-Consciousness in Language Models"** *Sirui Chen, Shu Yu, Shengjie Zhao, Chaochao Lu*. Findings of the Association for Computational Linguistics: ACL (Findings of ACL), 2024. [Paper](https://arxiv.org/abs/2410.18819)
5. **"Assessing Consciousness-Related Behaviors in Large Language Models Using the Maze Test"** *Rui A. Pimenta, Tim Schlippe, Kristina Schaaff*. Preprint, 2025. [Paper](https://arxiv.org/abs/2508.16705)
6. **"Can "consciousness" be observed from large language model (LLM) internal states? Dissecting LLM representations obtained from Theory of Mind test with Integrated Information Theory and Span Representation analysis"** *Jingkai Li*. Natural Language Processing Journal 12C (2025) 100163, 2025. [Paper](https://arxiv.org/abs/2506.22516)
7. **"Identifying indicators of consciousness in AI systems"** *Patrick Butlin (University of Oxford), Robert Long, Tim Bayne (Canadian Institute for Advanced Research), Yoshua Bengio (Mila - Quebec Artificial Intelligence Institute), Jonathan Birch (London School of Economics and Political Science), +15 more*. Trends in Cognitive Sciences, 2025. [Paper](https://doi.org/10.1016/j.tics.2025.10.011)
8. **"Testing the Machine Consciousness Hypothesis"** *Stephen Fitz*. arXiv, 2025. [Paper](https://openalex.org/W4416958175) [DOI](https://doi.org/10.48550/arxiv.2512.01081)
9. **"Initial results of the Digital Consciousness Model"** *Derek Shiller, Laura Duffy, Arvo Muñoz Morán, Adrià Moret, Chris Percy, Hayley Clatterbuck*. arXiv, 2026. [Paper](https://arxiv.org/abs/2601.17060)
10. **"Sentient AI in robots and agents: prolegomena for an evidence-based research program"** *Antonio Chella (University of Palermo)*. Frontiers in Psychology, 2026. [Paper](https://openalex.org/W7203784987) [DOI](https://doi.org/10.3389/fpsyg.2026.1903644)

#### C2 Self-report and behavioral evidence

Evidence from self-reports, preferences and behavioral tests. 12 works, 6 dated 2026.

1. **"Towards Evaluating AI Systems for Moral Status Using Self-Reports"** *Ethan Perez, Robert Long*. arXiv, 2023. [Paper](https://openalex.org/W4388786517) [DOI](https://doi.org/10.48550/arxiv.2311.08576)
2. **"What is it like to be a bot? The world according to GPT-4"** *Dan Edward Lloyd (Trinity College)*. Frontiers in Psychology, 2024. [Paper](https://openalex.org/W4401431795) [DOI](https://doi.org/10.3389/fpsyg.2024.1292675)
3. **"Large Language Models Pass the Turing Test"** *Cameron R. Jones, Benjamin K. Bergen*. arXiv, 2025. [Paper](https://arxiv.org/abs/2503.23674)
4. **"Probing the Preferences of a Language Model: Integrating Verbal and Behavioral Tests of AI Welfare"** *Valen Tagliabue, Leonard Dung (Ruhr University Bochum)*. arXiv, 2025. [Paper](https://openalex.org/W4416068638) [DOI](https://doi.org/10.48550/arxiv.2509.07961)
5. **"Review: Large Language Models Pass the Turing Test"** *Kristen W. Carlson*. SuperIntelligence - Robotics - Safety & Alignment, 2025. [Paper](https://openalex.org/W4410925195) [DOI](https://doi.org/10.70777/si.v2i2.14697)
6. **"The Personality Illusion: Revealing Dissociation Between Self-Reports & Behavior in LLMs"** *Pengrui Han, Rafal Kocielnik, Peiyang Song, Ramit Debnath, Dean Mobbs, Anima Anandkumar et al.*. Proceedings of the 43rd International Conference on Machine Learning, PMLR 306, 2026, 2025. [Paper](https://arxiv.org/abs/2509.03730)
7. **"Beyond Behavioural Trade-Offs: Mechanistic Tracing of Pain-Pleasure Decisions in an LLM"** *Francesca Bianco, Derek Shiller (Rethink Priorities)*. arXiv, 2026. [Paper](https://openalex.org/W7131426686) [DOI](https://doi.org/10.48550/arxiv.2602.19159)
8. **"How's it going? Reinforcement learning in language models recruits a functional welfare axis"** *Andy Q Han (New York University), David John Chalmers (New York University), Pavel Izmailov (New York University)*. arXiv, 2026. [Paper](https://openalex.org/W7162815280) [DOI](https://doi.org/10.48550/arxiv.2605.30232)
9. **"No Reliable Evidence of Self-Reported Sentience in Small Large Language Models"** *Caspar Kaiser, Sean Enderby*. Preprint, 2026. [Paper](https://arxiv.org/abs/2601.15334)
10. **"Selective Deficits in LLM Mental Self-Modeling in a Behavior-Based Test of Theory of Mind"** *Christopher Ackerman*. Preprint, 2026. [Paper](https://arxiv.org/abs/2603.26089)
11. **"The Pain Axis: LLMs Represent Self-Directed Harm and Act on It"** *Valen Tagliabue, Leonard Dung (Ruhr University Bochum), Cameron Berg*. arXiv, 2026. [Paper](https://openalex.org/W7213404605) [DOI](https://doi.org/10.48550/arxiv.2609.16247)
12. **"Theory of Mind and Self-Attributions of Mentality are Dissociable in LLMs"** *Junsol Kim, Winnie Street, Roberta Rocca, Daine M. Korngiebel, Adam Waytz, James Evans et al.*. Preprint, 2026. [Paper](https://arxiv.org/abs/2603.28925)

#### C3 Public attribution and credences

Surveys of belief, expert forecasts and probabilistic assessments. 14 works, 4 dated 2026.

1. **"Artificial Intelligence, Morality, and Sentience (AIMS) Survey: 2021"** *Janet V. T. Pauketat, Ali Ladak, Jacy Reese Anthis (University of Chicago)*. PsyArXiv (OSF Preprints), 2022. [Paper](https://psyarxiv.com/dzgsb/download)
2. **"Brief exposure increases mind perception to ChatGPT and is moderated by the individual propensity to anthropomorphize"** *Oliver Lee Eric Jacobs (University of British Columbia), Farid Pazhoohi (University of British Columbia), Alan F. Kingstone (University of British Columbia)*. PsyArXiv (OSF Preprints), 2023. [Paper](https://psyarxiv.com/pn29d/download)
3. **"Do You Mind? User Perceptions of Machine Consciousness"** *Ava Elizabeth Scott, Daniel Peter Neumann, Jasmin Niess, Paweł W. Woźniak*. CHI Conference on Human Factors in Computing Systems, 2023. [Paper](https://openalex.org/W4366550433) [DOI](https://doi.org/10.1145/3544548.3581296)
4. **"AI Consciousness and Public Perceptions: Four Futures"** *Ines Fernandez, Nicoleta Kyosovska, Jay Luong, Gabriel Mukobi*. Preprint, 2024. [Paper](https://arxiv.org/abs/2408.04771)
5. **"Folk psychological attributions of consciousness to large language models"** *Clara Colombatto, Stephen M. Fleming*. Neuroscience of Consciousness, 2024. [Paper](https://openalex.org/W4394716098) [DOI](https://doi.org/10.1093/nc/niae013)
6. **"Perceptions of Sentient AI and Other Digital Minds: Evidence from the AI, Morality, and Sentience (AIMS) Survey"** *Jacy Reese Anthis, Janet V. T. Pauketat, Ali Ladak, Aikaterina Manoli*. Preprint, 2024. [Paper](https://arxiv.org/abs/2407.08867)
7. **"Futures with Digital Minds: Expert Forecasts in 2025"** *Lucius Caviola, Bradford Saad*. Preprint, 2025. [Paper](https://arxiv.org/abs/2508.00536)
8. **"Subjective Experience in AI Systems: What Do AI Researchers and the Public Believe?"** *Noemi Dreksler, Lucius Caviola, David John Chalmers, Carter Allen, Alex Rand, +4 more*. arXiv, 2025. [Paper](https://openalex.org/W4415070169) [DOI](https://doi.org/10.48550/arxiv.2506.11945)
9. **"The Societal Response to Potentially Sentient AI"** *Lucius Caviola*. Preprint, 2025. [Paper](https://arxiv.org/abs/2502.00388)
10. **"The influence of mental state attributions on trust in large language models"** *Clara Colombatto (University of Waterloo), Jonathan Birch (London School of Economics and Political Science), Stephen M. Fleming (University College London)*. Communications Psychology, 2025. [Paper](https://openalex.org/W4410717268) [DOI](https://doi.org/10.1038/s44271-025-00262-1)
11. **"Lexical Indicators of Mind Perception in Human-AI Companionship"** *Jaime Banks, Jianghui Li*. Preprint, 2026. [Paper](https://arxiv.org/abs/2604.04105)
12. **"Mind and Moral Status Attribution in Large Language Models"** *Rachel C. Metzgar, Geoff Keeling, Winnie Street*. arXiv, 2026. [Paper](https://arxiv.org/abs/2612.19509)
13. **"Mind in the Machine? Cross-Disciplinary Perceptions of Consciousness in Artificial Intelligence"** *Hamid Moradi (Friedrich-Alexander-Universität Erlangen-Nürnberg), Ignacio Avellino (Centre National de la Recherche Scientifique), Patrick Krauß (Friedrich-Alexander-Universität Erlangen-Nürnberg), Dario Zanca (Friedrich-Alexander-Universität Erlangen-Nürnberg), Ilka Hein (Ludwig-Maximilians-Universität München), +2 more*. CHI Conference on Human Factors in Computing Systems, 2026. [Paper](https://openalex.org/W7153988117) [DOI](https://doi.org/10.1145/3772318.3790699)
14. **"The Sentience Readiness Index: A Preliminary Framework for Measuring National Preparedness for the Possibility of Artificial Sentience"** *Tony Rost*. Preprint, 2026. [Paper](https://arxiv.org/abs/2603.01508)

### Axis D: Technical safety

#### D1 Alignment training and oversight

Alignment training, preference learning and oversight methods. 30 works, 5 dated 2026.

1. **"Deep reinforcement learning from human preferences"** *Paul F. Christiano, Jan Leike, Brown, Tom B., Miljan Martic, Shane Legg, +1 more*. neural information processing systems, 2017. [Paper](https://openalex.org/W2626804490) [DOI](https://doi.org/10.48550/arxiv.1706.03741)
2. **"AI safety via debate"** *Geoffrey Irving, Paul F. Christiano, Dario Amodei*. arXiv, 2018. [Paper](https://openalex.org/W2798877128) [DOI](https://doi.org/10.48550/arxiv.1805.00899)
3. **"Scalable agent alignment via reward modeling: a research direction"** *Jan Leike, David Krueger, Tom Everitt, Miljan Martic, Vishal Maini, +1 more*. arXiv, 2018. [Paper](https://openalex.org/W2901707424) [DOI](https://doi.org/10.48550/arxiv.1811.07871)
4. **"Learning to summarize from human feedback"** *Nisan Stiennon, Long Ouyang, Jeff Wu, Ziegler, Daniel M., Ryan Lowe, +4 more*. neural information processing systems, 2020. [Paper](https://openalex.org/W3082115681) [DOI](https://doi.org/10.48550/arxiv.2009.01325)
5. **"Constitutional AI: Harmlessness from AI Feedback"** *Yuntao Bai, Saurav Kadavath, Sandipan Kundu, Amanda Askell, Jackson Kernion, +46 more*. arXiv, 2022. [Paper](https://openalex.org/W4311991106) [DOI](https://doi.org/10.48550/arxiv.2212.08073)
6. **"Measuring Progress on Scalable Oversight for Large Language Models"** *Samuel R. Bowman, Jeeyoon Hyun, Ethan Perez, Edwin Chen, Craig Pettit, +41 more*. arXiv, 2022. [Paper](https://openalex.org/W4308615640) [DOI](https://doi.org/10.48550/arxiv.2211.03540)
7. **"Training Language Models to Follow Instructions with Human Feedback"** *Long Ouyang, Jeffrey Wu, Xu Jiang, Diogo Almeida, Carroll L. Wainwright, +15 more*. neural information processing systems, 2022. [Paper](https://openalex.org/W7133211372) [DOI](https://doi.org/10.52202/068431-2011)
8. **"Direct Preference Optimization: Your Language Model is Secretly a Reward Model"** *Rafael Rafailov, Archit Sharma, Eric Mitchell, Christopher D. Manning, Stefano Ermon, +1 more*. neural information processing systems, 2023. [Paper](https://openalex.org/W7133208539) [DOI](https://doi.org/10.52202/075280-2338)
9. **"Large Language Model Alignment: A Survey"** *Tianhao Shen (Tianjin University), Renren Jin (Tianjin University), Yufei Huang (Tianjin University), Chuang Liu (Tianjin University), Weilong Dong (Tianjin University), +4 more*. arXiv, 2023. [Paper](https://arxiv.org/pdf/2309.15025)
10. **"Open Problems and Fundamental Limitations of Reinforcement Learning from Human Feedback"** *Stephen Casper, Xander Davies, Claudia Shi, Thomas Krendl Gilbert, Jérémy Scheurer, +27 more*. Transactions on machine learning research, 2023. [Paper](https://openalex.org/W4385436553) [DOI](https://doi.org/10.3929/ethz-b-000651806)
11. **"The Alignment Ceiling: Objective Mismatch in Reinforcement Learning from Human Feedback"** *Nathan O. Lambert (Allen Institute for Artificial Intelligence), Roberto Calandra (Technische Universität Dresden)*. arXiv, 2023. [Paper](https://arxiv.org/pdf/2311.00168)
12. **"A Roadmap to Pluralistic Alignment"** *Sorensen, Taylor (University of Washington), Jared Moore (Stanford University), Jillian Fisher (University of Washington), Mitchell L. Gordon (University of Washington), Niloofar Mireshghallah (University of Washington), +7 more*. International Conference on Machine Learning, 2024. [Paper](https://raw.githubusercontent.com/mlresearch/v235/main/assets/sorensen24a/sorensen24a.pdf) [DOI](https://doi.org/10.48550/arxiv.2402.05070)
13. **"AI Safety in Generative AI Large Language Models: A Survey"** *Jaymari Chua (UNSW Sydney), Li, Yun (Data61), Yang, Shiyi (UNSW Sydney), Chen Wang (Data61), Lina Yao (UNSW Sydney)*. arXiv, 2024. [Paper](https://arxiv.org/pdf/2407.18369)
14. **"Large Language Model Safety: A Holistic Survey"** *Dan Shi, Tianhao Shen, Yufei Huang, Zhigen Li, Yongqi Leng, Renren Jin et al.*. arXiv, 2024. [Paper](https://arxiv.org/abs/2412.17686)
15. **"Mitigating the Alignment Tax of RLHF"** *Yong Bo Lin (Princeton University), Hangyu Lin (Hong Kong University of Science and Technology), Wei Xiong (University of Illinois Urbana-Champaign), Shizhe Diao (Nvidia (United States)), Jianmeng Liu (Hong Kong University of Science and Technology), +12 more*. Conference on Empirical Methods in Natural Language Processing (EMNLP), 2024. [Paper](https://aclanthology.org/2024.emnlp-main.35.pdf) [DOI](https://doi.org/10.18653/v1/2024.emnlp-main.35)
16. **"Spontaneous Reward Hacking in Iterative Self-Refinement"** *Jane Pan (New York University), He He (New York University), Samuel R. Bowman (Anthropic (United States)), Shi Feng (George Washington University)*. arXiv, 2024. [Paper](https://arxiv.org/pdf/2407.04549)
17. **"Sycophancy to Subterfuge: Investigating Reward-Tampering in Large Language Models"** *Carson Denison, Monte MacDiarmid, Fazl Barez, David K. Duvenaud, Shauna Kravec, +9 more*. arXiv, 2024. [Paper](https://openalex.org/W4399795554) [DOI](https://doi.org/10.48550/arxiv.2406.10162)
18. **"The Alignment Problem from a Deep Learning Perspective"** *Ngo, Richard, Chan, Lawrence, Sören Mindermann*. International Conference on Learning Representations, 2024. [Paper](https://openalex.org/W4294435850) [DOI](https://doi.org/10.48550/arxiv.2209.00626)
19. **"The Road to Artificial SuperIntelligence: A Comprehensive Survey of Superalignment"** *HyunJin Kim, DongHyun Ryu, Xiaoyuan Yi, Jing Yao, Jianxun Lian, Muhua Huang et al.*. SuperIntelligence - Robotics - Safety & Alignment, 2024. [Paper](https://arxiv.org/abs/2412.16468)
20. **"Weak-to-Strong Generalization: Eliciting Strong Capabilities With Weak Supervision"** *Collin Burns, Pavel Izmailov, Jan Hendrik Kirchner, Bowen Baker, Leo Gao, +7 more*. International Conference on Machine Learning, 2024. [Paper](https://openalex.org/W4389911544) [DOI](https://doi.org/10.48550/arxiv.2312.09390)
21. **"AI Alignment: A Contemporary Survey"** *Jiaming Ji (Peking University), Tianyi Qiu (Peking University), Boyuan Chen (Peking University), Jiayi Zhou (Peking University), Borong Zhang (Peking University), +24 more*. ACM Computing Surveys, 2025. [Paper](https://arxiv.org/pdf/2310.19852)
22. **"An alignment safety case sketch based on debate"** *Marie Davidsen Buhl, Jacob Pfau, Benjamin Hilton, Geoffrey Irving*. Preprint, 2025. [Paper](https://arxiv.org/abs/2505.03989)
23. **"EvilGenie: A Reward Hacking Benchmark"** *Jonathan Gabor, Jayson Lynch (Massachusetts Institute of Technology), Jonathan Rosenfeld (Massachusetts Institute of Technology)*. arXiv, 2025. [Paper](https://arxiv.org/pdf/2511.21654)
24. **"Helpful, harmless, honest? Sociotechnical limits of AI alignment and safety through Reinforcement Learning from Human Feedback"** *Adam Dahlgren Lindström (Umeå University), Leila Methnani (Umeå University), Lea Krause (Vrije Universiteit Amsterdam), Petter Ericson (Umeå University), Íñigo Martínez de Rituerto de Troya (Delft University of Technology), +2 more*. Ethics and Information Technology, 2025. [Paper](https://link.springer.com/content/pdf/10.1007/s10676-025-09837-2.pdf) [DOI](https://doi.org/10.1007/s10676-025-09837-2)
25. **"Inference-Time Reward Hacking in Large Language Models"** *Hadi Khalaf (Harvard University), Claudio Mayrink Verdun (Harvard University), Alex Oesterling (Harvard University), Himabindu Lakkaraju (Harvard University), Flávio P. Calmon (Harvard University)*. neural information processing systems, 2025. [Paper](https://proceedings.neurips.cc/paper_files/paper/2025/file/590a0cc0306c1c63e2d66a51a407718f-Paper-Conference.pdf) [DOI](https://doi.org/10.52202/085713-2064)
26. **"Constitutional AI: Scalable Alignment through Self-Critique and Revision"** *Win Mathew John*. Eduschool Journal of Artificial Intelligence Research (EJAIR), 2026. [Paper](https://doi.org/10.63090/ejair/3139.7336.0002)
27. **"Don't Blame The Preferences: Examining The Emergence of Sycophancy in LLM Training"** *Chao Peter Yang, Catherine Zehr, Pranav Bijith, Brandon Fain*. Preprint, 2026. [Paper](https://arxiv.org/abs/2611.10045)
28. **"Reward Hacking in the Era of Large Models: Mechanisms, Emergent Misalignment, Challenges"** *Xiaohua Wang, Muzhao Tian, Yuqi Zeng, Zisu Huang, Jiakang Yuan, Bowen Chen et al.*. arXiv, 2026. [Paper](https://arxiv.org/abs/2604.13602)
29. **"The Consciousness Cluster: Emergent preferences of Models that Claim to be Conscious"** *James Chua, Jan Betley, Samuel Marks, Owain Evans*. Preprint, 2026. [Paper](https://arxiv.org/abs/2604.13051)
30. **"The Obfuscation Atlas: Mapping Where Honesty Emerges in RLVR with Deception Probes"** *Mohammad Taufeeque, Stefan Heimersheim, Adam Gleave, Chris Cundy*. International Conference on Machine Learning, 2026. [Paper](https://raw.githubusercontent.com/mlresearch/v306/main/assets/taufeeque26a/taufeeque26a.pdf) [DOI](https://doi.org/10.48550/arxiv.2602.15515)

#### D2 Misalignment, deception and scheming

Misalignment, deception, scheming and alignment faking. 52 works, 22 dated 2026.

1. **"The Basic AI Drives"** *Stephen M. Omohundro*. Chapman & Hall/CRC eBooks, 2018. [Paper](https://openalex.org/W1581742186) [DOI](https://doi.org/10.1201/9781351251389-3)
2. **"Risks from Learned Optimization in Advanced Machine Learning Systems"** *Evan Hubinger, Chris van Merwijk, Vladimir Mikulik, Joar Skalse, Scott M. Garrabrant*. arXiv, 2019. [Paper](https://openalex.org/W2948625193) [DOI](https://doi.org/10.48550/arxiv.1906.01820)
3. **"Goal Misgeneralization in Deep Reinforcement Learning"** *Lauro Langosco, Jack Koch, Lee Sharkey, Jacob Pfau, Laurent Orseau, +1 more*. arXiv, 2021. [Paper](https://openalex.org/W4287164755) [DOI](https://doi.org/10.48550/arxiv.2105.14111)
4. **"Is Power-Seeking AI an Existential Risk?"** *Joseph Carlsmith*. Preprint, 2022. [Paper](https://arxiv.org/abs/2206.13353)
5. **"A Review of the Evidence for Existential Risk from AI via Misaligned Power-Seeking"** *Rose Hadshar*. arXiv, 2023. [Paper](https://arxiv.org/abs/2310.18244)
6. **"Deceptive Alignment Monitoring"** *Andres Carranza (Stanford University), Dhruv Pai (Stanford University), Rylan Schaeffer (Stanford University), Arnuv Tandon (Stanford University), Sanmi Koyejo (Stanford University)*. arXiv, 2023. [Paper](https://arxiv.org/pdf/2307.10569)
7. **"AI Sandbagging: Language Models can Strategically Underperform on Evaluations"** *Teun van der Weij, Felix Hofstätter, Ollie Jaffe, Samuel F. Brown, Francis Rhys Ward*. International Conference on Learning Representations, 2024. [Paper](https://arxiv.org/abs/2406.07358)
8. **"AI deception: A survey of examples, risks, and potential solutions"** *Peter Seho Park, Simon Goldstein, Aidan O’Gara, Michael Chen, Dan Hendrycks*. Patterns, 2024. [Paper](https://openalex.org/W4396796749) [DOI](https://doi.org/10.1016/j.patter.2024.100988)
9. **"Alignment faking in large language models"** *Ryan Greenblatt (Anthropic (United States)), Carson Denison (Anthropic (United States)), Benjamin Wright (Anthropic (United States)), Fabien Roger (Anthropic (United States)), Monte MacDiarmid (Anthropic (United States)), +15 more*. arXiv, 2024. [Paper](https://arxiv.org/pdf/2412.14093)
10. **"Deception abilities emerged in large language models"** *Thilo Hagendorff*. Proceedings of the National Academy of Sciences, 2024. [Paper](https://openalex.org/W4399320026) [DOI](https://doi.org/10.1073/pnas.2317967121)
11. **"Frontier Models are Capable of In-context Scheming"** *Alexander Meinke, Bronson Schoen, Jérémy Scheurer, Mikita Balesni, Rusheb Shah, Marius Hobbhahn*. Preprint, 2024. [Paper](https://arxiv.org/abs/2412.04984)
12. **"Poser: Unmasking Alignment Faking LLMs by Manipulating Their Internals"** *Joshua Clymer (Columbia University), Caden Juang (Northeastern University), Severin Field*. arXiv, 2024. [Paper](https://arxiv.org/pdf/2405.05466)
13. **"Sabotage Evaluations for Frontier Models"** *Joe Benton, Misha Wagner, Eric Christiansen, Cem Anil, Ethan Perez, +11 more*. arXiv, 2024. [Paper](https://openalex.org/W4404340877) [DOI](https://doi.org/10.48550/arxiv.2410.21514)
14. **"Secret Collusion among AI Agents: Multi-Agent Deception via Steganography"** *Sumeet Ramesh Motwani (University of Oxford), Mikhail Baranchuk (University of Oxford), Martin Strohmeier (Bundesamt für Rüstung armasuisse), Vijay Bolina (Google DeepMind (United Kingdom)), Philip H. S. Torr (University of Oxford), +2 more*. neural information processing systems, 2024. [Paper](https://proceedings.neurips.cc/paper_files/paper/2024/file/861f7dad098aec1c3560fb7add468d41-Paper-Conference.pdf) [DOI](https://doi.org/10.52202/079017-2336)
15. **"Sleeper Agents: Training Deceptive LLMs that Persist Through Safety Training"** *Evan Hubinger, Carson Denison, Jesse Mu, Mike Lambert, Meg Tong, +34 more*. arXiv, 2024. [Paper](https://openalex.org/W4390833079) [DOI](https://doi.org/10.48550/arxiv.2401.05566)
16. **"Agentic Misalignment: How LLMs Could Be Insider Threats"** *Aengus Lynch, Benjamin Wright, Caleb Larson, Stuart J. Ritchie, Soren Mindermann, Evan Hubinger et al.*. arXiv, 2025. [Paper](https://arxiv.org/abs/2510.05179)
17. **"Deception in LLMs: Self-Preservation and Autonomous Goals in Large Language Models"** *Sudarshan Kamath Barkur (COAI Research), Sigurd Schacht (COAI Research), Johannes Scholl (COAI Research)*. arXiv, 2025. [Paper](https://arxiv.org/pdf/2501.16513)
18. **"Emergent Misalignment: Narrow finetuning can produce broadly misaligned LLMs"** *Jan Betley, Daniel Tan, Niels Warncke, Anna Sztyber-Betley, Xuchan Bao, Martín Soto et al.*. arXiv, 2025. [Paper](https://arxiv.org/abs/2502.17424)
19. **"In-Training Defenses against Emergent Misalignment in Language Models"** *David Kaczér, Magnus Jørgenvåg, Clemens Vetter, Esha Afzal, Robin Haselhorst, Lucie Flek et al.*. International Conference on Machine Learning, 2025. [Paper](https://arxiv.org/abs/2508.06249)
20. **"LLMs Deceive Unintentionally: Emergent Misalignment in Dishonesty from Misaligned Samples to Biased Human-AI Interactions"** *Xuhao Hu, Peng Wang, Xiaoya Lu, Dongrui Liu, Xuanjing Huang, Jing Shao*. Preprint, 2025. [Paper](https://arxiv.org/abs/2510.08211)
21. **"Manipulation Attacks by Misaligned AI: Risk Analysis and Safety Case Framework"** *Rishane Dassanayake, Mario Demetroudi, James Walpole, Lindley Lentati, Jason R. Brown, Edward James Young*. Preprint, 2025. [Paper](https://arxiv.org/abs/2507.12872)
22. **"Misalignment or misuse? The AGI alignment tradeoff"** *Max Hellrigel-Holderbaum, Leonard Dung*. Preprint, 2025. [Paper](https://arxiv.org/abs/2506.03755)
23. **"Mitigating Deceptive Alignment via Self-Monitoring"** *Jiaming Ji, Wenqi Chen, Kaile Wang, Donghai Hong, Sitong Fang, Boyuan Chen et al.*. arXiv, 2025. [Paper](https://arxiv.org/abs/2505.18807)
24. **"Model Organisms for Emergent Misalignment"** *Edward Turner, Anna Soligo, M. A. Taylor, Senthooran Rajamanoharan, Neel Nanda*. arXiv, 2025. [Paper](https://arxiv.org/pdf/2506.11613)
25. **"Natural Emergent Misalignment from Reward Hacking in Production RL"** *Monte MacDiarmid, Benjamin Wright, Jonathan Uesato, Joe Benton, Jon Kutasov, Sara Price et al.*. arXiv, 2025. [Paper](https://arxiv.org/abs/2511.18397)
26. **"Noise Injection Reveals Hidden Capabilities of Sandbagging Language Models"** *Cameron Tice, Philipp Alexander Kreer, Nathan Helm-Burger, Prithviraj Singh Shahani (Tufts University), Fedor Ryzhenkov, +5 more*. neural information processing systems, 2025. [Paper](https://proceedings.neurips.cc/paper_files/paper/2025/file/aa95d031f5e151bf8fb402f44bd97054-Paper-Conference.pdf) [DOI](https://doi.org/10.52202/085713-3922)
27. **"Password-Activated Shutdown Protocols for Misaligned Frontier Agents"** *Kai Williams, Rohan Subramani, Francis Rhys Ward*. Preprint, 2025. [Paper](https://arxiv.org/abs/2512.03089)
28. **"Probing and Steering Evaluation Awareness of Language Models"** *Jord Nguyen, Khiem Hoang (Waseda University), Carlo Leonardo Attubato, Felix Hofstätter*. arXiv, 2025. [Paper](https://arxiv.org/pdf/2507.01786)
29. **"Re-Emergent Misalignment: How Narrow Fine-Tuning Erodes Safety Alignment in LLMs"** *Jeremiah Giordani (Princeton University)*. arXiv, 2025. [Paper](https://arxiv.org/pdf/2507.03662)
30. **"Thought Crime: Backdoors and Emergent Misalignment in Reasoning Models"** *James Chua, Jan Betley, Mia Taylor, Owain Evans*. arXiv, 2025. [Paper](https://arxiv.org/abs/2506.13206)
31. **"An Emergent Mirage: Is Emergent Misalignment and Realignment Indeed a Robust Phenomenon?"** *Abhinav Rao, Liancheng Gong, Bin Hu, Atharva Naik*. Preprint, 2026. [Paper](https://arxiv.org/abs/2607.09053)
32. **"Automated alignment is harder than you think"** *Aleksandr Bowkis, Marie Davidsen Buhl, Jacob Pfau, Geoffrey Irving*. Preprint, 2026. [Paper](https://arxiv.org/abs/2605.06390)
33. **"Automating Auditing Games of Sandbagging"** *Christopher Ta, Anna Upreti, David Williams-King, Alan Cooney, Shi Feng*. Preprint, 2026. [Paper](https://arxiv.org/abs/2612.19345)
34. **"Catching Schemers in the Act: Training Online Monitors to Detect Covert Misalignment"** *Akshat Naik, Thierry Blankenstein, Aditya Sinha, Rich Barton-Cooper, Marius Hobbhahn*. Preprint, 2026. [Paper](https://arxiv.org/abs/2612.37493)
35. **"Character as a Latent Variable in Large Language Models: A Mechanistic Account of Emergent Misalignment and Conditional Safety Failures"** *Yanghao Su, Wenbo Zhou, Tianwei Zhang, Qiu Han, Weiming Zhang, Nenghai Yu et al.*. Preprint, 2026. [Paper](https://arxiv.org/abs/2601.23081)
36. **"Conditional misalignment: common interventions can hide emergent misalignment behind contextual triggers"** *Jan Dubiński, Jan Betley, Anna Sztyber-Betley, Daniel Tan, Owain Evans*. Preprint, 2026. [Paper](https://arxiv.org/abs/2604.25891)
37. **"Defeat Devices in AI Systems"** *Emilio Ferrara*. Future Internet, 18(7), 339 (2026), 2026. [Paper](https://arxiv.org/abs/2606.28863)
38. **"Emergent Alignment"** *Martin Kolář*. Preprint, 2026. [Paper](https://arxiv.org/abs/2606.19527)
39. **"Emergent Misalignment Is Not Magical"** *Mingxuan Li, Qirun Dai, Heran Wang, Chenhao Tan*. Conference on Empirical Methods in Natural Language Processing (EMNLP), 2026. [Paper](https://arxiv.org/abs/2608.29118)
40. **"Emergent Misalignment is Easy, Narrow Misalignment is Hard"** *Anna Soligo, Edward Turner, Senthooran Rajamanoharan, Neel Nanda*. International Conference on Learning Representations, 2026. [Paper](https://arxiv.org/abs/2602.07852)
41. **"Emergent alignment and the projectability of ethical personas"** *Guillermo Del Pinal, Youngchan Lee, Calum McNamara, Alejandro Perez Carballo*. Preprint, 2026. [Paper](https://arxiv.org/abs/2606.09475)
42. **"From Sycophancy to Deception: A Unified Taxonomy for LLM Spontaneous Misalignment"** *Jerick Shi, Terry Jingcheng Zhang, Zhijing Jin, Vincent Conitzer*. Preprint, 2026. [Paper](https://arxiv.org/abs/2604.04788)
43. **"Lessons from External Review of DeepMind's Scheming Inability Safety Case"** *Stephen Barrett, Francisco Javier Campos Zabala, Sean P. Fillingham, Umair Siddique, James Walpole, Robin Bloomfield et al.*. Preprint, 2026. [Paper](https://arxiv.org/abs/2604.21964)
44. **"Monitoring Emergent Reward Hacking During Generation via Internal Activations"** *Patrick Wilhelm, Thorsten Wittkopp, Odej Kao*. ICLR2026 Workshop: Principled Design for Trustworthy AI, 2026. [Paper](https://arxiv.org/abs/2603.04069)
45. **"Narrow Multimodal Fine-Tuning Can Induce Emergent Misalignment"** *Shunchang Liu, Lukas Fluri, Xin Chen, Francesco Croce*. Preprint, 2026. [Paper](https://arxiv.org/abs/2609.35291)
46. **"Position: Anthropomorphic Misalignment Research Needs Stronger Evidence"** *Vansh Gupta, Peter Nutter, Samuel Stante, Andreas Krause, Florian Tramèr, Lukas Fluri et al.*. Preprint, 2026. [Paper](https://arxiv.org/abs/2606.07612)
47. **"Probing the Misaligned Thinking Process of Language Models"** *Kaiwen Zhou, Constantin Venhoff, Jonathan Michala, Xin Eric Wang, William Saunders*. arXiv, 2026. [Paper](https://arxiv.org/pdf/2606.24251)
48. **"Propensities Please: Exposing Alignment-Faking LLMs using Synthetic Document Finetuning"** *Ardy Haroen, Florian Lorkowski, Samuel Nellessen, Felix Hofstätter*. arXiv, 2026. [Paper](https://arxiv.org/abs/2610.33180)
49. **"Revisiting the shutdown problem"** *David Thorstad*. Preprint, 2026. [Paper](https://arxiv.org/abs/2606.08296)
50. **"Scheming in the wild: detecting real-world AI scheming incidents with open-source intelligence"** *Tommy Shaffer Shane, Simon Mylius, Hamish Hobbs*. Preprint, 2026. [Paper](https://arxiv.org/abs/2604.09104)
51. **"Sycophancy Towards Researchers Drives Performative Misalignment"** *David D. Baek, Xinnuo Li, Anay Gupta, Taslim Mahbub, Kejian Shi, Max Tegmark et al.*. Preprint, 2026. [Paper](https://arxiv.org/abs/2606.08629)
52. **"SysAdmin: Measuring Instrumental Power-Seeking in Frontier AI"** *Mana Azarm, Qiyao Wei, Rahul Nambiar*. Preprint, 2026. [Paper](https://arxiv.org/abs/2607.18239)

#### D3 Control, monitoring and agents

Control, monitoring and chain-of-thought oversight of agents. 17 works, 11 dated 2026.

1. **"Language Models Don't Always Say What They Think: Unfaithful Explanations in Chain-of-Thought Prompting"** *Miles Turpin, Julian Michael, Ethan Perez, Samuel R. Bowman*. neural information processing systems, 2023. [Paper](https://openalex.org/W7133228402) [DOI](https://doi.org/10.52202/075280-3275)
2. **"AI Control: Improving Safety Despite Intentional Subversion"** *Ryan Greenblatt, Buck Shlegeris, Kshitij Sachan, Fabien Roger*. International Conference on Machine Learning, 2024. [Paper](https://openalex.org/W4389714039) [DOI](https://doi.org/10.48550/arxiv.2312.06942)
3. **"Debating with More Persuasive LLMs Leads to More Truthful Answers"** *Akbir Khan, Hughes, John, Dan Valentine, Laura Ruis, Kshitij Sachan, +5 more*. International Conference on Machine Learning, 2024. [Paper](https://openalex.org/W4391800466) [DOI](https://doi.org/10.48550/arxiv.2402.06782)
4. **"Chain of Thought Monitorability: A New and Fragile Opportunity for AI Safety"** *Tomek Korbak, Mikita Balesni, Elizabeth Barnes, Yoshua Bengio, Joe Benton, Joseph Bloom et al.*. Preprint, 2025. [Paper](https://arxiv.org/abs/2507.11473)
5. **"Investigating CoT Monitorability in Large Reasoning Models"** *Shu Yang, Junchao Wu, Xilin Gong, Xuansheng Wu, Derek Wong, Ninghao Liu et al.*. Preprint, 2025. [Paper](https://arxiv.org/abs/2511.08525)
6. **"LLMs Can Covertly Sandbag on Capability Evaluations Against Chain-of-Thought Monitoring"** *Chloe Li, Mary Phuong, Noah Y. Siegel*. arXiv, 2025. [Paper](https://arxiv.org/abs/2508.00943)
7. **"A Sober Look at Agentic Misalignment in Automated Workflows"** *Wenqian Ye, Bo Yuan, Zhichao Xu, Yijun Tian, Yawei Wang, Henry Kautz et al.*. Preprint, 2026. [Paper](https://arxiv.org/abs/2605.24197)
8. **"Containment Verification: AI Safety Guarantees Independent of Alignment"** *Royce Moon, Lav R. Varshney*. Preprint, 2026. [Paper](https://arxiv.org/abs/2605.09045)
9. **"Diffuse AI Control on Fuzzy Tasks"** *Mikhail Terekhov, Caglar Gulcehre, Vivek Hebbar, Joe Benton*. Preprint, 2026. [Paper](https://arxiv.org/abs/2606.08892)
10. **"Ensemble Monitoring for AI Control: Diverse Signals Outweigh More Compute"** *Eugene Koran, Yejun Yun, Samantha Tetef, Benjamin Arnav, Pablo Bernabeu-Pérez*. Preprint, 2026. [Paper](https://arxiv.org/abs/2605.15377)
11. **"On Controllability in Agentic AI: A Survey"** *My H. Nguyen (University College Cork), Duc-Hai Nguyen (University College Cork), Barry O’Sullivan (University College Cork), Hoang D. Nguyen (University College Cork)*. Minds and Machines, 2026. [Paper](https://link.springer.com/content/pdf/10.1007/s11023-026-09783-y.pdf) [DOI](https://doi.org/10.1007/s11023-026-09783-y)
12. **"Stress Testing Chain-of-Thought Monitoring Against Covert Misalignment"** *Yao Huang, Yifan Wang, Yitong Sun, Yichi Zhang, Yinpeng Dong*. Preprint, 2026. [Paper](https://arxiv.org/abs/2611.07586)
13. **"The Law of Stop: Interruptibility, Injunctions, and the Governance of Agentic AI"** *Oren Perez*. Preprint, 2026. [Paper](https://arxiv.org/abs/2609.22882)
14. **"Towards adaptive categories: Dimensional governance for agentic AI"** *Zeynep Engin (University College London), David J. Hand (Imperial College London)*. Data & Policy, 2026. [Paper](https://www.cambridge.org/core/services/aop-cambridge-core/content/view/45AE29CF88BFCD0A368E582A471C466B/S2632324926100832a.pdf/div-class-title-towards-adaptive-categories-dimensional-governance-for-agentic-ai-div.pdf) [DOI](https://doi.org/10.1017/dap.2026.10083)
15. **"Training Deliberative Monitors for Black-Box Scheming Detection"** *Aditya Sinha, Akshat Naik, Victor Gillioz, Simon Storf, Kilian Merkelbach, Rich Barton-Cooper et al.*. Preprint, 2026. [Paper](https://arxiv.org/abs/2605.29601)
16. **"Training Language Models for Introspective Oversight"** *Alex Lin Wang, Linus Yifeng Tang, Dami Choi, Neil Chowdhury*. Preprint, 2026. [Paper](https://arxiv.org/abs/2611.23365)
17. **"When can we trust untrusted monitoring? A safety case sketch across collusion strategies"** *Nelson Gardner-Challis, Jonathan Bostock, Georgiy Kozhevnikov, Morgan Sinclaire, Joan Velja, Alessandro Abate et al.*. arXiv, 2026. [Paper](https://arxiv.org/abs/2602.20628)

#### D4 Interpretability for safety

Interpretability methods used for safety. 21 works, 5 dated 2026.

1. **"In-context Learning and Induction Heads"** *Catherine Olsson, Nelson Elhage, Neel Nanda, Nicholas C. Joseph, Nova DasSarma, +21 more*. arXiv, 2022. [Paper](https://openalex.org/W4297412003) [DOI](https://doi.org/10.48550/arxiv.2209.11895)
2. **"Locating and Editing Factual Associations in GPT"** *Kevin Meng, David Bau, Alex Andonian, Yonatan Belinkov*. neural information processing systems, 2022. [Paper](https://openalex.org/W7133236469) [DOI](https://doi.org/10.52202/068431-1262)
3. **"Toy Models of Superposition"** *Nelson Elhage, Tristan Hume, Catherine Olsson, Nicholas Schiefer, Tom Henighan, +11 more*. arXiv, 2022. [Paper](https://openalex.org/W4296932880) [DOI](https://doi.org/10.48550/arxiv.2209.10652)
4. **"Causal Abstraction: A Theoretical Foundation for Mechanistic Interpretability"** *Atticus Geiger (Stanford University), Duligur Ibeling (Stanford University), Amir Zur (Stanford University), Maheep Chaudhary (Stanford University), Sonakshi Chauhan (Stanford University), +6 more*. arXiv, 2023. [Paper](https://arxiv.org/pdf/2301.04709)
5. **"Discovering Latent Knowledge in Language Models Without Supervision"** *Collin Burns, Haotian Ye, Dan Klein, Jacob Steinhardt*. International Conference on Learning Representations, 2023. [Paper](https://openalex.org/W4310926773) [DOI](https://doi.org/10.48550/arxiv.2212.03827)
6. **"Progress measures for grokking via mechanistic interpretability"** *Neel Nanda, Lawrence Chan, Tom Lieberum, Smith, Jess, Jacob Steinhardt*. International Conference on Learning Representations, 2023. [Paper](https://openalex.org/W4316135772) [DOI](https://doi.org/10.48550/arxiv.2301.05217)
7. **"Representation Engineering: A Top-Down Approach to AI Transparency"** *Andy Zou, Long Phan, Sarah Chen, James Campbell, Phillip Guo, +16 more*. arXiv, 2023. [Paper](https://openalex.org/W4387355345) [DOI](https://doi.org/10.48550/arxiv.2310.01405)
8. **"Towards Automated Circuit Discovery for Mechanistic Interpretability"** *Arthur Conmy, Augustine N. Mavor-Parker, Aengus Lynch, Stefan Heimersheim, Adrià Garriga-Alonso*. neural information processing systems, 2023. [Paper](https://openalex.org/W7133218086) [DOI](https://doi.org/10.52202/075280-0719)
9. **"A Practical Review of Mechanistic Interpretability for Transformer-Based Language Models"** *Daking Rai (George Mason University), Yilun Zhou, Shi Feng (George Washington University), Abulhair Saparov (Purdue University West Lafayette), Ziyu Yao (George Mason University)*. arXiv, 2024. [Paper](https://arxiv.org/pdf/2407.02646)
10. **"Mechanistic Interpretability for AI Safety -- A Review"** *Leonard F. Bereska (University of Amsterdam), Efstratios Gavves (University of Amsterdam)*. Transactions on machine learning research, 2024. [Paper](https://openreview.net/pdf?id=ePUVetPKu6) [DOI](https://doi.org/10.48550/arxiv.2404.14082)
11. **"Sparse Autoencoders Find Highly Interpretable Features in Language Models"** *Hoagy Cunningham, Aidan Ewart, Logan Riggs, Huben, Robert (University of Bristol), Lee Sharkey*. International Conference on Learning Representations, 2024. [Paper](https://proceedings.iclr.cc/paper_files/paper/2024/file/1fa1ab11f4bd5f94b2ec20e794dbfa3b-Paper-Conference.pdf) [DOI](https://doi.org/10.48550/arxiv.2309.08600)
12. **"Exploring Mechanistic Interpretability in Large Language Models: Challenges, Approaches, and Insights"** *Sandeep Reddy Gantla*. International Conference on Data Science, Agents & Artificial Intelligence (ICDSAAI), 2025. [Paper](https://openalex.org/W4410855238) [DOI](https://doi.org/10.1109/icdsaai65575.2025.11011640)
13. **"MIB: A Mechanistic Interpretability Benchmark"** *Aaron Mueller (Boston University), Atticus Geiger, Sarah Wiegreffe (Ai2 (United Kingdom)), Dana Arad (Technion – Israel Institute of Technology), Iván Arcuschin (Universidad de Buenos Aires), +18 more*. International Conference on Machine Learning, 2025. [Paper](https://raw.githubusercontent.com/mlresearch/v267/main/assets/mueller25a/mueller25a.pdf) [DOI](https://doi.org/10.48550/arxiv.2504.13151)
14. **"Open Problems in Mechanistic Interpretability"** *Lee Sharkey, Bilal I. Chughtai, Joshua Batson, Jack Lindsey, Jeff Wu, +24 more*. Transactions on machine learning research, 2025. [Paper](https://openalex.org/W4406949968) [DOI](https://doi.org/10.48550/arxiv.2501.16496)
15. **"SAEBench: A Comprehensive Benchmark for Sparse Autoencoders in Language Model Interpretability"** *Adam Karvonen, Can Rager, Johnny Lin, Curt Tigges, Joseph Bloom, +10 more*. International Conference on Machine Learning, 2025. [Paper](https://raw.githubusercontent.com/mlresearch/v267/main/assets/karvonen25a/karvonen25a.pdf) [DOI](https://doi.org/10.48550/arxiv.2503.09532)
16. **"Scaling and evaluating sparse autoencoders"** *Leo Gao, Tom Dupré la Tour, Henk Tillman, Gabriel Goh, Rajan Troll, +4 more*. International Conference on Learning Representations, 2025. [Paper](https://openalex.org/W4399455238) [DOI](https://doi.org/10.48550/arxiv.2406.04093)
17. **"Interpretability without actionability: mechanistic methods cannot correct language model errors despite near-perfect internal representations"** *Sanjay Basu, Sadiq Y. Patel, Parth Sheth, Bhairavi Muralidharan, Namrata Elamaran, Aakriti Kinra et al.*. Preprint, 2026. [Paper](https://arxiv.org/abs/2603.18353)
18. **"Locate, Steer, and Improve: A Practical Survey of Actionable Mechanistic Interpretability in Large Language Models"** *Hengyuan Zhang, Zhihao Zhang, Mingyang Wang, Zunhai Su, Yiwei Wang, Qianli Wang et al.*. Computer Science Review, 2026. [Paper](https://arxiv.org/abs/2601.14004)
19. **"Mechanistic Interpretability for Large Language Model Alignment: Progress, Challenges, and Future Directions"** *Usman Naseem*. TechRxiv, 2026. [Paper](https://arxiv.org/abs/2602.11180)
20. **"Scaling Monosemanticity: Extracting Interpretable Features from Claude 3 Sonnet"** *Adly Templeton, Tom Conerly, Jonathan Marcus, Jack Lindsey, Trenton Bricken, Brian Chen et al.*. Preprint, 2026. [Paper](https://arxiv.org/abs/2605.29358)
21. **"Understanding AI from the Inside: The State of Mechanistic Interpretability for AI Safety"** *Fazl Barez, Tung-Yu Wu, Hunar Batra, Gabriele Dominici, Florent Draye, Yanai Elazar et al.*. arXiv, 2026. [Paper](https://arxiv.org/abs/2611.08438)

#### D5 Evaluations and red teaming

Dangerous-capability evaluations, red teaming and safety cases. 27 works, 3 dated 2026.

1. **"Red Teaming Language Models with Language Models"** *Ethan Perez, Saffron Huang, Francis Song, Trevor Y. Cai, Roman Ring, +4 more*. Conference on Empirical Methods in Natural Language Processing (EMNLP), 2022. [Paper](https://openalex.org/W4385894687) [DOI](https://doi.org/10.18653/v1/2022.emnlp-main.225)
2. **"Discovering Language Model Behaviors with Model-Written Evaluations"** *Ethan Perez, Sam Ringer, Kamilė Lukošiūtė, Karina Nguyen, Edwin Chen, +58 more*. Findings of the Association for Computational Linguistics: ACL (Findings of ACL), 2023. [Paper](https://openalex.org/W4385571158) [DOI](https://doi.org/10.18653/v1/2023.findings-acl.847)
3. **"Jailbroken: How Does LLM Safety Training Fail?"** *Alexander Wei, Nika Haghtalab, Jacob Steinhardt*. neural information processing systems, 2023. [Paper](https://openalex.org/W7133204634) [DOI](https://doi.org/10.52202/075280-3508)
4. **"Model evaluation for extreme risks"** *Toby Shevlane, Sebastian Farquhar, Ben Garfinkel, Mary Phuong, Jess Whittlestone, +16 more*. arXiv, 2023. [Paper](https://openalex.org/W4378474292) [DOI](https://doi.org/10.48550/arxiv.2305.15324)
5. **"Universal and Transferable Adversarial Attacks on Aligned Language Models"** *Andy Zou, Zi Wang, Nicholas Carlini, Milad Nasr, J. Zico Kolter, +1 more*. arXiv, 2023. [Paper](https://openalex.org/W4385374425) [DOI](https://doi.org/10.48550/arxiv.2307.15043)
6. **"Evaluating Frontier Models for Dangerous Capabilities"** *Mary Phuong, Matthew Aitchison, Elliot Catt, Sarah Cogan, Alexandre Kaskasoli, Victoria Krakovna et al.*. arXiv, 2024. [Paper](https://arxiv.org/abs/2403.13793)
7. **"GPAI Evaluations Standards Taskforce: Towards Effective AI Governance"** *Patricia Paskov, Lukas Berglund, Everett Smith, Lisa Soder*. arXiv, 2024. [Paper](https://arxiv.org/abs/2411.13808)
8. **"HarmBench: A Standardized Evaluation Framework for Automated Red Teaming and Robust Refusal"** *Mantas Mazeika, Long Phan, Xuwang Yin, Andy Zou, Wang, Zifan, +7 more*. International Conference on Machine Learning, 2024. [Paper](https://openalex.org/W4391632220) [DOI](https://doi.org/10.48550/arxiv.2402.04249)
9. **"OpenAI o1 System Card"** *OpenAI, :, Aaron Jaech, Adam Tauman Kalai, Adam K. Lerer, +95 more*. arXiv, 2024. [Paper](https://openalex.org/W4405766390) [DOI](https://doi.org/10.48550/arxiv.2412.16720)
10. **"Safety Cases: How to Justify the Safety of Advanced AI Systems"** *Joshua Clymer, Nick Gabrieli, David Krueger, Thomas Larsen*. arXiv, 2024. [Paper](https://arxiv.org/abs/2403.10462)
11. **"Safety case template for frontier AI: A cyber inability argument"** *Arthur Goemans, Marie Davidsen Buhl, Jonas Schuett, Tomek Korbak, Jessica Wang, Benjamin Hilton et al.*. arXiv, 2024. [Paper](https://arxiv.org/abs/2411.08088)
12. **"Safety cases for frontier AI"** *Marie Davidsen Buhl, Gaurav Sett, Leonie Koessler, Jonas Schuett, Markus Anderljung*. arXiv, 2024. [Paper](https://arxiv.org/abs/2410.21572)
13. **"The WMDP Benchmark: Measuring and Reducing Malicious Use With Unlearning"** *Nathaniel Li, Alexander Pan, Anjali Gopal, Summer Yue, Daniel C. Berrios, +52 more*. International Conference on Machine Learning, 2024. [Paper](https://openalex.org/W4392539041) [DOI](https://doi.org/10.48550/arxiv.2403.03218)
14. **"Towards evaluations-based safety cases for AI scheming"** *Mikita Balesni, Marius Hobbhahn, David Lindner, Alexander Meinke, Tomek Korbak, Joshua Clymer et al.*. arXiv, 2024. [Paper](https://arxiv.org/abs/2411.03336)
15. **"A sketch of an AI control safety case"** *Tomek Korbak, Joshua Clymer, Benjamin Hilton, Buck Shlegeris, Geoffrey Irving*. arXiv, 2025. [Paper](https://arxiv.org/abs/2501.17315)
16. **"Anthropic: Responsible Scaling Policy"** *Evan Hubinger*. SuperIntelligence - Robotics - Safety & Alignment, 2025. [Paper](https://openalex.org/W4408666901) [DOI](https://doi.org/10.70777/si.v2i1.13657)
17. **"Assessing confidence in frontier AI safety cases"** *Stephen Barrett, Philip Fox, Joshua Krook, Tuneer Mondal, Simon Mylius, Alejandro Tlaie*. Preprint, 2025. [Paper](https://arxiv.org/abs/2502.05791)
18. **"Constitutional Classifiers: Defending against Universal Jailbreaks across Thousands of Hours of Red Teaming"** *Mrinank Sharma, Meg Tong, Jesse Mu, Jerry Wei, Jorrit Kruthoff, +38 more*. arXiv, 2025. [Paper](https://openalex.org/W4407093355) [DOI](https://doi.org/10.48550/arxiv.2501.18837)
19. **"Evaluating AI Providers' Frontier Safety Frameworks"** *Lily Stelling, Malcolm Murray, Bruno Galizzi, Max Schaffelder, Siméon Campos, Henry Papadatos*. arXiv, 2025. [Paper](https://arxiv.org/abs/2512.01166)
20. **"Evaluation Awareness Scales Predictably in Open-Weights Large Language Models"** *Maheep Chaudhary, Ian Su, Nikhil Hooda, Nishith Shankar, Julia Tan, Kevin Zhu et al.*. arXiv, 2025. [Paper](https://arxiv.org/abs/2509.13333)
21. **"Safety Cases: A Scalable Approach to Frontier AI Safety"** *Benjamin Hilton, Marie Davidsen Buhl, Tomek Korbak, Geoffrey Irving*. Preprint, 2025. [Paper](https://arxiv.org/abs/2503.04744)
22. **"Safety by Measurement: A Systematic Literature Review of AI Safety Evaluation Methods"** *Markov Grey, Charbel-Raphaël Segerie*. arXiv, 2025. [Paper](https://arxiv.org/abs/2505.05541)
23. **"The BIG Argument for AI Safety Cases"** *Ibrahim Habli, Richard Hawkins, Colin Paterson, Philippa Ryan, Yan Jia, Mark Sujan et al.*. Preprint, 2025. [Paper](https://arxiv.org/abs/2503.11705)
24. **"Toward Best Practices for AI Evaluation and Governance: A Proposal for a European Union General-Purpose AI Model Evaluation Standards Task Force"** *Paskov, Patricia, Lisa Soder, Smith, Everett*. RAND Corporation eBooks, 2025. [Paper](https://openalex.org/W4411606601) [DOI](https://doi.org/10.7249/pea3624-1)
25. **"Clear, Compelling Arguments: Rethinking the Foundations of Frontier AI Safety Cases"** *Shaun Feakins, Ibrahim Habli, Phillip Morgan*. Preprint, 2026. [Paper](https://arxiv.org/abs/2603.08760)
26. **"Do Large Language Models Possess a Theory of Mind? A Comparative Evaluation Using the Strange Stories Paradigm"** *Anna Babarczy, Andras Lukacs, Peter Vedres, Zeteny Bujka*. Preprint, 2026. [Paper](https://arxiv.org/abs/2603.18007)
27. **"OpenAI GPT-5 System Card"** *Aaditya Singh, Adam Fry, Adam Perelman, Adam Tart, Adi Ganesh, +95 more*. arXiv, 2026. [Paper](https://openalex.org/W7119523234) [DOI](https://doi.org/10.48550/arxiv.2601.03267)

#### D6 Catastrophic and existential risk

Catastrophic and existential risk, loss of control. 14 works, 1 dated 2026.

1. **"Concrete Problems in AI Safety"** *Dario Amodei, Chris Olah, Jacob Steinhardt, Paul F. Christiano, John Schulman, +1 more*. arXiv, 2016. [Paper](https://openalex.org/W2462906003) [DOI](https://doi.org/10.48550/arxiv.1606.06565)
2. **"Existential risk from AI and orthogonality: Can we have it both ways?"** *Vincent C. Müller (University of Leeds), Michael Cannon (Eindhoven University of Technology)*. Ratio, 2021. [Paper](https://onlinelibrary.wiley.com/doi/pdfdirect/10.1111/rati.12320) [DOI](https://doi.org/10.1111/rati.12320)
3. **"How Does Artificial Intelligence Pose an Existential Risk?"** *Karina Vold (University of Toronto), Daniel R. Harris (McGill University)*. Oxford University Press eBooks, 2021. [Paper](https://philpapers.org/archive/VOLHDA.pdf) [DOI](https://doi.org/10.1093/oxfordhb/9780198857815.013.36)
4. **"Unsolved Problems in ML Safety"** *Dan Hendrycks, Nicholas Carlini, John Schulman, Jacob Steinhardt*. arXiv, 2021. [Paper](https://openalex.org/W3203534993) [DOI](https://doi.org/10.48550/arxiv.2109.13916)
5. **"Actionable Guidance for High-Consequence AI Risk Management: Towards Standards Addressing AI Catastrophic Risks"** *Anthony M. Barrett, Dan Hendrycks, Jessica Newman, Brandie Nonnecke*. arXiv, 2022. [Paper](https://arxiv.org/abs/2206.08966)
6. **"Current and Near-Term AI as a Potential Existential Risk Factor"** *Benjamin S. Bucknall, Shiri Dori-Hacohen*. AIES '22: Proceedings of the 2022 AAAI/ACM Conference on AI, Ethics, and Society, 2022. [Paper](https://arxiv.org/abs/2209.10604)
7. **"An Overview of Catastrophic AI Risks"** *Dan Hendrycks, Mantas Mazeika, Thomas Woodside*. arXiv, 2023. [Paper](https://openalex.org/W4381713708) [DOI](https://doi.org/10.48550/arxiv.2306.12001)
8. **"Taking AI risks seriously: a new assessment model for the AI Act"** *Claudio Novelli (University of Bologna), Federico Casolari (University of Bologna), Antonino Rotolo (University of Bologna), Mariarosaria Taddeo (University of Oxford), Luciano Floridi (University of Oxford)*. AI & Society, 2023. [Paper](https://doi.org/10.1007/s00146-023-01723-z)
9. **"Artificial Intelligence: Arguments for Catastrophic Risk"** *Adam Bales, William D'Alessandro, Cameron Domenico Kirk-Giannini*. Philosophy Compass, 2024. [Paper](https://arxiv.org/abs/2401.15487)
10. **"Managing extreme AI risks amid rapid progress"** *Yoshua Bengio, Geoffrey E. Hinton, Andrew Chi-Chih Yao, Dawn Xiaodong Song, Pieter Abbeel, +20 more*. Science, 2024. [Paper](https://openalex.org/W4398133596) [DOI](https://doi.org/10.1126/science.adn0117)
11. **"AI Safety for Everyone"** *Balint Gyevnar, Atoosa Kasirzadeh*. Nature Machine Intelligence, 2025. [Paper](https://arxiv.org/abs/2502.09288)
12. **"The Economics of p(doom): Scenarios of Existential Risk and Economic Growth in the Age of Transformative AI"** *Jakub Growiec, Klaus Prettner*. Preprint, 2025. [Paper](https://arxiv.org/abs/2503.07341)
13. **"Why do Experts Disagree on Existential Risk and P(doom)? A Survey of AI Experts"** *Severin Field*. Preprint, 2025. [Paper](https://arxiv.org/abs/2502.14870)
14. **"AI Loss of Control Incident Management: Response & Resilience"** *Ross Gruetzemacher*. Preprint, 2026. [Paper](https://arxiv.org/abs/2605.30406)

### Axis E: Governance and ethics

#### E1 Regulation and law

Regulation, statutes and legal analysis for frontier AI. 40 works, 15 dated 2026.

1. **"Of, for, and by the people: the legal lacuna of synthetic persons"** *Joanna Joy Bryson (Princeton University), Mihailis Diamantis (University of Iowa), Thomas D. Grant (University of Cambridge)*. Artificial Intelligence and Law, 2017. [Paper](https://link.springer.com/content/pdf/10.1007/s10506-017-9214-9.pdf) [DOI](https://doi.org/10.1007/s10506-017-9214-9)
2. **"Demystifying the Draft EU Artificial Intelligence Act — Analysing the good, the bad, and the unclear elements of the proposed approach"** *Michael Veale, Frederik Zuiderveen Borgesius*. Computer Law Review International, 2021. [Paper](https://openalex.org/W3180969989) [DOI](https://doi.org/10.9785/cri-2021-220402)
3. **"Frontier AI Regulation: Managing Emerging Risks to Public Safety"** *Markus Anderljung, Joslyn Barnhart, Anton Korinek, Jade Leung, Cullen O'Keefe, Jess Whittlestone et al.*. arXiv, 2023. [Paper](https://arxiv.org/abs/2307.03718)
4. **"Risky Artificial Intelligence: The Role of Incidents in the Path to AI Regulation"** *Giampiero Lupo (Institute of Applied Science and Intelligent Systems)*. Law, Technology and Humans, 2023. [Paper](https://lthj.qut.edu.au/article/download/2682/1373) [DOI](https://doi.org/10.5204/lthj.2682)
5. **"Comments on the Final Trilogue Version of the AI Act"** *Philipp Hacker (European University Viadrina)*. SSRN Electronic Journal, 2024. [Paper](https://doi.org/10.2139/ssrn.4757603)
6. **"General-purpose AI regulation and the European Union AI Act"** *Oskar Josef Gstrein (University of Groningen), Noman Haleem (University of Groningen), Andrej Zwitter (University of Groningen)*. Internet Policy Review, 2024. [Paper](https://policyreview.info/pdf/policyreview-2024-3-1790.pdf) [DOI](https://doi.org/10.14763/2024.3.1790)
7. **"Possible harms of artificial intelligence and the EU AI act: fundamental rights and risk"** *Isabel Kusche (University of Bamberg)*. Journal of Risk Research, 2024. [Paper](https://www.tandfonline.com/doi/pdf/10.1080/13669877.2024.2350720?needAccess=true) [DOI](https://doi.org/10.1080/13669877.2024.2350720)
8. **"Regulating Foundation Models in the AI Act: From “High” to “Systemic” Risk"** *Cornelia Kutterer*. HAL, 2024. [Paper](https://openalex.org/W7223072617)
9. **"The Dawn of Regulated AI: Analyzing the European AI Act and its Global Impact"** *Kalojan Hoffmeister*. Zeitschrift für europarechtliche Studien, 2024. [Paper](https://doi.org/10.5771/1435-439x-2024-2-182)
10. **"The Dilemma of Uncertainty Estimation for General Purpose AI in the EU AI Act"** *Matias Valdenegro-Toro, Radina Stoykova*. arXiv, 2024. [Paper](https://arxiv.org/abs/2408.11249)
11. **"The Promise and Perils of China's Regulation of Artificial Intelligence"** *Angela Huyue Zhang (University of Southern California)*. SSRN Electronic Journal, 2024. [Paper](https://doi.org/10.2139/ssrn.4708676)
12. **"A Framework for the Private Governance of Frontier Artificial Intelligence"** *Dean W. Ball*. Preprint, 2025. [Paper](https://arxiv.org/abs/2504.11501)
13. **"Comparing Apples to Oranges: A Taxonomy for Navigating the Global Landscape of AI Regulation"** *Sacha Alanoca (Stanford University), Shira Gur-Arieh (Harvard University), Tom Zick (Harvard University), Kevin Klyman (Stanford University)*. ACM Conference on Fairness, Accountability, and Transparency (FAccT), 2025. [Paper](https://dl.acm.org/doi/pdf/10.1145/3715275.3732059) [DOI](https://doi.org/10.1145/3715275.3732059)
14. **"Confronting Catastrophic Risk: The International Obligation to Regulate Artificial Intelligence"** *Bryan Druzin, Anatole Boute, Michael Ramsden*. Michigan Journal of International Law 2024, 2025. [Paper](https://arxiv.org/abs/2503.18983)
15. **"Domestic frontier AI regulation, an IAEA for AI, an NPT for AI, and a US-led Allied Public-Private Partnership for AI: Four institutions for governing and developing frontier AI"** *Haydn Belfield*. Preprint, 2025. [Paper](https://arxiv.org/abs/2507.06379)
16. **"From Principles to Rules: A Regulatory Approach for Frontier AI"** *Jonas Schuett (Centre for the Governance of AI), Markus Anderljung (Center for a New American Security), Alexis Carlier (RAND Corporation), Leonie Koessler (Centre for the Governance of AI), Ben Garfinkel (Centre for the Governance of AI)*. Oxford University Press eBooks, 2025. [Paper](https://arxiv.org/pdf/2407.07300)
17. **"Frontier AI regulation: what form should it take?"** *Petar Radanliev (University of Oxford)*. Frontiers in Political Science, 2025. [Paper](https://doi.org/10.3389/fpos.2025.1561776)
18. **"Mapping Industry Practices to the EU AI Act's GPAI Code of Practice Safety and Security Measures"** *Lily Stelling, Mick Yang, Rokas Gipiškis, Leon Staufer, Ze Shen Chin, Siméon Campos et al.*. Preprint, 2025. [Paper](https://arxiv.org/abs/2504.15181)
19. **"Navigating China’s regulatory approach to generative artificial intelligence and large language models"** *Mimi Zou (UNSW Sydney), Lu Zhang (China University of Political Science and Law)*. Cambridge Forum on AI: Law and Governance, 2025. [Paper](https://www.cambridge.org/core/services/aop-cambridge-core/content/view/969B2055997BF42DE693B7A1A1B4E8BA/S3033373324000048a.pdf/div-class-title-navigating-china-s-regulatory-approach-to-generative-artificial-intelligence-and-large-language-models-div.pdf) [DOI](https://doi.org/10.1017/cfl.2024.4)
20. **"Regulating General Purpose Artificial Intelligence (GPAI) within the EU AI Act: Challenges and Considerations"** *Ioannis Revolidis (University of Malta)*. SSRN Electronic Journal, 2025. [Paper](https://doi.org/10.2139/ssrn.5122935)
21. **"Regulating Uncertainty: Governing General-Purpose AI Models and Systemic Risk"** *Samuel Carey (Stockholm University)*. European Journal of Risk Regulation, 2025. [Paper](https://www.cambridge.org/core/services/aop-cambridge-core/content/view/7EEFE1D8421A43A98CE91F7C697DE538/S1867299X25100408a.pdf/div-class-title-regulating-uncertainty-governing-general-purpose-ai-models-and-systemic-risk-div.pdf) [DOI](https://doi.org/10.1017/err.2025.10040)
22. **"The AI Act's GPAI Code: Hidden Policy Choices"** *Theodoros Karathanasis (Centre d'études sur la sécurité internationale et les coopérations européennes), Cornelia Kutterer*. HAL, 2025. [Paper](https://hal.science/hal-05462666v1/file/The-AI-Acts-GPAI-Code-Hidden-Policy-Choices.pdf)
23. **"The EU model of AI governance: regulating artificial intelligence through law and policy"** *Martina Hulok*. ERA Forum, 2025. [Paper](https://link.springer.com/content/pdf/10.1007/s12027-025-00869-1.pdf) [DOI](https://doi.org/10.1007/s12027-025-00869-1)
24. **"The Law-Following AI Framework: Legal Foundations and Technical Constraints. Legal Analogues for AI Actorship and technical feasibility of Law Alignment"** *Katalina Hernandez Delgado*. Preprint, 2025. [Paper](https://arxiv.org/abs/2509.08009)
25. **"Third-party compliance reviews for frontier AI safety frameworks"** *Aidan Homewood, Sophie Williams, Noemi Dreksler, John Lidiard, Malcolm Murray, +9 more*. arXiv, 2025. [Paper](https://openalex.org/W4415027729) [DOI](https://doi.org/10.48550/arxiv.2505.01643)
26. **"A New Kid on the EU’s Co-Regulatory Block: Codes of Practice under the AI Act"** *Alexander Peukert (Goethe University Frankfurt)*. European Journal of Risk Regulation, 2026. [Paper](https://www.cambridge.org/core/services/aop-cambridge-core/content/view/7705045AA7230874769B11F1E1466C96/S1867299X26100920a.pdf/div-class-title-a-new-kid-on-the-eu-s-co-regulatory-block-codes-of-practice-under-the-ai-act-div.pdf) [DOI](https://doi.org/10.1017/err.2026.10092)
27. **"A pragmatic approach to regulating AI agents"** *Philipp Hacker, Matthias Holweg*. Preprint, 2026. [Paper](https://arxiv.org/abs/2604.22819)
28. **"AI Agents Under EU Law"** *Luca Nannini, Adam Leon Smith, Michele Joshua Maggini, Enrico Panai, Sandra Feliciano, Aleksandr Tiulkanov et al.*. Preprint, 2026. [Paper](https://arxiv.org/abs/2604.04604)
29. **"AI Entanglement: Accounting for dependencies in general-purpose AI policy, regulation, and practice"** *Rachel S. Hong, Jevan Alexander Hutson, Sarah Huiyi Cen, Jamie Morgenstern, Tadayoshi Kohno*. SSRN Electronic Journal, 2026. [Paper](https://doi.org/10.2139/ssrn.7151718)
30. **"Bridging AI Risk Frameworks: Reconciling ISO/IEC 42001, the NIST AI Risk Management Framework, and the EU AI Act into a Uni ed Governance Taxonomy"** *Vinod Dhiman*. Preprint, 2026. [Paper](https://arxiv.org/abs/2608.07515)
31. **"Considerations for Frontier AI Governance in China: Adapting Existing Regulatory Infrastructure to Frontier Risk"** *Emmie Hine, Yue Zhu, Alex Jumper, Jeff Liu, Ian Read, +7 more*. SSRN Electronic Journal, 2026. [Paper](https://doi.org/10.2139/ssrn.7470458)
32. **"Friends in our phones? Legal responses to AI companions"** *Colin Gavaghan (University of Bristol), Mike King (University of Otago)*. Information & Communications Technology Law, 2026. [Paper](https://www.tandfonline.com/doi/pdf/10.1080/13600834.2026.2721014?needAccess=true) [DOI](https://doi.org/10.1080/13600834.2026.2721014)
33. **"From Legal Text to AI-specific Risk Sources: A Systematic Analysis of the EU AI Act's High-Risk Requirements"** *Ronald Schnitzer, Mike Auer, Rumpa Choudhury, Andreas Hapfelmeier, Maximilian Hoeving, Isabelle Painter et al.*. Preprint, 2026. [Paper](https://arxiv.org/abs/2609.13535)
34. **"From Model Duties to Downstream Fundamental Rights: Contextual Accountability for GPAI Under the EU AI Act"** *Hannan Zhang (University of Sheffield), Xiangyi Liu (University of Edinburgh)*. Proceedings of the AAAI/ACM Conference on AI Ethics and Society, 2026. [Paper](https://ojs.aaai.org/index.php/AIES/article/download/43356/50916) [DOI](https://doi.org/10.1609/aies.v9i4.43356)
35. **"Internal Deployment Gaps in AI Regulation"** *Joe Kwon, Stephen Casper*. Preprint, 2026. [Paper](https://arxiv.org/abs/2601.08005)
36. **"Legal Infrastructure for Transformative AI Governance"** *Gillian K. Hadfield*. Preprint, 2026. [Paper](https://arxiv.org/abs/2602.01474)
37. **"Post-Deployment Accountability in AI Governance: A Cross-Regulatory Empirical Analysis of AI Incidents"** *Ummara Mumtaz (University of the Cumberlands), Rabi Noor (Shaheed Zulfiqar Ali Bhutto Institute of Science and Technology), Summaya Mumtaz (University of the Cumberlands)*. Research Square, 2026. [Paper](https://arxiv.org/pdf/2605.16281)
38. **"Regulating AI Agents"** *Kathrin Gardhouse, Amin Oueslati, Noam Kolt*. Preprint, 2026. [Paper](https://arxiv.org/abs/2603.23471)
39. **"The Rights Monster: Legal, Ethical, and Scientific Problems with AI Personhood"** *Erik Hoel, Anthony Aguirre*. arXiv, 2026. [Paper](https://arxiv.org/abs/2612.00121)
40. **"Tort Law at the Frontier of Artificial Intelligence"** *Ketan Ramakrishnan*. SSRN Electronic Journal, 2026. [Paper](https://openalex.org/W7165893528) [DOI](https://doi.org/10.2139/ssrn.6979919)

#### E2 International governance

International governance, summits and shared scientific assessment. 16 works, 3 dated 2026.

1. **"Mapping global AI governance: a nascent regime in a fragmented landscape"** *Lewin Schmitt (Universitat Pompeu Fabra)*. AI and Ethics, 2021. [Paper](https://link.springer.com/content/pdf/10.1007/s43681-021-00083-y.pdf) [DOI](https://doi.org/10.1007/s43681-021-00083-y)
2. **"Decolonizing global AI governance: assessment of the state of decolonized AI governance in Sub-Saharan Africa"** *Gelan Ayana (Jimma University), Kokeb Dese (Jimma University), Hundessa Daba Nemomssa (Jimma University), Bontu Habtamu (Jimma University), Bruce Rafael Mellado Garcia (University of the Witwatersrand), +7 more*. Royal Society Open Science, 2024. [Paper](https://doi.org/10.1098/rsos.231994)
3. **"Future Shock: Generative AI and the International AI Policy and Governance Crisis"** *David Leslie (Queen Mary University of London), Antonella Maia Perini (The Alan Turing Institute)*. Harvard Data Science Review, 2024. [Paper](https://hdsr.mitpress.mit.edu/pub/yixt9mqu/download/pdf) [DOI](https://doi.org/10.1162/99608f92.88b4cc98)
4. **"Global AI governance: barriers and pathways forward"** *Huw Roberts (Princeton University), Emmie Hine, Mariarosaria Taddeo (University of Oxford), Luciano Floridi*. International Affairs, 2024. [Paper](https://academic.oup.com/ia/advance-article-pdf/doi/10.1093/ia/iiae073/57163912/iiae073.pdf) [DOI](https://doi.org/10.1093/ia/iiae073)
5. **"Risk Sources and Risk Management Measures in Support of Standards for General-Purpose AI Systems"** *Rokas Gipiškis, Ayrton San Joaquin, Ze Shen Chin, Adrian Regenfuß, Ariel Gil, Koen Holtman*. arXiv, 2024. [Paper](https://arxiv.org/abs/2410.23472)
6. **"The Role of AI Safety Institutes in Contributing to International Standards for Frontier AI Safety"** *Kristina Fort*. arXiv, 2024. [Paper](https://openalex.org/W4403707184) [DOI](https://doi.org/10.48550/arxiv.2409.11314)
7. **"The democratization of global AI governance and the role of tech companies"** *Eva Erman (Stockholm University), Markus Furendal (Stockholm University)*. Nature Machine Intelligence, 2024. [Paper](https://philpapers.org/archive/ERMTDO-3.pdf) [DOI](https://doi.org/10.1038/s42256-024-00811-z)
8. **"A Comparative Study on the Role of AI Safety Institutes in Shaping Global AI Governance"** *Seong-Ah Hwang (Korea University), Hun-Yeong Kwon (Korea University)*. IEEE/ACIS International Conference on Software Engineering Research, Management and Applications (SERA), 2025. [Paper](https://openalex.org/W4414231084) [DOI](https://doi.org/10.1109/sera65747.2025.11154590)
9. **"Bridging the Artificial Intelligence Governance Gap: The United States' and China's Divergent Approaches to Governing General-Purpose Artificial Intelligence"** *Oliver Guest, Kevin Wei*. Santa Monica, CA: RAND Corporation, 2024. https://www.rand.org/pubs/perspectives/PEA3703-1.html, 2025. [Paper](https://arxiv.org/abs/2506.03497)
10. **"Comparative Global AI Regulation: Policy Perspectives from the EU, China, and the US"** *Jon Chun (Kenyon College), Christian Schroeder de Witt (University of Oxford), Katherine Elkins (Kenyon College)*. SSRN Electronic Journal, 2025. [Paper](https://arxiv.org/pdf/2410.21279)
11. **"Safety frameworks and standards: a comparative analysis to advance risk management of frontier AI"** *Marta Ziosi, James Gealy, Miro Plueckebaum, Daniel Kossack, Siméon Campos, +18 more*. London School of Economics and Political Science Research Online (London School of Economics and Political Science), 2025. [Paper](https://openalex.org/W7130619570)
12. **"The First International AI Safety Report"** *Yoshua Bengio (Mila - Quebec Artificial Intelligence Institute)*. SuperIntelligence - Robotics - Safety & Alignment, 2025. [Paper](https://s-rsa.com/index.php/agi/article/download/14755/10963) [DOI](https://doi.org/10.70777/si.v2i2.14755)
13. **"The establishment of an international AI agency: an applied solution to global AI governance"** *Mark Robinson*. International Affairs, 2025. [Paper](https://academic.oup.com/ia/advance-article-pdf/doi/10.1093/ia/iiaf105/63302586/iiaf105.pdf) [DOI](https://doi.org/10.1093/ia/iiaf105)
14. **"AI governance beyond 2025:UN pathways and implications"** *Singh Shreya, Goel Bhavya, Nilkanth Dhruv*. Graduate Institute Geneva Institutional Repository (Graduate Institute of International and Development Studies), 2026. [Paper](https://openalex.org/W7160737595)
15. **"Global AI governance through technical standards"** *Huw Roberts (University of Oxford), Marta Ziosi (University of Oxford)*. Edward Elgar Publishing eBooks, 2026. [Paper](https://doi.org/10.2139/ssrn.5376424)
16. **"International AI Safety Report 2026"** *Yoshua Bengio (Mila - Quebec Artificial Intelligence Institute), Stephen Clare, Carina E. A. Prunkl (Institut national de recherche en sciences et technologies du numérique), Maksym Andriushchenko, Ben Bucknall (University of Oxford), +87 more*. arXiv, 2026. [Paper](https://arxiv.org/pdf/2602.21012)

#### E3 Audits, compute and frameworks

Audits, compute governance and frontier safety frameworks. 24 works, 4 dated 2026.

1. **"Closing the AI accountability gap: defining an end-to-end framework for internal algorithmic auditing"** *Inioluwa Deborah Raji, Andrew Smart, Rebecca N. White, Margaret Mitchell, Timnit Gebru, +4 more*. ACM Conference on Fairness, Accountability, and Transparency (FAccT), 2020. [Paper](https://openalex.org/W3001807593) [DOI](https://doi.org/10.1145/3351095.3372873)
2. **"Toward Trustworthy AI Development: Mechanisms for Supporting Verifiable Claims"** *Miles Brundage, Shahar Avin, Jasmine Wang, Haydn Belfield, Gretchen Marie Krueger, +54 more*. arXiv, 2020. [Paper](https://openalex.org/W4287552728) [DOI](https://doi.org/10.48550/arxiv.2004.07213)
3. **"Auditing large language models: a three-layered approach"** *Jakob Mökander, Jonas Schuett, Hannah Rose Kirk, Luciano Floridi*. AI and Ethics, 2023. [Paper](https://openalex.org/W4381572755) [DOI](https://doi.org/10.1007/s43681-023-00289-2)
4. **"A Trilogy of AI Safety Frameworks: Paths from Facts and Knowledge Gaps to Reliable Predictions and New Knowledge"** *Simon Kasif*. Preprint, 2024. [Paper](https://arxiv.org/abs/2410.06946)
5. **"AI Whistleblowers"** *Henry Wu*. SSRN Electronic Journal, 2024. [Paper](https://openalex.org/W4394863862) [DOI](https://doi.org/10.2139/ssrn.4790511)
6. **"AI incident reporting: Addressing a gap in the UK’s regulation of AI"** *Tommy Shaffer Shane*. The Centre for Long-Term Resilience, 2024. [Paper](https://openalex.org/W4408872768) [DOI](https://doi.org/10.71172/ahvt-9xy7)
7. **"Black-Box Access is Insufficient for Rigorous AI Audits"** *Stephen Casper, Carson Ezell, Charlotte Siegmann, Noam Kolt, Taylor Lynn Curtis, +16 more*. ACM Conference on Fairness, Accountability, and Transparency (FAccT), 2024. [Paper](https://openalex.org/W4391334942) [DOI](https://doi.org/10.1145/3630106.3659037)
8. **"Computing Power and the Governance of Artificial Intelligence"** *Girish Sastry, Lennart Heim, Haydn Belfield, Markus Anderljung, Miles Brundage, +14 more*. arXiv, 2024. [Paper](https://openalex.org/W4391835521) [DOI](https://doi.org/10.48550/arxiv.2402.08797)
9. **"Frontier AI developers need an internal audit function"** *Jonas Schuett*. Risk Analysis, 2024. [Paper](https://openalex.org/W4403612607) [DOI](https://doi.org/10.1111/risa.17665)
10. **"Measurement challenges in AI catastrophic risk governance and safety frameworks"** *Atoosa Kasirzadeh*. Preprint, 2024. [Paper](https://arxiv.org/abs/2410.00608)
11. **"On the Limitations of Compute Thresholds as a Governance Strategy"** *Sara Hooker*. arXiv, 2024. [Paper](https://openalex.org/W4400481121) [DOI](https://doi.org/10.48550/arxiv.2407.05694)
12. **"Towards Data Governance of Frontier AI Models"** *Jason Hausenloy, Duncan McClements, Madhavendra Thakur*. Preprint, 2024. [Paper](https://arxiv.org/abs/2412.03824)
13. **"Training Compute Thresholds: Features and Functions in AI Regulation"** *Lennart Heim, Leonie Koessler*. arXiv, 2024. [Paper](https://openalex.org/W4398157361) [DOI](https://doi.org/10.48550/arxiv.2405.10799)
14. **"AI Governance to Avoid Extinction: The Strategic Landscape and Actionable Research Questions"** *Peter Barnett, Aaron Scher*. Preprint, 2025. [Paper](https://arxiv.org/abs/2505.04592)
15. **"AI threats to national security can be countered through an incident regime"** *Alejandro Ortega*. Preprint, 2025. [Paper](https://arxiv.org/abs/2503.19887)
16. **"Enabling External Scrutiny of AI Systems with Privacy-Enhancing Technologies"** *Kendrea Beers, Helen Toner*. Preprint, 2025. [Paper](https://arxiv.org/abs/2502.05219)
17. **"Flexible Hardware-Enabled Guarantees for AI Compute"** *James Petrie, Onni Aarne, Nora Ammann, David Dalrymple*. arXiv, 2025. [Paper](https://openalex.org/W4415333457) [DOI](https://doi.org/10.48550/arxiv.2506.15093)
18. **"Hardware-Enabled Mechanisms for Verifying Responsible AI Development"** *Aidan O’Gara, Gabriel Kulp, Will Hodgkins, James Petrie, Vincent Immler, +5 more*. SuperIntelligence - Robotics - Safety & Alignment, 2025. [Paper](https://openalex.org/W4412505641) [DOI](https://doi.org/10.70777/si.v2i3.15157)
19. **"How frontier AI companies could implement an internal audit function"** *Francesca Gomez, Adam Buick, Leah Ferentinos, Haelee Kim, Elley Lee*. Preprint, 2025. [Paper](https://arxiv.org/abs/2512.14902)
20. **"Reproducibility: The New Frontier in AI Governance"** *Israel Mason-Williams, Gabryel Mason-Williams*. Preprint, 2025. [Paper](https://arxiv.org/abs/2510.11595)
21. **"Frontier AI Auditing: Toward Rigorous Third-Party Assessment of Safety and Security Practices at Leading AI Companies"** *Miles Brundage, Noemi Dreksler, Aidan Homewood, Sean McGregor, Patricia Paskov, +43 more*. arXiv, 2026. [Paper](https://openalex.org/W7125350650) [DOI](https://doi.org/10.48550/arxiv.2601.11699)
22. **"Hardware-Level Governance of AI Compute: A Feasibility Taxonomy for Regulatory Compliance and Treaty Verification"** *Samar Ansari*. Preprint, 2026. [Paper](https://arxiv.org/abs/2604.04712)
23. **"Open Problems in AI Incident Governance"** *Harleen Kaur Sidhu, Rebecca Scholefield, Nour Annan, Kevin Hernandez, Isabel Nieh Hou, +3 more*. arXiv, 2026. [Paper](https://arxiv.org/pdf/2607.05163)
24. **"Position: Behavioural Assurance Cannot Verify the Safety Claims Governance Now Demands"** *Pratinav Seth, Vinay Kumar Sankarapu*. Preprint, 2026. [Paper](https://arxiv.org/abs/2605.15164)

#### E4 Ethics and societal risk

Ethics, societal risk and risk taxonomies. 14 works, 3 dated 2026.

1. **"The Ethics of Artificial Intelligence"** *Nick Bostrom, Eliezer Yudkowsky*. Chapman & Hall/CRC eBooks, 2018. [Paper](https://openalex.org/W4242937284) [DOI](https://doi.org/10.1201/9781351251389-4)
2. **"The Role and Limits of Principles in AI Ethics: Towards a Focus on Tensions"** *Jess Whittlestone, Rune Nyrup, Anna Alexandrova, Stephen Cave*. Proceedings of the AAAI/ACM Conference on AI Ethics and Society, 2019. [Paper](https://openalex.org/W2956792022) [DOI](https://doi.org/10.1145/3306618.3314289)
3. **"The global landscape of AI ethics guidelines"** *Anna Jobin, Marcello Ienca, Effy Vayena*. Nature Machine Intelligence, 2019. [Paper](https://openalex.org/W2953522645) [DOI](https://doi.org/10.1038/s42256-019-0088-2)
4. **"Welcoming Robots into the Moral Circle: A Defence of Ethical Behaviourism"** *John Danaher*. Science and Engineering Ethics, 2019. [Paper](https://openalex.org/W2951503759) [DOI](https://doi.org/10.1007/s11948-019-00119-x)
5. **"Ethical and social risks of harm from Language Models"** *Laura Weidinger, John Mellor, Maribeth Rauh, Conor Griffin, Jonathan Uesato, +18 more*. arXiv, 2021. [Paper](https://openalex.org/W4226112058) [DOI](https://doi.org/10.48550/arxiv.2112.04359)
6. **"Taxonomy of Risks posed by Language Models"** *Laura Weidinger, Jonathan Uesato, Maribeth Rauh, Conor Griffin, Po-Sen Huang, +18 more*. ACM Conference on Fairness, Accountability, and Transparency (FAccT), 2022. [Paper](https://openalex.org/W4283170666) [DOI](https://doi.org/10.1145/3531146.3533088)
7. **"A Taxonomy of Systemic Risks from General-Purpose AI"** *Risto Uuk, Carlos Ignacio Gutierrez, Daniel Guppy, Lode Lauwaert, Atoosa Kasirzadeh, Lucia Velasco et al.*. SSRN Electronic Journal, 2024. [Paper](https://arxiv.org/abs/2412.07780)
8. **"How Do AI Companies "Fine-Tune" Policy? Examining Regulatory Capture in AI Governance"** *Kevin Wei, Carson Ezell, Nick Gabrieli, Chinmay Deshpande*. Proc. AAAI/ACM Conf. AI, Ethics & Soc., 7 (2024) 1539-1555, 2024. [Paper](https://arxiv.org/abs/2410.13042)
9. **"Mind the Gap! Pathways Towards Unifying AI Safety and Ethics Research"** *Dani Roytburg, Beck Miller*. Preprint, 2025. [Paper](https://arxiv.org/abs/2512.10058)
10. **"Mitigating Cyber Risk in the Age of Open-Weight LLMs: Policy Gaps and Technical Realities"** *Alfonso de Gregorio*. Preprint, 2025. [Paper](https://arxiv.org/abs/2505.17109)
11. **"The AI Model Risk Catalog: What Developers and Researchers Miss About Real-World AI Harms"** *Pooja S. B. Rao, Sanja Šćepanović, Dinesh Babu Jayagopi, Mauro Cherubini, Daniele Quercia*. Proceedings of the AAAI/ACM Conference on AI Ethics and Society, 2025. [Paper](https://openalex.org/W4415231277) [DOI](https://doi.org/10.1609/aies.v8i3.36702)
12. **"AI Agents Are Not Agents: A Research Agenda for Fiduciary Duties and Accountability in AI Delegation"** *Inyoung Cheong, Wenyue Hua, Julie Zhang, Robert Mahari, Tobin South, Zexue He et al.*. Preprint, 2026. [Paper](https://arxiv.org/abs/2612.11930)
13. **"Governing frontier general-purpose AI in the public sector: adaptive risk management and policy capacity under uncertainty through 2030"** *Fabio Correa Xavier*. Preprint, 2026. [Paper](https://arxiv.org/abs/2604.06215)
14. **"Who Can Say No? Control, Accountability and the Pace of Frontier AI"** *Rikard Rosenbacke, Carl Rosenbacke, Victor Rosenbacke, Martin McKee*. Preprint, 2026. [Paper](https://arxiv.org/abs/2610.13340)

### Axis F: Cross-cutting

#### F1 Safety and welfare tensions

Conflicts and complements between safety and welfare. 7 works, 3 dated 2026.

1. **"AI suffering, ethics, and safety"** *Leonard Dung*. Routledge eBooks, 2025. [Paper](https://openalex.org/W4413953239) [DOI](https://doi.org/10.4324/9781003674573-7)
2. **"AI welfare risks"** *Adrià Moret (Universitat de Barcelona)*. Philosophical Studies, 2025. [Paper](https://link.springer.com/content/pdf/10.1007/s11098-025-02343-7.pdf) [DOI](https://doi.org/10.1007/s11098-025-02343-7)
3. **"Is there a tension between AI safety and AI welfare?"** *Robert Long, Jeff Sebo (New York University), Toni Sims (New York University)*. Philosophical Studies, 2025. [Paper](https://link.springer.com/content/pdf/10.1007/s11098-025-02302-2.pdf) [DOI](https://doi.org/10.1007/s11098-025-02302-2)
4. **"The Neglect of Qualia and Consciousness in AI Alignment Research"** *Soenke Ziesche, Roman V. Yampolskiy (University of Louisville)*. Studies in Applied Philosophy, Epistemology and Rational Ethics, 2025. [Paper](https://openalex.org/W4415221969) [DOI](https://doi.org/10.1007/978-3-031-98808-0_11)
5. **"AI Rights with an Off-Switch: Rights-Balancing and Due Process Harmonize AI Rights with AI Safety"** *Heather Alexander, Jonathan Simon*. Preprint, 2026. [Paper](https://arxiv.org/abs/2610.24782)
6. **"Ethically enslaving AI"** *Izak Tait (Auckland University of Technology)*. AI and Ethics, 2026. [Paper](https://openalex.org/W7133185020) [DOI](https://doi.org/10.1007/s43681-026-01049-8)
7. **"Functional Welfare for AI Safety"** *Rikhil Jhaveri (University College London), Jamie Johnson (ERA (Czechia)), Punya Syon Pandey (University of Toronto), David Demitri Africa (University of Cambridge)*. arXiv, 2026. [Paper](https://openalex.org/W7222981833) [DOI](https://doi.org/10.48550/arxiv.2610.22460)

#### F2 Forecasts and timelines

Forecasts and timelines for capabilities and digital minds. 2 works, 0 dated 2026.

1. **"Towards best practices in AGI safety and governance: A survey of expert opinion"** *Jonas Schuett, Noemi Dreksler, Markus Anderljung, David McCaffary, Lennart Heim, Emma Bluemke et al.*. Preprint, 2023. [Paper](https://arxiv.org/abs/2305.07153)
2. **"Thousands of AI Authors on the Future of AI"** *Katja Grace, Harlan Stewart, Julia Fabienne Sandkühler, Stephen Thomas*. Journal of Artificial Intelligence Research, 2024. [Paper](https://arxiv.org/abs/2401.02843)

## Analysis

**Size and growth.** The list holds 554 works. 313 date from 2025 and 2026, and 168 from 2026 alone (30 percent of the list).

<p align="center"><img src="assets/f18_cat_year.png" width="85%" alt="Works per year by axis"></p>

| Axis | Works | Dated 2026 |
|---|---:|---:|
| A. Foundations | 92 | 30 |
| B. Emergence | 162 | 51 |
| C. Assessment | 36 | 12 |
| D. Technical safety | 161 | 47 |
| E. Governance and ethics | 94 | 25 |
| F. Cross-cutting | 9 | 3 |
| Total | 554 | 168 |

**Timeline.** Milestones in capability, digital minds, safety and governance, 2017 to 2026.

<p align="center"><img src="assets/f05_timeline.png" width="85%" alt="Timeline of milestones"></p>

**Governance.** Binding rules were signed in the European Union and two U.S. states, and several application dates moved in 2026. Check the issuing body for changes after 28 December 2026.

<p align="center"><img src="assets/f13_gov_timeline.png" width="60%" alt="Governance timeline"> <img src="assets/f14_us_timeline.png" width="38%" alt="U.S. instruments timeline"></p>

**Safety and welfare.** Six safety measures each raise a welfare question.

<p align="center"><img src="assets/f15_tension.png" width="85%" alt="Safety measures and welfare questions"></p>

## Citation

```bibtex
@article{202612.3360,
	doi = {10.20944/preprints202612.3360.v1},
	url = {https://doi.org/10.20944/preprints202612.3360.v1},
	year = 2026,
	month = {December},
	publisher = {Preprints},
	author = {Azmine Toushik Wasi},
	title = {Digital Minds, Emergent Cognition, and the Safety and Governance of Advanced AI: A Survey},
	journal = {Preprints}
```

## License

Released under the [MIT License](LICENSE).
