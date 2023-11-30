# 1. Background

We want to specify the expected behaviour of submissions on collections of testcases.
(Collections could be singletons, sets, lists (so they’re ordered), or trees, optionally with `testdata.yaml` applying to internal nodes. Not important here.)

## 1.1 By folder name

The CLICS specification defines expectations in terms of placement of submission source files in subdirectories of `/submissions`.

* The semantics are not uniformly enforced
* margins for timings are not adressed
* various parallel naming traditions have evolved (`mixed`, `other`, `partially_accepted`)

## 1.2 @EXPECTED_RESULTS@ in DomJudge

This allows specification of expectations for a single submission, but only for the _final_ verdict/grade/outcome/result, which itself is not uniformly well-defined.

Specified in the submission source code.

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