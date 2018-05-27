## Goals
- We don't want to just support the lowest common denominator. For example, if Amazon's Devices and API has Display's and Google does not have displays, we want to support Displays. Which means Platform API support will likely need to be provided through plugins.
- We want to use *good software engineering principles*. We see this as making it easy for experienced developers who are new to Voice; building a highly modular framework; leveraging software engineering practices recognizable from other domains; 
using off-the-shelf tools if possible; releasing in an agile way; and providing users with an upgrade path.
- Voice recognition systems can have problems if they cannot take advantage of application state and therefore can recognize incorrectly. An ideal solution would need intent recognition probabilities either being exposed OR need to be able to provide application context to the voice recognition system. We are designing to enable the latter to happen.
- We need to support run-time conversational needs such as permanent storage of user data, analytics data, and allowing conversations to run on one of many platforms (like Alexa and Google's Dialogflow).



## Design Thoughts
1. It will be good for people to understand what is happening behind the covers. So violet-core should not be very heavy/thick. It will be good for it to just be express plus a little more.
2. A CLI is nice but it also obfuscates and should ideally not be needed
3. Putting the debugging tools inside the core client add perhaps more weight to it than might be appreciated by others.
4. It will be nice to have scripts to get started by themselves but to also have app folder structures for full-fledged projects.
5. Don’t want a user to author anything in a format that is hard to understand


## Components
- Platforms ← Alexa, Google, etc
- Component Handler ← implements the components using the state manager
- State Manager ← includes the state machine management and ideally pushes the state down to the platform
- Conversational Object Model (COM)
- Conversational Script Language (CSL) ← XML Script
- Output Manager ← Managing the difference between +say+, +ask+, and other commands that a user might want to use
- Input Manager ← ?Is this really needed?
- CSL Parser
- Embedded Literal Parser ← For any parsing needed by the literals in JS or in CSL

## Plugin Types
- Components ← Similar to Angular's components, for example, to do faceted navigation.
- Stores ← To easily query a persistent data store (Postgres, DynamoDB etc)
- Analytics

## Design Patterns to Support
### Varied Output
In order to make the system not sound mechanical, multiple equivalent outputs should be supported. For example: Great, Awesome, Got it.

*Easy with JS (return an array instead of a string). Need to figure an answer for *ml or other representations*

### User Level
Voice scripts will likely need to provide more information to a user using a system for the first time as opposed to the nth time. While this can be done via app logic, given how commonly this happens in voice (due to its temporal nature), this likely needs to be supported by the framework.

*Just like expecting’s can be enhanced for Copywriters, we can provide a special type of PluggableOutputManager which will support logic and will hook into the right say’s.*
