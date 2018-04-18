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

## Frames
Implements the hierarchy in a voice conversation. Allows the user to say, go back.

**Menus are mostly branches + frames.**

A frame is a point in the flow that the conversation will return to when the flow below the frame finishes and has nothing more to talk about. A frame could also be used to guard and area of the application from un-intentional exit. (e.g. Are you sure you want to quit, your progress will be lost).

Possible better names for frames: Checkpoint, Return point, Revert point


### Menus with a frame
Insurance Advisor does this. At the top of the app you get this question:

- A: Would you like to take the assessment quiz, or get answers to common insurance questions
- U: Take the quiz.
- A: Ok. Here's your first question....
- U & A do the quiz.
- A: Thank you for taking the quiz. Would you like to take the assessment quiz, or get answers to common insurance questions

The above is a frame, since the user returned to the earlier decision point when they finished the quiz flow.

### Menu w/o a frame
Insurance Advisor does something like this when hearing answers to insurance questions:

- A: Would you like to take the assessment quiz, or get answers to common insurance questions?
- U: Answer some questions
- A: Do you want to hear about auto insurance, life insurance, or renter's insurance <=== This is a menu w/o a frame
- U: Auto
- A: Auto insurance is ......... blah blah blah .......  Would you like to take the assessment quiz, or get answers to common insurance questions?

Not all menus are worth returning to when lower-level conversations wrap up. These menus don't have frames

### Frame w/o a menu
You could probably think of one for any interaction that asks a question. That could be yes/no, pick from a list, a menu,  etc.

Yes/No:

- A: Do you want to play the game?
- U: Yes
- U & A play the game
- A: Do you want to play again?

Pick from a large list:

- A: Which football team do you want to hear statistics about?
- U: Baltimore Ravens
- A: The Baltimore Ravens scored ..... Which Football team do you want to hear statistics about?

## Forms -> Dialog
Filling a form includes supporting:

- 1 or more fields given at a time
- Prompting user when 2 fields are provided but are not compatible with each other
- Prompting user when 2 fields have been provided but not the 3rd

A: No! Filling a field might just be specialized branching.


## Ceding Control
Control is by default handled at multiple levels:
- requests for the top-level (global for app)
- requests that match any active elements
- requests that match the active leaf element that is being examined

If a leaf element finished processing and it does not have any children then the conversation moves back up the tree (we are essentially doing a depth first traversal with the user picking branches).

