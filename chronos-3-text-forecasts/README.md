# Chronos-3: Steering Forecasts With Plain English

Amazon released Chronos-3 on December 4, 2026. It is a time series foundation model that accepts a written note alongside your numbers, so holidays, launches, policy changes, and deployment plans can shape the forecast without hand built covariate columns.

Primary source: Amazon Science, Introducing Chronos-3: Steering forecasts with natural language, December 4, 2026: https://www.amazon.science/blog/introducing-chronos-3-steering-forecasts-with-natural-language

All performance numbers below are as Amazon reports them. Test on your own data before relying on them.

## What shipped

- Five sizes: Tiny, Mini, Small, Base, and Large
- Open weights under Apache 2.0
- Amazon reports Large ranks first on fev-bench, GIFT-Eval, and TIME
- Amazon reports Base beats Chronos-2 on 90 percent of tasks, and even Tiny beats Chronos-2
- New text input, plus a native aggregation layer for totals, maximums, and minimums over a horizon

## How it works, in plain words

1. You keep your history as numbers, as before.
2. You write the context the numbers cannot show, in a sentence.
3. A language model translates that sentence into a restricted vocabulary of events: spikes, level shifts, trends, with time markers.
4. A frozen text encoder, Qwen3-Embedding-0.6B, turns those statements into prefix tokens.
5. Chronos-3 reads the text tokens plus the time series tokens and produces the forecast.

Training used synthetic generators that injected events into series and described each event with templates, so the text was true by construction.

## Step by step

1. Pick a model size from Hugging Face. Start with Base for a first test.
2. Load one series you know well, with a known event in its future window: a holiday, a promotion, a planned outage.
3. Run the forecast with no text. Save it as your baseline.
4. Write one clear note about the event, with dates and the size of the past effect if you know it. Example: Monday is a public holiday. Load fell sharply on the last two such holidays.
5. Run again with the note, using the translator flow from the Chronos repository.
6. Compare both forecasts against what actually happened, on your error metric.
7. Only then try harder cases: a store opening, a price change, a traffic handover between deployments.

## The three Amazon examples

- Austrian electricity load before Easter Monday, 2019: with the holiday note, Amazon reports forecast error fell 53 percent.
- A new supermarket leaving soft opening: with a note that full trading starts Saturday, Amazon reports error fell 79 percent.
- A cloud deployment handover over 24 hours: with the deployment note, Amazon reports error fell 92 percent, with the old deployment draining to zero and the new one ramping up.

On fev-text, Amazon's new benchmark of real and simulated scenarios with text, Amazon reports text cut error by about 30 percent on average.

## Cost note

Amazon reports that with Opus 5.5 as translator, 1,000 forecasts cost about 27 dollars and took under 10 seconds each, versus about 1,120 dollars and about 100 seconds when the same model revised forecasts directly. That is the design lesson: let the language model translate, let the forecaster forecast.

## Horizon totals

Do not sum daily point forecasts to get a weekly total. For a product selling about one unit a week on an unpredictable day, summed daily forecasts can give zero. Chronos-3 forecasts the total, maximum, or minimum over the horizon natively, with uncertainty. Amazon reports this cuts error by up to 30 percent versus naive summing on fev-bench.

## Catches

- Every benchmark and example above is Amazon reported. No independent verification is cited in the announcement.
- Training text is synthetic and templated. Real notes are messier, so expect a translation step and test it.
- A vague note helps nobody. Give dates, direction, and past effect size when you can.

## Links

- Amazon Science announcement: https://www.amazon.science/blog/introducing-chronos-3-steering-forecasts-with-natural-language
- Episode: EP88 on Agentic Pod: https://youtu.be/ucvrB--C1x0
