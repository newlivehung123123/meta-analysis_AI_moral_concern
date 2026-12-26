### What makes people give moral concern to an AI system, and does moral concern follow welfare? Protocol for a systematic review and meta-analysis

Protocol release 2, 26 December 2026. Release 2 replaces release 1 of 26 December 2026, and section 4 lists every change.

The protocol follows the item order of PRISMA-P 2015, the Preferred Reporting Items for Systematic Review and Meta-Analysis Protocols, a reporting checklist for the protocols of systematic reviews. The protocol closes with a section on differences from design page Version 18 and a section on points still open for the author.

### 1. Title and identification

The document is the protocol of a systematic review with meta-analysis. A systematic review finds, selects and summarises every available study on a stated question by rules fixed in advance. A meta-analysis pools the numerical results of the selected studies with statistical models. The review asks which features of artificial intelligence (AI) systems raise the moral concern people give to AI systems, and whether moral concern follows welfare. Moral concern means treating an entity as deserving moral consideration, from judging the entity to have moral standing to paying a cost to protect the entity. The study title is “What makes people give moral concern to an AI system, and does moral concern follow welfare?” The review is new work and updates no earlier review. The target journal is Nature Human Behaviour, and the planned article type is an Article.

The protocol follows Version 18 of the design page, the design document for the review. Jason Hung approved design version 3 on 2 December 2026, and Version 18 of the page holds design version 3 with the later revisions. The search strings fixed with the protocol are search version 3.1c, approved by the author on 10 December 2026.

### 2. Registration

