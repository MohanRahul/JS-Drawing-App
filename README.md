# Ex07 Smiley Drawing using HTML5 Canvas
## Date:4.12.2026
## AIM:
To design a web application to draw a smiley face using HTML5 Canvas and JavaScript.
## DESIGN STEPS:
### Step 1:
Create an HTML5 web page with a Canvas element for drawing the smiley face.

### Step 2:
Set the width and height of the Canvas and define its drawing area.

### Step 3:
Use JavaScript to obtain the Canvas context and draw the circular face using the arc() method.

### Step 4:
Use different colors and drawing methods to create the face, eyes, nose and smiling mouth.

### Step 5:
Use CSS to create an attractive webpage and properly align the Canvas.

### Step 6:
Validate the HTML and CSS code and execute the web application in Localhost.

## PROGRAM
### HTML 

<!DOCTYPE html>

<html>
  
<head>
  
    <title>Smiley Face using Canvas</title>
  
    <link rel="stylesheet" href="style.css">
  
</head>
  
<body>


    <h1>Smiley Face Using HTML5 Canvas</h1>

    <canvas id="myCanvas" width="400" height="400">
        Your browser does not support Canvas.
    </canvas>

    <script src="script.js"></script>

</body>

</html>

 ### CSS
 
 body
 
 {
 
    text-align:center;
    
    font-family:Arial, sans-serif;
    
    background-color:#f4f4f4;
    
}

canvas

{

    border:2px solid black; 
    
    background-color:white;
}

### JS

var canvas=document.getElementById("myCanvas");

var ctx=canvas.getContext("2d");


ctx.beginPath();

ctx.arc(200,200,100,0,2*Math.PI);

ctx.fillStyle="yellow";

ctx.fill();

ctx.stroke();


ctx.beginPath();

ctx.arc(165,170,10,0,2*Math.PI);

ctx.fillStyle="black";

ctx.fill();

ctx.beginPath();

ctx.arc(235,170,10,0,2*Math.PI);

ctx.fill();

ctx.beginPath();

ctx.arc(200,210,50,0,Math.PI);

ctx.lineWidth=3;

ctx.stroke();

## OUTPUT
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/54e8a90c-2fad-41d3-8792-492c389dda92" />



## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
