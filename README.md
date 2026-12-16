# Psychology experiments

Course projects from PSY310: Lab in Psychology. The repository is grouped by study so the PsychoPy project, available data, stimuli or analysis files, and report for each experiment stay together.

These are small course exercises. Most use one participant or a few participants, so the results describe these runs and should not be treated as population estimates.

## Studies

| Study | What it asks | Reported result |
| --- | --- | --- |
| [Simple reaction time](experiments/simple-reaction-time/README.md) | How quickly does one person respond to a visual target? | Five trials; mean 291.8 ms. |
| [Stroop](experiments/stroop/README.md) | Do incongruent colour words slow responses? | Incongruent trials were 124.68 ms slower on average in the report's 20 trials. |
| [Adaptive staircase](experiments/adaptive-staircase/README.md) | What orientation difference is hard to discriminate? | Reported threshold: 1.20° in one 100-trial run. |
| [Orientation signal detection](experiments/orientation-signal-detection/README.md) | How well were target gratings detected? | 100 trials; d′ = 1.889 and criterion c = -0.166. |
| [Visual search](experiments/visual-search/README.md) | Does a larger display set slow target search? | 10 distractors produced slower accurate-trial responses than 5. |
| [Motor sequence learning](experiments/motor-sequence-learning/README.md) | Does a repeated key sequence improve response time? | The small mean difference went against the prediction. |
| [Word priming](experiments/word-priming/README.md) | Does prior word exposure help complete word fragments? | Only one of four scores was slightly positive. |
| [Intentional binding](experiments/intentional-binding/README.md) | Does an expected tone change perceived action timing? | Unexpected-tone intervals were shorter on average, opposite the prediction. |
| [Delay discounting](experiments/delay-discounting/README.md) | How do choices change when a larger reward is delayed? | Four participants had different estimated discounting values. |
| [When Old Advice Persists](experiments/when-old-advice-persists/README.md) | Does earlier advice reliability still affect choices after a reset? | No reliable history-by-difficulty interaction was found in five participants. |

## Folder contents

- `experiment.psyexp`: the PsychoPy project file.
- `data/`: available exported data. Participant names in data labels and filenames were replaced with P-codes where the source label was clear. Motor-sequence practice files are kept separate from the analyzed participant data.
- `stimuli/`: available condition and stimulus files.
- `analysis/`: available analysis workbook.
- `report.pdf` or `report.docx`: the submitted report.

The Visual Search workbook has five sheets but only four distinct row-level participant codes. One source tab label did not match the participant field in its rows; the row values were used. The second P8 sheet is labelled `P8_second_sheet`. The report describes five participants, while the row-level data support four distinct labels. See that study's README.

Some PsychoPy projects refer to input files that are not in this repository. The study READMEs name the missing files. Those projects are not runnable from this checkout until the inputs are restored.

## Privacy and history

The author's name and university email remain in reports. Five source PDFs were left unchanged because a text-only edit could not pass a strict before/after text check. Those reports may still contain participant names and the student's enrollment identifier, so they should not be treated as de-identified. Git history was not rewritten; older commits retain the earlier filenames and contents.
