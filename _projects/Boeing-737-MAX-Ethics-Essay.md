---
layout: project
title: Boeing 737 MAX Ethical Analysis
description: An essay applying the Luegenbiehl framework and the ASME Code of Ethics to the Boeing 737 MAX crashes
technologies: [Luegenbiehl Framework, ASME Code of Ethics]
image: /assets/images/Boeing Crash.png
---

# Answering the "Should" Questions of the Boeing 737 MAX

**Course:** MAE 4300 – Engineers in Society (Fall 2026)

## Background

Between October 2018 and March 2019, two Boeing 737 MAX 8 aircraft crashed, killing all 189 people aboard Lion Air Flight 610 and all 157 aboard Ethiopian Airlines Flight 302 [1]. In both accidents, the Maneuvering Characteristics Augmentation System (MCAS) repeatedly pushed the aircraft's nose down after receiving faulty data from a single angle-of-attack (AOA) sensor, and the MAX was grounded worldwide after the second crash. This essay brings together my work from Weeks 7 through 9 of MAE 4300, where I applied the Luegenbiehl framework for ethical analysis [8] to the case, and completes the framework's final two steps: identifying practical constraints and proposing ways to prevent the same problems. I focus on three questions: whether Boeing employees should have escalated safety concerns outside the company, whether Boeing's leadership should have rewarded schedule without equal weight on safety, and whether engineers certifying the aircraft on the FAA's behalf should have put the public ahead of their employer.

## System Design and Failure Modes

Boeing launched the MAX in 2011 to compete with the Airbus A320neo, with the goal that pilots already flying the 737NG would not need simulator training to fly it [1]. The larger LEAP-1B engines were mounted farther forward on the wing, which gave the aircraft a nose-up tendency at high angles of attack, and Boeing added MCAS so the MAX would handle like its predecessor [1]. In 2016, after flight testing, Boeing extended MCAS to low speeds and raised its maximum stabilizer command from 0.6 to 2.5 degrees without fully updating the safety assessment [1]. The resulting system took input from one AOA sensor with no cross-check, could activate repeatedly, and was not described in pilot manuals or training [4]. Boeing's safety assessment assumed pilots would quickly correct an uncommanded stabilizer movement, but it did not account for the cascade of simultaneous alerts that an AOA failure produces [3]. On Lion Air 610, a faulty replacement sensor triggered exactly that sequence [1]. Each of these choices could be defended on its own. Together, they produced a system in which one sensor failure could overwhelm a crew that did not know the system existed.

## Stakeholders and Risk Distribution

The stakeholders in the case include passengers and flight crews; Boeing engineers, technical pilots, and managers; the FAA and the foreign regulators who relied on its certification; airlines; and the families of the 346 victims. Decision-making power sat with Boeing leadership, the Boeing employees performing certification work, and FAA oversight staff, while pilots and passengers carried the risk without knowing MCAS existed. Those most exposed to harm had the least say in the design, the training requirements, and what was disclosed.

This imbalance is why I define several contested terms the way I do. Boeing treated safety as meeting certification and remaining "similar" to earlier 737s. I treat a design as safe only if it is robust against foreseeable failures, such as a single bad sensor. I consider a risk acceptable only when the people exposed to it know about it, and training adequate only when pilots understand every system that can move the flight controls. By those definitions, no level of risk from an undisclosed MCAS was acceptable, and the crews were set up to fail.

## Organizational Pressure and Incentives

Commercial pressure shaped the technical choices. Boeing's contract with Southwest Airlines included a $1 million per-plane discount if simulator training turned out to be required [1], which made any feature that might trigger training, such as an MCAS alert or a two-sensor design, a direct cost. The revised MCAS now compares both AOA sensors, which shows a more redundant design was feasible.

The pressure also showed up in the culture. In a 2016 internal Boeing survey, 39% of respondents reported undue pressure from management and 29% feared consequences for reporting it [1]. In November 2016, Boeing's chief technical pilot wrote that MCAS was "running rampant" in the simulator, but the concern was not escalated, and Boeing later admitted that two technical pilots withheld information about MCAS's expanded range from the FAA group that set training requirements [1], [5]. In June 2018, Ed Pierson, a senior manager at the Renton factory, urged leadership to shut down the 737 line over fatigue and quality problems, and leadership did not act [1]. None of this requires anyone to have intended harm. It describes an environment where schedule and cost targets steadily outweighed safety margins.

## Regulatory Structure and Delegated Certification

Much of the certification work on the MAX was done by Boeing employees acting for the FAA under the Organization Designation Authorization (ODA) program. These employees owed a duty to the regulator while being paid and evaluated by the company being regulated. The FAA did not fully understand Boeing's MCAS safety assessments until after Lion Air [2], and international regulators found that the agency had too few specialists to assess Boeing's work independently and that MCAS was never evaluated as an integrated function [4]. After the first crash, the FAA's own risk analysis projected about 15 more fatal accidents over the fleet's life without a fix, yet the aircraft kept flying until Ethiopian 302 crashed about four months later [1]. Delegation turned independent review into a partnership, and each layer of oversight assumed another layer was checking.

## Applying the ASME Code of Ethics

Four canons of the ASME Code of Ethics [6] frame the case: Canon 1 (hold paramount the safety, health, and welfare of the public), Canon 2 (perform services only in areas of competence), Canon 4 (act as faithful agents for employers while avoiding conflicts of interest), and Canon 7 (issue statements in an objective and truthful manner). In all three issues, the central conflict is between Canon 4 and Canon 1, and in all three I rank Canon 1 first.

