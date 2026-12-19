# Ex07 Smiley Drawing using HTML5 Canvas
## Date:19/12/2026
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
smiley.html
<html>
<head>
    <title>CANVAS</title>
</head>
<body>
    <h2>VARSHIKA T(26019047)</h2>

    <canvas id="canvas1" width="800" height="660"
    style="border:7px solid rgb(0, 255, 247);"></canvas>

    <script>
        var c = document.getElementById("canvas1");
        var ctx = c.getContext("2d");

        // Face
        ctx.beginPath();
        ctx.arc(400, 330, 280, 0, 2*Math.PI);
        ctx.fillStyle = "green";
        ctx.fill();
        ctx.stroke();

        
        ctx.beginPath();
        ctx.arc(280, 280, 50, Math.PI, 2*Math.PI);
        ctx.lineWidth = 15;
        ctx.stroke();

        
        ctx.beginPath();
        ctx.arc(520, 280, 50, Math.PI, 2*Math.PI);
        ctx.stroke();

        
        ctx.beginPath();
        ctx.arc(400, 380, 100, 0, Math.PI);
        ctx.fillStyle = "pink";
        ctx.fill();

        
        ctx.beginPath();
        ctx.arc(600, 130, 30, 0, 2*Math.PI);
        ctx.fillStyle = "blue";
        ctx.fill();

    </script>

</body>
</html>

```


## OUTPUT
![alt text](<Screenshot (94).png>)


## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
