### How HTML5 Drag and Drop works in VisualGit? 

1. Make an Element Draggable.   
`fileElement.draggable="true";`

2. What to Drag on drag start?   
`event.dataTransfer.setData("text", event.target.id);`

3. Prevent the default handling of the element.    
`event.preventDefault();`

4. If the drag ends in the target location then move the files to the new location(or activate checkbox click)  

5. Currently, event listeners have been added for `dragstart`, `drag` and `dragend`   
_The above code is in git.ts_


### Impediments
* On drag over/end Graph Loading function was getting activated
     * **Solution:** Commented out the `prepareDontMissDND :  function()` in file _'add.repository.component.ts'_

### Future work related to this issue
* Add styles for UI to _stycle.css_ and replace/delete that code from _git.ts_
* Change the mouse cursor while grabbing and dragging the staged/unstaged files
* Add 🚫 sign to mouse cursor while dragging outside of the file panel
* Create functions on events including `dragenter`, `dragleave`, `dragover` & `drop` to create a more appealing UI
* Highlight the target drop location when the file is being dragged

### Useful Articles  
* [HTML Drag and Drop API](https://developer.mozilla.org/en-US/docs/Web/API/HTML_Drag_and_Drop_API)
* [Getting the boundary of the Div container]( https://www.youtube.com/watch?v=MKpZadkuT-0)
* [Mouse Cursor CSS](https://www.w3schools.com/cssref/tryit.asp?filename=trycss_cursor)
* [Drag and Drop Tutorial](https://www.w3schools.com/html/html5_draganddrop.asp)
