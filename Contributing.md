<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**

- [Overview](#overview)
  - [Wiki contribution guidelines](#wiki-contribution-guidelines)
    - [Commit / update messages](#commit--update-messages)
    - [Formatting](#formatting)
    - [Generating a Table of Contents](#generating-a-table-of-contents)
  - [Code contribution guidelines](#code-contribution-guidelines)
- [What needs to be done?](#what-needs-to-be-done)
  - [Wikis](#wikis)
  - [Software](#software)
    - [Testing](#testing)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Overview

## Wiki contribution guidelines

### Commit / update messages

Be sure to make commit / update messages that are:

- Short
- Meaningful
- Easy to understand

### Formatting

- Use spaces, not tabs.
- There is no column limit for a line, so do not hard-wrap them.
  - Soft-wrap if you can't bear to look at long lines.
- Indents:
  - Lists: 2 spaces.
  - Block quotes: 4 spaces.
- If you're not sure how to format something, try to follow the overarching style of the rest of the wiki.

### Generating a Table of Contents

When adding, modifying, or removing headers within a wiki page, ensure that you either update the table of contents manually or (preferably) using the `coryfklein/doctoc` command-line tool to reflect the changes in document structure.

To install the aforementioned tool, you must have `npm` installed and run the following command:

    ```
    npm install -g coryfklein/doctoc
    ```

## Code contribution guidelines

Each repository's wiki *should* contain a `Contributing` page, with contribution guidelines listed therein. If a repository does not contain such a file, we would greatly appreciate if you submitted a GitHub Issue on that repository to let us know!

# What needs to be done?

## Wikis

- Document newly determined testing conventions

## Software

### Testing

- Determine a set of testing conventions (testing file naming schemes, etc)
- Write tests for currently existing code
