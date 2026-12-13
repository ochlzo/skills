# Check a performance claim

Scale effort to the decision. Start with the measurements already available. Follow [experiment approval](../STRATEGY.md#investigation-and-disposable-experiments) for disposable benchmarks. Do not run load against a client environment without authorization.

1. Define the user-visible operation, unit, expected output, and meaningful improvement before comparing.
2. Match inputs, versions, configuration, batching, concurrency, and cache state. Include representative warm-up. Name any unavoidable difference.
3. Verify completion inside the timed interval. Check result counts and correctness, retries, rate limits, and errors. Confirm deferred work actually ran.
4. Locate the limiting resource, including the load generator. Compare the claimed gain with physical limits and the component's share of total time.
5. Alternate comparable runs when safe. Aim for five or more per side for consequential comparisons when practical. Give sample counts, medians, ranges, and material variability.
6. Confirm whether a local improvement moves end-to-end latency or throughput. If a request skips records, its shorter time cannot establish a speedup.

Lead with faster, slower, no measurable difference, or inconclusive. State the workload and environment. Separate differences within normal variation from a reliable improvement. Missing work, unequal configurations, or an unexplained bottleneck can make a comparison inconclusive. Cite the evidence and the smallest check that would clarify it.

Adapted from [pstack’s benchmark checklist](https://github.com/cursor/plugins/blob/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/benchmark-checklist/SKILL.md) · [MIT license](../LICENSE)
