# Ex07 Smiley Drawing using HTML5 Canvas
## Date:19.11.2026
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

<!DOCTYPE html>
<html>
<head>
    <title>Smiley Face Drawing</title>

    <style>
        body {
            background-color: lightblue;
            text-align: center;
            font-family: Arial;
        }

        h1 {
            color: darkblue;
        }

        canvas {
            background-color: white;
            border: 3px solid black;
            border-radius: 10px;
        }
    </style>
</head>

<body>

    <h1>Smiley Face Using HTML5 Canvas</h1>

    <canvas id="myCanvas" width="400" height="400">
    </canvas>

    <script>
        var canvas = document.getElementById("myCanvas");
        var ctx = canvas.getContext("2d");

        // Draw face
        ctx.beginPath();
        ctx.arc(200, 200, 120, 0, 2 * Math.PI);
        ctx.fillStyle = "yellow";
        ctx.fill();
        ctx.strokeStyle = "black";
        ctx.lineWidth = 4;
        ctx.stroke();

        // Draw left eye
        ctx.beginPath();
        ctx.arc(160, 160, 12, 0, 2 * Math.PI);
        ctx.fillStyle = "black";
        ctx.fill();

        // Draw right eye
        ctx.beginPath();
        ctx.arc(240, 160, 12, 0, 2 * Math.PI);
        ctx.fill();

        // Draw nose
        ctx.beginPath();
        ctx.arc(200, 200, 10, 0, 2 * Math.PI);
        ctx.fillStyle = "orange";
        ctx.fill();

        // Draw smiling mouth
        ctx.beginPath();
        ctx.arc(200, 200, 70, 0, Math.PI);
        ctx.strokeStyle = "black";
        ctx.lineWidth = 5;
        ctx.stroke();

    </script>

</body>
</html>



## OUTPUT

<img width="1912" height="971" alt="image" src="https://github.com/user-attachments/assets/bb3e9206-123f-4d7d-8379-e01ea291acdf" />




## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
