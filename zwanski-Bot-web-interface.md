<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Zwanski Bot Interface</title>
    <style>
        body {
            margin: 0;
            padding: 0;
            display: flex;
            align-items: center;
            justify-content: center;
            height: 100vh;
            background-color: #2c3e50;
            font-family: 'Arial', sans-serif;
        }

        #interface {
            width: 80%;
            max-width: 600px;
            padding: 30px;
            background-color: #ecf0f1;
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
            border-radius: 10px;
            text-align: center;
            animation: fadeIn 1s ease-in-out;
        }

        h1 {
            color: #3498db;
        }

        p {
            color: #7f8c8d;
            margin-bottom: 20px;
        }

        button {
            padding: 10px 20px;
            background-color: #3498db;
            color: #fff;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            font-size: 16px;
            transition: background-color 0.3s ease-in-out;
        }

        button:hover {
            background-color: #2980b9;
        }

        #animatedElement {
            width: 50px;
            height: 50px;
            background-color: #e74c3c;
            margin-top: 20px;
            border-radius: 50%;
        }

        @keyframes fadeIn {
            from {
                opacity: 0;
                transform: translateY(-20px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        @keyframes moveRight {
            to {
                transform: translateX(200px);
            }
        }
    </style>
</head>
<body>
    <div id="interface">
        <h1>Zwanski Bot Interface</h1>
        <p>Explore the exciting world of Zwanski Bot! Click the button below to start an addictive animation.</p>
        <button onclick="startAnimation()">Start Animation</button>
        <div id="animatedElement"></div>

        <script>
            function startAnimation() {
                const animatedElement = document.getElementById('animatedElement');
                animatedElement.style.animation = 'moveRight 2s ease-in-out forwards';

                setTimeout(() => {
                    animatedElement.style.animation = '';
                }, 2000);
            }
        </script>
    </div>
</body>
</html>
