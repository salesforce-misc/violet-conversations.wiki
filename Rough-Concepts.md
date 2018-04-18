## App Design

Voice-Apps consists of:

* Menu
* ‘Forms’ consisting of Widgets which can be one of:
  - Numeric selection
  - Multi-select ← this might be really hard
  - Yes/No
  - Single item from small list
  - Single item from large list ← how is this different from above or below?
  - Faceted search/navigation

## Modularization
A significant amount of user intents do not interact with one another. We likely do want some intents that are global.
Challenge: We will need to define (and implement) what happens when a user is interacting with a module and an intent from another module gets triggered (because the underlying recognition system is not context aware).

Q: Is there anything else to modularization than just chained branching?

## Branching -> Decision
Voice scripts uniquely branch a lot. Branching is essentially a conditional/case statement with additional support for repeating prompts as requested by the user, misrecognition and  else implementations (and needs to support the modularization rules).


## Forms -> Dialog
Filling a form includes supporting:

- 1 or more fields given at a time
- Prompting user when 2 fields are provided but are not compatible with each other
- Prompting user when 2 fields have been provided but not the 3rd

A: No! Filling a field might just be specialized branching.

