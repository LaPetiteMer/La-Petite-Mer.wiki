code JS :  


window.addEventListener("load", function(e){
	
	var descentList = document.getElementById("descentList");
	var personList = document.getElementById("personList");
	var input = document.getElementById("input");

	var adultsPrices = function(){
		var x = descentList.value;
		var y = personList.value;
		if(x === "d1" && y == "p1"){
			input.innerHTML = "<p>16&#128;</p>";
		}else if(x === "d2" && y == "p1"){
			input.innerHTML = "<p>20&#128;</p>";
		}else if(x === "d3" && y == "p1"){
			input.innerHTML = "<p>24&#128;</p>";
		}else if(x === "d4" && y == "p1"){
			input.innerHTML = "<p>35&#128;</p>";
		}else if(x === "d5" && y == "p1"){
			input.innerHTML = "<p>34&#128;</p>";
		}
	}

	var childsPrices = function(){
		var x = descentList.value;
		var y = personList.value;
		if(x === "d1" && y == "p2"){
			input.innerHTML = "<p>8&#128;</p>";
		}else if(x === "d2" && y == "p2"){
			input.innerHTML = "<p>10&#128;</p>";
		}else if(x === "d3" && y == "p2"){
			input.innerHTML = "<p>12&#128;</p>";
		}else if(x === "d4" && y == "p2"){
			input.innerHTML = "<p>17.5&#128;</p>";
		}else if(x === "d5" && y == "p2"){
			input.innerHTML = "<p>17&#128;</p>";
		}else if(x === "d1" && y == "p3"){
			input.innerHTML = "<p>14&#128;</p>";
		}else if(x === "d2" && y == "p3"){
			input.innerHTML = "<p>18&#128;</p>";
		}else if(x === "d3" && y == "p3"){
			input.innerHTML = "<p>20&#128;</p>";
		}else if(x === "d4" && y == "p3"){
			input.innerHTML = "<p>30&#128;</p>";
		}else if(x === "d5" && y == "p3"){
			input.innerHTML = "<p>29&#128;</p>";
		}
	}

	var descentChange = function(){
		adultsPrices();
		childsPrices();
	} 

	var personChange = function(){
		adultsPrices();
		childsPrices();
	} 

descentList.onchange = function(){descentChange()};
personList.onchange = function(){personChange()};





// document.addEventListener("click", function(e){

// 	if(select.selectedIndex == 0 && select2.selectedIndex == 0){
// 		console.log("test1");
// 	}else if(select.selectedIndex == 1 && select2.selectedIndex == 1){
// 		console.log("test2");
// 	}else if(select.selectedIndex == 2 && select2.selectedIndex == 2){
// 		console.log("test3");
// 	}

// }, false);
	




}, false);