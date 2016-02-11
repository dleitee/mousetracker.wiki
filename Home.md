```javascript
var timeout = null;
document.addEventListener("mousemove", function(data){
    if(timeout){
    	return;
    }    
    timeout = window.setTimeout(function(){
      console.log("move", data.offsetX, data.offsetY);
      timeout = null;
    }, 700);
    
});

document.addEventListener("click", function(data){
	console.log("click", data.offsetX, data.offsetY);
});

document.addEventListener("dblclick", function(data){
	console.log("dblclick", data.offsetX, data.offsetY);
});