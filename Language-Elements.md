Voice conversations are supported by combining language elements for input/output along with conversational elements. Custom elements (widgets) can also be created and used as needed.

Each element can be given an `id` for accessing later to either extend the conversational model or to allow the flow to jump to the point.


## Input & Output Elements

Voice scripts can communicate to users primarily through the `say` element and can define what phrases could trigger an intent through the `expecting` element. When there are multiple `say` elements, they are concatenated.

A trivial voice script would be:
```xml
<app><choice id="launch">
  <expecting>Hello</expecting>
  <say>Hey</say>
  <say>Good to meet you</say>
</choice></app>
```

The above script on being triggered would say: 'Hey. Good to meet you'.

For input, scripts can add to the `expecting` element parameters that would be expected. To do this, they should ideally define the parameter types first. For example, the below lets the user give their name and greets them accordingly: 
```javascript
violet.addInputTypes({
  'name': 'firstName',
});

violet.addScript(`<app>
  <expecting>My name is [[name]]</expecting>
  <say>Hey [[name]]</say>
  <say>Good to meet you</say>
</app>`);
```

Supported parameter types include: `firstName`, `lastName`, `number`, `date`, `time`, `phoneNumber`, and `phrase`


For output, beyond the `say` element, scripts can:
- Use the `sayOne` element to describe multiple optional output phrases for the framework to pick one randomly and provide for a variety of responses. 
- Use the `ask` element to ask a question to the user, which the framework will present to the user at the end of all the `say` elements.
- Use the `prompt` element to ask one of up to 3 questions to the user, which will be presented together to the user at the end.

Furthermore, for output, there is also a potential to also have elements to support displays and other device-specific directives.


## Conversational Elements

Conversational elements enable controlling the flow of the conversation. Each element can be set as being `framed` or not (default is false).

### Decisions
Most voice applications boil down to the system asking a question, the user making a `decision`, responding back, and the conversation flow going into one of many `choices` or branches.

These can be written as - in JavaScript:
```javascript
violet.addDecision({
  ask: "..."
  choices: [
    {
      expecting: "",
      resolve: (response)=>{
        response.say("...");
      }
    },
    //...
  ]
});
```

And using the Conversation Language:
```xml
<decision>
  <ask>...</ask>
  <choice>
    <expecting>...</expecting>
    <say>...</say>
  </choice>
  <choice>
    ...
  </choice>
  ...
</decision>
```

### Dialogs
While most of a conversation can be defined by its branching nature, there are times when there are multiple inputs needed from a user for a particular task. In web apps, these are often done via forms.

We use `dialog` to enable obtaining data for such a situation. The biggest difference between a dialog and a form is that dialogs are constantly checking (via `resolveCheck`) if they have all the input parameters to `resolve`. Dialogs also define an `expecting` phrase, required parameters (via `redqParam`) which are the default for `resolveCheck` and optional parameters that can assist.

An example of a dialog in JavaScript:

```javascript
violet.addDialog({
  expecting: "What time does the [[airline]] flight arrive {from [[city]]|}"
  resolveCheck: violet.reqdParams
  items: [{
    param: "airline",
    required: true,
    prompt: "What airlines are you looking for the arrival time?",
    expecting: "[[airline]]"
  },
  {
    param: "city",
    required: true,
    prompt: "What city do you want the flight to be arriving from?",
    expecting: "[[city]]"
  },
  {
    param: "flightDay",
    required: true,
    prompt: "Are you looking for flights today, tomorrow, or the day after?",
    expecting: "[[flightDay]]"
  }],
  resolve: (response)=>{
    if (!response.dialog.hasReqdParams()) return;
    flightArrivalTimeSvc.query(response.params, (arrivalTime)=>{
      response.say(`Flight [[airline]] from [[city]] is expected to arrive [[flightDay]] at ${arrivalTime}`);
    });
  }
});
```

And using the Conversation Language:
```xml
<dialog resolveCheck="reqdParams" /*resolveCheck="flightParameters"*/>
  <expecting>What time does the [[airline]] flight arrive {from [[city]]|}</expecting>
  <item param="airline" required>
    <prompt>What airlines are you looking for the arrival time?</prompt>
    <expecting>[[airline]]</expecting>
  </item>
  <item param="city" required>
    <prompt>What city do you want the flight to be arriving from?</prompt>
    <expecting>[[city]]</expecting>
  </item>
  <item param="flightDay" required>
    <prompt>Are you looking for flights today, tomorrow, or the day after?</prompt>
    <expecting>[[flightDay]]</expecting>
  </item>
  <isTrue value="[[response.dialog.hasReqdParams()]]">
    <resolve value="flightArrivalTimeSvc.query(response, 'arrivalTime')">
      <say>Flight [[airline]] from [[city]] is expected to arrive [[flightDay]] at [[arrivalTime]]</say>
    </resolve>    
  </isTrue>
</dialog>
```

Dialogs can be used anywhere a `choice` is expected.

## Glue Elements

Voice scripts start with a top level `app` element that is used to add responses when `launch`ed, phrases to `close` a session with, as well as to add top-level branches.

```xml
<app>
  <choice id="launch">
    <sayOne>
      <say>Greeting<<say>
      <say>How can I help?<<say>
    </sayOne>
  </choice>
  <choice id="close">
    <expecting>Thanks</expecting>
  </choice>
  ...
</app>
```

Voice scripts can also use `scriptlet` elements that do not do anything other than grouping other elements. These are often helpful to just group bunch of logic of simplify complexity.


## Widgets
Widgets provide a higher level abstraction for common Voice Application needs. They are essentially built on top of other elements and are backed both by a voice script as well as code.

See an example for [[Creating a List Widget]]

