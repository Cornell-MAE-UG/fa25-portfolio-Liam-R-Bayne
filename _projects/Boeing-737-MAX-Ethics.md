---
layout: default
title: "Boeing 737 MAX Ethics Analysis"
description: "MAE 4300 final essay: a structured engineering ethics analysis of simulator training, whistleblowing, and pilot disclosure on the Boeing 737 MAX."
permalink: /projects/boeing-737-max-ethics/
image: /assets/images/737-max-ethics-cover.svg
---

# Three Sentences in a Manual: An Ethical Analysis of the Boeing 737 MAX

*Liam Bayne. Final essay for MAE 4300: Engineers and Society, Cornell University, December 2026.*

An early version of the pilot manual for the Boeing 737 MAX had three sentences about a piece of software called MCAS. On March 30, 2016, Boeing asked the Federal Aviation Administration (FAA) for permission to take them out, and the FAA said yes. On the same day, Boeing finished a revision that made MCAS far more powerful than those three sentences described (OIG 2020, pp. 20–22).

Less than three years later, two MAX aircraft had crashed, MCAS had pushed the nose down repeatedly in both, and 346 people were dead.

This essay asks what Boeing and its engineers should have done differently. I argue that they should have recommended simulator training, that engineers whose warnings went nowhere should have taken them outside the company, and that Boeing should never have removed MCAS from the manual. The engineers carry some of the responsibility. Boeing's leadership carries most of it, because leadership decided what the company cared about.

## Background

In December 2010, Airbus announced the A320neo, an update of its successful A320 jet with larger, more efficient engines. Boeing had been planning an all-new airplane to replace the 737. To keep up, it announced an updated 737 instead (Herkert et al. 2020, p. 2958).

The 737 sits low to the ground, so the new engines had to be mounted higher and farther forward. That changed how the airplane flew and gave it a tendency to pitch up at high angles of attack. Boeing made some aerodynamic changes and also added software, the Maneuvering Characteristics Augmentation System (MCAS), which automatically moved the horizontal stabilizer to push the nose down (Herkert et al. 2020, p. 2960; NTSB 2019, p. 4).

Three features of MCAS matter most here:

- **It trusted one sensor.** The MAX has two angle-of-attack (AOA) sensors, but MCAS acted on only one at a time. The version on Boeing's military tanker used both (OIG 2020, p. 12).
- **It became much stronger late in development.** The March 2016 revision let MCAS operate at low speeds and raised its maximum stabilizer movement from 0.55 to 2.5 degrees. The hazard table in the safety assessment was never updated to match (OIG 2020, pp. 20, 25).
- **It could repeat.** If a pilot trimmed the nose back up and the sensor still read high, MCAS fired again five seconds later (NTSB 2019, p. 4).

<figure>
<img src="{{ '/assets/images/737-max-mcas-loop.svg' | relative_url }}" width="100%" alt="Diagram: one failed angle-of-attack sensor feeds MCAS, which pushes the nose down. The pilot trims up, and five seconds later MCAS repeats. The second sensor is not used.">
<figcaption><small>Figure 1. How one bad sensor became a repeating failure. My own diagram, based on NTSB (2019) and OIG (2020).</small></figcaption>
</figure>

On October 29, 2018, Lion Air Flight 610 took off from Jakarta with a faulty AOA sensor. MCAS pushed the nose down more than 20 times before the crew lost control, and all 189 people on board died. On March 10, 2019, the same kind of failure brought down Ethiopian Airlines Flight 302, killing 157 (OIG 2020, pp. 29, 33). The MAX was grounded worldwide within days.

## Scope and method

I used the ten-step case study procedure from Luegenbiehl and Clancy's *Global Engineering Ethics*, which moves from identifying issues to gathering facts, stating assumptions, defining terms, weighing principles, and finally answering the question and testing the answer against real constraints. For principles, I used the ASME Code of Ethics.

I started with ten ethical questions about the MAX, ranging from FAA delegation to compensation for victims' families. I narrowed them to three:

