# UT-Austin CS 316s Computer Security

|||
|---|---|
| Instructor: | Seth James Nielson (sethjn@cs.utexas.edu) |
| TA: | Wangyang Li (wangyangli@utexas.edu) |
| Class Times: | Mondays/Wednesdays at 3pm |
| Location: | |
| Slack: | utaustin-cs316s-sp20 |
| Professor Office Hours | By Appointment |
| TA Office Hours | TBD |


***

# Contents
1. Overview
1. Expectations
1. Policies
1. Calendar
1. Labs
1. Resources

# Overview

# Expectations

## Pre-requisites

The formal prerequisite for CS 361S is CS 439 (or 352 or 372) or 
CS 439H (or 352H or 372H). This prerequisite will be strictly enforced.
If you wish to be added, we have been instructed to refer you to the
counseling office.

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

In this course, we are going to focus on the concept of _trust_. There
are a lot of different definitions of trust, but we are going to think
broadly about how humans _trust_ systems, software, and other people.
We are going to learn that attackers largely succeed by finding a way
to make the things we trust _untrustworthy_.

We will discuss how most computer security ends up addressing 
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

Because the computer security area is so broad, there is no way to cover all
possible topics during a single semester course. A brief overview of the
major topics we will cover this semester follow:

### System Security and Memory Safety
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

## Network Security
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

## Mobile Code Security

We expect students to be familiar with the concept of sandboxing
for permitting the execution of "mobile code" (such as Java
and JavaScript) and some sandboxing approaches have been 
more successful than others. Students will implement a software
sandbox for Python and try to find vulnerabilities in each 
other's implementations

# Policies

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

Office hours are the best way to get extended help with the course material. Please come to office hours!

# Calendar
[Public Google Calendar](https://calendar.google.com/calendar/embed?src=crimsonvista.com_uea6dac74pbfsvnce5t5bbm9mc%40group.calendar.google.com&ctz=America%2FChicago)

# Labs
| Lab | Date Assigned | Date Due |
| --- | --- | --- |
| [Lab 1, "1984"](Spring20Cs316sLab1) | 1/22/2020 | 2/5/2020 |
| Lab 2, Code Vulnerabilities #1 | 2/5/2020 | |
| Lab 3, Code Vulnerabilities #2 | 2/19/2020 | |
| Lab 4, Web Vulnerabilities | | |
| Lab 5, TLS MITM | | |
| Lab 6, Mobile Code Sandboxes | | |

# Resources