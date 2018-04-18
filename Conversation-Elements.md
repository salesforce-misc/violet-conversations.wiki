
The Violet Framework supports building conversations composed of the elements, defining custom elements if needed, and run-time conversational needs such as supporting permanent storage of user data, analytics data, and allowing conversations to run on one of many platforms (like Alexa and Google's Dialogflow).

These are of a few types of Elements:

* Output Elements: For example, `say` and `ask`, but also eventually to support displays and device-specific directives.
* Input Elements: To define how a user could trigger an intent or potentially a software event based on some sensor data.
* Components: That listen to the user and based on configured logic respond to the user as needed.

## Menus
```javascript
violet.addMenu({
    ask: "..."
    options: []
  })
```


```xml
/*<ask>...</ask>*/
<menu /*framed="true"*/>
	/*<ask>...</ask>*/
	<option>
		...
	</option>
	<option>
		...
	</option>
	...
</menu>
```