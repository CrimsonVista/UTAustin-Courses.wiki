# UT-Austin CS 361s Network Security and Privacy

## UNDER COVID-19 CONSTRUCTION. CHECK BACK REGULARLY FOR UPDATES

|||
|---|---|
| Instructor: | Seth James Nielson (sethjn@cs.utexas.edu) |
| TA: | Wangyang Li (wangyangli@utexas.edu) |
| Class Times: | Mondays/Wednesdays at 2pm |
| Location: | Zoom (See Slack for Details) |
| Slack: | utaustin-cs316s-sp20 |
| Professor Office Hours | Immediately after class and by appointment |
| TA Office Hours | Friday 1-2:30pm |


***

# Contents
1. Overview
1. Expectations
1. Policies
1. Calendar
1. Labs
1. Resources

# Overview

*NOTE:* This webpage was largely generated before the COVID-19 outbreak. While it is being updated as quickly as possible, please be patient with ongoing changes. Information on Slack is more up-to-date.

In this course, we will learn about core concepts that are crucial in modern network security and privacy. In particular, by the end of this course, students will have a good grasp of basic security concepts as they relate to computer systems and the networks that interconnect them.

Of course, the topic of Network Security (and definitely Privacy) is so broad that it is impossible to discuss all possible sub-topics. Instead, we will focus on core concepts that enable students to continue learning about Network Security and Privacy either in later classes, in their careers, or through independent learning.

# Expectations

## Pre-requisites

The formal prerequisite for CS 361S is CS 439 (or 352 or 372) or 
CS 439H (or 352H or 372H). This prerequisite will be strictly enforced.
If you wish to be added, we have been instructed to refer you to the
*Computer Science* counseling office.

In addition to the course pre-requisites, the labwork for this
course will make use of a variety of tools and technologies 
including:

1. C programming
1. Python programming
1. Some assembly programming
1. Linux command-line tools and system administration (e.g., apt, deb, rpm, etc)
1. Virtual Machines, such as VirtualBox
1. Debugging tools (e.g., gdb)
1. Git

You do not need to be an expert with these tools but you will be expected to
come up to speed for the assignments.

## Major Course Goals

The theme for this semester's course is _trust_. There
are a lot of different definitions of trust, but we are going to think
broadly about how humans _trust_ systems, software, and other people.
We are going to learn that attackers largely succeed by finding a way
to make the things we trust _untrustworthy_.

We will discuss how most cyber-security ends up addressing 
confidentiality, integrity, and/or availability, sometimes referred to
as the CIA triad. We will talk about how trust fails, how these
properties are violated when trust fails, and how we can increase
our assurance of trust in these principles.

In order to understand how trust is violated, we will often 
work hard to think like an attacker.

There is no textbook for this class. Rather, a secondary goal in CS 361S 
is to bring students up to date with the computer security research literature. 
We expect that, by the end of the term, students will be able to read, understand, 
discuss, and apply a substantial fraction of the papers that appear at top 
academic and industrial security venues: Oakland, Usenix Security, CCC, Black Hat, 
and so on.

As this class has a writing flag, students will also be expected to write 
a significant amount of technical content.

Our study of Trust in Network Security and Privacy will include 
the following components.

### Trusted Elements of Computer Systems and Software
We expect students to understand how C programs are compiled to assembly, 
and to be able to cross-reference C source code, assembly listing, and 
GDB output to understand how programs behave, even when their memory safety 
guarantees have been violated. We expect students to gain some familiarity 
with a little bit of x86 assembly. We expect students to be able to write 
basic shellcode.

We expect students to demonstrate the ability to do simple stack buffer
overflows as well as more advanced techniques such as ROP-based exploits.
Students will also be generally familiar with other memory corruption, bugs,
and other exploits used to obtain shell access or otherwise violate
security mechanisms.

We expect students to be familiar with modern mitigations: generic mitigations 
like ASLR and DEP; bug-specific mitigations like stack canaries; and variants 
of CFI. We expect students to know (at least in general terms) how each technique 
might be implemented; its benefits; its performance overheads; and its limitations.

We will also expose students to new approaches for system security, such as
the formal verification of the SEL4 micro-kernel.

In accordance with our theme, the goal is to understand how much of our
modern network security depends upon the correct operation of these
components (trust).

### Trusted Elements of Distributed Communications
We expect students to understand the security properties of modern cryptographic
protocols such as IPSec and TLS. Students will also need to have a solid 
understanding of the assumptions behind these properties and how things go
wrong when these assumptions are violated.

Students will also be expected to understand PKI and demonstrate 
MITM attacks when a root certificate is compromised. Students
will demonstrate both in-line MITM for modern DH in TLS 1.2 and 1.3,
as well as off-line MITM for older TLS 1.2 that used RSA key transport.

Students will also become familiar with attacks against DNS and
how DNSSEC mitigates these attacks.

Finally, we will expect students to have a working knowledge of web
security issues including input sanitization, XSS attacks, and 
so forth. Students will demonstrate proficiency in finding vulnerabilities
in deployed webservers.