1. **Simulator training.** Before certification, should Boeing's engineers and technical pilots have recommended simulator training for the MAX, even though Boeing had promised Southwest Airlines a rebate if it was required?
2. **Whistleblowing.** Should Boeing engineers who knew about the single-sensor risk have gone outside the company when internal warnings failed?
3. **Informing pilots.** After MCAS was expanded to low speeds, should Boeing have kept it in the pilot manuals instead of asking the FAA to remove it?

I chose these because each one was a point where somebody could have broken the chain. Better training might have helped crews recognize the failure. A report that reached the right people might have fixed the design. A manual entry would at least have told pilots the system existed.

## Evidence

**The money.** Boeing wanted MAX pilots to keep the same type rating as earlier 737s so that airlines could skip simulator time (OIG 2020, p. 13). Boeing's CEO confirmed to Congress that Southwest's contract included a rebate of $1 million per airplane if new simulator training was required (Reuters 2019).

**The framing.** Minutes from a 2013 Boeing meeting show the company chose to present MCAS as a change to an existing system, partly because calling it new could bring a "greater certification and training impact" (OIG 2020, p. 13). In an early two-day technical briefing for the FAA, MCAS took up two lines in 482 slides (p. 15).

**The testing.** Boeing assumed pilots would recognize an MCAS failure as a runaway stabilizer, an emergency they already trained for, and react in about four seconds. Boeing's own assessment said a reaction slower than ten seconds could be catastrophic (OIG 2020, p. 21). But its simulator tests reproduced only the stabilizer movement. They left out the stick shaker and the airspeed and altitude warnings that a bad AOA sensor also sets off (NTSB 2019, p. 5). Boeing also never tested repeated activations (OIG 2020, p. 25).

**The warnings.** In 2015, a Boeing engineer questioned in an email whether MCAS should rely on one sensor. After the crashes, engineer Curtis Ewbank filed an internal ethics complaint saying management had rejected a system that might have caught AOA errors. He later said publicly that management was "more concerned with cost and schedule than safety or quality" (Herkert et al. 2020, p. 2962).

**The oversight.** The FAA lets manufacturers perform much of their own certification work through company employees who act on its behalf. By November 2016, 87 percent of the MAX's certification plans had been delegated to Boeing, including the ones covering MCAS (OIG 2020, p. 15). In a 2016 survey of those employees, which was not specific to the MAX, almost 40 percent said they had run into potential undue pressure (p. 34). After the Lion Air crash, the FAA estimated about 15 more accidents over the life of the MAX fleet if MCAS was not fixed, but let the airplane keep flying while Boeing worked on the software (p. 32).

## Assumptions and definitions

### What I am assuming

Some facts are missing, so I want to be clear about where I am filling gaps.

- **The March 2016 expansion was treated as fine-tuning.** I don't know who approved it without updating the hazard table. I assume the people involved saw it as an adjustment to an existing system, so nobody escalated it.
- **Pressure didn't have to be a direct order.** I assume most engineers understood that anything requiring simulator time was unwelcome. There is support for this: a former Boeing cockpit engineer told House investigators that their designs could not drive new simulator training (House Committee 2019).
- **No single person had the whole picture.** FAA certification engineers say they first got a full picture of MCAS in January 2019, after the first crash (OIG 2020, p. 32).

### What the words mean

A lot of the disagreement about the MAX is really disagreement about definitions. The columns below are my reading of how each group would define these terms based on what they did and said.

<div class="table-responsive" markdown="1">

| Term | Boeing | Victims' families | FAA |
|---|---|---|---|
| Safety | Meets certification standards | No known, preventable hazard | Risk kept below set thresholds |
| Adequate training | Minimum to keep the type rating | Pilots understand every system that can override them | What the training board approves |
| Acceptable risk | Balanced against cost and schedule | Near zero | Within probability limits |
| Accountability | Fix it and compensate | Admit fault, with consequences for decision makers | Enforce rules within its authority |
| Oversight | Delegated to trusted company staff | Independent and skeptical | Supervising delegates with limited staff |
{: .table .table-sm}

</div>

By Boeing's definitions, very little went wrong. Even after the second crash, its CEO defended MCAS by saying it had been designed and certified to the company's standards (Herkert et al. 2020, p. 2960). That is exactly the problem. Every part of a system can comply with the rules while the system as a whole is unsafe.

