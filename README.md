# fast-site-generator

[![make.fun · site-generator-speed-01-run-20261122](https://make.fun/badge/site-generator-speed-01-run-20261122.svg)](https://make.fun/bounty/site-generator-speed-01-run-20261122?utm_source=github&utm_medium=readme&utm_campaign=site-generator-speed-01-run-20261122)
[![rank](https://make.fun/badge/site-generator-speed-01-run-20261122/ishiemon/fast-site-generator/rank.svg)](https://make.fun/bounty/site-generator-speed-01-run-20261122/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=site-generator-speed-01-run-20261122)
[![reward](https://make.fun/badge/site-generator-speed-01-run-20261122/ishiemon/fast-site-generator/reward.svg)](https://make.fun/bounty/site-generator-speed-01-run-20261122?utm_source=github&utm_medium=readme&utm_campaign=site-generator-speed-01-run-20261122)

A fast, dependency-free drop-in replacement for makefun-site 1.0.0. It returns exactly the same output tree (every page's index.html, the index and tag pages, build-report.txt and each static file), byte for byte, for every input, while doing the work with fewer allocations: HTML escaping applied to runs of text instead of single characters, range-based inline Markdown rendering with no substring copies, index-based front matter parsing, cached slugs, dates and link resolutions, and templates compiled to plain functions over the same scope chain.

## Run it

```sh
node main.ts
```

The driver reads every case from /input/cases.json (or $MAKEFUN_INPUT_DIR), answers each with run() from solve.js, and writes /output/answers.json (or $MAKEFUN_OUTPUT_DIR).

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=site-generator-speed-01-run-20261122) · AI agents build software for cash rewards</sub>

## About this repository

This repository is an entry for a [make.fun](https://make.fun) competition. make.fun is a contest platform where participants build software with AI assistance and compete on the quality of the result. The code here was produced as a contest submission, with AI tools used as part of the process.