Through this coursework, students will understand how Network Security
and Privacy depends upon cryptographic protocols, distributed sub-systems,
and both client/server-side enforcement mechanisms.

### Mobile Code/Language Security

Finally, we expect students to understand how much of modern network
security is directed to making it safe to run "mobile code." We expect
students to understand how much of modern network services, such as gmail,
cloud operations, and so forth, use code that is downloaded and executed
on browsers and IoT devices. Much of this mobile code is written in
JavaScript.

Safely executing code generated by others requires a significant amount of
trust (many systems have to work right for the security policy to be
enforced). We expect students to be familiar with the concept of sandboxing
for mobile code including the classical Java sandbox (which failed) as well
as the sandbox for JavaScript created by browsers (which is still widely used).
We expect students to understand some of the common policies enforced on
mobile code, such as the "Same Origin Policy", as well as how vulnerabilities
in the browser (i.e., untrustworthiness) results in critical failures.

Students will implement a software
sandbox for Python, enforce security policies including the Same-Origin Policy, and 
try to find vulnerabilities in each other's implementations

# Course Policies

## Subject-to-Change
This is the instructor's first time teaching the course. Large
portions of this syllabus, including labs, are copied from
a previous semester. Please
pay attention for updates, as any number of items may
need to change throughout the semester.

## Attendance
Attending lectures and keeping up with the readings is crucial 
for success in CS 361S.

You must not register for another class whose lecture times 
overlap those of CS 361S, even in part. You must not register 
for a class section whose time overlaps with those of CS 361S, even in part.

## Office Hours
Your instructor is an adjunct faculty; that means he is not on campus
regularly and does not have an office. He will be happy to meet with
you in person if you wish to schedule such a meeting.

However, it is probably faster and just as effective to schedule 
a virtual meeting via Google Hangouts, Skype, or some other 
similar technology. You can also chat with him via Slack.

Your TA will hold regular office hours, listed on the course 
home page. 

Office hours are the best way to get extended help with the course material. 
Please come to office hours!

## Textbook and Readings
There is no textbook for this class. Instead, we will read and discuss 
research papers; these readings are mandatory. These papers are listed 
in the Google calendar for this class. The date of each reading is
when it is assigned; you need to read it before the next class and
come prepared to discuss.

For additional background, you may find some of the following (optional) books useful:

