```javascript
var violet = require('violet');


// constructed (done at load-time) and then launched by calling respondWithItems (done at run-time)
class ListWidget {

  constructor(id, humanName, humanNamePl) {
    // ...
  }

  // use this in the parent script to define a branch so that the list items can be interacted with
  interactionBranchName() {
    return `interactWith${id}`;
  }

  // override this to customize how to find the name from the results
  getItemNameObj(listItemObj) {
    return listItemObj.value;
  }

  // call to kick off this widget
  respondWithItems(response, results) {
    response.sayFromScript('respondWithItems', results);

    if (results.length>3)
      response.addBranch(`hearPastThree${id}`);
    response.addBranch(interactionBranchName());
  }


  // called by the Widget to lists the next 7 items till the 17th item.
  respondWithMoreItems(response, results, start=0) {
    response.sayFromScript('respondWithMoreItems', results);

    if (results.length>10 && start===0) // we dont speak past 17 cases
      response.addBranch(`hearPastTen${id}`);
    response.addBranch(interactionBranchName());
  }

  // call from an interaction branch to get the value of the outlet
  getItemFromResults(response, itemNo) {
    if (itemNo) {
      itemNo = parseInt(itemNo)-1;
    }
    if (itemNo === undefined || itemNo === null || itemNo<0 || itemNo>17)
      return response.sayFromScript(errMgrInvalidItemNo);

    var results = response.get(id);
    if (results === undefined || results === null || !Array.isArray(results))
      return response.sayFromScript(errMgrNotFoundItems);
    if (results.length<itemNo)
      return response.sayFromScript(errMgrNotFoundTgtItem);

    return results[itemNo];
  }

  hearMore(start=0) {
    response.say(`Getting more ${humanNamePl}.`);
    var results = response.get(id);
    listWidget.respondWithMoreItems(response, results);
  }

}

var listWidgetCoreScript = `
  <scriptlet id="getItemName" params="ndx, listItemObj, widget.humanName">
    <say>${humanName} ${ndx+1} is ${getItemNameObj(listItemObj)}.</say>
  </scriptlet>
  <scriptlet id="respondWithItems">
    <say>I found ${results.length} ${humanNamePl}.</say>
    <say vFor="${results}" vFilter="firstThree">${getItemName}</say>
  </scriptlet>
  <scriptlet id="respondWithMoreItems">
    <say vFor="${results}" vFilter="items(${start}, 10)">${getItemName}</say>
  </scriptlet>
  <branch name="hearPastThree${id}">
    <prompt>Do you want to hear more ${humanNamePl}?</prompt>
    <respondTo>
      <expecting>Yes</expecting>
      <expecting>Hear more</expecting>
      <call resolve="self.hearMore"/>
    </respondTo>
    <respondTo>
      <expecting>No</expecting>
      <branch name="${interactionBranchName}"/>
    </respondTo>
  </branch>
  <branch name="hearPastTen${id}">
    <prompt>Do you want to hear more ${humanNamePl}?</prompt>
    <respondTo>
      <expecting>Yes</expecting>
      <expecting>Hear more</expecting>
      <call resolve="self.hearMore(10)"/>
    </respondTo>
    <respondTo>
      <expecting>No</expecting>
      <branch name="${interactionBranchName}"/>
    </respondTo>
  </branch>
  <scriptlet id="err" params="ndx, listItemObj, self.humanName">
    <say>${humanName} ${ndx+1} is ${getItemNameObj(listItemObj)}.</say>
  </scriptlet>
  <scriptlet id="errMgrNotFoundItems" params="self.humanNamePl">
    <say>Could not find ${humanNamePl}</say>
  </scriptlet>
  <scriptlet id="errMgrNotFoundTgtItem" params="self.humanName, itemNo">
    <say>Could not find ${humanName} ${itemNo}</say>
  </scriptlet>
  <scriptlet id="errMgrInvalidItemNo" params="self.humanName">
    <say>Invalid ${humanName} Number</say>
  </scriptlet>
`;

violet.addWidget('listWidget', listWidgetCoreScript, ListWidget);
```
