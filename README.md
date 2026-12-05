# Ex.06 Design of a Standard Calculator
## Date:05/12/2026

## AIM:
To design a web application for a standard calculator with minimum five operations using JavaScript.

## DESIGN STEPS:

### Step 1:
Clone the github repository and create Django admin interface.

### Step 2:
Change settings.py file to allow request from all hosts.

### Step 3:
Use CSS for creating attractive colors.

### Step 4:
Write JavaScript program for implementing five different operations.

### Step 5:
Validate the HTML and CSS code.

### Step 6:
Publish the website in Localhost.

## PROGRAM :

'''
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>

    <style>
        body {
        background-color: #75a3c2;
        font-family: Arial;
        display: flex;
        justify-content: center;
        align-items: center;
        height: 100vh;
    }

    .calc {
        width: 300px;
        padding: 20px;
        background-color: rgb(155, 232, 208);
        border-radius: 15px;
        text-align: center;
        display: flex;
        flex-direction: column;
        align-items: center;
    }

    h1 {
        font-size: 25px;
        color: black;
        margin-bottom: 20px;
    }

    #cal {
        width: 270px;
        height: 45px;
        font-size: 25px;
        margin-bottom: 15px;
        text-align: right;
    }

    .row {
        display: flex;
        justify-content: space-between;
        gap: 8px;
        margin-bottom: 8px;
    }

    input[type="button"] {
        width: 60px;
        height: 50px;
        font-size: 20px;
        background-color: #c6a2e6;
        color: white;
        border: none;
        border-radius: 8px;
        cursor: pointer;
    }

    input[value="C"] {
        background-color: rgb(179, 63, 63);
        color: white;
    }

    input[value="="] {
        background-color: rgb(71, 158, 71);
        color: white;
    }

        .calc {
        box-shadow: 0px 8px 20px rgba(0,0,0,0.2);
    }

    input[type="button"] {
        transition: 0.3s;
    }


    input[type="button"]:hover {
        background-color: #555;
        transform: scale(1.05);
    }

    #cal {
        border: 2px solid #cccccc;
        border-radius: 5px;
        outline: none;
    }

    </style>
</head>
<body>

    
    <div class="calc">
        <center><h2>NARMATHA S  (26018962)</h2></center>
        <h1>SIMPLE CALCULATOR</h1>
        <input type="text" id="cal">
        <div class="row">
        <input type="button" value="1" onclick="cal.value+='1'">
        <input type="button" value="2" onclick="cal.value+='2'">
        <input type="button" value="3" onclick="cal.value+='3'">
        <input type="button" value="+" onclick="cal.value+='+'">
        </div>

        <div class="row">
        <input type="button" value="4" onclick="cal.value+='4'">
        <input type="button" value="5" onclick="cal.value+='5'">
        <input type="button" value="6" onclick="cal.value+='6'">
        <input type="button" value="-" onclick="cal.value+='-'">
        </div>

        <div class="row">
        <input type="button" value="7" onclick="cal.value+='7'">
        <input type="button" value="8" onclick="cal.value+='8'">
        <input type="button" value="9" onclick="cal.value+='9'">
        <input type="button" value="*" onclick="cal.value+='*'">
        </div>

        <div class="row">
        <input type="button" value="0" onclick="cal.value+='0'">
        <input type="button" value="=" onclick="cal.value=eval(cal.value)">
        <input type="button" value="C" onclick="cal.value=''">
        <input type="button" value="/" onclick="cal.value+='/'">
        </div>
    </div>
</body>
</html>
'''

## OUTPUT:

![alt text](<Screenshot 2026-12-05 162636.png>)

![alt text](./image.png)

![alt text](./image-1.png)

## RESULT:
The program for designing a standard calculator using HTML, CSS and JavaScript is executed successfully.