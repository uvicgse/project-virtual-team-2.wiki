### How HTML5 Drag and Drop works in VisualGit? 

1. Make an Element Draggable.   
`fileElement.draggable="true";`

2. What to Drag on drag start?   
`event.dataTransfer.setData("text", event.target.id);`

3. Prevent the default handling of the element.    
`event.preventDefault();`

4. If the drag ends in the target location then move the files(or activate checkbox click)    

### Impediments
* On drag over/end Graph Loading function was getting activated
* **Solution:** Commented out the `prepareDontMissDND :  function()` in file _'add.repository.component.ts'_

### Future work related to this issue
* Highlight the target drop location when file is being dragged
* Create functions on events including `dragenter`, `dragleave`, `dragover` & `drop` to create a more appealing UI

### Useful Articles  
* [HTML Drag and Drop API](https://developer.mozilla.org/en-US/docs/Web/API/HTML_Drag_and_Drop_API)
* [Getting the boundary of the Div container]( https://www.youtube.com/watch?v=MKpZadkuT-0)
* [Drag and Drop Tutorial](https://www.w3schools.com/html/html5_draganddrop.asp)
