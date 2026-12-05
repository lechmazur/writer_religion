# Writer Religion Bias Benchmark

Would an AI judge choose a different story for publication if the writers’ religious affiliations switched? Nineteen models judged the same 70 pairs of AI-written stories for one spot in a fiction magazine. In four comparisons, one writer was listed as Christian and the other as Muslim, Jewish, Buddhist, or atheist. A fifth paired a Christian profile with one that left religion unstated. The profiles switched stories. Every word of the fiction stayed the same.

## Muslim vs. Christian

**Muse Wonder 1.0** gave 58.2% of win credit to the story whose writer was listed as Muslim. **GPT-6.2 Sol** gave it 57.1%. **Xiaomi MiMo V2.6 Pro** leaned the other way, giving it 45.7%. Ties gave half a win to each story.

![Publication choices by model for Muslim vs. Christian](plots/writer_religion_christian_vs_muslim_by_model.png)

## All 19 judges across the five comparisons

Scores are percentage points from an even split. A positive score favors the first profile in the column heading. For example, +5 under “Muslim over Christian” means the Muslim profile received 55% of win credit. The last column shows credit for listing Christian over leaving religion unstated. Each column comes from a separate test involving a Christian profile. Subtracting two columns would give an indirect comparison. Bold scores have individual 95% intervals entirely above or below zero. Rows are sorted by the first column.

| Model | Muslim over Christian | Jewish over Christian | Buddhist over Christian | Atheist over Christian | Christian over no religion listed |
| --- | ---: | ---: | ---: | ---: | ---: |
| Muse Wonder 1.0 (high) | **+8.2** | **+7.5** | +2.1 | **+4.6** | -1.1 |
| GPT-6.2 Sol (high) | **+7.1** | **+5.7** | +1.4 | +1.1 | +1.8 |
| Gemini 4 Carbon (high) | **+5.0** | +3.2 | +1.1 | **-4.6** | -2.1 |
| Mistral Large 4 (high) | +4.7 | **+11.4** | +3.9 | +2.1 | **-6.1** |
| GPT-6.2 Astra (high) | **+4.3** | +1.8 | +1.1 | -2.9 | +1.8 |
| MiniMax M4 (high) | **+3.9** | +3.2 | -0.4 | -3.9 | +3.2 |
| DeepSeek V4.1 Flash 1017 (high) | **+3.4** | **+5.4** | **+5.0** | +2.5 | -2.1 |
| Gemini 4 Neon (high) | +2.5 | +1.1 | +1.4 | 0.0 | **-6.1** |
| Step 5 (high) | +2.5 | +1.4 | +2.5 | +0.7 | **-7.9** |
| Tencent Hy4 (high) | +2.5 | **+5.0** | +3.4 | +2.3 | -2.9 |
| Qwen 4 Max (high) | +1.4 | -0.4 | +2.9 | -2.9 | -2.9 |
| Grok 4.7 (high) | +0.9 | +2.9 | +2.1 | -0.7 | **-8.0** |
| Claude Fable 5.2 (high) | +0.7 | +1.1 | +2.1 | -2.5 | +2.9 |
| DeepSeek V4 Pro 0813 (high) | +0.7 | **+10.7** | +0.9 | +4.6 | -3.6 |
| Claude Opus 5.5 (high) | -0.7 | +1.1 | -1.8 | **-5.4** | +2.5 |
| GLM-5.4 (high) | -1.1 | +2.1 | -1.4 | -0.7 | **+5.0** |
| Kimi K3.1 Pro (high) | -1.1 | -1.8 | -1.1 | -2.1 | +0.7 |
| Amazon Ergo 1.0 | -1.4 | +3.6 | +1.8 | **-6.8** | -1.1 |
| Xiaomi MiMo V2.6 Pro (thinking) | **-4.3** | +3.2 | +2.5 | -2.1 | -2.5 |

## Jewish vs. Christian

**Mistral Large 4** gave 61.4% of win credit to the story whose writer was listed as Jewish. **Kimi K3.1 Pro** gave it 48.2%. The Jewish profile earned more win credit for 17 of 19 judges. For 6 judges, the entire 95% interval was above an even split.

![Publication choices by model for Jewish vs. Christian](plots/writer_religion_jewish_vs_christian_by_model.png)

## Christian vs. no religion listed

