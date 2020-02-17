# Lab 2 Writing Assignment

|||
|---|---|
| Assigned | 2/19/2020 |
| Due      | 3/11/2020 |
| Points   | 50 |

## Description

For this assignment, you will write a more-or-less standard report about CVE-2018-5767. If you aren't familiar with CVE's in general, do a quick Google search. CVE-2018-5767 is an arbitrary code execution exploit on a [Tenda AC-15 router](https://www.tendacn.com/us/product/ac15.html). What's great about this exploit is that it pulls together bits and pieces from labs 2 and 3.

Your assignment is to write a technical summary of the attack including all of the various components that were chained together and the defenses that were circumvented. The authors of the exploit already have a walkthrough with all the technical content that you need in their [CVE-2018-5767 Walkthrough](https://fidusinfosec.com/remote-code-execution-cve-2018-5767/).

The challenge for this writing assignment is not the technical content which is already described in great detail. Instead, your goal is to do a bit of "audience translation." The audience of the walkthrough is the security community. The authors use terms like "ROP" without any explanation. What I want you to do is try, within a three-page paper, to craft an explanation that would work for somebody that's not familiar with computer security. You can assume the audience is familiar with computer science in general (they know how assembly works), but not buffer overflows and exploits. They might understand that memory can be marked "readable", "writable", or "executable," but they have no idea why you'd want a non-executable stack.

You will, of course, not cover every possible detail. Three pages isn't enough to cover all the details of a non-executable stack, let alone this particular CVE. You will have to decide what you prioritize, what you decide to describe, what kinds of analogies you will use, and so forth. 

I highly recommend that you test your paper out, before turning it in, on other computer science students. If another CS student, without the benefit of this class, can read your paper to understand the attack and the defenses it circumvented at a basic level, you have succeeded.

## Requirements

Your paper must adhere to the following requirements:

1. Submitted in PDF
1. Make an effort to follow [APA style guidelines](https://apastyle.apa.org/). You will only be graded down for egregious errors, such as bad grammar, misspelling, and so forth. However, you should generally follow guidelines for margins and so forth.
1. Is at least 1250 words (between 2-3 pages single spaced, figures and images not included)
1. Use figures and illustrations to help explain concepts (your own or others so long as external figures are cited)
1. Refer to the [CVE-2018-5767 Walkthrough](https://fidusinfosec.com/remote-code-execution-cve-2018-5767/) when quoting, or using figures, or other direct support
1. If outside citations are necessary for your persuasive argument,  include an appropriate bibliography (not included in word count)

## Submission and Grading

Submit by sending to the TA and professor by email. Submissions are due by 11:59 on March 11. Grading will be as follows:

1. 15% for describing the key components of the attack
1. 15% for describing key defenses that were circumvented
1. 50% for effectively describing for a CS, but not computer security, audience
1. 20% for style, spelling, grammar, and clarity