# TLS Man In The Middle

## This Page is Under Construction and May Change

## Introduction

Class. Given the realities of the COVID-19 outbreak, we are going to integrate a significant portion of our class-time learning with the lab itself.

There are THREE major goals for this lab, and the integrated classroom experiences.

1. You will learn a lot more hands-on networking. This includes a deeper understanding of protocols and protocol stacks as well as TCP/IP programming with sockets and asynchronous communication patterns.
1. You will learn how the TLs protocol works and how to read the RFC's that define this protocol. We will FOCUS on TLS 1.2, and all the labwork will be implemented around TLS 1.3, but we will also discuss the new TLS 1.3 protocol
1. You will learn a little about cryptography including certificates, certificate chains, asymmetric cryptography, symmetric ciphers, MACs, and so forth

In addition to any assigned readings, we will have in-class exercises that will help you complete the lab as well as learn the material in general. These include:

1. Creating network connections between you and others
1. Hand-crafting HTTP request and response headers
1. Using `scapy` to quickly build and parse packets
1. Using Python's `cryptography` module to do some basic crypto
1. MAYBE do some cryptography attacks... we'll see how it goes

## Setup

For this lab, you MUST use a virtual machine. You will need the virtual machine for three reasons.

1. A uniform setup for simplified professor technical support
1. Security protections for TLS visibility (preventing your computer from being hacked...)
1. Security protections for interconnecting with other students

There is no pre-configured virtual machine image. You will need to install VirtualBox, or a virtual machine hypervisor of your choosing, and then follow these instructions (some of which may be VirtualBox specific):

1. [Download Ubuntu](https://ubuntu.com/download/desktop)
1. Install in virtualbox (or a VM of your choice)
1. Install Ubuntu in your VM
1. Launch Ubuntu. The software will probably update
1. sudo apt install gcc make perl
1. install vbox add ons for screen resizing, drag and drop
1. sudo apt install git
1. use git/ssh/drag and drop to get files onto system
1. sudo apt install python3-pip
1. sudo apt install openssh-server, wget
1. pip install cryptography, scapy

This page will be updated with additional instructions. We will be providing a framework for classroom interaction and communications, as well as a shell file for the TLS visibility program.

This lab and the associated in-class learning experiences will be in Python 3.

## Reading Assignments

The following reading assignments are helpful for the lab and what we will discuss in class.

1. [RFC 5246](https://tools.ietf.org/html/rfc5246)