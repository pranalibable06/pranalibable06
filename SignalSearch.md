[← Pranali Bable](https://github.com/pranalibable06)

# SignalSearch

**Which sensor raised the warning, and what did it measure?**

SignalSearch lets an engineer ask about an alert in plain English, then follow the result back to the measurements. The example dataset contains 21 alerts and 12,952 simulated readings from nine instruments.

## A two-question investigation

> Three newest open drift warnings across all zones

The search returns alerts A16, A13 and A08, in that order. The first is a coolant temperature warning from sensor TT-303.

> Show the last two hours for the first result.

The application checks the previous result order and looks up TT-303. The chart below uses the 120 readings from 07:39 to 09:38 in the simulation.

![Coolant temperature for TT-303 dips to 24.3 °C at 08:24 and peaks at 26.2 °C at 09:22 against a 25 °C reference.](images/sensor-history.png)

The peak was **1.2 °C above the reference**. A detector looks for at least three consecutive readings on the same side of the allowed range. This trace has a five-minute dip and a ten-minute rise outside the band. A missing reading breaks a run and leaves a gap on the chart.

## When the model and the rules disagree

In a separate check, the request “Latest open bias alert in the north” exposed an ambiguity. Qwen classified “bias” as a battery problem. The rules interpreted it as sensor drift.

SignalSearch asked for confirmation before returning records. After the correction, the result was A13. This case was kept separate from the scored questions below.

## What runs the search?

- Python extracts the zone, status and result count. A local Qwen model can classify the remaining fault phrase.
- Python validates the filters and uses a read-only, parameterized SQL query. The model never writes or executes the query.
- Follow-up questions use the current tab's results. Python calculates the measurements and deviations from stored values.

## Evaluation

The test checked the exact alert IDs and their order for 27 original questions and 12 additional questions.

| Search mode | SQLite | PostgreSQL |
| --- | ---: | ---: |
| Rules alone | 39/39 | 39/39 |
| Rules with local Qwen | 39/39 | 39/39 |

Both modes passed the same small test set. That result leaves the benefit of the model unproven on these questions. A useful next test would collect unfamiliar descriptions from engineers and measure both wrong answers and unnecessary requests for clarification.

**Tools** · Python, SQLite, PostgreSQL, parameterized SQL, Qwen2.5, llama.cpp, few-shot prompting
