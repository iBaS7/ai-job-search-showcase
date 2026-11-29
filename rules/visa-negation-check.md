# Visa and sponsorship: read the sentence, not the keyword

**Problem.** A search for "visa sponsorship" is only a keyword match. It can also match postings that refuse sponsorship, offer it only conditionally, or offer relocation help alone.

| Posting sentence | Verdict |
|---|---|
| "We can offer visa sponsorship and a relocation package." | Pass; quote it. |
| "Relocation packages and visa sponsorship where necessary." | Conditional; does not count as visa support. |
| "We do not offer visa sponsorship for this role." | Fail. |
| "Candidates must already have the right to work without sponsorship." | Fail. |
| (no mention) | Fail for roles abroad that require explicit support; otherwise unverified. |

**Procedure.** Read the full sentence and its neighbours. Quote the sentence relied on in the fit report. Never summarise a refusal as support. Never drop a condition when summarising.

I proposed a generic version of the refusal rule to the upstream project's Eligibility Gate: [discussion #894](https://github.com/ai-job-search-dev/ai-job-search/discussions/894) and [pull request #895](https://github.com/ai-job-search-dev/ai-job-search/pull/895). The maintainer closed the pull request: in their tests, the existing gate already stopped postings that refused sponsorship, with or without my change. My original text also claimed that refusals had been presented to me as support. I could not show that from the logs I checked, and I corrected it in the pull request.
