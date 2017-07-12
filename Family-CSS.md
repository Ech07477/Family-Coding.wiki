h1 {
	
	color: gold;
	animation-name: colorchange;
	animation-duration: 1.5s;
	-webkit-animation-name: colorchange;
	-webkit-animation-duration: 1.5s;
	animation-iteration-count: infinite;
	animation-direction:alternate;
	font-size:35;
	color:white;
	text-align:center;
	font-style: italic;
}
@keyframes colorchange {
	0% {background-color: gold; }
	5% {background-color: yellow;}
	10% {background-color: lightgreen;}
	15% {background-color: green;}
	20% {background-color: darkgreen;}
	25% {background-color: brown; }
	50% {background-color: darkred; }
	75% {background-color:Black; }
	100% {background-color: blue; }
}
@-webkit-keyframes colorchange {
	
	0% {background-color: gold; }
	5% {background-color: yellow;}
	10% {background-color: lightgreen;}
	15% {background-color: green;}
	20% {background-color: darkgreen;}
	 25% {background-color: brown; }
	50% {background-color: darkred; }
	75% {background-color:Black; }
	100% {background-color: blue; }
}
