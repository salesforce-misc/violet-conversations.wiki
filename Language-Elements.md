Voice conversations are supported by combining language elements for input/output with conversational elements and creating custom elements (components) as needed.


## Input & Output Elements

* To communicate to the user voice scripts primarily include `say` and `ask` elements. An extension to `ask` is the `prompt` element which allows for up to 3 items to be presented to the user at a single time.

Furthermore, for output, there is also a potential to also have elements to support displays and other device-specific directives.

* Input Elements: To define how a user could trigger an intent or potentially a software event based on some sensor data, these include `expecting`

## Conversational Elements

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
Components/Widgets are built on top of decisions to provide a higher level abstraction for common Voice Application needs.

## Example
See [[Creating a List Widget]]

## Miscellaneous Elements

```xml
<scriptlet>
</scriptlet>
```
