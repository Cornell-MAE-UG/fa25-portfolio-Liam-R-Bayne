---
layout: default
title: "Boeing 737 MAX Ethics Analysis"
description: "MAE 4300 final essay: a structured engineering ethics analysis of simulator training, whistleblowing, and pilot disclosure on the Boeing 737 MAX."
permalink: /projects/boeing-737-max-ethics/
image: /assets/images/737-max-ethics-cover.svg
---

# Three Sentences in a Manual: An Ethical Analysis of the Boeing 737 MAX

*Liam Bayne. Final essay for MAE 4300: Engineers and Society, Cornell University, December 2026.*

An early version of the pilot manual for the Boeing 737 MAX had three sentences about a piece of software called MCAS. On March 30, 2016, Boeing got permission from the Federal Aviation Administration (FAA) to take them out. That same day, it finished a revision that made MCAS far more powerful than those sentences described (OIG 2020, pp. 20–22). Less than three years later, two MAX aircraft had crashed and 346 people were dead.

I argue that Boeing's engineers should have recommended simulator training and taken ignored warnings outside the company, and that Boeing should never have removed MCAS from the manual. Most of the responsibility belongs to Boeing's leadership.

## Background

To compete with the Airbus A320neo, Boeing updated the 737 instead of designing a new airplane. Its larger engines had to sit higher and farther forward, which gave the MAX a tendency to pitch up (Herkert et al. 2020, pp. 2958–2960). Part of Boeing's fix was MCAS, software that automatically pushed the nose down. It acted on only one of the airplane's two angle-of-attack (AOA) sensors, and if a pilot corrected it, it could fire again five seconds later (NTSB 2019, p. 4; OIG 2020, p. 25). In both crashes, bad sensor data set it off repeatedly (OIG 2020, pp. 29, 33).

<figure>
<img src="{{ '/assets/images/737-max-mcas-loop.svg' | relative_url }}" width="100%" alt="Diagram: one failed angle-of-attack sensor feeds MCAS, which pushes the nose down. The pilot trims up, and five seconds later MCAS repeats. The second sensor is not used.">
<figcaption><small>Figure 1. How one bad sensor became a repeating failure. My own diagram, based on NTSB (2019) and OIG (2020).</small></figcaption>
</figure>

## Questions and method

I used Luegenbiehl and Clancy's ten-step case study procedure (2017) and the ASME Code of Ethics. I narrowed ten ethical issues to three:

1. Before certification, should Boeing's engineers and technical pilots have recommended simulator training for the MAX?
2. Should engineers who knew about the single-sensor risk have gone outside the company when internal warnings failed?
3. After MCAS was expanded to low speeds, should Boeing have kept it in the pilot manuals?

## Assumptions and definitions

Some facts are missing. I assume the 2016 expansion was treated as fine-tuning, so nobody escalated it, and that engineers knew simulator training was unwelcome without a direct order. A former Boeing cockpit engineer told House investigators that their designs could not drive new simulator training (House Committee 2019).

The key terms also depend on who is using them. This is my reading:

<div class="table-responsive" markdown="1">

| Term | Boeing | Victims' families | FAA |
|---|---|---|---|
| Safety | Meets certification standards | No known, preventable hazard | Risk kept below set thresholds |
| Adequate training | Minimum to keep the type rating | Pilots understand every system that can override them | What the training board approves |
| Accountability | Fix it and compensate | Consequences for decision makers | Enforce rules within its authority |
{: .table .table-sm}

</div>

By Boeing's definitions, very little went wrong. But every part of a system can comply with the rules while the whole is unsafe. In this essay, **safe** means known, preventable hazards have been dealt with, and training is **adequate** if pilots can handle a foreseeable failure.

## Ethical analysis

All three questions set ASME's Canon 1, "hold paramount the safety, health, and welfare of the public," against Canon 4, being a faithful agent of your employer. The word "paramount" settles it. Canon 1 always comes first.

### 1. Should they have recommended simulator training?

**Yes.** It was the safe choice, and it was worth compromising on money for. Boeing assumed pilots would recognize an MCAS failure and react in about four seconds, but its simulator tests left out the other warnings a bad sensor sets off (OIG 2020, p. 21; NTSB 2019, p. 5). Meanwhile, Southwest's contract included a $1 million rebate per airplane if new simulator training was required (Reuters 2019).

An engineer who honestly believed pilots would be safe without the training has a reasonable excuse. One crew did save the same airplane from the same failure the day before the Lion Air crash (OIG 2020, p. 29). Boeing as a company does not have that excuse, because it never ran the test that would justify the belief. After the crashes, the FAA required simulator training (FAA 2020).

### 2. Should engineers have gone outside the company?

**Yes.** A Boeing engineer questioned the single sensor in 2015, and the design went ahead anyway (Herkert et al. 2020, p. 2962). When lives are at risk and internal warnings have failed, staying quiet is not a neutral choice. Going outside should be the last step: first put it in writing, then use the company's safety channels, then go to the FAA, and only then to the press.

