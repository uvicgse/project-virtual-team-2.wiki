# How HTML5 Drag and Drop works in VisualGit? 
1. Make an Element Draggable. `fileElement.draggable="true";`
2. What to Drag on drag start? `event.dataTransfer.setData("text", event.target.id);`
3. Prevent the default handling of the element. `e.preventDefault();`
4. If the drag ends in the target location then move the files(or activate checkbox click) 