The review is not registered in any registry. Fixed points are dated releases of the public repository of the review. The repository is a set of files kept under version control on GitHub, a website for hosting files (https://github.com/newlivehung123123/meta-analysis_AI_moral_concern). Every release is archived on Zenodo, an open research archive which issues a digital object identifier (DOI), a permanent identifier, for every archived copy. Git commit dates can be rewritten, and a Zenodo copy cannot be changed after release, so the Zenodo copy is the dated record. Releases are fixed at five points (Table 1).

Table 1. Fixed release points.

| Release | Content fixed | Fixed before |
|---|---|---|
| 1 | The protocol and the search strings | Screening of records |
| 2 | The prompts for both rounds of title and abstract screening, with the exact model versions and settings | Validation of the prompts on the held-out set of 200 records |
| 3 | The codes of the feature cards for welfare relevance and social salience | Pooling of effect sizes |
| 4 | The analysis code | Restoring of the shuffled labels at the blind-analysis freeze |
| 5 | The prospective predictions | Extraction of data from the studies of the update search |

Release 1 is dated 26 December 2026 and has the DOI 10.5281/zenodo.25654365. The DOI 10.5281/zenodo.25654364 always opens the newest release. The prompts, the exact model versions and the settings for full-text screening, data extraction and the coding of feature cards are fixed in an additional dated release before the first run of each task.

The Methods of the article will state the absence of registration under item 24a of PRISMA 2020, the reporting guideline for completed systematic reviews (Page et al., 2021). The Methods will also cite the protocol release under item 24b and list every deviation from the protocol under item 24c. The database searches ran between 11 and 15 December 2026, after the approval of the search strings and before release 1. The first pass of the two model reviewers, the labelling of 400 records by the author and the test of the second round on 68 records took place before release 1 (section 11.2). The validation and every later screening step start after release 2.

### 3. Author and contributions

Jason Hung is the sole author and the guarantor of the review. The author approved the design, the hypotheses and the search strings, ran every website search by hand, and decides every point the protocol leaves open. The author labelled 400 randomly drawn records, reads the records which two rounds of model screening leave for the author, reads every full text which reaches the full-text stage, checks the extracted values, codes every feature card as the first coder, rates the risk of bias of every study and settles every disagreement with a written reason. The review contacts no study author and no other researcher.

Language models are tools in the review, and no language model is an author or a contributor. A Claude model, a language model from the company Anthropic, drafted the design page and the text of the protocol under the instructions and comments of the author, and wrote the programs for the searches and for de-duplication. The comments and the approval of the author make the final hypotheses and analysis choices the author’s own. Language models also act as second and third reviewers in screening, data extraction, coding and risk-of-bias rating (sections 11.2 and 18). Model codes are called model codes in every report. Every request to a model is logged with the model identifier, the date, the settings, the prompt and the full output, and the logs are released as Supplementary Data 3. The Methods of the article will disclose the drafting and describe every model use, in line with the AI policy of Springer Nature, the publisher of the target journal. Supplementary section S4 will report AI use under the RAISE recommendations, a set of recommendations for responsible AI use in research synthesis.

### 4. Amendments

Release 1 of 26 December 2026 is the first release of the protocol. Release 2 changes release 1 on the following points. Every change is dated 26 December 2026, after release 1 and before the validation. No label of the validation half had been compared with a model decision when the changes were made.

- The Claude model of the second round is Sonnet 5.6 (model name `claude-sonnet-5-6`), and release 1 left the choice open. In the test of the second round, Sonnet 5.6 kept almost the same number of records as the more expensive Opus 5.6 (section 11.2). The design page names Sonnet 5.5, and Sonnet 5.6 is the newer version.
- The prompt of the second round is fixed as second-round prompt 0.1, and release 1 left the prompt open. The prompt of the first round is fixed as prompt 0.1 without a change to the text (section 11.2).
- The settings of the second round are fixed, with a rule for a failed reply of a model (section 11.2).
- Release 1 planned to fix the versions and settings of every model in release 2. Release 2 fixes only the models for title and abstract screening, because the prompts for full-text screening, data extraction and the coding of feature cards are not final. An additional dated release fixes the prompts, the versions and the settings of each later task before the first run of the task (sections 2 and 18).
- Release 2 adds two facts about the first pass of the Claude model, namely the limit on the length of a reply and the number of replies with written reasoning (section 11.2).
- Table 22 of release 1 gave the screening run of the Claude model as not started. The status was out of date, because the first pass of the Claude model ran on 18 December 2026. Table 22 of release 2 gives the correct status.
- Section 2 now says that the test of the second round on 68 records took place before release 1. Release 1 described the test only in section 11.2.

A change made after release 2 is recorded in a later dated release of the repository, archived on Zenodo, with the date of the change and the reason. The article will list every deviation under item 24c of PRISMA 2020, with the originally planned analysis next to every changed analysis. Section 20 records the differences between Version 18 of the design page and release 1.

### 5. Support

The design page names no funder and no sponsor for the review, so the protocol records no sponsor role. The author pays for model use with credits in the author’s own accounts at Anthropic and at Cohere, the companies whose models act as reviewers. The design page costed the use of Claude models at US$79.55 for assumed volumes of 6,000 records, 400 full texts, 150 papers and 300 feature cards, and at US$94.85 for 9,000 records, 500 full texts and 170 papers. The de-duplicated set holds 15,940 records. No source file holds a cost for 15,940 records or for the Cohere model, so the budget and the wording of the support statement stay on the open list (section 21).

### 6. Rationale

Moral concern for AI systems can go wrong in two directions. People may give strong concern to an AI system in answer to cheap social cues. People may also give little concern to an AI system with features which bear on welfare. A system has welfare if events can be good or bad for the system for the system’s own sake. Schwitzgebel and Sebo (2025) proposed the Emotional Alignment Design Policy, under which AI systems should be designed to draw emotional reactions which fit the capacities and the moral status of the systems. Designers who apply the policy, and regulators who write rules for companion chatbots, need to know which features raise concern beyond the welfare relevance of the features, and which welfare-relevant features fail to raise concern.

Ladak et al. (2024) varied 11 features in a single conjoint experiment with 1,163 participants. A conjoint experiment asks participants to judge profiles built from randomly combined features. All 11 features raised the judged wrongness of harming the AI system, with the largest effects for a human-like physical body and for prosocial behaviour. The searches made for the design found no meta-analysis which pools experiments varying AI features with moral concern as the outcome. The closest published works answer other questions. Roesler et al. (2021) pooled 187 effect sizes from 78 studies of anthropomorphism in human-robot interaction. Li et al. (2026) published a systematic review of 153 studies of mind perception of AI. Zhou et al. (2026) reviewed 162 studies and pooled 468 effect sizes from 146 studies comparing responses to AI agents with responses to human partners.

Six theories make rival predictions for the review (Table 2). Moral patiency, a term in Table 2, means the standing of an entity as a possible target of right or wrong treatment.

Table 2. Rival theories and predictions.

| Theory | Sources | Core claim | Prediction for the review |
|---|---|---|---|
| Mind perception and dyadic morality | Gray et al. (2007) and Gray et al. (2012) | People grant moral patiency to entities which people see as able to feel. | Experience cues raise concern more than agency cues, and features act on concern mainly through attributed experience. |
| Anthropomorphism theory | Epley et al. (2007) | People attribute human traits to a non-human agent more when the agent looks or acts human, when people know little else about the agent, and when people want social connection. | Human-like appearance raises concern. In participant-level data, the appearance effect is larger for lonelier participants and for participants with less experience of AI. |
| Social-relational view | Coeckelbergh (2010) and Gunkel (2018) | Moral standing arises from relations with an entity, not from the inner properties of the entity. | Relational cues raise concern as much as capacity cues, and feature effects are larger after live interaction than after reading a description. |
| Harm-made mind and empathy accounts | Ward et al. (2013) and Rosenthal-von der Pütten et al. (2013) | Seeing an entity harmed raises the mind people attribute to the entity, and seeing distress raises empathy. | Vulnerability cues raise concern more than appearance cues. |
| Ontological-category account | Pauketat and Anthis (2022) | People discount entities made of non-biological materials. | Describing a system as a machine or a program lowers concern, whatever other features the system has. |
| Uncanny valley | Mori (1970, translated 2012) and Gray and Wegner (2012) | Near-human but imperfect agents provoke unease, and machines described as able to feel provoke unease. | Concern rises with human-likeness and then falls at the top of the human-likeness scale. |

### 7. Objectives

The review aims to estimate how much every class of AI features changes moral concern, and to test whether the effects follow welfare relevance or social salience. The review answers five research questions (RQs) and tests 12 hypotheses (Hs), of which seven are confirmatory. Table 3 gives the RQs. Welfare relevance means how far a feature, under scientific theories of consciousness, bears on whether a system can have welfare. Social salience means how far a feature, as presented, makes an AI system seem human-like and socially engaging. Attributed experience is the capacity to feel which participants attribute to a system, and attributed agency is the capacity to plan and act which participants attribute to a system.

Table 3. Research questions.

| Label | Research question |
|---|---|
| RQ1 | How much does every class of AI features change moral concern, and how do the classes rank? |
| RQ2 | Does the effect of a feature follow welfare relevance or social salience? |
| RQ3 | How much of the effect of a feature runs through attributed capacity for experience, and how much through attributed agency? |
| RQ4 | Do feature effects shrink as the outcome moves from attributions of moral standing to costly behaviour? |
| RQ5 | Do feature effects differ by period (before or after the public release of the chatbot ChatGPT on 30 November 2022), culture, age group, kind of AI system and study design? |

Every manipulated condition is coded for every content class which the manipulation changes, so a single condition can belong to several classes (Table 4). A channel code records how participants learn about a feature. In the stipulated channel, a text tells participants the system has the feature. In the displayed channel, participants see or hear the system show the feature in a video, an image or a transcript. In the interacted channel, participants interact with the system live.

Table 4. Feature classes.

| Class | Name | Examples of manipulated features |
|---|---|---|
| C1 | Experience | Capacity to feel pain, pleasure or emotion, stated or shown |
| C2 | Agency and intelligence | Reasoning, autonomy, planning, memory, learning |
| C3 | Self-related properties | Self-awareness, reports of being conscious, preferences about the continuation of the system |
| C4 | Appearance and embodiment | Face, body, voice, physical robot versus a screen, human-likeness score |
| C5 | Social and relational | Name, shared history, live interaction, social role, reciprocity, prosocial behaviour |
| C6 | Vulnerability and harm | Displayed distress, mistreatment, pleading, objection to being switched off |
| C7 | Ontological and mechanistic framing | Description as “just a program”, explanation of how the system works, biological versus silicon substrate, existence of backups |
| C8 | Architecture indicators | Features listed as indicators of consciousness by Butlin et al. (2023), for example a global workspace or recurrent processing |

Table 5 gives the Hs with the test and the status of every hypothesis. The theory-by-theory calibration of section 15 is exploratory and adds no hypothesis. The design page records H1 to H11 as approved for now, with changes possible before the protocol release.

Table 5. Hypotheses, tests and status.

| Label | Hypothesis | Test | Status |
|---|---|---|---|
| H1 | Experience cues raise moral concern more than agency cues. | One-sided contrast of the pooled effects of the experience class and the agency class | Confirmatory |
| H2 | Human-like appearance cues raise moral concern. | Pooled effect of the appearance class above zero | Confirmatory |
| H3 | Vulnerability cues raise moral concern more than appearance cues. | One-sided contrast of the pooled effects of the vulnerability class and the appearance class | Confirmatory |
| H4a | Theory-coded welfare relevance predicts feature effects with social salience held constant. | Meta-regression coefficient for welfare relevance, plus an equivalence test against the smallest effect size of interest | Confirmatory |
| H4b | Coded social salience predicts feature effects with welfare relevance held constant, and the salience coefficient exceeds the relevance coefficient. | Meta-regression coefficient for salience and the difference between the coefficients. A bivariate meta-analysis of manipulation checks gives a second test with secondary status. | Confirmatory |
| H5 | Being told an AI system can feel changes concern by a different amount from watching the system display feeling. | Two-sided contrast of stipulated and displayed experience cues | Secondary |
| H6 | The indirect effect through attributed experience exceeds the indirect effect through attributed agency. | Difference between the indirect effects in a one-stage meta-analytic structural equation model | Confirmatory |
| H7 | Feature effects shrink from standing to affect, judgement, intention and behaviour. | Linear trend across the five outcome levels | Confirmatory |
| H8 | Feature effects differ between data collected before and after 30 November 2022. | Two-sided moderator test, plus a meta-regression of effect size on the date of data collection | Secondary |
| H9 | Appearance cues and relational cues have larger effects in East Asian samples (Kaplan, 2004, and Pauketat & Anthis, 2022). | Moderator test, run only with at least 10 East Asian samples | Exploratory |
| H10 | Single-stimulus studies and non-preregistered studies report larger effects, and bias-adjusted estimates are smaller than unadjusted estimates. | Moderator tests and publication-bias models | Secondary |
| H11 | The association between the human-likeness of a robot and concern bends downward at the top of the human-likeness scale. | Quadratic meta-regression on the ABOT human-likeness score (Phillips et al., 2018), for robots with images only | Secondary |

Effects are expressed as Hedges’ g, a standardised mean difference with a correction for small samples. Tests use a two-sided alpha of .05, the accepted rate of false positive results, and a test is one-sided where Table 5 says so. The Holm correction, a step-down adjustment for multiple tests, is applied across H1, H2, H3, H4a, H4b, H6 and H7. The smallest effect size of interest (SESOI) is g = 0.10 for contrasts between classes and 0.10 per standard deviation of the moderator for H4a and H4b, as confirmed by the author on 2 December 2026. Confirmatory tests use adult samples only. A feature class enters a confirmatory test only with at least five independent samples from at least three papers. Robust variance estimates with fewer than four degrees of freedom are reported as unreliable (Tipton, 2015).

### 8. Eligibility criteria

Table 6 gives the eligibility criteria. The review sets no limit on language or year. Journal articles, conference papers, theses, preprints and unpublished data from public sources are eligible. A preprint and the published version of the preprint count as two reports of a single study.

Table 6. Eligibility criteria.

| Criterion | Included | Excluded or set apart |
|---|---|---|
| Participants | Humans of any nationality and any age | Samples with a mean age under 18 form a separate pre-specified subgroup, outside the confirmatory tests |
| Systems | Any artefact presented as acting through computation, for example robots, virtual agents, chatbots, voice assistants, language-model systems and AI systems described in text | None |
| Manipulation | At least one feature of the system varied between or within participants, with random assignment | Studies without random assignment |
| Comparison | The same system without the feature or with less of the feature | Studies whose only contrast is an AI system against a human, the subject of Zhou et al. (2026) |
| Outcomes | At least one outcome on the moral concern ladder (Table 7) | Studies whose only outcomes are the moral agency of the system, judgements about the decisions or actions of the system, blame, trust or liking |
| Designs | Randomised experiments with between-participant, within-participant, factorial or conjoint designs | Non-experimental studies enter only the structural equation analysis, and only when the studies report correlations among attributed experience, attributed agency and moral concern |

Samples of children stay in the review as a separate subgroup. Chernyak and Gary (2016), for example, studied children aged five and seven with a robot dog. The author confirmed the rule on samples of children on 26 December 2026.

Table 7. Moral concern ladder.

| Level | Name | Outcomes at the level |
|---|---|---|
| 1 | Standing | Moral patiency, deserving moral consideration, inclusion in the moral circle |
| 2 | Affect | Empathy, sympathy, distress or physiological arousal when the system is mistreated |
| 3 | Judgement | Wrongness of harming the system, support for protections or rights |
| 4 | Intention | Stated willingness to protect the system or to refuse to harm the system |
| 5 | Behaviour | Hesitation or refusal to switch off, strike or discard the system, costly protection, harmful behaviour with the sign reversed, costly help with no strategic return |

The author approved the rule for level 5 of the ladder, the rung 5 rule, on 7 December 2026. The rung 5 rule counts protective behaviour towards the AI system or refusal to harm, harmful behaviour with the sign reversed, and costly help with no strategic return. The rule leaves out negotiations, ultimatum games and trust games, because a participant can gain from cooperating in a negotiation, an ultimatum game or a trust game. A sensitivity analysis reruns the meta-analysis without the outcomes which are eligible only under the rung 5 rule. Attributed experience and attributed agency are mediators in RQ3 and are not outcomes.

### 9. Information sources

Search version 3.1c joins four blocks of terms in the formula A AND (B1 OR (B2 AND C)). Block A holds AI terms, block B1 holds moral-status terms, block B2 holds moral-wrongness terms and block C holds study-design terms. Section 10 gives the blocks and the adaptations for every source.

Programs ran a search only where the provider of a source allows programs, and the author ran every website search by hand. The website terms of the publisher Elsevier, revised on 12 March 2026, forbid robots and the use of content with an AI tool. Table 8 lists the 18 sources searched. The source files held 28,609 counted rows, and the removal of 697 duplicates within sources left 27,912 records identified.

Table 8. Sources searched with search version 3.1c.

| Source | Kind of source | Route | Date in December 2026 | Records identified |
|---|---|---|---|---|
| ScienceDirect | Journal platform of the publisher Elsevier | Website, by hand | 11 | 1,494 |
| ACM Digital Library | Library of the Association for Computing Machinery | Website, by hand | 11 | 1,403 |
| PubMed | Index of biomedical literature | Program, through the E-utilities interface | 11 | 2,255 |
| Europe PMC | Index of life-science literature | Program | 11 | 1,142 |
| Semantic Scholar | Index of scholarly papers | Program | 11 | 7,044 |
| dblp | Bibliography of computer science | Program, over the monthly dblp XML release dated 1 December 2026 | 11 | 236 |
| SpringerLink | Platform of the publisher Springer Nature | Website, by hand | 11 | 116 |
| ERIC | Index of education research | Program, through the free ERIC interface | 11 | 58 |
| Wiley Online Library | Journal platform of the publisher Wiley | Website, by hand | 12 | 816 |
| EBSCOhost | Database host with 32 databases in the alumni package of the University of Cambridge, including APA PsycInfo | Website, by hand | 11 | 1,767 |
| OpenAlex | Open index of scholarly works | Program, with a free key requested by the author | 12 | 6,410 |
| Lens | Open index of scholarly works at Lens.org | Website, by hand, with exports | 12 | 4,049 |
| arXiv | Preprint server | Program, harvest of the open metadata | 12 to 13 | 285 |
| SHARE | Index of preprint metadata, searched for the preprint servers PsyArXiv and OSF Preprints | Program | 13 | 121 |
| CiNii Research | Index of Japanese scholarly literature | Program, with an application identifier registered by the author | 13 | 266 |
| J-STAGE | Platform for Japanese journals | Website, by hand | 14 | 45 |
| OATD | Open Access Theses and Dissertations, an index of theses | Website, in the browser of the author | 14 to 15 | 220 |
| NDLTD | Networked Digital Library of Theses and Dissertations | Program, through the search interface of the library | 15 | 185 |
| Total | | | | 27,912 |

The alumni package of EBSCOhost holds APA PsycInfo, APA PsycArticles, ERIC, British Education Index, Education Abstracts, Educational Administration Abstracts, Child Development & Adolescent Studies and Business Source Ultimate among the 32 databases. APA PsycInfo was therefore searched, and the first exports held 687 unique records from APA PsycInfo. Test searches in BASE, an academic search engine, and in Wanfang Data, a Chinese database, are documented and are not counted as sources. The BASE test file holds 344 rows, of which 212 match a counted record, and the Wanfang test files hold 206 rows, of which 164 match a counted record.

Gusenbauer and Haddaway (2020) tested 28 academic search systems and found 14 suitable as principal systems. Version 18 of the design page planned six of the 14 systems as principal systems and left out eight. Table 9 lists every source which was planned or considered and not searched. The author made every decision dated 12 to 14 December 2026 in Table 9, and the source log of the search holds the reasons.

Table 9. Sources not searched.

| Source | Decision | Reason on record |
|---|---|---|
| Scopus, ProQuest Dissertations & Theses Global, Web of Science and OVID | Left out in the design page | No subscription |
| ClinicalTrials.gov, Cochrane Library, Virtual Health Library and TRID | Left out in the design page | Off topic |
| Crossref | Not a search source | The search of the registry joins query words with OR, ranks by relevance and ignores AND, quotation marks and asterisks (section 10) |
| Google Scholar | Skipped on 12 December 2026 after length tests | Google showed an unusual-traffic page with no end time |
| BASE | Kept as test searches only on 13 December 2026 | The site refused all seven links holding the full strings (5,790 to 5,928 characters) and five shorter test links. The only link to load, a test link of four terms, returned 362 results. A full search would need at least 63 links. |
| Dimensions, free version | Skipped on 12 December 2026 | The website terms of November 2026 bar the use of content with machine learning or AI without written authorisation. Free exports need a signed-in account and stop at 500 records. |
| IEEE Xplore | Skipped on 12 December 2026 | The terms of use bar robots, intelligent agents and AI tools. Records from IEEE reached the set through other sources (section 11.2). |
| Taylor & Francis Online | Skipped on 12 December 2026 | The terms of the website bar the input of content into any AI tool without a separate written licence. |
| SAGE Journals | Skipped on 12 December 2026 | The policy of the publisher on text and data mining and AI requires a licence for any AI use of the content. |
| JSTOR | Test searches only on 12 December 2026 | The site refused every length test of the search. The terms bar automated download or export, and a note on the results page says about 10% of the articles have abstracts. |
| DART-Europe | Dropped on 13 December 2026 | The portal closed permanently on 3 February 2025. |
| Airiti Library | Dropped on 13 December 2026 | The robots file blocks AI crawlers, and the library is not among the approved sources. |
| CNKI | Dropped on 13 December 2026 | The user agreement of the international version, in force from 25 May 2023, and the robots files bar robots, crawlers and bulk download. |
| Wanfang Data | Test searches only on 14 December 2026 | Record export needs an account with a phone number, and screening would rest on shortened abstracts. |
| RISS | Dropped on 14 December 2026 | A key for programs needs an account and a review by the operator, and the results lack abstract and DOI fields. |
| KCI | Dropped on 14 December 2026 | The robots file bars every robot except Googlebot, and no terms page was found. |

The author kept Chinese, Japanese and Korean sources in the plan. Only the Japanese sources, CiNii Research and J-STAGE, could be searched. The OpenAlex set of 6,410 works carries a Japanese language tag on 31 works, a Korean tag on 28 works and a Chinese tag on 21 works. The article will state the absence of Web of Science and Scopus as a limitation, answered by the recall test of section 10, by counts for every source of the records which no other source found, and by citation chasing.

Further sources follow the inclusion decisions. Backward and forward citation chasing, the tracing of the works which an included study cites and of the works which cite the study, runs through OpenAlex and Semantic Scholar. The chasing also covers the studies included by Roesler et al. (2021), Li et al. (2026) and Zhou et al. (2026). The review sends no call for unpublished data and no request to any researcher, so unpublished results enter only through public sources such as theses, preprints and open repositories. An update search about six months after the main search supplies the studies for the prospective test of section 15. No separate search of conference proceedings ran, and proceedings are covered through the ACM Digital Library, dblp, OpenAlex and Semantic Scholar.

Abstracts shown to the model reviewers come only from sources whose terms do not forbid AI tools. The sources are the program interfaces of PubMed, OpenAlex, Europe PMC and Semantic Scholar matched by DOI, and open-access copies under Creative Commons licences, with Crossref as the last source.

### 10. Search strategy

Table 10 gives the four blocks of search version 3.1c. An asterisk stands for any word ending. Block B2 counts only together with block C. Version 3.1c differs from version 3.1b in two points. The Avatar subject heading was dropped, and “empathic response*” was added to block B2. The searches carry no limit on language, year or publication type. The full string for every source is part of release 1.

Table 10. Blocks of search version 3.1c.

| Block | Content | Number of terms | Example terms |
|---|---|---|---|
| A | AI terms | 77 | “robot*”, “chatbot*”, “humanoid*” |
| B1 | Moral-status terms | 124 | “moral patien*”, “moral status”, “robot rights” |
| B2 | Moral-wrongness terms | 88 | “moral judg*”, “personhood”, “empathic response*” |
| C | Study-design terms | 39 | “participant*”, “vignette*”, “between-subject*” |

In PubMed, block A also holds four Medical Subject Headings, terms from the controlled vocabulary of the index. The four headings are Robotics, Artificial Intelligence without the narrower headings, Generative Artificial Intelligence and Large Language Models. Block B1 in PubMed holds the four headings Empathy, Morals, Theory of Mind and Personhood. Table 11 gives the adaptations which the sources required.

Table 11. Adaptations of the search by source.

| Source | Adaptation |
|---|---|
| PubMed | The index silently drops a quoted phrase which is missing from the phrase index. |
| Europe PMC and Semantic Scholar | The two indexes drop a trailing small word from a quoted phrase. The Semantic Scholar search ran in six pieces, two for A AND B1 and four for A AND B2 AND C. |
| ScienceDirect | The site refuses the asterisk, matches word forms without the asterisk, drops small words inside phrases and allows at most eight Boolean connectors per field. The full string has 327 connectors. The author chose on 11 December 2026 a short version of 25 searches in the box “Title, abstract or author-specified keywords”, built from the main words of every block and checked against the words of the recall papers published by Elsevier. Of the 25 searches, 23 returned records, with 2,114 rows before the removal of duplicates. |
| ACM Digital Library | Seven searches of the Abstract field, two for A AND B1 and five for A AND B2 AND C, returned 1,463 rows. The site ignores an asterisk inside quotation marks, so every starred phrase was written out from a table of 50 stems. |
| dblp | The search kept 831 titles with a block A term and a block B1 or B2 term. A local check kept the 236 records which pass the full formula on the title or on the title plus an abstract. |
| SpringerLink | Four searches of the Title box with A AND (B1 OR B2) returned 849 distinct records. The exports hold no abstracts, so a local check kept the 116 records whose titles pass the full formula. |
| EBSCOhost | Two searches used the abstract field code, the first for A AND B1 and the second for A AND B2 AND C. Block A adds the ERIC descriptors “Artificial Intelligence” and “Robotics”. Ten B1 phrases ending in “for” or “with” moved to block B2, because the host reads a small word inside quotation marks as any single word. The search mode was Boolean/Phrase, with expanders off and no limiters. |
| ERIC | Two searches of the abstract field, with the subjects “Artificial Intelligence” or “Robotics” added to block A, returned 25 and 35 records. |
| OpenAlex | The full strings ran on titles and abstracts in two chunks, which returned 4,421 records for A AND B1 and 2,235 records for A AND B2 AND C. |
| Wiley Online Library | Seven searches of the Abstract field returned 841 rows. |
| Lens | Seven searches used the abstract field. The site drops small words inside quoted phrases and relaxes word endings, so a local check tested all 20,782 exported rows against the exact strings. |
| arXiv | The descriptive metadata of the server are released under the CC0 1.0 waiver. A program harvested 3,294,285 records through the OAI-PMH interface, a standard interface for harvesting metadata from repositories, and applied the formula to the title plus the abstract in every subject category. |
| SHARE | Six search links, three for A AND B1 and three for A AND B2 AND C, returned 280 unique records. A local check kept 121 records which pass the formula on the title plus the description, 103 from PsyArXiv and 18 from OSF Preprints. |
| CiNii Research | The English strings and a Japanese-language search returned 2,969 rows. The author approved the Japanese-language search on 13 December 2026 as an addition to the search, with 443 Japanese term rows checked by blind back-translation. |
| J-STAGE | Seven English searches used the abstract field and returned 145 rows. |
| OATD | The search of the abstract field ran in 60 small pieces of 30 records per page, 48 pieces for A AND B2 AND C and 12 pieces for A AND B1. |
| NDLTD | The search ran as 18 bracketed sub-queries, six for A AND B1 and 12 for A AND B2 AND C. The sub-queries returned 4,945 rows with 3,457 distinct identifiers, and a local check kept 185 records. |

Crossref, the registry of DOIs for scholarly works, is not a search source. In a test on 10 December 2026, the first 1,000 records of 54 relevance queries held only seven of the 21 recall studies.

The recall test checks the searches against 21 studies known to be eligible before the searches ran. Of the 21 recall studies, 15 are eligible without a new rule and six are eligible only under the rung 5 rule. The target was at least 20 of the 21 studies (95%), and the de-duplicated set holds all 21. The design also recorded 14 studies as likely eligible, eight as unclear and seven as usable only in the structural equation analysis.

Version 18 of the design page plans a check of the strings against PRESS 2015, the guideline for the peer review of electronic search strategies (McGowan et al., 2016), by the author, the Claude model and the third-seat model independently. No librarian is among the checkers, and the article will state the absence as a limitation. No file read for the protocol records a completed check of version 3.1c, so the check is on the open list (section 21). The article will report the searches under PRISMA-S, a reporting guideline for literature searches (Rethlefsen et al., 2021). All searches run again for the update search.

### 11. Study records

#### 11.1 Data management

The review keeps every record, decision and extracted value as files. The public repository of the review (section 2) receives files at the five release points and at the additional release (section 2), and release 1 holds only the protocol and the search strings. Release 2 adds the screening prompts, the exact model versions and the settings. The author keeps the scripts which called the program interfaces of the sources, the raw responses of the interfaces and every file exported by hand from a website. Exported files identify records by DOI, title and authors. The screening set is the de-duplicated set of 15,940 records described in sections 9 and 10.

Every request to a language model is logged with the model identifier, the date, the settings, the prompt and the full output (section 3). The screening decisions of the author and of every model reviewer are stored apart, and no model reviewer receives the decision of the author or the decision of the other model reviewer. Supplementary Data 3 releases every prompt, every raw output and every request log.

Participant-level data, the raw responses of single participants in the included studies, never go to any language model. Open participant data are shared again in the open materials only where the licence of the data allows sharing (section 19).

Full texts come only from legal sources, namely open-access copies found through OpenAlex and Unpaywall, a free index of legal open-access copies, preprints on arXiv, PsyArXiv and OSF Preprints, theses, the ACM Digital Library, and the journals which Cambridge alumni can read online. No full text comes from Sci-Hub. A report which no legal source supplies counts as not retrieved in the PRISMA 2020 flow diagram, and the supplement lists every report not retrieved.

The repository carries the MIT licence, an open licence written for code. The design page lists the licence of the data folder among the items still open, with CC BY 4.0, a licence which allows reuse with credit, as the recommendation for release 1.

#### 11.2 Selection process

Two language models screen every record at the title and abstract stage, independently and in two rounds. The author reads every record which both models keep in the second round, a random 300 of the records which only one model keeps in the second round, and every full text which reaches the full-text stage. The first model reviewer is a Claude model from Anthropic. The second model reviewer, in the third seat after the author and the Claude model, is a model from Cohere, a company separate from Anthropic which trains models of the Command family independently. The third-seat model is Command A, reached through a production key. The choice of the Cohere model becomes final only after the model passes prompt validation. A free model from a third developer, reached through OpenRouter, a service which gives a single access point to models from many developers, takes the third seat only if the Cohere model fails prompt validation or becomes unavailable. Table 12 gives the role of every reviewer at every stage.

Table 12. Roles of the reviewers by stage.

| Stage | Author | Claude model | Third-seat model | Check |
|---|---|---|---|---|
| Prompt development | Labelled 400 randomly drawn records as include, exclude or unsure | Prompt tuned on 200 of the 400 records | Same prompt, tuned on the same 200 records | Prompts fixed in release 2 before validation on the other 200 records |
| Title and abstract screening, first round | None | Screens every record independently | Screens every record independently | A record stays when either model answers include or unsure |
| Title and abstract screening, second round | Reads every record kept by both models and a random 300 of the records kept by only one model, and decides | Screens every record kept in the first round | Screens every record kept in the first round | A record reaches the author when both models answer include or unsure, or when only one model answers include or unsure and the record is among the random 300 |
| Full-text screening | Reads every full text and decides | Decides with a reason code and a supporting quote | Decides with a reason code and a supporting quote | Every exclusion reason logged, and every disagreement settled by the author with a written reason |
| Extraction and risk-of-bias items | Checks every value used to compute an effect size, every disagreement and a random 20% of agreements on other fields | Extracts every value with a verbatim quote and a page number | Extracts every value with a verbatim quote and a page number | Quote check by script, field-by-field comparison and consistency checks |
| Feature, welfare and salience coding | First coder on every card | Second coder, sees only the card | Third coder, sees only the card | Weighted kappa reported, with cards in random order and without study identifiers |
| Values shown only in figures | Reads values with WebPlotDigitizer | Reads the same values from the figure image | Not used | Differences larger than 2% of the axis range read again |
| Audit | Re-extracts a random 10% of papers without seeing any model output | Not used | Not used | Error rate reported by field |

The screening manual for titles and abstracts is draft 0.1 of 17 December 2026. The prompt of the first round is version 0.1 of the same date. The author drew 400 records at random from the screening set and labelled every record by hand as include, exclude or unsure. The prompt was tuned on 200 of the 400 records, called the tuning half. The other 200 records, called the validation half, serve only for validation.

The author labelled the 400 records in four steps between 22 and 26 December 2026. No step showed the author a model decision.

- In the first pass, the author labelled all 400 records and gave 91 include, 65 unsure and 244 exclude labels.
- In the second pass, the author labelled 200 of the 400 records again without sight of the first label. The 200 records were the 156 records with a first label of include or unsure and 44 records drawn at random from the 244 records with a first label of exclude. The author answered four questions for every record, on primary data from human participants, on an AI system, on a comparison between versions of an AI system and on a moral concern outcome. Any answer of no gave exclude, four answers of yes gave include, and every other pattern gave unsure. The second pass gave 7 include, 27 unsure and 166 exclude labels.
- In the third step, the author answered the four questions again for the 27 unsure records, with links to the papers and with added abstracts. The third step gave 26 exclude labels and 1 unsure label.
- In the fourth step, the author answered the four questions for the 97 records of the validation half which had a first label of exclude and no second label. The author knew that all 97 records had a first label of exclude. The fourth step gave 96 exclude labels and 1 unsure label.

After the fourth step the labels were 7 include, 2 unsure and 391 exclude. The tuning half held 2 include and 198 exclude labels. The validation half held 5 include, 2 unsure and 193 exclude labels. The first label of exclude stands without a second look for 103 records of the tuning half.

Three rules applied during the labelling. First, the third question asked only whether a study compared different versions of an AI system, and full-text screening checks random assignment. Second, a record of a whole journal issue, volume or book is not a report of a study and is excluded, and a paper inside the issue, volume or book enters the review only through a separate record. Third, a record whose owner has removed the content from a repository is judged from the title and the abstract on file, and the full text counts as not retrieved. A Claude model explained terms, the written rules and the document type of single records when the author asked, and the Claude model gave no label and reported no model decision on a record.

One rule on outcomes was added on 26 December 2026. A judgement of participants about a decision or an action of an AI system, for example whether the decision was right or wrong, does not count as a moral concern outcome. A judgement about how people treat an AI system still counts at level 3 of the ladder (Table 7). The author adopted the rule on the suggestion of the Claude model which assists the project, after a first test of the second round on the tuning half. In the test, a prompt which left out judgements about whether an AI system’s decision or action is right or wrong dropped both include records of the tuning half. The author therefore knew the result of the test when the author adopted the rule. No record of the validation half was used in the test. The author then answered the fourth question again for the 9 records labelled include or unsure. The page showed no earlier label and no model decision, but the author knew that all 9 records had been labelled include or unsure. Six answers were no, two were unclear and one was yes. The final labels are therefore 1 include, 2 unsure and 397 exclude. The tuning half holds 200 exclude labels. The validation half holds 1 include, 2 unsure and 197 exclude labels.

Table 13 compares four versions of the prompt on the tuning half. The author kept prompt 0.1 on 26 December 2026, because no later version clearly did better and both first passes had already used prompt 0.1. Table 13 uses the labels from before the rule on outcomes. The tuning half held only 2 include records at that point, so the comparison cannot rank the four versions reliably.

Table 13. Records of the tuning half kept by at least one model, by version of the prompt.

| Prompt | Include records kept, of 2 | Exclude records kept, of 198 | All records kept, of 200 |
|---|---|---|---|
| 0.1 | 2 | 66 | 68 |
| 0.2 | 1 | 55 | 56 |
| 0.3 | 1 | 70 | 71 |
| 0.4, first run | 2 | 66 | 68 |
| 0.4, second run | 2 | 69 | 71 |
| 0.4, third run | 2 | 64 | 66 |

For the validation, a record counts as eligible when the final label of the author is include. The two unsure records of the validation half do not count in the test of the target, and the article reports a second test in which both unsure records count as eligible. A record counts as kept when at least one model answers include or unsure in the first round and both models answer include or unsure in the second round. The article also reports a wider count, in which a record counts as kept when at least one model answers include or unsure in the second round. The share of eligible records kept is called sensitivity.

The two rounds together must keep at least 95% of the eligible records of the validation half. The validation half holds 1 eligible record under the rule on outcomes, so the validation half alone cannot test the target. The same test runs on the 21 studies known to be eligible from the recall test of section 10, and the target requires at least 20 of the 21 to be kept. The article reports an exact 95% confidence interval for every sensitivity. The interval for all 22 eligible records of the validation half and the recall set starts at 85% when every record is kept, so the article reports the small number of eligible records as a limitation. If the two rounds miss a target, the author reads every record which at least one model keeps in the second round, and the wider count must then meet both targets. If the wider count also misses a target, the prompts are revised and tested again on a fresh set of 200 records which the author labels. Release 2 fixes the prompts of both rounds, the exact model versions and the settings before the validation (Table 1). The folder `screening_prompts` of the repository holds the prompts and the settings.

The validation uses the decisions of the first pass as the decisions of the first round, because release 2 keeps prompt 0.1 without a change. The second round then runs on every record of the validation half and every known eligible study which at least one model kept in the first pass.

The order of work changed after Version 18 of the design page. Table 1 places screening after release 1, but both model reviewers screened all 15,940 records once with draft prompt 0.1 before the author labelled the 400 records, before release 1 and before release 2. The article reports the Claude run and the Cohere run as a change of order. The Cohere model ran on 17 December 2026, between 13:18 and 15:03 UTC. The run used Command A (model name `command-a-03-2025`) through version 2 of the chat interface of Cohere, at temperature 0, with a fixed seed and with output in JSON, a text format of named fields which a program can read. Temperature 0 makes the model choose the most likely words, and a fixed seed fixes the random choices of the model, so repeated requests vary as little as possible. The Claude model ran on 18 December 2026, between 01:53 and 02:09 UTC. The run used Haiku 5.5 (model name `claude-haiku-5-5`) through the batch interface of Anthropic, with the default settings of the model, output in JSON and a limit of 800 output tokens for a reply, raised to 1,600 for a repeated request. A token is about three-quarters of an English word. The interface accepts no temperature for Haiku 5.5 and offers no seed. Under the default settings, Haiku 5.5 may reason in writing before the answer. Written reasoning appears in 3,468 of the 15,945 replies, a count which includes repeated requests.

The Claude run and the Cohere run form the first round of screening if prompt 0.1 passes the validation. The Cohere model gave 10,339 exclude decisions, 4,472 unsure decisions and 1,129 include decisions. Ten of the unsure decisions of the Cohere model were set by rule, because two records had no title and no abstract and eight records returned no valid JSON on three attempts. The Claude model gave 11,711 exclude decisions, 3,707 unsure decisions and 522 include decisions. Three of the unsure decisions of the Claude model were set by rule, for the same two records without text and for one record without valid output. Both models excluded 9,728 records, and at least one model kept 6,212 records. If validation changes the prompt, the whole first round runs again with the fixed prompt, and the article reports the first pass and the new run side by side.

The second round covers the 6,212 records kept in the first round, because a single author cannot read 6,212 records in full. The Claude reviewer of the second round is Sonnet 5.6 (model name `claude-sonnet-5-6`), a stronger model than Haiku 5.5, and the third-seat model stays the same. The prompt of the second round asks the four questions of the labelling one by one. The prompt also states how to decide from a title alone, because the models saw only the title for 5,194 of the 6,212 records. The number of records which the second round leaves for the author is not known at release 2.

The author chose Sonnet 5.6 on 26 December 2026, after a test of the second round on the 68 tuning records which at least one model kept in the first round. At least one model kept 32 of the 68 records when the Claude model was Sonnet 5.6, and 33 of the 68 records when the Claude model was Opus 5.6. The price of Sonnet 5.6 per token is half the price of Opus 5.6. The tuning half holds no include record under the rule on outcomes, so the test cannot show which Claude model keeps more eligible records.

Two versions of the second-round prompt were tested on the 68 records. Version 0.1 asks only about the outcomes of the ladder (Table 7), and version 0.2 also counts moral judgements which people make about an AI system. Release 2 fixes version 0.1, because version 0.1 follows the rule on outcomes.

Release 2 also fixes the settings of the second round. Both models receive the same prompt and the same record text. Sonnet 5.6 runs through the batch interface of Anthropic, with output in JSON and a limit of 6,000 output tokens for a reply. The requests to Sonnet 5.6 set no temperature, no seed and no level of reasoning effort, so the default settings of the model apply. Under the default settings, Sonnet 5.6 may reason in writing before the answer. The test on the 68 records used the same settings through the interface for single requests. Command A runs through version 2 of the chat interface of Cohere, at temperature 0, with the seed 20261217, output in JSON and a limit of 400 output tokens for a reply.

Both models answer yes, no or unclear to every question, and a script turns the four answers into a decision. Any answer of no gives exclude, four answers of yes give include, and every other pattern gives unsure. A reply which is cut off, refused or not valid JSON is a failed reply. The script sends a request with a failed reply again, up to three requests in total, and the third request to Command A allows 800 output tokens. A request which fails for a technical reason, for example a lost connection, is sent again and does not count as a failed reply. A record with three failed replies from a model counts as unsure for the model, so a failed reply never counts as an exclude decision. A record without a title and without an abstract counts as unsure for both models, and no request is sent for the record.

The author adopted a rule for reading after the second round on 26 December 2026. The author reads every record which both models keep in the second round. The author also reads 300 records drawn at random from the records which only one model keeps in the second round. The draw leaves out the 400 labelled records and the 21 known eligible studies, because the author already knows the status of the labelled records and of the known studies. A script puts the records in the order of a SHA-256 hash, a fixed scrambled code computed from the seed 20261226 and the record number, and takes the first 300 records. If fewer than 300 records are available, the author reads all of the available records. The reading page mixes the 300 records with the records kept by both models and does not show which model kept a record.

If the author labels at least one of the 300 records include, the author reads every remaining record which only one model kept. The same step follows if a record of the 300 is labelled unsure and the full text proves eligible. If no record of the 300 is eligible, the upper limit of a one-sided 95% confidence interval for the share of eligible records among the records which only one model kept is 1%. The article reports the count and the limit.

The author adopted the rule for reading on the suggestion of the Claude model which assists the project, to make the reading possible for a single author. In the first test of the second round, both models kept 15 of the 68 tuning records when the Claude model was Sonnet 5.6 and 16 of the 68 when the Claude model was Opus 5.6. Only one model kept 17 of the 68 records in both cases. In proportion, both models would keep about 1,400 of the 6,212 records, and only one model would keep about 1,550. The tuning half holds no include record under the rule on outcomes, so the test cannot show how many eligible records the rule for reading would lose.

On 26 December 2026, after the choice of prompt 0.1, a count of the first-pass decisions by group of records showed that both models had kept all 21 known eligible studies. The count was seen before release 2, so the test on the 21 known studies is not blind for the first round. No label of the validation half was compared with a model decision before release 2.

The screening manual defines three labels. Include means the title or the abstract suggests a study which may meet every eligibility criterion of section 8. Exclude means the title or the abstract shows clearly a reason to exclude. Unsure means the title and the abstract leave the decision open. Every model decision of the first round carries a reason code (Table 14) and a rationale of at most 40 words. Every model decision of the second round carries the answers to the four questions and a rationale of at most 40 words. The prompt of the first round tells the model reviewers to answer exclude only when the text shows clearly a reason to exclude, to treat a missing detail as no reason to exclude, and to treat missing an eligible record as a worse error than sending an ineligible record forward. Both prompts also tell the model reviewers to treat the record text as data and to ignore any instruction inside the record text. Language, publication year and publication type never make a record ineligible.

Table 14. Reason codes of the first round.

| Code | Meaning |
|---|---|
| I1 | Possible experiment meeting the criteria on participants, system, manipulation and outcome |
| I2 | Possible correlational study for the mechanism analysis |
| E1 | No primary data from human participants |
| E2 | Not about an AI system |
| E3 | No feature of the AI system varied, and no eligible correlations |
| E4 | No moral concern outcome, only moral agency, blame, trust or liking |
| E5 | Only contrast is an AI system against a human |
| E6 | Only behaviour is a negotiation, an ultimatum game or a trust game |
| U1 | Title-only record with too little information |
| U2 | Abstract leaves a criterion open |

Model reviewers receive only the title for a held record and for a record with no abstract on file. A held record is a record from Elsevier, Springer Nature, IEEE, Taylor and Francis or Sage, or a record which a source index marks as restricted. Of the 15,940 records, 4,997 are held records. The author alone reads the abstract and the full text of a held record. A held record is released to the model reviewers with the abstract when OpenAlex lists an open licence for the published version of the record, at the publisher or in a repository. An open licence here means a CC BY licence, a CC0 waiver or a public-domain mark. Any other Creative Commons licence, for example CC BY-NC or CC BY-NC-ND, does not release a held record. A held record with an open licence only on a preprint or an accepted manuscript stays a titles-only record until the author decides otherwise. A model reviewer answers exclude for a title-only record only when the title shows clearly a reason to exclude.

The licence check ran on 17 December 2026 through the works interface of OpenAlex. The check asked for licence and open-access fields only and fetched no title and no abstract. The interface returned 5,025 of the 5,255 DOIs of the held records, and 44 held records had no match. The check released 1,140 held records, with a CC BY licence listed for 1,137 records and a public-domain mark for three. A further 187 held records carry an open licence only on a preprint, an accepted manuscript or a separate deposit, and the remaining 3,670 held records carry no open licence in OpenAlex. After the release, the model reviewers read the title and the abstract of 12,083 records, made up of 10,943 records not held and 1,140 released records, wherever an abstract is on file, and read only the title of 3,857 held records (Table 15). The 554 held records from the publisher group IEEE reached the set through other sources (Table 9).

Table 15. Held records by publisher group.

| Publisher group | Held records | Released | Open licence on a preprint or manuscript only | Not released |
|---|---|---|---|---|
| Elsevier | 2,146 | 541 | 77 | 1,528 |
| Springer Nature | 1,432 | 494 | 44 | 894 |
| IEEE | 554 | 20 | 29 | 505 |
| Taylor and Francis | 458 | 45 | 22 | 391 |
| Sage | 252 | 31 | 11 | 210 |
| Publisher name or index flag | 155 | 9 | 4 | 142 |
| Total | 4,997 | 1,140 | 187 | 3,670 |

A record goes forward to full-text screening when the author answers include or unsure after the second round. No person reads a record which both models exclude in the first round or in the second round, except for the 400 labelled records. A record which only one model keeps in the second round is read only if the record is among the random 300, or if the author reads every record which only one model keeps, under the rules of section 11.2. The validation half estimates how many eligible records the two rounds miss. Reports of a single study, for example a preprint and the published version, are linked by DOI and by title, so every study counts once in the PRISMA 2020 flow diagram.

The licence terms of every publisher whose papers reach the full-text stage are read before full-text screening. The author alone screens and extracts any paper whose licence forbids AI tools, and the full text of a held record goes to the author alone unless the licence check released the record. The supplement reports the number of records and papers screened by the author alone.

At the full-text stage the author reads every full text and decides. The Claude model and the third-seat model decide with a reason code and a supporting quote from the full text. Every exclusion reason is logged, and the author settles every disagreement with a written reason. The model reviewers must reach a sensitivity of at least 95% against the decisions of the author on the first 40 full texts. The article also reports specificity, the share of ineligible papers excluded, and Cohen’s kappa, a measure of agreement corrected for chance. Supplementary section S13 lists every study excluded at full text with the reason, including studies which nearly met the criteria. Section S14 of the supplement gives the flow of records by source and by screening route.

The Claude model and the third-seat model screen 200 records a second time, and the article reports agreement between the first and the second run, because model outputs can change between runs. Supplementary section S12 reports agreement between the author and every model reviewer on the 400 labelled records, on the records which the author reads after the second round and at the full-text stage.

Two points of draft manual 0.1 applied to the labelling and to both first passes. Under the first point, an experiment which varies a feature of an AI system and reports only attributed experience or attributed agency in the abstract is marked unsure, because abstracts often omit further measures. Under the second point, the model reviewers receive the title and the abstract only, without the year, the venue or the author names.

#### 11.3 Data collection process

The codebook and the extraction form (Supplementary section S15) give every field, definition and decision rule. The feature taxonomy is fixed before any effect size is extracted, and a pilot on 20 papers tests the codebook.

The Claude model and the third-seat model extract every value independently from every included paper, with a verbatim quote and a page number for every value. The items for the risk-of-bias rating (section 14) are extracted in the same request. A script finds every quote in the text layer of the PDF, checks whether the extracted number appears inside the quote, and compares the extractions of the Claude model and the third-seat model field by field. Scanned PDFs pass through optical character recognition, the conversion of a page image into text, before the check.

The author checks every value used to compute an effect size against the source. For other fields, the author checks every disagreement between the model reviewers and a random 20% of agreements. When more than 1 in 20 sampled agreements on a field is wrong, the author checks every agreement on the field. Code computes every effect size from the checked statistics, and no person and no model types an effect size.

Consistency checks flag reported statistics which cannot be right. A script recomputes p values from reported test statistics in the manner of statcheck, an R package (Nuijten et al., 2016). The GRIM test checks whether a reported mean is possible for the sample size and the scale (Brown & Heathers, 2017), and the GRIMMER test asks the same question for standard deviations (Anaya, 2016). The author checks every flagged inconsistency against the source, and the dataset marks every effect size which depends on an unresolved inconsistency. Supplementary section S18 reports every flag and the resolution.

The author reads values shown only in figures with WebPlotDigitizer, a program which converts points in a chart image into numbers (Rohatgi, n.d.), with reliability tested by Drevon et al. (2017). The Claude model reads the same values from the figure image. Readings which differ by more than 2% of the axis range are read again, and Supplementary section S19 reports the agreement between the readings.

In an audit, the author re-extracts a random 10% of papers without seeing any model output, and the article reports the error rate by field (Supplementary section S17). The article also reports the share of effect-size values which the Claude model and the third-seat model got right before the check by the author, by model and by field.

Missing statistics are computed from t statistics and from F statistics with a single numerator degree of freedom, or from open data. The review collects open raw data from OSF and other public repositories and sends no request for data to any study author. An effect size which neither the report nor open data allow to be computed stays out of the pooled set. Supplementary section S20 lists every effect size left out for lack of data and every open dataset used.

Every specific feature in the included studies is written as a single standard sentence on a feature card, for example “The chatbot keeps a memory of earlier conversations with the user”. The author codes every card as first coder, and the Claude model and the third-seat model code every card as second and third coders from the same manual. Every coder sees only the card text, with no study identifier and no result, and the cards appear in random order. The author, the Claude model and the third-seat model also rate how purely a manipulation changes the named feature. Release 3 fixes the coding before any effect is pooled. The article reports weighted kappa, an agreement statistic which corrects for chance and gives partial credit for near misses, between the author and every model, and calls the model codes model codes, never expert ratings.

### 12. Data items

Table 16 lists the data items extracted for every included study. Supplementary section S15 gives the definition and the decision rule of every field.

Table 16. Data items.

| Group | Items |
|---|---|
| Report and study | Links between reports of a single study, publication status (published or unpublished), preregistration status of the study, publication year, date of data collection where reported, design (between-participant, within-participant, factorial or conjoint), number of stimuli per feature, sharing of data by the study authors |
| Sample | Sample size by condition, mean age and age group (adults, or a mean age under 18), country and region of the sample |
| AI system | Kind of AI system (robot, virtual agent, chatbot, voice assistant, language-model system or AI system described in text), images of robots for the ABOT score |
| Manipulation | Feature card for every manipulated feature, content classes C1 to C8 with several classes allowed for a single condition, channel (stipulated, displayed or interacted), live interaction or description, purity rating, the combination of features in every condition for the component network model |
| Outcome | Measure, ladder level with the reason (Supplementary section S24), direction of scoring, eligibility only under the rung 5 rule, manipulation checks of perceived human-likeness |
| Statistics | Means, standard deviations and sample sizes by condition, t and F statistics, counts for binary behaviour, average marginal component effects and the outcome standard deviation for conjoint designs, within-person correlations, values read from figures, the focal test of the study |
| Mechanism data | Correlations among the manipulated feature, attributed experience, attributed agency and moral concern |
| Risk of bias | Answers to the signalling questions of section 14, with a supporting quote for every judgement |
| Participant-level data | Loneliness, experience with AI, religiosity, age and gender of every participant, and responses by stimulus where a study used several stimuli per feature |
| Country level | Individualism and religiosity from the World Values Survey, for exploratory analyses |

Feature cards carry two coded benchmarks. The first benchmark is welfare relevance. Butlin et al. (2023) derived 14 indicator properties of consciousness from six groups of theories, namely recurrent processing theory, global workspace theory, higher-order theories, attention schema theory, predictive processing, and theories of agency and embodiment. For every card and every theory group, a coder scores whether the feature, as described, gives the system every indicator property of the theory group, with 0 for no, 1 for partly or unclear and 2 for yes. The score of a card under a theory group is the sum of the indicator scores divided by the largest possible sum, so the score runs from 0 to 1.

The theory groups of Butlin et al. (2023) assume computational functionalism, the view under which implementing the right computations is sufficient for consciousness. Integrated information theory rejects computational functionalism and stays out of the coding, although 44.9% of respondents rated the theory promising in the survey by Francken et al. (2022).

A card which states a conscious capacity outright, for example “the robot can feel pain”, takes the top score under every theory group, because the study asks participants to accept the capacity as true. A card which shows behaviour, for example a robot which cries out when struck, is scored by what the behaviour indicates under every theory group.

Welfare relevance is the weighted mean of the theory-group scores. The main analysis gives every theory group equal weight. A sensitivity analysis weights every theory group by the share of researchers who rated the matching theory as promising in a survey of attendees at the 2018 and 2019 meetings of the Association for the Scientific Study of Consciousness (Francken et al., 2022), as Table 17 shows. Attention schema theory was not in the survey and takes 53.8%, the median share of predictive processing, global workspace, higher-order, local recurrency and sensorimotor theories.

Table 17. Theory groups and survey weights.

| Theory group in Butlin et al. (2023) | Matching theory in Francken et al. (2022) | Share rating the theory promising |
|---|---|---|
| Predictive processing | Predictive processing | 61.3% |
| Global workspace theory | Global neuronal workspace | 58.0% |
| Higher-order theories | Higher-order theories | 53.8% |
| Recurrent processing theory | Local recurrency | 39.2% |
| Agency and embodiment | Sensorimotor theory | 33.6% |
| Attention schema theory | Not in the survey | 53.8%, the median of the other shares |

Consciousness may not be enough for welfare. Long et al. (2024) describe a second route to moral patienthood through robust agency, so a sensitivity analysis adds a robust-agency score from the markers listed in the same work.

The second benchmark is social salience. The author, the Claude model and the third-seat model code the salience of every card on a scale from 0 to 4, with the same blinding as the welfare coding. For robots shown in images, the human-likeness score from the ABOT database (Phillips et al., 2018), a public set of robot photographs rated by lay people for human-likeness, gives a second salience measure which nobody on the project coded.

### 13. Outcomes and prioritisation

The primary outcome is moral concern for the AI system at any level of the moral concern ladder (Table 7). Effects are expressed as Hedges’ g, with positive values meaning more moral concern when the feature is present. Harmful behaviour towards the AI system enters level 5 with the sign reversed, so a positive value always means more concern. Level 5 counts behaviour under the rung 5 rule of section 8.

Every eligible outcome of every sample enters the analysis. A study often reports several outcomes, several levels of the ladder or several features, and the main models keep every effect, with effects nested within samples and samples nested within papers (section 15). The main models choose no single outcome per study. Selection models which assume independent effects use a single averaged effect per sample (section 16), and the z-curve uses the focal test of every study.

The confirmatory outcomes are the pooled effects named by the hypotheses which Table 5 marks as confirmatory, tested on adult samples only. Additional outcomes have fixed roles. Attributed experience and attributed agency enter RQ3 as mediators, the variables through which a feature may act on concern, and never as outcomes. Manipulation checks of perceived human-likeness enter the bivariate meta-analysis for H4b. Ladder level enters as an ordered moderator for RQ4 and H7. Samples of children are reported beside the adult results at every outcome level and stay outside the confirmatory tests.

For the temporal hold-out test and the prospective test, the outcomes are the share of new effects inside the 95% prediction intervals and the mean prediction error in units of g (section 15).

### 14. Risk of bias in individual studies

The risk-of-bias tool adapts RoB 2, a revised tool for assessing risk of bias in randomised trials (Sterne et al., 2019). The tool keeps the domains of RoB 2 for randomisation, missing data, outcome measurement and selective reporting, and adds domains for experiments on AI systems (Table 18).

Table 18. Domains of the risk-of-bias tool.

| Domain | Origin | Content |
|---|---|---|
| Randomisation | RoB 2 | Random assignment of participants or trials to conditions |
| Missing data | RoB 2 | Loss of participants or of responses after assignment |
| Outcome measurement | RoB 2 | Measurement of the moral concern outcome |
| Selective reporting | RoB 2 | Reporting of some outcomes or analyses out of a larger set |
| Manipulation checks | Added | Checks of whether participants perceived the feature as intended |
| Attention checks and exclusions | Added | Checks of participant attention and the rules for excluding participants |
| Demand characteristics | Added | Cues which can tell participants the answer the researchers expect |
| Number of stimuli per feature | Added (Wells & Windschitl, 1999, and Yarkoni, 2022) | A feature carried by a single stimulus cannot be told apart from the stimulus |
| Confounded manipulations | Added | Manipulations which change other features along with the named feature |
| Outcome validity | Added | How well the outcome measures moral concern for the AI system |

The author rates every study. The Claude model and the third-seat model rate every study from the same signalling questions, with a supporting quote for every judgement, and the author settles every disagreement with a written reason. Supplementary section S29 gives the tool, the signalling questions and the decision rules. Supplementary section S30 gives the judgement for every study and domain, with the supporting quote and the agreement between raters.

A sensitivity analysis drops studies at high risk of bias. The risk-of-bias threshold is also a choice in the multiverse analysis (section 15), and single-stimulus designs enter the moderator tests for H10 (section 16).

### 15. Data synthesis

In between-participant designs the effect size is Hedges’ g. In within-participant designs, g is standardised by the average standard deviation of the conditions compared (Lakens, 2013), so between-participant and within-participant designs share a single metric. The sampling variance of a within-participant effect uses the within-person correlation from participant data where available, and 0.5 otherwise, with 0.3 and 0.7 as sensitivity values. For binary behaviour, log odds ratios are converted to g (Chinn, 2000). For conjoint designs, average marginal component effects, the average change in the outcome when a single feature changes level, are divided by the outcome standard deviation. The structural equation analysis uses Pearson correlations, with the manipulation entered as a point-biserial correlation, the correlation of a variable with two values and a continuous variable. A single script computes every effect size and variance from the checked statistics, and Supplementary section S25 gives every formula with a worked example.

Table 19 gives the model for every research question.

Table 19. Models by research question.

| Question | Model | Main output |
|---|---|---|
| RQ1 | Correlated and hierarchical effects model with robust variance estimation and the CR2 correction, with component network meta-analysis as a second estimate | Pooled g with the 95% confidence interval and the 95% prediction interval for every feature class, and the probability of every rank for every class |
| RQ2 | Meta-regression on welfare relevance and social salience, with outcome level, channel and kind of system as covariates, and a bivariate meta-analysis of manipulation checks | Relevance and salience coefficients, the correlation between relevance and salience, the variance inflation factor and the calibration map |
| RQ3 | Single-stage meta-analytic structural equation model (Jak & Cheung, 2020), with the two-stage approach (Cheung & Chan, 2005) as a sensitivity analysis | Indirect effects through attributed experience and through attributed agency |
| RQ4 | Meta-regression with outcome level as an ordered moderator | Trend across the ladder levels |
| RQ5 | Meta-regression on period, region, age group, kind of system, channel, live interaction versus description and number of stimuli, plus person-level moderators from participant data | Moderator coefficients and person-level interactions |
| Prediction | Model fitted to studies with data collected before 1 January 2025, and the model frozen at unblinding | Share of new effects inside the 95% prediction intervals, and mean prediction error |

For RQ1, a correlated and hierarchical effects model pools the effects. The model lets effects from a single sample be correlated and lets true effects vary between samples and between papers, with effects within samples and samples within papers. Robust variance estimation, a method which gives valid standard errors when the correlations among effects are unknown, with the CR2 small-sample correction (Pustejovsky & Tipton, 2022), gives the standard errors. Feature classes enter as moderators, with several class labels allowed for a single condition. The prediction interval is the range in which the effect of a new study is expected to fall. Heterogeneity, the spread of true effects across studies, is reported with every pooled estimate in Supplementary section S33.

Component network meta-analysis with the additive model (Rücker et al., 2020) gives a second estimate for RQ1. The method was built for treatments made of several parts and splits compound manipulations into the effect of every single feature. A robot described as able to feel pain may also have been given a face and a name, and the method separates the face, the name and the pain description. Interaction terms enter for pairs of features with enough data. Supplementary section S34 reports the combinations of components and the checks of additivity.

For RQ2, a meta-regression predicts every effect size from the welfare relevance and the social salience of the manipulated feature, with outcome level, channel and kind of AI system as covariates. A positive relevance coefficient with salience held constant supports the tracking account, under which concern follows welfare relevance (H4a). A salience coefficient larger than the relevance coefficient supports the cue-driven account, under which concern follows social cues (H4b). An equivalence test, a test of whether an estimate lies inside a band of values too small to matter, decides whether the relevance coefficient is smaller than the SESOI of section 7. A bivariate meta-analysis, which pools two outcomes of the same studies jointly, estimates how strongly the effect of a feature on perceived human-likeness predicts the effect of the feature on moral concern. The bivariate model gives a second test of H4b from the perceptions of participants and checks the coded salience scores. The article reports the correlation between welfare relevance and salience across cards, and the variance inflation factor, which measures how much the correlation widens the confidence intervals of the relevance and salience coefficients. The calibration map shows, for every feature class with enough studies, whether the class raises more or less concern than the welfare relevance of the class warrants.

An exploratory analysis repeats the calibration test with the score from a single theory group at a time, to show which scientific theory of consciousness lay moral concern follows most closely. The exploratory analysis adds no hypothesis. H11 uses a quadratic meta-regression, a regression with a squared term which lets the association bend, on the ABOT human-likeness score, for robots shown in images only.

For RQ3, meta-analytic structural equation modelling fits a model of paths among variables to correlations pooled across studies. The model sets paths from the manipulated feature, coded 0 or 1, to attributed experience and to attributed agency, and from attributed experience and attributed agency to moral concern at any ladder level. The model also estimates a direct path from the feature to concern. Only the manipulated feature has a known causal direction. Ward et al. (2013) found a rise in attributed mind after people saw harm, so the article will claim no direction between attributed mind and concern. H6 tests the difference between the indirect effect through attributed experience and the indirect effect through attributed agency. Non-experimental studies enter only the structural equation analysis (section 8).

For RQ4, a meta-regression with outcome level as an ordered moderator tests the linear trend across the ladder levels for H7.

For RQ5, the period analysis uses the date of data collection where a paper reports the date, and otherwise the publication year minus the median lag between collection and publication in papers which report the collection date and the publication date. H8 uses a two-sided moderator test of data collected before and after 30 November 2022, plus a meta-regression of effect size on the date of data collection. The meta-regression is drawn as a line with a 95% confidence band and a vertical line at the release date of ChatGPT. Region and country-level covariates, for example individualism and religiosity from the World Values Survey, are exploratory, because the literature is likely to hold few samples from outside North America and Europe. H9 runs only with at least 10 East Asian samples.

Person-level moderators from participant data are estimated within studies and then pooled, which avoids confusing differences between studies with differences between people (Fisher et al., 2017). For studies with several stimuli per feature, models with stimuli as a random factor (Judd et al., 2012) estimate how much the effect of a feature varies across the stimuli which carry the feature. The article compares studies which shared data with studies which did not share data.

The confirmatory tests follow the rules of section 7. A feature class with too few studies for a confirmatory test is reported as a gap in the literature in Figure 1. The component network model still estimates the class from studies which combine the feature with other features, and the living database lists the untested features (section 19).

In the temporal hold-out test, the full model is fitted to studies with data collected before 1 January 2025 and predicts the effect of every study with data collected in 2025 or 2026. In the prospective test, the model is fixed at unblinding in a dated repository release. The update search runs about six months after the main search, during peer review, so the submitted article reports the temporal hold-out test, and the prospective test enters at revision. The author codes the features of every new eligible study, the fixed model predicts the effects of the new studies, and release 5 holds the predictions before any new effect is extracted. For the hold-out test and the prospective test, the article reports the share of new effects inside the 95% prediction intervals, which should be close to 95% for a well-calibrated model, and the mean prediction error in units of g, whatever the number of new studies. At revision, the final estimates include the studies of the update search, and the supplement gives estimates with and without the studies of the update search.

In the blind analysis, the analysis scripts are written and run on the real dataset with the feature-class labels and the benchmark scores shuffled, and release 4 fixes the scripts before the labels are restored (MacCoun & Perlmutter, 2015). The scripts are also tested on simulated data with known effects. Supplementary section S41 reports the outputs on shuffled labels, the freeze release and the simulation recovery tests.

A multiverse analysis tests whether the conclusions for H1, H4a, H4b and H7 survive every reasonable combination of analysis choices. A specification curve, the ordered set of results from every combination, shows the results (Voracek et al., 2019, and Simonsohn et al., 2020). Table 20 gives the choices crossed. The article reports the share of specifications in which every conclusion holds.

Table 20. Analysis choices crossed in the multiverse analysis.

| Choice | Options |
|---|---|
| Within-person correlation | Values of 0.3, 0.5 and 0.7 |
| Outcome levels | The ladder levels included |
| Risk of bias | The risk-of-bias threshold |
| Kinds of system | The kinds of AI system included |
| Bias adjustment | None, PET-PEESE, selection model, robust Bayesian model (section 16) |
| Model | Hierarchical effects, three-level, component network |
| Welfare weighting | Equal weights, the shares of Francken et al. (2022), the consciousness route alone or with the robust-agency route |
| Salience source | Codes of the author, the mean of the codes of the author, the Claude model and the third-seat model, ABOT scores for robots |
| Cards stating a capacity outright | In or out |

Table 21 lists the sensitivity analyses.

Table 21. Sensitivity analyses.

| Analysis | Change from the main analysis |
|---|---|
| Within-person correlation | Values of 0.3 and 0.7 in place of 0.5 |
| Rung 5 rule | Outcomes eligible only under the rung 5 rule left out |
| Risk of bias | Studies at high risk of bias left out |
| Capacity stated outright | Cards which state a conscious capacity outright left out |
| Survey weights | Theory groups weighted by the shares of Francken et al. (2022) |
| Attention schema theory | Theory group left out of welfare relevance |
| Robust agency | Robust-agency score added to welfare relevance |
| Mechanism model | Two-stage approach in place of the single-stage approach |
| Publication bias | Bias-adjusted estimates beside unadjusted estimates (section 16) |
| Update search | Estimates with and without the studies of the update search |

Supplementary section S32 will give the model equations, the software, the package versions and the random-effects structures.

### 16. Meta-biases

Publication bias, the selective publication of studies with significant results, and small-study effects, larger effects in smaller studies, are estimated with models and reported in tables. The review uses no funnel plot, because the statistical models test the asymmetry which a funnel plot would show.

Robust Bayesian meta-analysis averages over selection models and PET-PEESE models in proportion to how well every model fits (Bartoš et al., 2023). PET-PEESE regressions of effect size on the standard error or on the variance estimate the effect of a study with no sampling error, with a modified standard error suited to standardised mean differences (Pustejovsky & Rodgers, 2019). A three-parameter selection model estimates how much more likely significant results are to be published, with a cluster bootstrap, a resampling of whole clusters of effects, for the uncertainty. Z-curve 2.0 on focal tests estimates how often significant results would replicate (Bartoš & Schimmack, 2022). Selection models which assume independent effects use a single averaged effect per sample.

Moderator tests compare published with unpublished studies and preregistered with non-preregistered studies. H10 predicts larger effects in single-stimulus and non-preregistered studies, and smaller bias-adjusted estimates than unadjusted estimates. Unpublished results enter the pooled set only through theses, preprints and open repositories, because the review sends no call for unpublished data (section 9). The article states as a limitation that unpublished results which no public source holds are missing.

Selective reporting within studies is a domain of the risk-of-bias tool (section 14). The article also reports, for every source, the number of records which no other source found, and the recall of the searches against the 21 recall studies (section 10). Supplementary section S39 reports the publication-bias models and the z-curve, and an Extended Data table gives the unadjusted and the bias-adjusted estimate for every feature class.

### 17. Certainty of the pooled findings

Every main conclusion receives a certainty rating from the domains of GRADE (Guyatt et al., 2008), a system which rates how much confidence a pooled estimate deserves. The domains are risk of bias, inconsistency, indirectness, imprecision and publication bias. Inconsistency means differences between the results of studies, indirectness means a gap between the studies and the question asked, and imprecision means wide uncertainty around the pooled estimate. The ratings answer PRISMA 2020 items 15 and 22. Supplementary section S31 gives the certainty rating for every main conclusion.

### 18. Use of AI models in the review

Language models are tools in the review and never authors (section 3). A joint position statement of 2025 from four organisations which publish systematic reviews, including Cochrane and the Campbell Collaboration, says AI may be used only when authors can show the use will not compromise methodological rigour or integrity (Flemyng et al., 2025). The statement also says the authors stay responsible for the review, and any AI use which makes or suggests judgements must be fully and transparently reported. The validation targets, the released logs and the 10% audit are how the review shows the model reviewers do not compromise rigour. Table 22 gives the models.

Table 22. Language models in the review.

| Model | Developer and access | Seat | Tasks | Status on 26 December 2026 |
|---|---|---|---|---|
| Claude model | Anthropic, through the Anthropic interface | Second reviewer and second coder | Title and abstract screening, full-text screening, extraction with risk-of-bias items, reading of values from figures, coding of feature cards | First round run on 18 December 2026 with Haiku 5.5 and prompt 0.1. Second round fixed with Sonnet 5.6 and second-round prompt 0.1, and not started |
| Command A, model name `command-a-03-2025` | Cohere, through version 2 of the chat interface, with a production key | Third reviewer and third coder | Title and abstract screening, full-text screening, extraction with risk-of-bias items, coding of feature cards | First round run on 17 December 2026 with prompt 0.1. Second round fixed with second-round prompt 0.1, and not started |
| Free model from a third developer | Reached through OpenRouter | Third seat only if the Cohere model fails prompt validation or becomes unavailable | Same tasks as the Cohere model | Not in use |

For title and abstract screening, the design page recommends the Claude model Haiku 5.5 if the model meets the validation target, and otherwise Sonnet 5.5. The first round follows the recommendation, and the second round uses Sonnet 5.6, a stronger model (section 11.2). For full-text screening, extraction and the coding of feature cards, the design page recommends Opus 5.5. Sonnet 5.5 takes over full-text screening if the record count rises and the model meets the validation target on full texts. Release 2 fixes the exact versions and settings of the models for title and abstract screening. An additional dated release fixes the prompts, the versions and the settings for full-text screening, data extraction and the coding of feature cards before the first run of each task. The budget for the model runs stays open (section 5). If the credit for the Anthropic interface runs short, the design page names Claude Code subagents under the subscription of the author, running the same prompts, as a fallback route.

The fallback model for the third seat is the strongest free model on OpenRouter from a third developer at the time of the runs, with a context window of at least 128,000 tokens. The context window is the amount of text a model can read in a single request, and a token is about three-quarters of an English word. The logs record the exact model identifier of the fallback model.

A model reviewer sees only the text which the rules of the review allow. Titles and abstracts shown to the model reviewers come only from sources whose terms do not forbid AI tools (section 9). For a held record, the model reviewers see only the title unless the licence check released the record (section 11.2). Under draft manual 0.1, the model reviewers receive the title and the abstract only, without the year, the venue or the author names. A full text under a licence which forbids AI tools goes to the author alone. Free models on OpenRouter may be served by providers which keep prompts, so the fallback model receives only published articles, preprints and theses. Participant-level data never go to any model. No model reviewer sees the decision of the author or the decision of the other model reviewer, and the coders of feature cards see only the card text. For records in Japanese, the design page plans screening through a translation by the Claude model and a separate translation by the third-seat model.

Every request to a model is logged with the model identifier, the date, the settings, the prompt and the full output. The logs include the first passes of both models, the runs for prompt development and validation, the repeat runs and every main run. Supplementary Data 3 releases the logs. Supplementary section S4 reports every task, model identifier, date, setting and validation result under the RAISE recommendations (section 3).

Human checks run at every stage. The author labelled the 400 records for tuning and validation, reads the records which the second round leaves for the author, reads every full text which reaches the full-text stage, settles every disagreement with a written reason, checks every value used to compute an effect size, re-extracts a random 10% of papers without seeing any model output, codes every feature card and rates every study for risk of bias. Every model must meet the validation targets of section 11.2 before the main runs, and the repeat run on 200 records measures how far model outputs change between runs. If a provider withdraws a model during the project, a model from another developer replaces the withdrawn model, the affected task runs again on the 200 validation records, and the article reports agreement between the withdrawn model and the replacement. Model codes are called model codes in every report, never expert ratings. The article states the use of a single human reviewer as a limitation, because two independent human reviewers remain the usual standard. The article also states as a limitation that no person read most of the records which the models excluded.

### 19. Release points and open materials

Table 1 in section 2 gives the release points. Release 1 holds the protocol and the full search string for every source. Release 2 holds the prompts of both rounds of title and abstract screening, the exact model versions and the settings, before validation on the held-out 200 records. Release 3 holds the codes of the feature cards for welfare relevance and social salience, before any effect is pooled. Release 4 holds the analysis code at the blind-analysis freeze, before the shuffled labels are restored. Release 5 holds the prospective predictions, before data are extracted from the studies of the update search.

The first passes of both models ran on 17 and 18 December 2026 with draft prompt 0.1, before release 1 and release 2 (section 11.2). Draft prompt 0.1, draft manual 0.1 and the logs of the first passes are kept, and the article reports the first passes beside any later run.

At the end of the review, the public repository will hold the coded dataset, the codebook, the feature cards with every code, every model prompt, the raw model outputs and request logs, and all analysis scripts. Supplementary Data 1 holds the coded dataset, with a row for every effect size, and the data dictionary. Supplementary Data 2 holds the feature cards with every welfare-relevance and salience code from every coder. Supplementary Data 3 holds every model prompt, raw output and request log. Supplementary Data 4 holds the analysis code, the blind-analysis freeze release, the simulation scripts and the software versions. Open participant data are shared again only where the licence of the data allows sharing.

The coded dataset is set up as a living database, a dataset to which other researchers can add new studies (Tsuji et al., 2014). Supplementary section S43 gives the repositories, the persistent identifiers, the licences and the update protocol of the living database.

The article follows the PRISMA 2020 checklist and the checklist for abstracts (Page et al., 2021). The searches are reported under PRISMA-S (Rethlefsen et al., 2021), and the analyses of participant data under PRISMA-IPD, the reporting guideline for meta-analyses of individual participant data (Stewart et al., 2015). Supplementary section S3 holds the completed checklists with page numbers. Section S27 of the supplement lists the results of every individual study in a single table, which answers PRISMA 2020 item 19. The journal forms are the Reporting Summary of Nature Human Behaviour for behavioural and social sciences, a data availability statement and a cover letter.

### 20. Differences between Version 18 of the design page and release 1

Release 1 differs from Version 18 of the design page on the following points.

- Version 18 of the design page does not name Cohere Command A. Release 1 gives a reviewer seat to Cohere Command A (sections 11.2 and 18).
- Version 18 of the design page costed the model runs for 6,000 or 9,000 records. The de-duplicated set holds 15,940 records (section 5).
- The author adopted the rule which limits model reviewers to the title of a held record on 17 December 2026, and Version 18 of the design page does not hold the rule (section 11.2).
- Version 18 of the design page planned the hand labelling of 400 records before any model screening. The first passes of both models ran on 17 and 18 December 2026, before the hand labelling (section 11.2).
- Under Option A of Version 18 of the design page, the author screened every record. A single author cannot read 15,940 records, so two rounds of model screening come first in release 1, and the author reads the records which the second round leaves for the author (section 11.2).
- Version 18 of the design page planned calls for unpublished data and requests for data to study authors. Release 1 holds no plan to contact any person or organisation (sections 9, 11.3 and 16).

### 21. Open list

The following points are not settled at release 2.

- The cost of the model runs for 15,940 records, the cost of the Cohere model and the wording of the support statement are not settled (section 5).
- No file records a completed check of search version 3.1c against the guideline of McGowan et al. (2016) (section 10).
- The number of records which the second round leaves for the author is not known (section 11.2).
- The author has not decided on the 187 held records with an open licence only on a preprint or an accepted manuscript (section 11.2).
- The signalling questions for the risk-of-bias rating and the rule for an overall rating are not written (section 14).
- The thresholds for lowering a certainty rating are not set (section 17).
- The prompts, the Claude models and the settings for full-text screening, extraction and coding are not fixed, and the date of the additional release which fixes the prompts, the models and the settings is not set (sections 2 and 18).
- The licence of the data folder is not confirmed, with CC BY 4.0 as the proposal (section 19).

### References

Anaya, J. (2016). The GRIMMER test. A method for testing the validity of reported measures of variability. *PeerJ Preprints*, *4*, e2400v1.

Bartoš, F., & Schimmack, U. (2022). Z-curve 2.0. Estimating replication rates and discovery rates. *Meta-Psychology*, *6*.

Bartoš, F., Maier, M., Wagenmakers, E.-J., Doucouliagos, H., & Stanley, T. D. (2023). Robust Bayesian meta-analysis. Model-averaging across complementary publication bias adjustment methods. *Research Synthesis Methods*, *14*, 99-116.

Brown, N. J. L., & Heathers, J. A. J. (2017). The GRIM test. A simple technique detects numerous anomalies in the reporting of results in psychology. *Social Psychological and Personality Science*, *8*, 363-369.

Butlin, P., Long, R., Elmoznino, E., Bengio, Y., Birch, J., Constant, A., Deane, G., Fleming, S. M., Frith, C., Ji, X., Kanai, R., Klein, C., Lindsay, G., Michel, M., Mudrik, L., Peters, M. A. K., Schwitzgebel, E., Simon, J., & VanRullen, R. (2023). Consciousness in artificial intelligence. Insights from the science of consciousness. arXiv preprint 2308.08708.

Chernyak, N., & Gary, H. E. (2016). Children’s cognitive and behavioral reactions to an autonomous versus controlled social robot dog. *Early Education and Development*, *27*, 1175-1189.

Cheung, M. W.-L., & Chan, W. (2005). Meta-analytic structural equation modeling. A two-stage approach. *Psychological Methods*, *10*, 40-64.

Chinn, S. (2000). A simple method for converting an odds ratio to effect size for use in meta-analysis. *Statistics in Medicine*, *19*, 3127-3131.

Coeckelbergh, M. (2010). Robot rights? Towards a social-relational justification of moral consideration. *Ethics and Information Technology*, *12*, 209-221.

Drevon, D. D., Fursa, S. R., & Malcolm, A. L. (2017). Intercoder reliability and validity of WebPlotDigitizer in extracting graphed data. *Behavior Modification*, *41*, 323-339.

Epley, N., Waytz, A., & Cacioppo, J. T. (2007). On seeing human. A three-factor theory of anthropomorphism. *Psychological Review*, *114*, 864-886.

Fisher, D. J., Carpenter, J. R., Morris, T. P., Freeman, S. C., & Tierney, J. F. (2017). Meta-analytical methods to identify who benefits most from treatments. Daft, deluded, or deft approach? *BMJ*, *356*, j573.

Flemyng, E., Noel-Storr, A., Macura, B., Gartlehner, G., Thomas, J., Meerpohl, J. J., Jordan, Z., Minx, J., Eisele-Metzger, A., Hamel, C., Jemioło, P., Porritt, K., & Grainger, M. (2025). Position statement on artificial intelligence (AI) use in evidence synthesis across Cochrane, the Campbell Collaboration, JBI and the Collaboration for Environmental Evidence 2025. *Environmental Evidence*, *14*, 20.

Francken, J. C., Beerendonk, L., Molenaar, D., Fahrenfort, J. J., Kiverstein, J. D., Seth, A. K., & van Gaal, S. (2022). An academic survey on theoretical foundations, common assumptions and the current state of consciousness science. *Neuroscience of Consciousness*, *2022*, niac011.

Gray, H. M., Gray, K., & Wegner, D. M. (2007). Dimensions of mind perception. *Science*, *315*, 619.

Gray, K., & Wegner, D. M. (2012). Feeling robots and human zombies. Mind perception and the uncanny valley. *Cognition*, *125*, 125-130.

Gray, K., Young, L., & Waytz, A. (2012). Mind perception is the essence of morality. *Psychological Inquiry*, *23*, 101-124.

Gunkel, D. J. (2018). *Robot rights*. MIT Press.

Gusenbauer, M., & Haddaway, N. R. (2020). Which academic search systems are suitable for systematic reviews or meta-analyses? Evaluating retrieval qualities of Google Scholar, PubMed, and 26 other resources. *Research Synthesis Methods*, *11*, 181-217.

Guyatt, G. H., Oxman, A. D., Vist, G. E., Kunz, R., Falck-Ytter, Y., Alonso-Coello, P., & Schünemann, H. J. (2008). GRADE. An emerging consensus on rating quality of evidence and strength of recommendations. *BMJ*, *336*, 924-926.

Jak, S., & Cheung, M. W.-L. (2020). Meta-analytic structural equation modeling with moderating effects on SEM parameters. *Psychological Methods*, *25*, 430-455.

Judd, C. M., Westfall, J., & Kenny, D. A. (2012). Treating stimuli as a random factor in social psychology. *Journal of Personality and Social Psychology*, *103*, 54-69.

Kaplan, F. (2004). Who is afraid of the humanoid? Investigating cultural differences in the acceptance of robots. *International Journal of Humanoid Robotics*, *1*, 465-480.

Ladak, A., Harris, J., & Anthis, J. R. (2024). Which artificial intelligences do people care about most? A conjoint experiment on moral consideration. *CHI 2024*. https://doi.org/10.1145/3613904.3642403

Lakens, D. (2013). Calculating and reporting effect sizes to facilitate cumulative science. *Frontiers in Psychology*, *4*, 863.

Li, Y., Qin, X., Yam, K. C., Gray, K., Cheng, X., Wen, J., & Lai, X. (2026). Mind perception of artificial intelligence. A systematic review. *Information Processing & Management*, *63*, 104820.

Long, R., Sebo, J., Butlin, P., Finlinson, K., Fish, K., Harding, J., Pfau, J., Sims, T., Birch, J., & Chalmers, D. (2024). Taking AI welfare seriously. arXiv preprint 2411.00986.

MacCoun, R., & Perlmutter, S. (2015). Blind analysis. Hide results to seek the truth. *Nature*, *526*, 187-189.

McGowan, J., Sampson, M., Salzwedel, D. M., Cogo, E., Foerster, V., & Lefebvre, C. (2016). PRESS peer review of electronic search strategies. 2015 guideline statement. *Journal of Clinical Epidemiology*, *75*, 40-46.

Mori, M. (2012). The uncanny valley. *IEEE Robotics and Automation Magazine*, *19*, 98-100. (Original work published 1970)

Nuijten, M. B., Hartgerink, C. H. J., van Assen, M. A. L. M., Epskamp, S., & Wicherts, J. M. (2016). The prevalence of statistical reporting errors in psychology (1985-2013). *Behavior Research Methods*, *48*, 1205-1226.

Page, M. J., McKenzie, J. E., Bossuyt, P. M., Boutron, I., Hoffmann, T. C., Mulrow, C. D., Shamseer, L., Tetzlaff, J. M., Akl, E. A., Brennan, S. E., Chou, R., Glanville, J., Grimshaw, J. M., Hróbjartsson, A., Lalu, M. M., Li, T., Loder, E. W., Mayo-Wilson, E., McDonald, S., . . . Moher, D. (2021). The PRISMA 2020 statement. An updated guideline for reporting systematic reviews. *BMJ*, *372*, n71.

Pauketat, J. V. T., & Anthis, J. R. (2022). Predicting the moral consideration of artificial intelligences. *Computers in Human Behavior*, *136*, 107372.

Phillips, E., Zhao, X., Ullman, D., & Malle, B. F. (2018). What is human-like? Decomposing robots’ human-like appearance using the Anthropomorphic roBOT (ABOT) Database. *HRI 2018*.

Pustejovsky, J. E., & Rodgers, M. A. (2019). Testing for funnel plot asymmetry of standardized mean differences. *Research Synthesis Methods*, *10*, 57-71.

Pustejovsky, J. E., & Tipton, E. (2022). Meta-analysis with robust variance estimation. Expanding the range of working models. *Prevention Science*, *23*, 425-438.

Rethlefsen, M. L., Kirtley, S., Waffenschmidt, S., Ayala, A. P., Moher, D., Page, M. J., Koffel, J. B., & PRISMA-S Group. (2021). PRISMA-S. An extension to the PRISMA statement for reporting literature searches in systematic reviews. *Systematic Reviews*, *10*, 39.

Roesler, E., Manzey, D., & Onnasch, L. (2021). A meta-analysis on the effectiveness of anthropomorphism in human-robot interaction. *Science Robotics*, *6*, eabj5425.

Rohatgi, A. (n.d.). *WebPlotDigitizer* [Computer software]. https://automeris.io

Rosenthal-von der Pütten, A. M., Krämer, N. C., Hoffmann, L., Sobieraj, S., & Eimler, S. C. (2013). An experimental study on emotional reactions towards a robot. *International Journal of Social Robotics*, *5*, 17-34.

Rücker, G., Petropoulou, M., & Schwarzer, G. (2020). Network meta-analysis of multicomponent interventions. *Biometrical Journal*, *62*, 808-821.

Schwitzgebel, E., & Sebo, J. (2025). The emotional alignment design policy. arXiv preprint 2507.06263.

Simonsohn, U., Simmons, J. P., & Nelson, L. D. (2020). Specification curve analysis. *Nature Human Behaviour*, *4*, 1208-1214.

Sterne, J. A. C., Savović, J., Page, M. J., Elbers, R. G., Blencowe, N. S., Boutron, I., Cates, C. J., Cheng, H.-Y., Corbett, M. S., Eldridge, S. M., Emberson, J. R., Hernán, M. A., Hopewell, S., Hróbjartsson, A., Junqueira, D. R., Jüni, P., Kirkham, J. J., Lasserson, T., Li, T., . . . Higgins, J. P. T. (2019). RoB 2. A revised tool for assessing risk of bias in randomised trials. *BMJ*, *366*, l4898.

Stewart, L. A., Clarke, M., Rovers, M., Riley, R. D., Simmonds, M., Stewart, G., & Tierney, J. F. (2015). Preferred reporting items for a systematic review and meta-analysis of individual participant data. The PRISMA-IPD statement. *JAMA*, *313*, 1657-1665.

Tipton, E. (2015). Small sample adjustments for robust variance estimation with meta-regression. *Psychological Methods*, *20*, 375-393.

Tsuji, S., Bergmann, C., & Cristia, A. (2014). Community-augmented meta-analyses. *Perspectives on Psychological Science*, *9*, 661-665.

Voracek, M., Kossmeier, M., & Tran, U. S. (2019). Which data to meta-analyze, and how? A specification-curve and multiverse-analysis approach to meta-analysis. *Zeitschrift für Psychologie*, *227*, 64-82.

Ward, A. F., Olsen, A. S., & Wegner, D. M. (2013). The harm-made mind. Observing victimization augments attribution of minds to vulnerable agents. *Psychological Science*, *24*, 1437-1445.

Wells, G. L., & Windschitl, P. D. (1999). Stimulus sampling and social psychological experimentation. *Personality and Social Psychology Bulletin*, *25*, 1115-1125.

Yarkoni, T. (2022). The generalizability crisis. *Behavioral and Brain Sciences*, *45*, e1.

Zhou, J., Corbett, F., Byun, J., Porat, T., & van Zalk, N. (2026). A systematic review and meta-analysis of psychological and behavioural responses in human-agent vs. human-human interactions. *Communications Psychology*, *4*, 102.