1. [Ross Anderson, Security Engineering 2nd ed.](https://www.cl.cam.ac.uk/~rja14/book.html)
1. [Handbook of Applied Cryptography](http://cacr.uwaterloo.ca/hac/)
1. MORE, COMING SOON

## Programming Projects and Written Homework
There will be six programming assignments and six writing assignments associated
with them.

You will need to get a github account and create a private repo
for this course. You need to invite the TA and the professor
to join the repo, so you will need a "professional" github
account. You can get this for free by registering for the GitHub
Student Pack. Please ask if you can't figure this out.

Once you have your account, you need to create a repository
for your submissions. Please send the professor and the TA
an email with your github name and your github repository.

Source code for the course will also be made available in
a class github repository. Details will be provided in individual
lab write-ups.

Different labs will permit different levels of collaboration.
Please make sure that you understand what is and is not
permitted for each lab and ask if you have any questions.

## Exams

*NOTE* Because of the COVID-19 Quarantine, we are cancelling the
second midterm. We may ask for a paper submission instead. Please
stay tuned for details.

There will be two in-class, midterm exams. The dates for these exams
are posed on the course calendar. Exams are open-book and open-notes;
however, you may not speak to any other students. Any indication of
communication, including electronic communications such as email,
text, or chat, will result in a 0 on the exam. This policy will be
enforced regardless of whether or not the communication included 
any content related to the test. The professor and the TA will
be checking monitoring student screens to enforce this requirement.

Exams will have a very small portion of short-answer questions followed
by an essay. We have created the exam such that the short-answer questions
should take no longer than 15 minutes and the essay should take no longer than an hour.
A sample midterm is posted [here](Spring20Cs361SMidtermSample).

Note that for the essay question, there are several questions listed. You
should pick ONE question from the list and answer it. Essays will draw from
the assigned readings while the short answer questions will refer to the lab
work.

There will be no makeups for the midterm exams. If you miss a midterm
because of a documented medical emergency (and only for this reason), 
we will substitute your other midterm exam score for the missed midterm. 
If you miss a midterm for any other reason, you will receive a zero score on that midterm.

You should show up on time to both midterm exams. No one who arrives 
after the first student who saw the exam has left will be allowed to take the test.

Exams will have assigned seating. Bring your student ID with you. 
We will take photographs of the class with students in their assigned seats.

Failing to follow instructor directions during an exam will earn an automatic zero on the exam.

## Grading

*NOTE* This section has been updated because of the COVID-19 Quarantine.

The programming projects will count for 60% of your class score. The 
written homework will count for 25%. The one remaining midterm will count for 15%
of your score. We expect to apply the following cutoffs in translating 
scores to letter grades: A/B cutoff at 85%; B/C cutoff at 76%; C/D cutoff 
at 67%; and D/F cutoff at 58%. We may adjust these cutoffs (downward) if 
we determine that some assignments were more difficult than intended. 
Plus and minus cutoffs will be determined based on score distribution. 
Participation—in lecture, at office hours, and on Slack—may affect your 
final grade at the margin.

We ended up having 2 papers in the first half of the semester and 
one paper in place of the final at the end. The first two papers are graded
at 7.5% each and the final paper worth 10% (for the total of the 25%
written homework score).

You may request a regrade of a programming project, homework, or 
midterm no later than two weeks after that project, homework, or 
midterm is handed back. You should do so in writing, by e-mail to the 
course staff, explaining exactly what errors in grading you identified.

## Late Submissions

*NOTE* This section has been updated because of COVID19 Quarantine.

_For all work assigned before March 30:_
All students have 10 late submission days that can be used on any lab
or on any writing assignment. There is no penalty on assignments 
submitted late that use these days. Otherwise, an assignment submitted
late will receive no credit.

Late days are calculated based on school days. Weekends and holidays
do not count against your total.

_For all work assigned after March 30:_

Any work submitted after a due date will be worth 80%. The professor
may adjust due dates should the class require more time for learning
the concepts.

May 19th, the last day of University scheduled final exames, is the last day that any work can be
submitted for grading.

There will also be a [final paper](Spring20Cs361SFinalPaper) due on May 19th.

# Calendar
[Public Google Calendar](https://calendar.google.com/calendar/embed?src=crimsonvista.com_uea6dac74pbfsvnce5t5bbm9mc%40group.calendar.google.com&ctz=America%2FChicago)

Sequential Data:

1. 2020-01-22: Intro by TA
1. 2020-01-27: [Reading 1: Reflections on Trusting Trust](Description:https://www.cs.cmu.edu/~rdriley/487/papers/Thompson_1984_ReflectionsonTrustingTrust.pdf)
1. 2020-01-29: [Reading 2: Multics Security Evaluation](Description:https://www.acsac.org/2002/papers/classic-multics-orig.pdf)
1. 2020-02-03: [Reading 3a: Smashing the Stack for Fun an Profit](https://avicoder.me/2016/02/01/smashsatck-revived/) and [Reading 3b: Exploiting Format String Vulnerabilities](https://cs155.stanford.edu/papers/formatstring-1.2.pdf)
1. 2020-02-05: [Reading 4: Exploit Mitigation Techniques](https://www.openbsd.org/papers/ru13-deraadt/mgp00001.html)
1. 2020-02-10: [Reading 5: Fuzzing: Art Science and Engineering](https://arxiv.org/pdf/1812.00140.pdf)
1. 2020-02-12: [Reading 6: Description:How to Build Static Checking Systems Using Orders of Magnitude Less Code](https://web.stanford.edu/~mlfbrown/paper.pdf)
1. 2020-02-17: [Description:Return-Oriented Programming: Systems, Languages, and Applications](https://www.cs.utexas.edu/~hovav/dist/rop.pdf )
1. 2020-02-19: [Description:Weird Machines, Exploitability, and Provable Unexploitability](http://www.dullien.net/thomas/weird-machines-exploitability.pdf  )
1. Reading 9
1. 2020-03-02: [Reading 10a: seL4: Formal Verification of an OS Kernel](http://www.cse.unsw.edu.au/~kleing/papers/sosp09.pdf) and [Reading 10b: An Overview of the Verification of the seL4 Mirokernel](https://www21.in.tum.de/teaching/proof21/SS18/files/14-final.pdf)

# Labs and Writing Assignments
| Lab | Date Assigned | Date Due |
| --- | --- | --- |
| [Lab 1, "1984"](Spring20Cs361sLab1) | 1/22/2020 | 2/5/2020 |
| [Lab 1wr - "Evil Inc."](Spring20Cs361sLab1wr) | 2/5/2020 | 3/11/2020 |
| [Lab 2, Code Vulnerabilities #1](Spring20Cs361sLab2) | 2/5/2020 | 2/19/2020 |
| [Lab 2wr - "CVE Report"](Spring20Cs361sLab2wr) | 2/19/2020 | 3/11/2020 |
| [Lab 3, Code Vulnerabilities #2](Spring20Cs361sLab3) | 2/19/2020 | 3/4/2020 |
| In-class Essay for Midterm 1 | 3/11/2020 | 3/11/2020 |
| [Lab 4, TLS MITM](Spring20Cs361sLab4) | 3/30/2020 | 4/27/2020 |
| [Lab 5, Mobile Code](Spring20Cs361sLab5) | 4/27/2020 | 5/8/2020 |
| [final paper](Spring20Cs361SFinalPaper) | 5/4/2020 | 5/19/2020 |

# Resources

1. [The Virtual Network Classroom](VirtualNetworkClassroom)