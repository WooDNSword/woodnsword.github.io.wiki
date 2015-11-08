<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**

- [Naming/placement conventions](#namingplacement-conventions)
	- [File names](#file-names)
	- [Package names](#package-names)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

For the WooDNSword Registrar and Registrant, which are both written in
[Go](https://golang.org), a common convention for testing should be followed.

# Naming/placement conventions

## File names

- There should be exactly (no more, no less than) one test file for each `.go`
  file.
- Each test file should exist in the same directory as the file whose contents
  it is testing.

## Package names

- Each test file should be in the same package as the file whose contents it is
  testing.
