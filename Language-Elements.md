
The Violet Framework supports building conversations composed of the elements, defining custom elements if needed, and run-time conversational needs such as supporting permanent storage of user data, analytics data, and allowing conversations to run on one of many platforms (like Alexa and Google's Dialogflow).

## Input/Output Elements
These are of a few types of Elements:

* Output Elements: To communicate to the user, these primarily include `say` and `ask` and can potentially support displays and device-specific directives. Additional elements include `prompt` which behaves like `ask` but collects up to 3 other `prompts` to be presented to the user at a single time.
* Input Elements: To define how a user could trigger an intent or potentially a software event based on some sensor data, these include `expecting`

## Core Elements

### Decisions
Most voice applications boil down to the system asking something, the user making a `decision`, saying something, and the logic following one of many `choices` or branches.

```javascript
violet.addDecision({
    ask: "..."
    choices: []
  })
```


```xml
<decision /*id="main"*/ /*framed="true"*/>
	<ask>...</ask>
	<choice>
		...
	</choice>
	<choice>
		...
	</choice>
	...
</decision>
```

### Dialogs
Voice applications often need to collect multiple inputs from a user. In web apps, these are often done via Forms. 
```javascript
violet.addDialog({
    ...
  })
```


```xml
<dialog>
</dialog>
```

## Components
That listen to the user and based on configured logic respond to the user as needed.
