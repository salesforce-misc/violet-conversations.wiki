
The Violet Framework supports building conversations composed of the elements, defining custom elements if needed, and run-time conversational needs such as supporting permanent storage of user data, analytics data, and allowing conversations to run on one of many platforms (like Alexa and Google's Dialogflow).

These are of a few types of Elements:

* Output Elements: For example, `say` and `ask`, but also eventually to support displays and device-specific directives.
* Input Elements: To define how a user could trigger an intent or potentially a software event based on some sensor data.
* Components: That listen to the user and based on configured logic respond to the user as needed.

## Decisions
```javascript
violet.addDecision({
    ask: "..."
    options: []
  })
```


```xml
/*<ask>...</ask>*/
<decision /*framed="true"*/>
	/*<ask>...</ask>*/
	<choice>
		...
	</choice>
	<choice>
		...
	</choice>
	...
</decision>
```