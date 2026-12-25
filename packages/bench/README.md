# jevkit-bench

Score a labeled Jev suite for accuracy **and** cost, and compare two runs.

Any one number alone is easy to win. Accuracy without cost hides that you spent
ten times the tokens; cost without accuracy hides that you broke the task. This
reports them together.

> Unofficial and unaffiliated with TypeSafe.

```bash
npm install jevkit-bench
```

## Use

```ts
import { readRecords } from "jevkit-core";
import { compareSuites, scoreRecords } from "jevkit-bench";

const suite = scoreRecords(readRecords("suite.jevl"));
console.log(suite.summary());

for (const failure of suite.failures().slice(0, 5)) {
  console.log(failure.questionId, failure.predicted, "should be", failure.label);
}
```

`failures()` sorts by probability descending, so the most confident wrong answers
come first. Those are the interesting bugs: a wrong answer at 0.35 is the model
telling you it was unsure, while a wrong answer at 0.98 is a question that needs
rewriting.

## Comparing runs

```ts
const comparison = compareSuites(baseline, candidate);
console.log(comparison.summary());
console.log(comparison.regressions);   // right before, wrong now
```

Aggregate accuracy can hold perfectly steady while the set of things you get
right churns underneath. That matters when a specific case is the one you
promised someone would work, so regressions and fixes are tracked individually
rather than netted off.

## CLI

```bash
npx jevkit-bench suite.jevl
npx jevkit-bench suite.jevl --baseline last-week.jevl
npx jevkit-bench suite.jevl --min-accuracy 0.90              # CI gate
npx jevkit-bench suite.jevl --baseline last-week.jevl --max-regressions 0
npx jevkit-bench suite.jevl --show-failures 10
```

## Cost

Computed from input tokens at $0.042 per million, Jev's published price. Output
tokens are free on Jev, so they are reported but never billed. Override with
`--price-per-mtok` if your plan differs.

## License

MIT
