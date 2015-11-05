<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Overview](#overview)
  - [Role](#role)
- [Implementation](#implementation)
  - [Tools](#tools)
    - [Language](#language)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Overview

[WooDNSword Registrar](https://github.com/WooDNSword/woodnsword-registrar) is a program that uses the WDNS protocol, administrating and facilitating a network of WDNS registrants and resolvers. A WDNS registrar is effectively the "center" of a WDNS network.

## Role

WDNS Registrar provides the ability to:

- Register domain names (with registrants)
- Unregister domain names (with registrants)
- Update domain registrations
- Control domain registration (with registrants)
- Control domain access (with resolvers)
- Handle domain reservation requests (with registrants)
- Handle domain reservation renewals (with registrants)
- Handle domain reservation cancellations (with registrants)
- Fulfill resolve requests (with resolvers)

# Implementation

## Tools

### Language

We use [Go](https://golang.org) for the WooDNSword Registrar, in order to make development easier when scaled up to many collaborators, and to efficiently handle business logic and network scaling.
