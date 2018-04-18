Violet Conversations are created by connecting a set of elements. 


## Concepts
### Conversational Flow
Control is by default handled at multiple levels:
- requests for the top-level (global for app)
- requests that match any active elements
- requests that match the active leaf element that is being examined

If a leaf element finished processing and it does not have any children then the conversation moves back up the tree (we are essentially doing a depth first traversal with the user picking branches).

### Frames
Frames allow for the the implementation of a hierarchy in a voice conversation. They allow the user to say, go back.

Menus are most often branches + frames.

A frame is a point in the flow that the conversation will return to when the flow below the frame finishes and has nothing more to talk about. A frame could also be used to guard and area of the application from un-intentional exit. (e.g. Are you sure you want to quit, your progress will be lost).


#### Menus with a frame
Insurance Advisor does this. At the top of the app you get this question:

- A: Would you like to take the assessment quiz, or get answers to common insurance questions
- U: Take the quiz.
- A: Ok. Here's your first question....
- U & A do the quiz.
- A: Thank you for taking the quiz. Would you like to take the assessment quiz, or get answers to common insurance questions

The above is a frame, since the user returned to the earlier decision point when they finished the quiz flow.

#### Menu w/o a frame
Insurance Advisor does something like this when hearing answers to insurance questions:

- A: Would you like to take the assessment quiz, or get answers to common insurance questions?
- U: Answer some questions
- A: Do you want to hear about auto insurance, life insurance, or renter's insurance <=== This is a menu w/o a frame
- U: Auto
- A: Auto insurance is ......... blah blah blah .......  Would you like to take the assessment quiz, or get answers to common insurance questions?

Not all menus are worth returning to when lower-level conversations wrap up. These menus don't have frames

#### Frame w/o a menu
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


## Conversational Elements

The Violet Framework supports building conversations composed of the elements, defining custom elements if needed, and run-time conversational needs such as supporting permanent storage of user data, analytics data, and allowing conversations to run on one of many platforms (like Alexa and Google's Dialogflow).

These are of a few types of Elements:

* Output Elements: For example, `say` and `ask`, but also eventually to support displays and device-specific directives.
* Input Elements: To define how a user could trigger an intent or potentially a software event based on some sensor data.
* Components: That listen to the user and based on configured logic respond to the user as needed.
