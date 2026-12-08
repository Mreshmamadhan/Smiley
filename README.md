# Ex07 Smiley Drawing using HTML5 Canvas
## Date:08/12/2026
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
```
happy.html

<html>
<head>
    <title>SMILE</title>
    <h1 align="center">RESHMA M-(26018352)</h1>
</head>
<center>
<canvas id="Canvas" width="900" height="700">
</canvas>
<script>

var c = document.getElementById("Canvas");
var ctx = c.getContext("2d");

ctx.beginPath();
ctx.arc(400, 300, 220, 0, 2*Math.PI);
ctx.fillStyle = "orange";
ctx.fill();
ctx.lineWidth = 3;
ctx.strokeStyle = "black";
ctx.stroke();

ctx.beginPath();
ctx.arc(320, 240, 40, 0, 2*Math.PI);
ctx.fillStyle = "black";
ctx.fill();
ctx.strokeStyle = "black";
ctx.stroke();

ctx.beginPath();
ctx.arc(480, 240, 40, 0, 2*Math.PI);
ctx.fillStyle = "black";
ctx.fill();
ctx.strokeStyle = "black";
ctx.stroke();

ctx.beginPath();
ctx.moveTo(290, 370);
ctx.arc(400, 370, 110, 0, Math.PI);
ctx.lineTo(290, 370);
ctx.fillStyle = "Red";
ctx.fill();
ctx.strokeStyle = "black";
ctx.stroke();

</script>
</center>
</body>
</html>
```


## OUTPUT
![alt text](<Screenshot (67).png>)
![alt text](<Screenshot (66).png>)


## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