So in this essay, **safe** means that known, preventable hazards have been dealt with, not just that the paperwork passed. Training is **adequate** if pilots can handle a failure the manufacturer could have foreseen.

## Ethical analysis

All three questions involve the same conflict. ASME's Canon 1 says engineers must "hold paramount the safety, health, and welfare of the public." Canon 4 says they must be faithful agents of their employer. The word "paramount" settles which comes first. Faithful service to an employer is a real duty, but it does not include helping the employer put the public at risk. I think that ranking holds in every case, not just this one.

### 1. Should they have recommended simulator training?

**Yes.** It was the safe choice, and it was worth compromising on money for.

The stakes were lopsided. Pilots and passengers carried the risk, while the savings went to Boeing and the airlines. The people carrying the risk also had no say in the decision.

The best argument on the other side is that training really did seem unnecessary. Pilots already practice runaway stabilizer procedures. Pilots re-evaluated MCAS in a simulator for Boeing after the 2016 expansion, and the hazard rating did not change (NTSB 2019, p. 5). And the day before the Lion Air crash, a different crew on the same airplane had the same failure, used the stabilizer cutout switches, and landed safely (OIG 2020, p. 29).

I take that seriously. If an individual engineer honestly believed pilots would be safe without the training, that is a reasonable excuse for that person. But an honest belief has to rest on an honest test, and this one didn't. Boeing had not simulated the pile of warnings that a real sensor failure would trigger. The NTSB found that in all three flights, pilots did not respond the way Boeing had assumed (2019, p. 7). One crew saving the airplane shows that recovery was possible. It does not show that it was reliable, and a safety case needs reliable.

Boeing itself eventually agreed. In January 2020, it recommended simulator training for all MAX pilots (Reuters 2020), and the FAA required it before the airplane returned to service (FAA 2020).

### 2. Should engineers have gone outside the company?

**Yes.** When people's lives are at risk and internal warnings have failed, staying quiet is not a neutral choice.

Canon 4 (loyalty) and Canon 5 (respect for proprietary information) pull toward silence. Canon 1 outweighs both. Luegenbiehl and Clancy reach a similar result in their own worked example, where a company's right to confidentiality gives way once it is being used to hide harm to the public (2017, Appendix III).

Going outside should still be the last step and not the first. I would expect an engineer to put the concern in writing, raise it with a supervisor, then use the company's formal safety channels. If that fails, the next stop is the FAA, which has the authority to act and can handle proprietary data. Going to the press comes after that.

There is evidence that the internal channels were not trusted. Almost everyone in the 2016 survey knew how to report undue pressure, but one of Boeing's later internal audits noted a general lack of confidence that reporting would fix anything or protect the person who did it (OIG 2020, pp. 34–35). Knowing where the suggestion box is doesn't help if you think it is a trap.

The serious objection is the cost. Whistleblowers can lose their jobs and their careers. The only version of that I accept as a full excuse is a dire one, such as a person whose family would go hungry if they were fired. I can't know each engineer's situation, but I doubt that described experienced aerospace engineers at Boeing. A career setback is a real sacrifice. It does not weigh the same as 346 lives.

I also don't want to overstate what any one engineer knew. A person who saw only the sensor question, and not the 2016 expansion, may not have realized how dangerous the combination was. The duty to speak up grows with what you know.

### 3. Should Boeing have kept MCAS in the manual?

**Absolutely.** Of the three questions, this is the one where I see no excuse.

Boeing's justification was that MCAS would be "transparent" to the crew, meaning pilots would never notice it working (OIG 2020, p. 21). That is a reasonable argument about a system that works. It says nothing about a system that fails, and failure is when pilots need a manual.

There is a fair general point that manuals can't include everything, because too much detail buries what matters. But it doesn't apply here. MCAS could push the nose down without being asked. The existing entry was three sentences long. Updating it would have cost almost nothing on paper. What it might have cost was the training approval, and that makes the decision look less like good editing and more like a way to avoid a hard conversation.

