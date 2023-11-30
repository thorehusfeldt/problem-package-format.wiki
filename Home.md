# 1. Background

We want to specify the expected behaviour of submissions on collections of testcases.
(Collections could be singletons, sets, lists (so they’re ordered), or trees, optionally with `testdata.yaml` applying to internal nodes. Not important here.)

## 1.1 By folder name

The CLICS specification defines expectations in terms of placement of submission source files in subdirectories of `/submissions`.

* The semantics are not uniformly enforced
* margins for timings are not adressed
* various parallel naming traditions have evolved (`mixed`, `other`, `partially_accepted`)

## 1.2 @EXPECTED_RESULTS@ in DomJudge

This allows specification of permitted expectations for a single submission, but only for the _final_ verdict/grade/outcome/result, which itself is not uniformly well-defined.

Specified in the submission source code. Looks like this:
```c
@EXPECTED_RESULTS@: CORRECT, WRONG-ANSWER
```

In our syntax, this means
```yaml
permitted_verdicts: ["AC", "WA"]
```
See the specification: https://www.domjudge.org/snapshot/manual/problem-format.html

## 1.3 EXPECTED GRADES Kodsport’s testdata_tools

The source code comment like

```c
@EXPECTED_GRADES@ AC WA TLE TLE
```
applies to final verdicts on testdata groups, equivalent to
```yaml
sample: accepted
secret/group1: wrong answer
secret/group2: time limit exceeded
secret/group1: time limit exceeded
```

Free-standing implementation on top of `problemtools`: https://github.com/Kodsport/testdata_tools

# Thore's Goal for Today

* Define the allowed keys in `#expectations`.

To make progress, we need to decide between

1. timing issues beyond `result.time < timelimit` versus `result.time >= timelimit` are _not_ part of the expectations framework
2. timing issues _are_ part of the framework, in particular we can express “all testcase results have `result.time < timelimit / ac_margin`” and “some testcase result has `result.time >= timelimit * tle_margin`”)

Point 2 seems _very difficult_ to reach consensus on.

There are currently 2 complete proposals that implement ambition 2:

* Expectations 0.2. This refines the verdicts `AC` and `TLE` into two new verdict each. Proposed terminologies include `AC! AC TLE TLE!` and `AC AC- TLE- TLE` with the obvious semantics. The former proposal retains the meanings of what `AC` and `TLE` currently mean. I
* Expectations 0.3. This proposal instead adds another discretisation of `result` into four different sets, called `fast enough with margin`, `fast enough`, `too slow` and `too slow with margin`, and adds new keys `required_timings` and `expected_timings` to `#expectations`. This is the most flexible and easy-to specify/read/implement way of doing it, 
    - and has the advantage of not touching the set of `#verdicts`
    - somewhat redundant and less elegant than 0.2.
    - the added redundancy and extra fields area _almost never used_, so maybe it’s not a problem because it doesn’t weigh down the framework much.
* Introduce `with_margin` or `used_for_timelimit`. Some ideas are at https://github.com/Kattis/problem-package-format/issues/135#issuecomment-1833954632

## Maybe-goal for today (good to keep in mind)

* Make sure the rules allow clear _composition rules_. If expectation `E` and expectation `F` apply to the same submission, then what is the semantics of this. 
* (Comment: All of Thore’s proposal makes this clear: all Thore’s rules are either additive or subtractive, and the composition rules are clear: sets of permissions intersect, set of requirements union, ranges intersect.)

## Non-goals for today

* What is the set of pre-defined expectations, such as `accepted` and `time limit exceeded`? (For intance, do we want `permitted_verdicts: ["AC", "RTE", "TLE"]; required_verdicts: ["RTE", "TLE"]` )
* What should the _names_ of these abbreviations then be? `not accepted`, `sluggish`, `correct but too slow` …
* How are expectations specified (by placement of files in the directory structure, by source code comments, by an explicit yaml file.)