On escalation, my answer is yes. Employees with safety concerns should have raised them internally and, once internal channels failed, reported them in writing to the FAA, with Canon 7 requiring those reports to be factual. The ranking holds in every case, but the order of escalation is specific to this one: there was time before delivery to try internal channels first, while an imminent hazard would justify going straight to the regulator.

On incentives, my answer is no. Leadership should not have rewarded schedule and training savings without weighting safety equally. Canon 4 is best read as faithful service to the employer's long-term interest, and the crashes, the grounding, and the $2.51 billion Boeing paid to resolve a charge of conspiracy to defraud the FAA show that interest was not served [5]. Because the code binds engineers rather than boards, the obligation falls on the engineers in leadership who set or accept these incentives.

On delegated certification, my answer is yes. When acting for the FAA, ODA members owed their first duty to the regulator and the public, followed by the Canon 7 duty of complete and truthful disclosure, since accurate findings are how a delegated system protects safety. Canon 2 adds that a review of one component cannot competently certify how it interacts with the rest of the aircraft. The FAA should also have kept direct review of the MCAS expansion, a safety-critical change that increased the system's authority about fourfold.

These answers go beyond compliance. The MAX was certified, yet design choices that removed redundancy and kept pilots uninformed conflicted with the obligation to protect the public. Following the process did not make the outcome safe.

## Practical Constraints

Step 9 of the Luegenbiehl framework asks what real-world constraints might have kept people from the ideal answers above. Fear of retaliation was a real constraint on escalation: with nearly a third of surveyed employees afraid to report [1], speaking up could reasonably look like a career risk. Information silos meant most employees saw only part of MCAS, and Pierson, for example, could see factory conditions but not the flight control design. On incentives, the no-simulator goal was a contractual commitment years before the 2016 MCAS change, and most engineers have no authority over executive pay or customer contracts. On certification, FAA staffing made delegation a practical necessity, and an outdated safety assessment left reviewers evaluating a system they had not been shown.

These constraints reduce individual blame, and some change what the right action would have been, but none fully excuses the outcome when lives were at risk. They do show that ethical action in this case depended too heavily on individual courage, which is itself a failure of the system.

## Prevention at Three Levels

Step 10 asks how these problems could have been avoided, and each answer targets one of the constraints above. At the individual level, engineers need training on how to escalate when employer loyalty conflicts with public safety, a habit of documenting concerns in writing as soon as they arise, and professional networks outside the company where they can test a concern before raising it. The technical pilot's 2016 concerns existed only in informal messages, so they never entered a formal process.

At the organizational level, executive and program incentives should weight safety as heavily as schedule and cost. An independent safety review board outside the program's chain of command should have authority to halt certification, and any change to a safety-critical system should trigger an updated, integrated safety assessment shared with every reviewer who depends on it.

At the systemic level, delegation should be kept but made independent. The Aircraft Certification, Safety, and Accountability Act of December 2020 moved in this direction by penalizing interference with ODA members, requiring FAA advisors to oversee ODA work, requiring manufacturers to adopt safety management systems, and adding confidential reporting channels for manufacturer employees [7]. Beyond that, changes that expand a flight control system's authority should always receive direct FAA review, foreign regulators should review safety-critical systems themselves, and industry-wide standards should keep safety from becoming a competitive disadvantage.

## Conclusion

The 737 MAX accidents did not come from one bad decision or one negligent engineer. They came from a system design with little tolerance for sensor failure, commercial incentives that made transparency expensive, and a certification structure that blurred independence. Applying the Luegenbiehl framework led me to three answers, each placing public safety ahead of loyalty to the employer, and to the conclusion that the most effective fixes are structural: incentives that value safety, review that is actually independent, and reporting channels engineers trust. The lesson I am taking from this case is that meeting a standard is not the same as being safe. Whatever role I am in, I want to put concerns in writing, question the assumptions behind a decision, and never assume someone else is checking.

## References

1. U.S. House Committee on Transportation and Infrastructure, [*The Design, Development & Certification of the Boeing 737 MAX*](https://democrats-transportation.house.gov/imo/media/doc/final_boeing_737_max_report.pdf), Final Committee Report, Sept. 2020.
2. U.S. Department of Transportation, Office of Inspector General, [*Weaknesses in FAA's Certification and Delegation Processes Hindered Its Oversight of the 737 MAX 8*](https://www.oversight.gov/report/DOT/Weaknesses-FAAs-Certification-and-Delegation-Processes-Hindered-Its-Oversight-737-MAX-8), Report AV2021020, Feb. 23, 2021.
3. National Transportation Safety Board, [*Safety Recommendation Report ASR-19-01*](https://data.ntsb.gov/investigations/AccidentReports/Reports/ASR1901.pdf), Sept. 19, 2019.
4. Joint Authorities Technical Review, *Boeing 737 MAX Flight Control System: Observations, Findings, and Recommendations*, Oct. 11, 2019.
5. U.S. Department of Justice, *Deferred Prosecution Agreement, United States v. The Boeing Company*, N.D. Tex., Jan. 7, 2021; terms as reported in [Boeing's SEC Form 8-K](https://www.sec.gov/Archives/edgar/data/12927/000001292721000003/ba-20210106.htm).
6. ASME, [*Code of Ethics of Engineers*](https://www.asme.org/wwwasmeorg/media/resourcefiles/aboutasme/get%20involved/advocacy/policy-publications/p-15-7-ethics.pdf), Society Policy P-15.7.
7. *Aircraft Certification, Safety, and Accountability Act*, enacted Dec. 27, 2020; provisions as summarized by [Business Traveller](https://www.businesstraveller.com/news/airlines/congress-passes-faa-management-reform/).
8. H. Luegenbiehl and R. Clancy, *Global Engineering Ethics*. Oxford, UK: Butterworth-Heinemann, 2017.
