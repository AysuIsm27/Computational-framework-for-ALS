# Supplementary Material

for **"A Computational Framework for Adaptive Learning Services in Education"**  
Aysu Ismayilova, Johan Jeuring, and Onuralp Ulusoy  
Utrecht University and National Education Lab Artificial Intelligence (NOLAI), The Netherlands

This document contains material that supports, but is not needed to follow, the main article. Section numbers such as "Section 4.6" refer to the main article. A PDF version (`supplementary_material.pdf`) with the same content is provided alongside this file. Table S3 (Section S5) is also available as a separate file, `learner_modeling_services.md`, and as a CSV file, `learner_modeling_services.csv`.

## Contents

- [S1 Prompt for Coding Adaptive Learning Services](#s1-prompt-for-coding-adaptive-learning-services) (Section 2.2)
- [S2 Prompt for Screening Records for Additional Services](#s2-prompt-for-screening-records-for-additional-services) (Section 2.2)
- [S3 Project Descriptions and Identified Services](#s3-project-descriptions-and-identified-services) (Section 4.6), including Table S1
- [S4 Comparison of Projects Mapped by Two Groups](#s4-comparison-of-projects-mapped-by-two-groups) (Section 4.8), Table S2
- [S5 Studies Underlying Table 2 of the Main Article](#s5-studies-underlying-table-2-of-the-main-article) (Section 4.2), Table S3
- [References](#references)

## S1 Prompt for Coding Adaptive Learning Services

We applied the coding prompt to the 38 papers and the three random samples of 100 records that we had already coded manually, supplying each paper to GPT-5.6 Sol individually. The prompt asked the model to classify each of the eight services, map the authors’ terminology onto the classification, and propose any adaptive service that the classification did not cover. The full prompt is reproduced verbatim below.

---

### Adaptive Learning Services Literature Review Protocol

I am conducting a literature review on adaptive learning services.

### Taxonomy

1.  **Recommend** a list of top N learning activities based on learner behavior in an adaptive learning system, a learner profile, a learner model, and/or a peer-learner model. The receiver of the recommendation, which may be a student, a teacher, or a researcher, often has a choice to follow the recommendation or not. Recommendation services recommend a task, learning material, course, learning path, curriculum, and more. This also includes adaptive navigation support, which assists the user by suggesting the most relevant links to follow, limiting the browsing space, or providing adaptive comments to visible links based on individual goals and knowledge.

2.  **Sequence** a single learning activity based on learner behavior in an adaptive learning system, a learner profile, a learner model, and/or a peer-learner model. Unlike a recommendation service, a sequence service does not provide multiple alternatives or allow a user to choose; the system determines a single learning activity that should be performed next, corresponding to the task-selection “outer loop” of tutoring systems.

3.  **Predict** an observable result based on learner behavior in an adaptive learning system, a learner profile, a learner model, and/or a peer-learner model. An observable result can be a behavior, performance, an outcome, and more.

4.  **Give Feedback** on a learner’s response, work product (e.g., an essay or a solution step), performance, strategy, or understanding, based on a learner model and/or a peer-learner model, to support improvement. Feedback may indicate correctness, explain errors or misconceptions, or clarify the relationship between the learner’s current and desired performance, i.e., the gap between what the learner did and what was expected. Unlike a hint service, feedback is retrospective in its reference point: it responds to what the learner has already done, while serving the prospective purpose of improving subsequent learning.

5.  **Hint** at how to progress in a learner’s current task, based on a learner model and/or a peer-learner model, by directing attention to relevant information or suggesting a concept, strategy, intermediate goal, or productive next step, without necessarily revealing the complete solution. Hints are tailored to the learner’s current situation and are delivered when the learner requests help or when the learner model detects insufficient progress. Unlike a feedback service, a hint service does not primarily evaluate what the learner has done; it points forward to what the learner could do next.

6.  **Scaffold** a learner’s engagement in a task that would be difficult to accomplish independently, based on a learner model and/or a peer-learner model. Scaffolding provides contingent support (support adapted to the learner’s current level of understanding) that may structure or simplify the task, direct attention, model strategies, or guide learner actions, and is gradually withdrawn as the learner becomes more competent and takes over responsibility for the task; such scaffolding has been shown to support skill acquisition in adaptive learning systems. Unlike a hint service, a scaffold service reshapes the learner’s task engagement itself rather than only supplying a clue or next step. Scaffolding may also be realized through adaptive dialog-based tutoring, where a conversational agent guides the learner through a task with proactive theory input and adaptive feedback derived from automated analysis of the learner’s output; such dialog-based tutoring combines scaffolding with feedback elements.

7.  **Visualize** observable results (e.g., progress, engagement, or collaboration patterns) based on a learner model and/or a peer-learner model, typically presented via learning analytics dashboards or reports.

8.  **Assess** a learner’s knowledge, misconceptions, or mastery by presenting system-selected assessment items and interpreting responses as evidence about the learner’s learning state, as in knowledge tracing and computerized adaptive testing. Unlike a recommendation service, an assessment service does not allow the learner to choose which item is presented; the outcome is a mastery estimate or diagnostic result used to guide subsequent instruction or adaptation.

### Analysis procedure

For each paper, analyze only the evidence explicitly presented by the authors. Do not infer the existence of a service solely because it is common in adaptive learning systems.

#### 1. Identify adaptive learning services

For each taxonomy service, classify it as one of the following:

- Explicitly described

- Implicitly implemented

- Not present

- Uncertain (insufficient evidence)

For every classification, provide:

- Classification

- Evidence (direct quotation or concise summary)

- Location in the paper (page, section, figure, or paragraph whenever available)

- Explanation of why the evidence supports the classification

When evidence is weak or ambiguous, prefer *Uncertain* rather than assuming the service exists.

#### 2. Identify additional adaptive learning services

Identify adaptive learning services that are not represented in the taxonomy. For each proposed service, provide:

- Proposed service name

- Description

- Evidence from the paper

- Why it cannot reasonably be classified under an existing taxonomy service

- Whether it should be considered as a candidate extension to the taxonomy

Do not propose a new service if it is simply a different implementation of an existing taxonomy service.

#### 3. Map the paper terminology

Authors may use terminology different from my taxonomy. Create a mapping between:

- Author terminology

- Corresponding taxonomy service

- Mapping confidence (High, Medium, Low)

- Explanation

If no suitable mapping exists, state this explicitly.

#### 4. Summarise the adaptation

Summarise the adaptive functionality by answering the following questions:

- What is being adapted?

- Who or what performs the adaptation?

- What learner data, learner model, or peer-learner model is used?

- What adaptation technique or algorithm is employed?

- What educational objective does the adaptation support?

#### 5. Confidence assessment

Assign a confidence level (High, Medium, Low) for every service classification. Base confidence on:

- the clarity of the paper’s description;

- the amount of supporting evidence;

- the certainty of the mapping to the taxonomy.

#### 6. Final taxonomy assessment

Produce the following table.

| Taxonomy service | Status (Explicit / Implicit / Absent / Uncertain) | Evidence | Location | Confidence |
|:-----------------|:--------------------------------------------------|:---------|:---------|:-----------|

#### 7. Candidate new services

Produce the following table.

| Proposed service | Description | Evidence | Reason not covered by existing taxonomy | Candidate for taxonomy extension? |
|:-----------------|:------------|:---------|:----------------------------------------|:----------------------------------|

#### 8. Overall assessment

Conclude with a brief summary (approximately 150–250 words) addressing:

- which adaptive learning services are central to the paper;

- which taxonomy categories are well supported;

- whether the paper suggests extending the taxonomy;

- any important ambiguities or limitations in the classification.

### Classification rules

1.  Use only evidence contained in the paper.

2.  Distinguish clearly between evidence and interpretation.

3.  Be conservative; avoid false positives.

4.  Do not infer services that are not supported by evidence.

5.  If a functionality partially matches multiple taxonomy services, explain the overlap and justify the final classification.

6.  If the same functionality could reasonably belong to multiple services, discuss the alternative interpretations before making a final decision.

7.  Prefer precision over completeness.

---

## S2 Prompt for Screening Records for Additional Services

The screening prompt served as a completeness check on the classification in Table 1 of the main article, with the aim of identifying implemented adaptive services not captured by the eight existing services. For each Scopus record, we supplied the DOI, title, publication year, and abstract to GPT-5.6 Sol. Because abstracts rarely describe a system completely, the prompt does not allow a service to be classified as absent on the basis of an abstract alone. We verified all candidate additional services against the full publications. The prompt below was used verbatim.

---

### Objective

Analyse each record in the supplied Scopus CSV export and determine only whether the focal adaptive-learning system it describes implements an adaptive service that is not covered by the following eight services.

### Existing services

The eight services are defined exactly as in the coding prompt (Section S1): *Recommend*, *Sequence*, *Predict*, *Give Feedback*, *Hint*, *Scaffold*, *Visualize*, and *Assess*.

### What counts as a new service?

A candidate new service must:

- Be implemented or evaluated in the focal system.

- Use learner-specific information, a learner model, or a peer-learner model.

- Produce an educationally relevant action or output.

- Perform a function that cannot reasonably be classified under any of the eight services, either individually or in combination.

The following are not new services:

- Different terminology for an existing service.

- A new algorithm or machine-learning model.

- A learner-data source.

- An interface or delivery format.

- A different implementation of an existing service.

- A combination of existing services.

- Functionality mentioned only in background literature or future work.

### Analysis rules

1.  Use only evidence contained in the supplied Scopus CSV record.

2.  Analyse the focal system described in the record, not systems mentioned as related work.

3.  Identify what the system actually does before considering the authors’ terminology.

4.  Map functionally equivalent terminology to the existing services.

5.  Do not infer undocumented functionality.

6.  Provide an exact quotation and location (the record’s DOI and the CSV field, e.g. Title or Abstract) for every candidate new service.

7.  If the evidence is ambiguous, classify the result as `UNCERTAIN`.

8.  Use `NO_NEW_SERVICE_IDENTIFIED` only after inspecting the complete searchable full text.

9.  If only an abstract or incomplete text is available, use `NOT_ASSESSABLE` unless a potential new service is explicitly described.

10. Treat every proposed new service as a candidate requiring researcher verification.

### Required output

Provide the following for each record in the CSV, identified by its DOI.

#### Final decision

Select exactly one:

- `NO_NEW_SERVICE_IDENTIFIED`

- `CANDIDATE_NEW_SERVICE_IDENTIFIED`

- `UNCERTAIN`

- `NOT_ASSESSABLE`

#### Evidence table

| Adaptive service identified | Existing service mapping | Evidence and location | Reason |
|:----------------------------|:-------------------------|:----------------------|:-------|

#### Candidate new service

Complete this section only when the decision is `CANDIDATE_NEW_SERVICE_IDENTIFIED`.

| Candidate name | Definition | Exact evidence | Location | Why none of the eight services covers it | Confidence |
|:---------------|:-----------|:---------------|:---------|:-----------------------------------------|:-----------|

#### Brief conclusion

In no more than 100 words, explain whether:

- every adaptive service maps to the existing taxonomy;

- a potentially distinct service was identified; or

- the available evidence was insufficient.

Do not state that a new service definitively exists. State only that a candidate new service was identified for researcher review.

---

## S3 Project Descriptions and Identified Services

This section describes the 19 NOLAI co-creation projects used to validate the framework (Section 4.6 of the main article). Table S1 gives an overview of the services identified in each project; the descriptions below give the project summary and the function of each service. Projects 1–8 were mapped by the authors. Projects 9–19 were mapped by co-creation managers and teachers in residence during the workshop and then checked by the authors against the public project descriptions; only services marked as *present* or *planned* are listed. Projects 9 and 10, which were both mapped independently by the same two workshop groups ([Section S4](#s4-comparison-of-projects-mapped-by-two-groups)), and projects 18 and 19, whose final mappings differed most from the participants’ mappings, are also described in Section 4.6 of the main article.

**Table S1.** Overview of the 19 NOLAI co-creation projects and the adaptive learning services identified in each. Projects 1–8 were mapped by the authors; projects 9–19 were mapped in the workshop and checked by the authors against the public project descriptions.

| # | Project | Mapped by | Services identified |
|---:|---|---|---|
| 1 | mAIchart PO | Authors | Recommend, Visualize |
| 2 | Learning to read technically with ASR | Authors | Recommend, Give Feedback, Visualize |
| 3 | Adaptive learning and testing of knowledge | Authors | Sequence, Assess, Visualize |
| 4 | Self-regulation while writing | Authors | Scaffold, Visualize |
| 5 | Personal learning trajectory in Computer Science | Authors | Recommend |
| 6 | Developing vocabulary with VR | Authors | Recommend, Visualize |
| 7 | mAIchart VO for promising determination | Authors | Recommend, Predict, Visualize |
| 8 | VIAT for teachers (Video Interaction Analysis Tool) | Authors | Give Feedback |
| 9 | Improving reading skills for practical assignments | Workshop | Sequence, Assess, Scaffold |
| 10 | begrAIp: supporting text comprehension with AI | Workshop | Assess, Give Feedback, Hint, Visualize |
| 11 | Adaptive learning materials for TOS students | Workshop | Scaffold |
| 12 | Learning to present with AI | Workshop | Give Feedback, Visualize |
| 13 | Visualising learning goals for mathematics | Workshop | Recommend, Assess, Visualize |
| 14 | Boosting speaking motivation with AI | Workshop | Assess, Give Feedback |
| 15 | SCRIPT-ai: monitoring handwriting development with AI | Workshop | Assess, Give Feedback |
| 16 | Smart Math Feedback with AI | Workshop | Give Feedback, Visualize |
| 17 | Montessori materials with sensors | Workshop | Assess, Visualize (planned) |
| 18 | Learning to calculate with percentages in a personalised manner | Workshop | Sequence, Assess, Visualize |
| 19 | Learning to argue with AI | Workshop | Give Feedback, Hint, Scaffold |

*Number of projects per service:* Visualize 12, Assess 8, Give Feedback 8, Recommend 6, Scaffold 4, Sequence 3, Hint 2, Predict 1.

### 1. mAIchart PO

A dashboard combining data streams to visualize students’ mathematics progress and notify teachers when intervention is needed.

*Services:* **Visualize** progress; **Recommend** tasks (for students to practice) to teachers.

### 2. Learning to read technically with ASR

An adaptive system using Automatic Speech Recognition to give pupils feedback on pronunciation and recommend practice tasks.

*Services:* **Visualize** dashboards; **Give Feedback** on pronunciation; **Recommend** tasks.

### 3. Adaptive learning and testing of knowledge

A cognitive AI model estimating mastery of fact-based knowledge and presenting suitable exercises, alerting teachers when a student behaves differently from the rest of the class.

*Services:* **Assess** mastery; **Sequence** exercises; **Visualize** progress.

### 4. Self-regulation while writing

Uses the FLoRA approach to monitor students’ self-regulation activities during writing and provide personalized support for their learning process.

*Services:* **Visualize** self-regulation activities; **Scaffold** the writing and self-regulation process.

### 5. Personal learning trajectory in Computer Science

An online Computer Science platform recommending tasks based on learner data to target insufficiently mastered learning goals.

*Service:* **Recommend** tasks using a student model.

### 6. Developing vocabulary with VR

Virtual Reality environments contextualize new words for preschool pupils and suggest related activities.

*Services:* **Visualize** vocabulary in context; **Recommend** related activities.

### 7. mAIchart VO for promising determination

An AI algorithm supporting teachers in recommending secondary school streams, using past learning activities and exam results shown on dashboards.

*Services:* **Visualize** student data; **Predict** the likely outcome (shown to teachers); **Recommend** school streams.

### 8. VIAT for teachers (Video Interaction Analysis Tool)

Analyzes classroom recordings to identify critical situations, offering teachers feedback to improve teaching quality.

*Service:* **Give Feedback** on teaching using a peer-learner model.

### 9. Improving reading skills for practical assignments

A data-driven AI algorithm charting the vocabulary, language comprehension and ability to translate instructions into actions of vmbo students (pre-vocational secondary education, typically ages 12–16), offering tailor-made training or advising teachers about training.

*Services:* **Assess** reading skills and vocabulary; **Sequence** practice for students; **Scaffold** the understanding of written instructions.

### 10. begrAIp: supporting text comprehension with AI

An AI reading environment for upper-primary and transition-year pupils that registers reading behavior, models vocabulary, strategy use and comprehension, and offers adaptive support that teachers can switch on or off.

*Services:* **Assess** vocabulary, strategy use and comprehension; **Give Feedback** to students during reading; **Hint** with contextual, interactive support; **Visualize** insights for teachers.

### 11. Adaptive learning materials for TOS students

Dutch education tries to become more inclusive, which requires learning environments that are accessible for all students. This includes children with specific learning needs such as language development disorders (TOS). Children with TOS experience significant barriers in regular education due to the mismatch between their language skills and the requirements of standard learning materials and methods. This leads to challenges when it comes to independent learning and social integration. An innovative tool that uses a large language model (LLM) adapts learning materials to the specific language level of students with TOS. These adjustments do not affect the professional quality of the material, and match the students’ individual needs and capacities better.

*Service:* **Scaffold** learning tasks by adapting learning materials to the student’s language level.

### 12. Learning to present with AI

A prototype generating personalized feedback on pupils’ posture, gestures and speech, so they can practice presenting more safely, more often and in a more targeted way.

*Services:* **Give Feedback** on posture, gestures and speech; **Visualize** feedback for students.

### 13. Visualising learning goals for mathematics

Teachers in secondary education often combine the standard learning method with other, sometimes self-developed, learning materials, such as online instruction videos or practice environments. This raises the question whether all learning goals are still addressed. An AI application structures the mathematics learning goals and connects them to the learning materials, so that teachers can see which goals their materials cover. It also maintains a student model that shows students and teachers to what extent each student has mastered each learning goal.

*Services:* **Recommend** learning materials to students; **Assess** mastery of learning goals; **Visualize** progress for students and teachers.

### 14. Boosting speaking motivation with AI

A chatbot acting as a virtual conversation partner with which pupils practice speaking a foreign language and receive immediate feedback, while teachers gain insight into each pupil’s language development.

*Services:* **Give Feedback** to students on speaking; **Assess** speaking for teachers.

### 15. SCRIPT-ai: monitoring handwriting development with AI

A classroom AI tool analyzing pupils’ written work in groups 4 to 8 to objectively assess legibility and speed, track progress over time and flag pupils who need extra support.

*Services:* **Assess** handwriting legibility and speed; **Give Feedback** to teachers.

### 16. Smart Math Feedback with AI

For many vmbo pupils, mathematics is difficult because minor ambiguities or errors have major consequences, and it is often difficult for teachers to identify quickly and precisely where and why things go wrong. Pupils would benefit from a learning tool that combines a step-by-step approach with immediate, constructive feedback. Teachers need a tool that provides insight into the learning process and supports them in differentiating their teaching.

*Services:* **Give Feedback** to pupils on their steps; **Visualize** the learning process for teachers.

### 17. Montessori materials with sensors

Sensors collect data on how students use Montessori materials, which an AI application uses to diagnose their approach, strategy and results and point teachers to crucial moments in the learning process.

*Services (planned):* **Assess** use of materials and results; **Visualize** crucial learning moments for teachers.

### 18. Learning to calculate with percentages in a personalised manner

Calculating with percentages is part of the basic arithmetic skills in the economics course at vmbo-t level (the most theoretical pathway of pre-vocational secondary education in the Netherlands, for pupils aged about 12 to 16). Teachers spend a lot of time on it in the second, third, and fourth year. An AI application develops a personal learning route through the economics course materials, with an emphasis on calculating with percentages. The teacher can see each student’s progress and results, and use these to provide further guidance and support.

*Services:* **Assess** students’ progress and results; **Sequence** course materials in a personal learning route; **Visualize** progress and results for teachers.

### 19. Learning to argue with AI

The project is developing an AI tool with multiple ‘agents’ that supports upper-year pupils in devising, organising and clearly formulating arguments before they take part in a debate. In this safe, controlled environment, pupils can ask questions, explore different viewpoints and receive feedback. Each agent has a specific role tailored to the lesson and uses only the information that has been deliberately included in the tool.

*Services:* **Give Feedback** on pupils’ arguments; **Scaffold** devising, organising and formulating arguments; **Hint** at how to develop an argument when pupils ask questions.

## S4 Comparison of Projects Mapped by Two Groups

Two projects were mapped independently by two groups during the workshop, which allowed an exploratory comparison of their classifications (Section 4.8 of the main article). Table S2 shows the services that each group identified and the agreement between the groups.

**Table S2.** Adaptive learning services identified for the two projects mapped by two groups, with the agreement between the groups

| Project / group | Recommend | Sequence | Predict | Assess | Give Feedback | Hint | Scaffold | Visualize |
|---|---|---|---|---|---|---|---|---|
| **Improving reading skills for practical assignments** | | | | | | | | |
| First group | | Present (S) | | Present (S) | *Not sure* | | Present (S) | *Not sure* (S, T) |
| Second group | | Present (S) | | Present (S) | | | Present (S) | *Not sure* |
| *Agreement* (6 same, 1 similar, 1 different) | **Same** | **Same** | **Same** | **Same** | Different | **Same** | **Same** | Similar |
| **begrAIp: supporting text comprehension with AI** | | | | | | | | |
| First group | | | | Present (S, R) | | Planned (S) | | Present (T) |
| Second group | | | | Present (S) | Present (S) | Present (S) | | Present (T) |
| *Agreement* (5 same, 2 similar, 1 different) | **Same** | **Same** | **Same** | Similar | Different | Similar | **Same** | **Same** |

*Present*: the service is present in the project; *Planned*: the service is planned; *Not sure*: the group was not sure whether the service is present; empty cell: the group answered "Not present" on the mapping sheet. Receiver of the output in brackets: S = student, T = teacher, R = researcher.
*Agreement*: **Same**, both groups gave an identical answer with identical receivers; Similar, both groups gave the same answer but named different receivers, or one group reported the service as present and the other as planned; Different, the groups gave different answers.

## S5 Studies Underlying Table 2 of the Main Article

Table 2 of the main article summarises, for each learner modeling service, the data components and models reported in the literature. Table S3 repeats that table and adds the studies from which each row is derived (Section 4.2 of the main article). The full references are listed below. Model abbreviations are those used in the source papers.

**Table S3.** Learner modeling services, data components, models used, and the studies from which each row is derived (Table 2 of the main article with sources)

| Service | Type | Data components | Models used | References |
|---|---|---|---|---|
| **Recommend** | Course | Enrollment histories, course grades | RNN/LSTM with skip-gram course embeddings; LSTM grade prediction; grade-aware ranking (SVD, course2vec) | [Morsy & Karypis, 2019](#ref-morsy2019will); [Pardos et al., 2019](#ref-pardos2019connectionist) |
| **Recommend** | Curriculum | Assessment responses, knowledge states, activity outcomes | Knowledge Space Theory; generated curriculum graph + multi-armed bandit | [Cosyn et al., 2021](#ref-cosyn2021practical); [Mu et al., 2021](#ref-mu2021automatic) |
| **Recommend** | Path | Learner features, past learning paths, knowledge structure | Clustering + LSTM; knowledge tracing + actor-critic RL | [Liu et al., 2019](#ref-liu2019exploiting); [Zhou et al., 2018](#ref-zhou2018personalized) |
| **Recommend** | Task | Exercise correctness, concept tags, topic-tagged activities | Concept-aware DKVMN + deep RL; deep Q-network; multivariate Elo | [Ai et al., 2019](#ref-ai2019concept); [Huang et al., 2019](#ref-huang2019exploring); [Khosravi et al., 2019](#ref-khosravi2019ripple) |
| **Recommend** | Peer | Proficiency indicators, assessor competency, test results, demographics, progress | Graph-based ranking; clustering + combinatorial optimization; vector-based and similarity-based matching | [Abrache et al., 2021](#ref-abrache2021clustering); [Bouchet et al., 2017](#ref-bouchet2017comparing); [Labarthe et al., 2016](#ref-labarthe2016does); [Liang et al., 2025](#ref-liang2025data); [Troussas et al., 2020](#ref-troussas2020collaboration) |
| **Sequence** | Task | Correctness, response time, prerequisite graph, item difficulty | Multi-armed bandits (ZPDES, RiARiT); BKT; EduRank + bandit; Elo rating | [Ben David et al., 2016](#ref-bendavid2016sequencing); [Brinkhuis et al., 2018](#ref-brinkhuis2018learning); [Clement et al., 2015](#ref-clement2015multi); [Segal et al., 2018](#ref-segal2018combining) |
| **Predict** | Dropout | Clickstream, user/course context, profile, grades, submissions | CFIN (attention network); deep neural network; daily classifier (PDAR) | [Bañeres et al., 2023](#ref-baneres2023early); [Feng et al., 2019](#ref-feng2019understanding); [Xing & Du, 2019](#ref-xing2019dropout) |
| **Predict** | Performance | In-game solutions and CT skill use; assessment grades | Bayesian network; GAR model with personalised messages | [Guerrero-Roldán et al., 2021](#ref-guerrero2021experiences); [Hooshyar et al., 2021](#ref-hooshyar2021gaming) |
| **Predict** | Pass/Fail | Continuous-assessment grades | GAR model (Naive Bayes; best of NB, DT, k-NN, SVM) | [Bañeres et al., 2019](#ref-baneres2019early); [Bañeres et al., 2020](#ref-baneres2020early) |
| **Predict** | At-Risk | Course points, VLE effort, prior academic history, clickstream | Student-success algorithm (traffic lights); random forest / logistic regression with automatic emails | [Arnold & Pistilli, 2012](#ref-arnold2012course); [Borrella et al., 2019](#ref-borrella2019predict) |
| **Give Feedback** | Solution Steps | Problem-solving steps, correctness, knowledge components | Example tracing; BKT | [Aleven et al., 2016](#ref-aleven2016example) |
| **Give Feedback** | Artifact | Free-text answers, attempt history, program code | ML feedback selection (linguistic and performance features); misconception detection | [Gusukuma et al., 2018](#ref-gusukuma2018misconception); [Kochmar et al., 2020](#ref-kochmar2020automated) |
| **Hint** | Next Step | Step logs, prior solution paths, step time, hint use | Hint Factory (MDP); HelpNeed classifier; productivity model | [Maniktala et al., 2020](#ref-maniktala2020extending); [Maniktala et al., 2023](#ref-maniktala2023enhancing) |
| **Scaffold** | Task Steps | Action logs in virtual-lab inquiry | Knowledge-engineered and decision-tree (J48) skill detectors | [Gobert et al., 2018](#ref-gobert2018realtime) |
| **Scaffold** | Dialogue | Chat utterances, written arguments, free-text answers | Rasa NLU/Core; BERT argument mining; LSA | [Graesser, 2016](#ref-graesser2016conversations); [Wambsganss et al., 2021](#ref-wambsganss2021arguetutor) |
| **Visualize** | Knowledge | Skill performance, quiz results, learner challenges | OLM skill meters (BKT); persuadable OLM | [Bull et al., 2016](#ref-bull2016introduction); [Long & Aleven, 2017](#ref-long2017enhancing) |
| **Visualize** | Progress | Topic progress, class/peer aggregates | OLM; OSLM (Mastery Grids) | [Brusilovsky et al., 2015](#ref-brusilovsky2015value); [Guerra et al., 2016](#ref-guerra2016intelligent); [Somyürek et al., 2020](#ref-somyurek2020supporting) |
| **Visualize** | Behavior | Weekly MOOC behavior indicators | Comparison with successful learners | [Davis et al., 2017](#ref-davis2017follow) |
| **Visualize** | Peers | Peer topic progress, grades, goal grades | Learner-controlled OSLM comparison; goal-grade comparison + grade prediction | [Akhuseyinoglu et al., 2022](#ref-akhuseyinoglu2022my); [Fleur et al., 2023](#ref-fleur2023social) |
| **Assess** | Mastery | Correctness, response time, concept-tagged exercise logs | BKT; Elo rating; concept-aware DKVMN | [Ai et al., 2019](#ref-ai2019concept); [Brinkhuis et al., 2018](#ref-brinkhuis2018learning); [Long & Aleven, 2017](#ref-long2017enhancing) |
| **Assess** | Misconception | Solutions, constraint violations, program code | Constraint-based modeling; misconception detection | [Gusukuma et al., 2018](#ref-gusukuma2018misconception); [Mitrovic & Ohlsson, 2016](#ref-mitrovic2016implementing) |
| **Assess** | Affective state | Interaction logs, Kinect posture, speech | Sensor-free and posture-based (SVM) detectors; Bayesian networks | [DeFalco et al., 2018](#ref-defalco2018detecting); [Grawemeyer et al., 2017](#ref-grawemeyer2017affective) |

## References

<a id="ref-abrache2021clustering"></a>Abrache, M.-A., Bendou, A., & Cherkaoui, C. (2021). Clustering and combinatorial optimization based approach for learner matching in the context of peer assessment. *Journal of Educational Computing Research*, *59*(6), 1135–1168. https://doi.org/10.1177/0735633121992411

<a id="ref-ai2019concept"></a>Ai, F., Chen, Y., Guo, Y., Zhao, Y., Wang, Z., Fu, G., & Wang, G. (2019). Concept-aware deep knowledge tracing and exercise recommendation in an online learning system. In M. C. Desmarais, C. F. Lynch, A. Merceron, & R. Nkambou (Eds.), *Proceedings of the 12th International Conference on Educational Data Mining*. International Educational Data Mining Society.

<a id="ref-akhuseyinoglu2022my"></a>Akhuseyinoglu, K., Klašnja-Milićević, A., & Brusilovsky, P. (2022). Who are my peers? Learner-controlled social comparison in a programming course. In I. Hilliger, P. J. Muñoz-Merino, T. De Laet, A. Ortega-Arranz, & T. Farrell (Eds.), *Educating for a New Future: Making Sense of Technology-Enhanced Learning Adoption (EC-TEL 2022)* (pp. 1–15). Springer. https://doi.org/10.1007/978-3-031-16290-9_1

<a id="ref-aleven2016example"></a>Aleven, V., McLaren, B. M., Sewall, J., van Velsen, M., Popescu, O., Demi, S., Ringenberg, M., & Koedinger, K. R. (2016). Example-tracing tutors: Intelligent tutor development for non-programmers. *International Journal of Artificial Intelligence in Education*, *26*(1), 224–269. https://doi.org/10.1007/s40593-015-0088-2

<a id="ref-arnold2012course"></a>Arnold, K. E., & Pistilli, M. D. (2012). Course Signals at Purdue: Using learning analytics to increase student success. In *Proceedings of the 2nd International Conference on Learning Analytics and Knowledge (LAK ’12)* (pp. 267–270). ACM. https://doi.org/10.1145/2330601.2330666

<a id="ref-baneres2020early"></a>Bañeres, D., Rodríguez, M. E., Guerrero-Roldán, A. E., & Karadeniz, A. (2020). An early warning system to detect at-risk students in online higher education. *Applied Sciences*, *10*(13), Article 4427. https://doi.org/10.3390/app10134427

<a id="ref-baneres2023early"></a>Bañeres, D., Rodríguez-González, M. E., Guerrero-Roldán, A.-E., & Cortadas, P. (2023). An early warning system to identify and intervene online dropout learners. *International Journal of Educational Technology in Higher Education*, *20*, Article 3. https://doi.org/10.1186/s41239-022-00371-5

<a id="ref-baneres2019early"></a>Bañeres, D., Rodríguez-González, M. E., & Serra, M. (2019). An early feedback prediction system for learners at-risk within a first-year higher education course. *IEEE Transactions on Learning Technologies*, *12*(2), 249–263. https://doi.org/10.1109/TLT.2019.2912167

<a id="ref-bendavid2016sequencing"></a>Ben David, Y., Segal, A., & Gal, Y. (2016). Sequencing educational content in classrooms using Bayesian knowledge tracing. In *Proceedings of the Sixth International Conference on Learning Analytics & Knowledge (LAK ’16)* (pp. 354–363). ACM.

<a id="ref-borrella2019predict"></a>Borrella, I., Caballero-Caballero, S., & Ponce-Cueto, E. (2019). Predict and intervene: Addressing the dropout problem in a MOOC-based program. In *Proceedings of the Sixth (2019) ACM Conference on Learning @ Scale (L@S ’19)* (Article 24). ACM.

<a id="ref-bouchet2017comparing"></a>Bouchet, F., Labarthe, H., Yacef, K., & Bachelet, R. (2017). Comparing peer recommendation strategies in a MOOC. In *Adjunct Publication of the 25th Conference on User Modeling, Adaptation and Personalization (UMAP ’17)* (pp. 129–134). ACM. https://doi.org/10.1145/3099023.3099036

<a id="ref-brinkhuis2018learning"></a>Brinkhuis, M. J. S., Savi, A. O., Hofman, A. D., Coomans, F., van der Maas, H. L. J., & Maris, G. (2018). Learning as it happens: A decade of analyzing and shaping a large-scale online learning system. *Journal of Learning Analytics*, *5*(2), 29–46. https://doi.org/10.18608/jla.2018.52.3

<a id="ref-brusilovsky2015value"></a>Brusilovsky, P., Somyürek, S., Guerra, J., Hosseini, R., & Zadorozhny, V. (2015). The value of social: Comparing open student modeling and open social student modeling. In F. Ricci, K. Bontcheva, O. Conlan, & S. Lawless (Eds.), *User Modeling, Adaptation and Personalization: 23rd International Conference, UMAP 2015* (pp. 44–55). Springer. https://doi.org/10.1007/978-3-319-20267-9_4

<a id="ref-bull2016introduction"></a>Bull, S., Ginon, B., Boscolo, C., & Johnson, M. (2016). Introduction of learning visualisations and metacognitive support in a persuadable open learner model. In *Proceedings of the Sixth International Conference on Learning Analytics & Knowledge (LAK ’16)* (pp. 30–39). ACM. https://doi.org/10.1145/2883851.2883853

<a id="ref-clement2015multi"></a>Clement, B., Roy, D., Oudeyer, P.-Y., & Lopes, M. (2015). Multi-armed bandits for intelligent tutoring systems. *Journal of Educational Data Mining*, *7*(2), 20–48.

<a id="ref-cosyn2021practical"></a>Cosyn, E., Uzun, H., Doble, C., & Matayoshi, J. (2021). A practical perspective on knowledge space theory: ALEKS and its data. *Journal of Mathematical Psychology*, *101*, Article 102512. https://doi.org/10.1016/j.jmp.2021.102512

<a id="ref-davis2017follow"></a>Davis, D., Jivet, I., Kizilcec, R. F., Chen, G., Hauff, C., & Houben, G.-J. (2017). Follow the successful crowd: Raising MOOC completion rates through social comparison at scale. In *Proceedings of the Seventh International Learning Analytics & Knowledge Conference (LAK ’17)* (pp. 454–463). ACM. https://doi.org/10.1145/3027385.3027411

<a id="ref-defalco2018detecting"></a>DeFalco, J. A., Rowe, J. P., Paquette, L., Georgoulas-Sherry, V., Brawner, K., Mott, B. W., Baker, R. S., & Lester, J. C. (2018). Detecting and addressing frustration in a serious game for military training. *International Journal of Artificial Intelligence in Education*, *28*(2), 152–193. https://doi.org/10.1007/s40593-017-0152-1

<a id="ref-feng2019understanding"></a>Feng, W., Tang, J., & Liu, T. X. (2019). Understanding dropouts in MOOCs. In *Proceedings of the AAAI Conference on Artificial Intelligence* (pp. 517–524). https://doi.org/10.1609/aaai.v33i01.3301517

<a id="ref-fleur2023social"></a>Fleur, D. S., van den Bos, W., & Bredeweg, B. (2023). Social comparison in learning analytics dashboard supporting motivation and academic achievement. *Computers and Education Open*, *4*, Article 100130. https://doi.org/10.1016/j.caeo.2023.100130

<a id="ref-gobert2018realtime"></a>Gobert, J. D., Moussavi, R., Li, H., Sao Pedro, M., & Dickler, R. (2018). Real-time scaffolding of students’ online data interpretation during inquiry with Inq-ITS using educational data mining. In M. E. Auer, A. K. M. Azad, A. Edwards, & T. de Jong (Eds.), *Cyber-Physical Laboratories in Engineering and Science Education* (pp. 191–217). Springer. https://doi.org/10.1007/978-3-319-76935-6_8

<a id="ref-graesser2016conversations"></a>Graesser, A. C. (2016). Conversations with AutoTutor help students learn. *International Journal of Artificial Intelligence in Education*, *26*(1), 124–132. https://doi.org/10.1007/s40593-015-0086-4

<a id="ref-grawemeyer2017affective"></a>Grawemeyer, B., Mavrikis, M., Holmes, W., Gutiérrez-Santos, S., Wiedmann, M., & Rummel, N. (2017). Affective learning: Improving engagement and enhancing learning with affect-aware feedback. *User Modeling and User-Adapted Interaction*, *27*(1), 119–158. https://doi.org/10.1007/s11257-017-9188-z

<a id="ref-guerra2016intelligent"></a>Guerra, J., Hosseini, R., Somyürek, S., & Brusilovsky, P. (2016). An intelligent interface for learning content: Combining an open learner model and social comparison to support self-regulated learning and engagement. In *Proceedings of the 21st International Conference on Intelligent User Interfaces (IUI ’16)* (pp. 152–163). ACM. https://doi.org/10.1145/2856767.2856784

<a id="ref-guerrero2021experiences"></a>Guerrero-Roldán, A.-E., Rodríguez-González, M. E., Bañeres, D., Elasri-Ejjaberi, A., & Cortadas, P. (2021). Experiences in the use of an adaptive intelligent system to enhance online learners’ performance: A case study in Economics and Business courses. *International Journal of Educational Technology in Higher Education*, *18*, Article 36. https://doi.org/10.1186/s41239-021-00271-0

<a id="ref-gusukuma2018misconception"></a>Gusukuma, L., Bart, A. C., Kafura, D., & Ernst, J. (2018). Misconception-driven feedback: Results from an experimental study. In *Proceedings of the 2018 ACM Conference on International Computing Education Research (ICER ’18)* (pp. 160–168). ACM. https://doi.org/10.1145/3230977.3231002

<a id="ref-hooshyar2021gaming"></a>Hooshyar, D., Pedaste, M., Yang, Y., Malva, L., Hwang, G.-J., Wang, M., Lim, H., & Delev, D. (2021). From gaming to computational thinking: An adaptive educational computer game-based learning approach. *Journal of Educational Computing Research*, *59*(3), 383–409. https://doi.org/10.1177/0735633120965919

<a id="ref-huang2019exploring"></a>Huang, Z., Liu, Q., Zhai, C., Yin, Y., Chen, E., Gao, W., & Hu, G. (2019). Exploring multi-objective exercise recommendations in online education systems. In *Proceedings of the 28th ACM International Conference on Information and Knowledge Management (CIKM ’19)* (pp. 1261–1270). ACM. https://doi.org/10.1145/3357384.3357995

<a id="ref-khosravi2019ripple"></a>Khosravi, H., Kitto, K., & Williams, J. J. (2019). RiPPLE: A crowdsourced adaptive platform for recommendation of learning activities. *Journal of Learning Analytics*, *6*(3), 91–105. https://doi.org/10.18608/jla.2019.63.12

<a id="ref-kochmar2020automated"></a>Kochmar, E., Vu, D. D., Belfer, R., Gupta, V., Serban, I. V., & Pineau, J. (2020). Automated personalized feedback improves learning gains in an intelligent tutoring system. In I. I. Bittencourt, M. Cukurova, K. Muldner, R. Luckin, & E. Millán (Eds.), *Artificial Intelligence in Education: 21st International Conference, AIED 2020* (pp. 140–146). Springer. https://doi.org/10.1007/978-3-030-52240-7_26

<a id="ref-labarthe2016does"></a>Labarthe, H., Bouchet, F., Bachelet, R., & Yacef, K. (2016). Does a peer recommender foster students’ engagement in MOOCs? In T. Barnes, M. Chi, & M. Feng (Eds.), *Proceedings of the 9th International Conference on Educational Data Mining* (pp. 418–423). International Educational Data Mining Society.

<a id="ref-liang2025data"></a>Liang, C., Jiang, P., Takii, K., & Ogata, H. (2025). Data-driven peer recommendation in higher education: A pilot study on academic reading. *Australasian Journal of Educational Technology*, *41*(3), 84–101. https://doi.org/10.14742/ajet.10411

<a id="ref-liu2019exploiting"></a>Liu, Q., Tong, S., Liu, C., Zhao, H., Chen, E., Ma, H., & Wang, S. (2019). Exploiting cognitive structure for adaptive learning. In *Proceedings of the 25th ACM SIGKDD International Conference on Knowledge Discovery and Data Mining (KDD ’19)*. ACM. https://doi.org/10.1145/3292500.3330922

<a id="ref-long2017enhancing"></a>Long, Y., & Aleven, V. (2017). Enhancing learning outcomes through self-regulated learning support with an open learner model. *User Modeling and User-Adapted Interaction*, *27*(1), 55–88. https://doi.org/10.1007/s11257-016-9186-6

<a id="ref-maniktala2023enhancing"></a>Maniktala, M., Chi, M., & Barnes, T. (2023). Enhancing a student productivity model for adaptive problem-solving assistance. *User Modeling and User-Adapted Interaction*, *33*(1), 159–188. https://doi.org/10.1007/s11257-022-09338-7

<a id="ref-maniktala2020extending"></a>Maniktala, M., Cody, C., Isvik, A., Lytle, N., Chi, M., & Barnes, T. (2020). Extending the Hint Factory for the assistance dilemma: A novel, data-driven HelpNeed predictor for proactive problem-solving help. *Journal of Educational Data Mining*, *12*(4), 24–65. https://doi.org/10.5281/zenodo.4399683

<a id="ref-mitrovic2016implementing"></a>Mitrovic, A., & Ohlsson, S. (2016). Implementing CBM: SQL-Tutor after fifteen years. *International Journal of Artificial Intelligence in Education*, *26*(1), 150–159. https://doi.org/10.1007/s40593-015-0049-9

<a id="ref-morsy2019will"></a>Morsy, S., & Karypis, G. (2019). Will this course increase or decrease your GPA? Towards grade-aware course recommendation. *Journal of Educational Data Mining*, *11*(2), 20–46.

<a id="ref-mu2021automatic"></a>Mu, T., Wang, S., Andersen, E., & Brunskill, E. (2021). Automatic adaptive sequencing in a webgame. In A. I. Cristea & C. Troussas (Eds.), *Intelligent Tutoring Systems: 17th International Conference, ITS 2021* (pp. 430–438). Springer. https://doi.org/10.1007/978-3-030-80421-3_47

<a id="ref-pardos2019connectionist"></a>Pardos, Z. A., Fan, Z., & Jiang, W. (2019). Connectionist recommendation in the wild: On the utility and scrutability of neural networks for personalized course guidance. *User Modeling and User-Adapted Interaction*, *29*(2), 487–525.

<a id="ref-segal2018combining"></a>Segal, A., Ben David, Y., Williams, J. J., Gal, K., & Shalom, Y. (2018). Combining difficulty ranking with multi-armed bandits to sequence educational content. In *Artificial Intelligence in Education: 19th International Conference, AIED 2018* (pp. 317–321). Springer. https://doi.org/10.1007/978-3-319-93846-2_59

<a id="ref-somyurek2020supporting"></a>Somyürek, S., Brusilovsky, P., & Guerra, J. (2020). Supporting knowledge monitoring ability: Open learner modeling vs. open social learner modeling. *Research and Practice in Technology Enhanced Learning*, *15*, Article 17. https://doi.org/10.1186/s41039-020-00137-5

<a id="ref-troussas2020collaboration"></a>Troussas, C., Krouska, A., & Sgouropoulou, C. (2020). Collaboration and fuzzy-modeled personalization for mobile game-based learning in higher education. *Computers & Education*, *144*, Article 103698. https://doi.org/10.1016/j.compedu.2019.103698

<a id="ref-wambsganss2021arguetutor"></a>Wambsganss, T., Küng, T., Söllner, M., & Leimeister, J. M. (2021). ArgueTutor: An adaptive dialog-based learning system for argumentation skills. In *Proceedings of the 2021 CHI Conference on Human Factors in Computing Systems* (pp. 1–13). ACM. https://doi.org/10.1145/3411764.3445781

<a id="ref-xing2019dropout"></a>Xing, W., & Du, D. (2019). Dropout prediction in MOOCs: Using deep learning for personalized intervention. *Journal of Educational Computing Research*, *57*(3), 547–570. https://doi.org/10.1177/0735633118757015

<a id="ref-zhou2018personalized"></a>Zhou, Y., Huang, C., Hu, Q., Zhu, J., & Tang, Y. (2018). Personalized learning full-path recommendation model based on LSTM neural networks. *Information Sciences*, *444*, 135–152. https://doi.org/10.1016/j.ins.2018.02.053
