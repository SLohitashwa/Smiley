# Ex07 Smiley Drawing using HTML5 Canvas
## Date:04/12/2026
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
smily.html

<html>
<head>
  <style>
    canvas 
    {
      border: 2px solid brown;
    }
  </style>
</head>
<body
  <canvas id="graph" width="800" height="500"></canvas>

  <script>
    var c = document.getElementById('graph');
    var ctx = c.getContext('2d');
    ctx.beginPath();
    ctx.arc(450, 250, 150, 0, 2 * Math.PI);
    ctx.fillStyle = 'yellow';
    ctx.strokeStyle = 'blue';
    ctx.lineWidth = 5;
    ctx.fill();
    ctx.stroke();
    ctx.beginPath();
    ctx.arc(400, 200, 18, 0, 2 * Math.PI);
    ctx.fillStyle = 'black';
    ctx.fill();
    ctx.beginPath();
    ctx.arc(500, 200, 18, 0, 2 * Math.PI);
    ctx.fillStyle = 'black';
    ctx.fill();
    ctx.beginPath();
    ctx.beginPath();
    ctx.arc(450, 260, 90,0,  Math.PI);
    ctx.fillStyle = 'red';
    ctx.strokeStyle = 'black';
    ctx.lineWidth = 6;
    ctx.stroke();
    ctx.fill();
    ctx.font='36px Arial';
    ctx.fillStyle='black';
    ctx.fillText('Lohitashwa S - 26015531',250,450);
  </script>
</body>
</html>

```


## OUTPUT

![alt text](image.png)

## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