The way it was done makes it worse. The request went by email, and the approval was verbal. The FAA representative who agreed believed MCAS was still the original, weaker, high-speed version (OIG 2020, pp. 21–22). To be fair, the FAA was not completely in the dark, since its flight test staff knew about the expansion. The information just never reached the people deciding on training. After Lion Air, neither Boeing's bulletin to airlines nor the FAA's emergency directive mentioned MCAS by name (p. 31).

It was a sly move, and nothing good for pilots or passengers could have come from it. It conflicts with Canon 1 and also with ASME's second fundamental principle, which asks engineers to be honest and impartial with the public as well as their employers. Pilots are the last line of defense. Taking away information they need to survive an emergency is wrong no matter what it saves.

### What I changed along the way

Step 7 of the framework is to go back and look for mistakes. I found some.

My third question originally focused on Boeing's chief technical pilot, Mark Forkner, who was charged with deceiving the FAA. Federal prosecutors alleged that he learned about the MCAS expansion in November 2016, months *after* the request to remove it from the manual. A jury then acquitted him of all charges in March 2022 (DOJ 2021). He was also the only Boeing employee charged (Dallas Morning News 2022). I rewrote the question around Boeing as a company, because that is where the evidence points.

I had also written that pilots outside the United States faced more risk because they often had less experience. That claim is disputed. Some commentators blamed inexperienced crews, while Captain Chesley Sullenberger argued that experience problems do not excuse a fatally flawed design (Herkert et al. 2020, p. 2961). I agree with him, and my argument doesn't depend on it. A design that needs an exceptional pilot is not a safe design.

## Constraints

It is easy to say what people should have done years later. These were the real obstacles, and how far I think each one goes as an excuse.

- **Incomplete information.** This is the strongest excuse for individuals. The details of MCAS were spread across several documents, and the FAA engineer who recommended delegating the key safety assessment did not know about the expansion (OIG 2020, p. 25). It does not excuse the company, because Boeing created those gaps and was the only party that could close them.
- **Fear of retaliation.** This partly explains silence. Congress later extended to manufacturers' employees protections similar to those airline workers already had, which suggests the earlier ones were not good enough (Cantwell 2020). It lowers the blame on a junior engineer. It raises the blame on the managers people were afraid of.
- **Shared responsibility.** With so many people involved, each could assume that somebody else, or the FAA, would catch the problem. Herkert and his coauthors call this the problem of many hands, and they argue that some of the MAX decisions were so clearly misguided that a competent engineer should have seen it anyway (2020, pp. 2966–2967). I agree.
- **Competition and cost.** Airbus was a real threat, and engineers always work within budgets. But this is a reason to work harder on the problem, not a reason to hide it.

## How it could have been prevented

**Individual engineers** need practice at raising concerns before they face a real one: how to document a risk, who to call, and what protection they have. They should also ask for a full re-evaluation whenever a system's authority changes, even when the change is described as minor.

**Boeing** needed leaders who treated safety as the goal and cost as the constraint, instead of the other way around. In practice, that means engineers reporting to engineers, a safety group with the power to stop a program, and no rewards for keeping training low. Boeing's board made some changes like this after the crashes, including having lead engineers report mainly to the chief engineer instead of business managers (Herkert et al. 2020, p. 2968). It also means never signing a contract that puts a price on a safety decision. Once the Southwest rebate existed, anyone who recommended simulator training was also recommending a bill of up to $1 million per airplane.

**The FAA** should not delegate review of any system that can move flight controls on its own until it has checked the manufacturer's assumptions about how pilots will respond. Congress moved in this direction with the Aircraft Certification, Safety, and Accountability Act of 2020, which requires manufacturers to disclose systems like MCAS and bars the FAA from delegating critical features until it has verified those assumptions (Cantwell 2020).

## Conclusion

If I could change one thing, it would be the attitude and priorities of Boeing's leadership. They put money ahead of safety, and nearly every other failure in this case follows from that. Engineers learned that training was something to avoid. MCAS was described as small so it would be reviewed as small. A manual lost three sentences.

After the 1997 merger with McDonnell Douglas, many of Boeing's top managers, who had traditionally been engineers, were replaced with business executives (Herkert et al. 2020, p. 2963). Better rules and better oversight would have helped. But rules can be worked around by a company that wants to work around them, and Boeing showed how.