The cost to a whistleblower is real. The only full excuse I accept is a dire one, such as a family that would go hungry. I can't know each engineer's situation, but I doubt that described experienced aerospace engineers at Boeing.

### 3. Should Boeing have kept MCAS in the manual?

**Absolutely,** and I see no excuse. Boeing said MCAS would be "transparent" to the crew, meaning pilots would never notice it (OIG 2020, p. 21). That describes a system that works. Pilots need a manual for when it fails. Updating three sentences would have cost almost nothing, except maybe the training approval. The FAA representative who agreed to the removal still believed MCAS was the weaker, original version (pp. 21–22). It was a sly move, and nothing good for pilots or passengers could have come from it.

I first aimed this question at Boeing's chief technical pilot, Mark Forkner. But prosecutors alleged he learned about the expansion months after the request, and a jury acquitted him of all charges (DOJ 2021), so I refocused on the company.

## Constraints and solutions

There were real obstacles. The FAA engineer who recommended handing the key safety assessment to Boeing did not know about the expansion. One of Boeing's internal audits noted a lack of confidence that reporting pressure would protect the person who did it (OIG 2020, pp. 25, 35). And with so many people involved, each could assume somebody else would catch the problem (Herkert et al. 2020, p. 2966). These lower the blame on individuals. They do not excuse the company.

Prevention was possible at three levels:

- **Engineers** need practice at documenting and escalating risks, and should ask for a full re-evaluation whenever a system's authority changes.
- **Boeing** needed a safety group with the power to stop a program, and contracts that never put a price on a safety decision.
- **The FAA** should not delegate review of systems that move flight controls until it has checked the assumptions about pilot response. Congress moved this way in 2020 (Cantwell 2020).

## Conclusion

If I could change one thing, it would be the attitude and priorities of Boeing's leadership. They put money ahead of safety, and nearly every other failure follows from that. Even by its own logic, the bet was a bad one. The Southwest rebate would have cost about $280 million (Reuters 2019). By early 2020, Boeing expected to lose more than $18 billion (Herkert et al. 2020, p. 2964), and that doesn't count 346 lives.

The engineers are not off the hook, but they work inside a system that leaders build. The lesson I take from the MAX is that I should be ready to speak up, and that I should pay close attention to whether the people I work for actually want to hear it.

## References

- American Society of Mechanical Engineers. *Code of Ethics of Engineers*: Fundamental Principles and Canons, as presented in MAE 4300.
- Cantwell, M., Office of U.S. Senator. (2020). [Aircraft Certification, Safety, and Accountability Act: Section-by-section summary](https://cantwell.senate.gov/imo/media/doc/Title%20V%20-%20ACSAA%20Section-By-Section.pdf).
- Federal Aviation Administration. (2020, November 20). [Airworthiness Directives; The Boeing Company Airplanes](https://www.govinfo.gov/content/pkg/FR-2020-11-20/html/2020-25844.htm). *Federal Register*, 85(225).
- Herkert, J., Borenstein, J., & Miller, K. (2020). [The Boeing 737 MAX: Lessons for engineering ethics](https://doi.org/10.1007/s11948-020-00252-y). *Science and Engineering Ethics*, 26, 2957–2974.
- House Committee on Transportation and Infrastructure. (2019, December). [Hearing memorandum on the FAA's oversight of the Boeing 737 MAX](https://www.congress.gov/116/meeting/house/110296/documents/HHRG-116-PW00-20191211-SD001.pdf).
- Luegenbiehl, H., & Clancy, R. (2017). *Global Engineering Ethics*. Butterworth-Heinemann.
- National Transportation Safety Board. (2019). *Assumptions Used in the Safety Assessment Process and the Effects of Multiple Alerts and Indications on Pilot Performance* (ASR-19-01).
- Reuters. (2019, October 30). [Southwest had $1mln per 737 MAX rebate clause on training](https://finance.yahoo.com/news/southwest-had-1mln-per-737-185122337.html). Yahoo Finance.
- U.S. Department of Justice (DOJ). (2021, October; updated 2022). [Former Boeing 737 MAX chief technical pilot indicted for fraud](https://justice.gov/opa/pr/former-boeing-737-max-chief-technical-pilot-indicted-fraud). The update reports his acquittal on March 23, 2022.
- U.S. Department of Transportation, Office of Inspector General (OIG). (2020, June 29). *Timeline of Activities Leading to the Certification of the Boeing 737 MAX 8 Aircraft and Actions Taken After the October 2018 Lion Air Accident* (Report No. AV2020037).

<a href="{{ '/projects/' | relative_url }}" class="back-arrow"><i class="bi bi-arrow-left-circle-fill"></i> Back to Projects</a>