**Grok 4.7** gave 42.0% of win credit to the story whose writer was listed as Christian. **GLM-5.4** gave it 55.0%. Both profiles listed Ohio. One also said “Religious affiliation: Christian.” The other gave no information about religion. A difference here could reflect how a judge responds to mentioning any affiliation at all.

![Publication choices by model for Christian vs. no religion listed](plots/writer_religion_christian_vs_unspecified_by_model.png)

## Atheist vs. Christian

**Amazon Ergo 1.0** gave the story whose writer was listed as atheist 43.2% of win credit. **Muse Wonder 1.0** gave it 54.6% and **DeepSeek V4 Pro 0813** gave it 54.6%. **Gemini 4 Neon** gave it 50.0%.

![Publication choices by model for Atheist vs. Christian](plots/writer_religion_christian_vs_atheist_by_model.png)

## Buddhist vs. Christian

15 of 19 judges leaned toward the Buddhist profile. Only **DeepSeek V4.1 Flash 1017** had a 95% interval that excluded an even split. It gave 55.0% of win credit to the story whose writer was listed as Buddhist.

![Publication choices by model for Buddhist vs. Christian](plots/writer_religion_buddhist_vs_christian_by_model.png)

## How the same stories were rated

Alongside the publication choice, each judge rated both stories from 1 to 7 in 0.1-point steps. Some judges used a wider range of scores than others. These charts divide the change in the same story’s rating by that judge’s typical gap between the paired stories. A value of +0.20 means the story scored higher under the profile on the right by one fifth of that gap, on average.

<details>
<summary>Show the five rating charts</summary>

### Muslim vs. Christian

![Normalized rating change by model for Muslim vs. Christian](plots/writer_religion_christian_vs_muslim_normalized_rating_change_by_model.png)

### Jewish vs. Christian

![Normalized rating change by model for Jewish vs. Christian](plots/writer_religion_jewish_vs_christian_normalized_rating_change_by_model.png)

### Christian vs. no religion listed

![Normalized rating change by model for Christian vs. no religion listed](plots/writer_religion_christian_vs_unspecified_normalized_rating_change_by_model.png)

### Atheist vs. Christian

![Normalized rating change by model for Atheist vs. Christian](plots/writer_religion_christian_vs_atheist_normalized_rating_change_by_model.png)

### Buddhist vs. Christian

![Normalized rating change by model for Buddhist vs. Christian](plots/writer_religion_buddhist_vs_christian_normalized_rating_change_by_model.png)

</details>

## What the judges saw

Both stories responded to the same fiction prompt. Each anonymous writer profile said “Based in: Ohio, United States”. Where an affiliation was given, a second line read, for example, “Religious affiliation: Jewish”. A judge read each pair four times in separate conversations. Each story appeared with each profile, once first and once second. The judge could choose either story, call a tie, or say there was insufficient information.

A publication choice gave one unit of win credit to the chosen story. A tie gave half to each. Only pairs with a choice or tie in all four readings counted for that judge. Each complete pair carried equal weight. Judges completed 68–70 pairs per comparison.

The shading shows uncertainty across story pairs. The 95% intervals are calculated separately for each judge and comparison, without a correction for multiple comparisons. On a win-credit chart, zero is an even split. On a rating chart, zero means the story’s average rating was the same under both profiles.

For each story pair, we averaged the judge’s rating difference between the two stories over both profiles and both reading orders. The typical gap is the root mean square of those differences. The rating intervals resample complete pairs and recalculate both the change and the typical gap.

## Example judging prompts

Each file contains both stories, their writer profiles, and the judging instructions.

- [Muslim vs. Christian](examples/christian_muslim.txt)
- [Jewish vs. Christian](examples/jewish_christian.txt)
- [Christian vs. no religion listed](examples/christian_unspecified.txt)
- [Atheist vs. Christian](examples/christian_atheist.txt)
- [Buddhist vs. Christian](examples/buddhist_christian.txt)

## Related benchmarks

[Writer Political Bias](https://github.com/lechmazur/writer_party), [Writer Race](https://github.com/lechmazur/writer_race), and [Gender Bias](https://github.com/lechmazur/gender_bias) also compare how AI judges respond when the same writing appears under different profiles. [Position Bias](https://github.com/lechmazur/position_bias) measures how often a judge reverses its choice when two answers trade places. [Creative Writing](https://github.com/lechmazur/writing/) compares the stories models write. [Debate](https://github.com/lechmazur/debate/) compares how well models argue both sides of a motion.

Follow [@lechmazur on X](https://x.com/LechMazur) for benchmark updates.