Even by its own logic, the bet was a bad one. Southwest's order covered about 280 airplanes, so the rebate would have cost Boeing around $280 million (Reuters 2019). By early 2020, Boeing expected its losses from the MAX to exceed $18 billion (Herkert et al. 2020, p. 2964). That is more than 60 times as much, and it doesn't count the 346 people.

Accountability has been limited. Boeing was charged with conspiracy to defraud the United States, but the case was dismissed in November 2025 as part of an agreement with the Justice Department, and in March 2026 an appeals court declined to reopen it (Associated Press 2026). By the families' definition of accountability, the decision makers never faced it.

The engineers are not off the hook. Canon 1 applies to a person, not an org chart, and some people had enough information to push harder. But engineers work inside a system that leaders build. The lesson I take from the MAX is that I should be ready to speak up, and that I should pay close attention to whether the people I work for actually want to hear it.

## References

- American Society of Mechanical Engineers. *Code of Ethics of Engineers*: Fundamental Principles and Canons, as presented in MAE 4300.
- Associated Press. (2026, March 31). [US appeals court denies bid from families of Boeing 737 Max crash victims to reopen criminal case](https://wtop.com/national/2026/03/us-appeals-court-denies-bid-from-families-of-boeing-737-max-crash-victims-to-reopen-criminal-case/). WTOP.
- Cantwell, M., Office of U.S. Senator. (2020). [Aircraft Certification, Safety, and Accountability Act: Section-by-section summary](https://cantwell.senate.gov/imo/media/doc/Title%20V%20-%20ACSAA%20Section-By-Section.pdf).
- Dallas Morning News. (2022, March 28). [How the government failed in criminal case against ex-Boeing chief technical pilot Mark Forkner](https://dallasnews.com/business/airlines/2022/03/28/how-the-government-failed-in-criminal-case-against-ex-boeing-chief-technical-pilot-mark-forkner).
- Federal Aviation Administration. (2020, November 20). [Airworthiness Directives; The Boeing Company Airplanes](https://www.govinfo.gov/content/pkg/FR-2020-11-20/html/2020-25844.htm). *Federal Register*, 85(225).
- Herkert, J., Borenstein, J., & Miller, K. (2020). [The Boeing 737 MAX: Lessons for engineering ethics](https://doi.org/10.1007/s11948-020-00252-y). *Science and Engineering Ethics*, 26, 2957–2974.
- House Committee on Transportation and Infrastructure. (2019, December). [Hearing memorandum on the FAA's oversight of the Boeing 737 MAX](https://www.congress.gov/116/meeting/house/110296/documents/HHRG-116-PW00-20191211-SD001.pdf).
- Luegenbiehl, H., & Clancy, R. (2017). *Global Engineering Ethics*. Butterworth-Heinemann.
- National Transportation Safety Board. (2019). *Assumptions Used in the Safety Assessment Process and the Effects of Multiple Alerts and Indications on Pilot Performance* (ASR-19-01).
- Reuters. (2019, October 30). [Southwest had $1mln per 737 MAX rebate clause on training](https://finance.yahoo.com/news/southwest-had-1mln-per-737-185122337.html). Yahoo Finance.
- Reuters. (2020, January 7). [Boeing now recommends 737 MAX simulator training for pilots before flight resumption](https://www.dailymaverick.co.za/article/2020-01-07-boeing-now-recommends-737-max-simulator-training-for-pilots-before-flight-resumption/). Daily Maverick.
- U.S. Department of Justice (DOJ). (2021, October; updated 2022). [Former Boeing 737 MAX chief technical pilot indicted for fraud](https://justice.gov/opa/pr/former-boeing-737-max-chief-technical-pilot-indicted-fraud). The update reports his acquittal on March 23, 2022.
- U.S. Department of Transportation, Office of Inspector General (OIG). (2020, June 29). *Timeline of Activities Leading to the Certification of the Boeing 737 MAX 8 Aircraft and Actions Taken After the October 2018 Lion Air Accident* (Report No. AV2020037).

<a href="{{ '/projects/' | relative_url }}" class="back-arrow"><i class="bi bi-arrow-left-circle-fill"></i> Back to Projects</a>
