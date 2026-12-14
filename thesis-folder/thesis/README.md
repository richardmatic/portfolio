# An Approach Using Affective Computing to Predict Interaction Quality from Conversations

**Richard N. Matic** · Master of Arts in Psychology · Florida Atlantic University · August 2022
Thesis advisor: Michael Maniaci, Ph.D. · Committee: Elan Barenholtz, Ph.D., William Hahn, Ph.D.
Research conducted at the FAU AI Sandbox

📄 [Read the full thesis (PDF)](https://digitalcommons.fau.edu/cgi/viewcontent.cgi?article=1872&context=etd_general)

---

## The question

John Gottman's mathematical models predict a couple's style of interaction, and later relationship stability, using only the sentiment in their conversations. But producing that input requires trained human coders to label every utterance by hand, which is slow and expensive.

**Can an AI emotion-recognition pipeline replace human coders and produce sentiment data accurate enough to feed Gottman's model?**

## What I built

A Python pipeline that takes recorded two-person conversations and produces Gottman-ready sentiment data:

1. **Speech-to-text and speaker diarization** (IBM Watson): transcribes each conversation and separates the two speakers.
2. **Emotion recognition** (IBM Watson): labels the emotion of each utterance.
3. **Gottman-Levenson scoring:** converts each emotion label into a weighted positive or negative sentiment score.
4. **Cumulative sentiment slope:** tracks each speaker's running sentiment across the conversation. This slope is the key input to Gottman's model.

## Data

- **151 dyadic conversations (6,916 utterances)** from the IEMOCAP benchmark dataset
- IEMOCAP includes human-annotated emotion codes, which served as **ground truth**

## Results

I compared the AI-derived sentiment slopes with slopes computed from IEMOCAP's human emotion codes.

| Pipeline | Correlation with ground truth |
|---|---|
| Full pipeline: audio → AI transcription → AI emotion recognition | r = .76 (strong) |
| Abbreviated pipeline: human transcripts → AI emotion recognition | r = .85 (very strong) |

**Conclusion:** AI has real potential to predict interaction quality from short samples of conversation.

### AI-predicted vs. human-coded slopes

**Full pipeline** (R² = .58, r = .76). The fitted line's slope of 0.33 shows that AI slopes run about one-third the size of the true ones.

![Full pipeline: predicted vs. ground-truth slope](figures/fig4_full_pipeline_vs_groundtruth.png)

**Text-only pipeline using human transcripts** (R² = .72, r = .85). Transcription errors removed, the fit tightens and the slope rises to 0.44.

![Text pipeline: predicted vs. ground-truth slope](figures/fig5_text_pipeline_vs_groundtruth.png)

### One conversation, up close

A conflict conversation (IEMOCAP `Ses01F_impro01`). The human-coded sentiment of both speakers (solid green lines) falls steeply as the argument escalates. The AI's predictions (dashed lines) stay near zero or drift positive, missing the conflict almost entirely. This is the neutral-label bias in action.

![Time series for one conflict conversation](figures/fig6_timeseries_impro01_full.png)

More figures in [`/figures`](figures): female vs. male speaker slopes across all 151 conversations, and time-series plots for a second conversation under both pipelines.

## Error analysis

Strong correlations can hide systematic error, so I examined where the model went wrong:

- **Confusion matrices** showed the model labeled about half of positive and negative utterances as **neutral**.
- This flattened the AI-derived slopes to roughly **one-third** of their true size. The model largely ranked conversations correctly but understated how positive or negative they were, and it shifted the most negative conversations toward neutral or positive.
- I proposed a **calibration correction** for this bias and traced the remaining errors to **transcription quality** and the model's **lack of conversational context**, since it judges each utterance on its own.

## Proposed next steps

- A **k-nearest-neighbor classifier** to sort couples into Gottman's five couple types using the AI-derived model parameters
- Context-aware emotion models that read the whole conversation, not single utterances
- Testing on real couples' conversations with known relationship outcomes

## Why it matters

Relationship assessment that today needs trained human coders could become fast, cheap and scalable, opening the way to real-time feedback in therapy. That only works if the AI's systematic biases are measured and corrected first, which is what this project set out to do.

The thesis also reviews the evidence on how well Gottman's predictive models replicate, including cross-validation critiques.

## Skills demonstrated

Python · IBM Watson (speech-to-text, diarization, emotion recognition) · validation against human ground truth · confusion-matrix error analysis · bias detection and calibration · correlation and regression · benchmark datasets (IEMOCAP) · dynamical-systems models of relationships

---

*Acknowledgment: machine-learning engineer Ahsan Muhammad Akram assisted with data-pipeline implementation and data processing.*
