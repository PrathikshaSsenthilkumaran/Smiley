# Ex07 Smiley Drawing using HTML5 Canvas
## Date:08/12//2026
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
<head>
    
    <title> Smiling Emoji</title>
    <style>
        body {
            background-color:saddlebrown;
            text-align: center;
            font-family: Arial, sans-serif;
        }
        canvas {
            border: 5px solid navy;
            border-radius: 12px;
            background-color:cyan;
            margin-top: 20px;
        }
    </style>
</head>
<body>
    <canvas id="emojiCanvas" width="600" height="600"></canvas>

    <script>
        var c = document.getElementById('emojiCanvas');
        var ctx = c.getContext('2d');

        
        ctx.font = 'bold 26px Verdana';
        ctx.fillStyle = 'black';
        ctx.textAlign = 'center';
        ctx.fillText('Prathiksha (26002593)', 300, 50);

        
        var gradient = ctx.createRadialGradient(300, 310, 20, 300, 310, 170);
        gradient.addColorStop(0, 'yellow');
        gradient.addColorStop(1, 'orange');
        ctx.beginPath();
        ctx.arc(300, 310, 170, 0, 2 * Math.PI);
        ctx.fillStyle = gradient;
        ctx.fill();
        ctx.lineWidth = 5;
        ctx.strokeStyle = 'darkorange';
        ctx.stroke();

        
        ctx.fillStyle = 'black';
        ctx.beginPath();
        ctx.ellipse(245, 270, 14, 22, 0, 0, 2 * Math.PI);
        ctx.fill();
        ctx.beginPath();
        ctx.ellipse(355, 270, 14, 22, 0, 0, 2 * Math.PI);
        ctx.fill();

        
        ctx.lineWidth = 8;
        ctx.strokeStyle = 'black';
        ctx.lineCap = 'round';
        ctx.beginPath();
        ctx.arc(300, 290, 90, 0.25 * Math.PI, 0.75 * Math.PI);
        ctx.stroke();
    </script>
</body>
</html>
```



## OUTPUT
![alt text](<Screenshot (81).png>)


## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
