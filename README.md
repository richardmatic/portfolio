# Richard Matic — AI for Psychology

**Measuring whether AI understands people.** I'm a psychology researcher and former clinician who builds and evaluates AI systems that judge human emotion, personality and relationships — and tests them against human judgment.

> **Research focus:** How much of human behavior, in individuals and relationships, can be compressed into a compact representation that still predicts outcomes — and can AI extract that representation reliably?
>
> My master's thesis reduced thousands of emotion-labeled utterances to a single sentiment slope per speaker, the input to Gottman's model of relationship stability. My doctoral work tested whether GPT-4 can condense a person's relational behavior into a few-sentence "dramatis persona" that captures who they are. Both ask the same measurement question: how compact can a summary of a person get before it stops being valid?

- 🎓 MA Psychology (Florida Atlantic University) · PhD coursework completed (ABD), Experimental Psychology
- 🔬 Focus: affective computing, LLM evaluation, LLM personality assessment, AI for couples therapy
- 🌎 Also: MS Environmental Engineering · 11 years managing water-quality research for New York City · bilingual English/Spanish
- 📫 richardmatic@yahoo.com · [LinkedIn](https://www.linkedin.com/in/richard-matic-4329106)

---

## Projects

### 1. Affective Computing to Predict Interaction Quality from Conversations
*Master's thesis, Florida Atlantic University, 2022* · [Read the thesis (PDF)](https://digitalcommons.fau.edu/cgi/viewcontent.cgi?article=1872&context=etd_general)

**Question:** Can an AI pipeline automate the slow, expert-coded analysis behind John Gottman's well-known model of relationship stability?

**What I built:** A Python pipeline using IBM Watson for speech-to-text, speaker diarization and emotion recognition. It labels each utterance, converts the labels into weighted Gottman-Levenson sentiment scores, and computes each speaker's cumulative sentiment slope — the key input to Gottman's model.

**Data:** 151 dyadic conversations (6,916 utterances) from the IEMOCAP benchmark dataset, which has human-annotated emotion labels as ground truth.

**Results:**

| Pipeline | Correlation with human-coded slopes |
|---|---|
| Full audio pipeline (AI transcription + AI emotion) | r = .76 |
| Human transcripts + AI emotion | r = .85 |

**Error analysis:** Confusion matrices showed the model labeled about half of positive and negative utterances as *neutral*, flattening slopes to roughly one-third of their true values. I proposed a calibration correction and traced remaining errors to transcription quality and missing conversational context.

**Next step proposed:** a k-nearest-neighbor classifier sorting couples into Gottman's five couple types from the AI-derived model parameters.

**Why it matters:** Relationship assessment that today needs trained human coders could become fast and scalable — but only if the AI's systematic biases are measured and corrected first.

---

### 2. LLMs as Raters of Relationships and Personality
*Doctoral research, Florida Atlantic University, 2023–2024* — working title: *Using Artificial Intelligence to Characterize Social Interaction and Relationship Quality*

**Question:** Can a large language model read real conversations and capture who people are — and can that be used to build more likeable virtual agents and AI therapy bots?

**What I did:**
- **Curated a video database** of real couples in conflict and casual conversation (reality-TV scenes).
- **Trained a team of research assistants** in structured review criteria and compiled their ratings for 13 video conversations as the human benchmark. Inter-rater reliability was within the acceptable range.
- **Built a Python + GPT-4 test pipeline** that rates relational dimensions, emotion and narrative quality of each interaction.
- **Developed the "dramatis persona" method:** GPT-4 condenses a wide set of relational features into one compact character profile (traits + goals), testing whether a single summary can practically capture complex relational behavior.
- **Probed LLM rating reliability** across prompt variations and temperature settings.
- **Began collecting relationship-outcome data** to test whether the ratings predict how couples fare.

**Planned experiments (five-study design):**
1. Can GPT-4 extract an accurate dramatis persona from conversation? *(validated against published character descriptions; naive raters match descriptions to characters)*
2. Can a persona drive a virtual agent's dialog convincingly? *(naive raters vs. a mismatched-character control; Big Five cross-checks)*
3. Are agents that mirror a user's persona rated as more likeable? *(controlled user study, university subject pool)*
4. Can GPT-4 continue real couples' conversations in character?
5. Does mirroring Big Five scores work as well as mirroring personas?

**Why it matters:** As AI companions and therapy bots spread, we need rigorous ways to test whether models actually perceive personality and relationships accurately — and whether that perception makes them more helpful or just more persuasive.

---

### 3. GPT-4 Couples-Therapy Chatbot & Virtual Human
Adapted ChatGPT / GPT-4 to deliver couples-therapy guidance, using my clinical training (CBT, DBT, family and couples therapy) to shape and review responses. Built an animated virtual-human interface linking an LLM to speech-to-text, text-to-speech and an on-screen character.

---

## Skills

**AI evaluation:** validation against human ground truth · inter-rater reliability · confusion-matrix error analysis · bias detection and calibration · LLM-as-rater testing · user-study design
**AI & data:** Python · GPT-4 / OpenAI API · IBM Watson (STT, diarization, NLU) · emotion recognition · NLP · machine learning · Looker Studio
**Statistics:** correlation and regression · multilevel modeling · k-NN classification · dynamical-systems models · experimental design
**Domain:** social, personality and computational psychology · couples and family therapy · environmental science and engineering

---

## Repository contents

```
/thesis          Master's thesis PDF, pipeline code and a one-page summary
/dissertation    Study design, dramatis-persona prompts and sample outputs
/chatbot         Couples-therapy chatbot and virtual-human materials
```
