Welcome to the day-1 wiki!
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Pong Game with Difficulty Modes</title>
    <style>
        body {
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            background-color: #222;
            margin: 0;
            color: white;
            font-family: Arial, sans-serif;
        }
        #pongCanvas {
            border: 2px solid white;
        }
        #menu {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            font-size: 24px;
            text-align: center;
        }
        button {
            background-color: #00BFFF;
            color: white;
            padding: 10px 20px;
            border: none;
            font-size: 20px;
            cursor: pointer;
            margin: 10px;
        }
        button:hover {
            background-color: #008CBA;
        }
    </style>
</head>
<body>
    <div id="menu">
        <h2>Select Difficulty</h2>
        <button onclick="startGame('easy')">Easy</button>
        <button onclick="startGame('medium')">Medium</button>
        <button onclick="startGame('hard')">Hard</button>
    </div>
    <canvas id="pongCanvas" width="800" height="400"></canvas>

    <script>
        const canvas = document.getElementById('pongCanvas');
        const ctx = canvas.getContext('2d');

        // Create the paddle object
        const paddleWidth = 10, paddleHeight = 60;
        const player1 = {
            x: 0,
            y: canvas.height / 2 - paddleHeight / 2,
            width: paddleWidth,
            height: paddleHeight,
            color: '#00BFFF', // Light blue paddle color
            dy: 0
        };
        const player2 = {
            x: canvas.width - paddleWidth,
            y: canvas.height / 2 - paddleHeight / 2,
            width: paddleWidth,
            height: paddleHeight,
            color: '#FF1493', // Deep pink paddle color
            dy: 0
        };

        // Create the ball object
        const ball = {
            x: canvas.width / 2,
            y: canvas.height / 2,
            radius: 10,
            speed: 0,  // Speed will be set based on difficulty
            dx: 5,
            dy: 5,
            color: '#FFFF00',
            glow: 'rgba(255, 255, 0, 0.7)'
        };

        // Score variables
        let player1Score = 0;
        let player2Score = 0;

        // Start the game with selected difficulty
        function startGame(difficulty) {
            // Set the ball speed based on difficulty
            if (difficulty === 'easy') {
                ball.speed = 3;
            } else if (difficulty === 'medium') {
                ball.speed = 5;
            } else if (difficulty === 'hard') {
                ball.speed = 7;
            }

            // Hide the menu and start the game
            document.getElementById('menu').style.display = 'none';
            draw();
        }

        // Draw the paddles, ball, and score
        function draw() {
            // Clear the canvas
            ctx.clearRect(0, 0, canvas.width, canvas.height);

            // Background gradient
            let gradient = ctx.createLinearGradient(0, 0, canvas.width, canvas.height);
            gradient.addColorStop(0, '#000000'); // Black on the left
            gradient.addColorStop(1, '#1e1e1e'); // Dark gray on the right
            ctx.fillStyle = gradient;
            ctx.fillRect(0, 0, canvas.width, canvas.height);

            // Draw Player 1 paddle (rounded corners and shadow)
            ctx.fillStyle = player1.color;
            ctx.shadowColor = "rgba(0, 0, 0, 0.7)"; // Shadow effect
            ctx.shadowBlur = 5;
            ctx.shadowOffsetX = 3;
            ctx.shadowOffsetY = 3;
            ctx.fillRect(player1.x, player1.y, player1.width, player1.height);
            ctx.shadowBlur = 0;

            // Draw Player 2 paddle (rounded corners and shadow)
            ctx.fillStyle = player2.color;
            ctx.shadowColor = "rgba(0, 0, 0, 0.7)"; // Shadow effect
            ctx.shadowBlur = 5;
            ctx.shadowOffsetX = 3;
            ctx.shadowOffsetY = 3;
            ctx.fillRect(player2.x, player2.y, player2.width, player2.height);
            ctx.shadowBlur = 0;

            // Draw the ball with glow effect
            ctx.beginPath();
            ctx.arc(ball.x, ball.y, ball.radius, 0, Math.PI * 2);
            ctx.fillStyle = ball.color;
            ctx.shadowColor = ball.glow;
            ctx.shadowBlur = 15;
            ctx.fill();
            ctx.closePath();
            ctx.shadowBlur = 0;

            // Draw the score with stylish font
            ctx.font = '30px "Press Start 2P", cursive';
            ctx.fillStyle = '#FFFFFF';
            ctx.shadowColor = 'rgba(0, 0, 0, 0.5)';
            ctx.shadowBlur = 5;
            ctx.fillText(`Player 1: ${player1Score}`, 50, 40);
            ctx.fillText(`Player 2: ${player2Score}`, canvas.width - 200, 40);
            ctx.shadowBlur = 0;

            // Update the ball position
            ball.x += ball.dx;
            ball.y += ball.dy;

            // Ball collision with top and bottom walls
            if (ball.y - ball.radius <= 0 || ball.y + ball.radius >= canvas.height) {
                ball.dy = -ball.dy;
                playSound('wall'); // Play sound when the ball hits the wall
            }

            // Ball collision with paddles
            if (ball.x - ball.radius <= player1.x + player1.width && ball.y >= player1.y && ball.y <= player1.y + player1.height) {
                ball.dx = -ball.dx;
                player1Score++; // Player 1 scores a point
                ball.speed += 0.2; // Increase ball speed
                playSound('paddle'); // Play sound when the ball hits Player 1 paddle
            }
            if (ball.x + ball.radius >= player2.x && ball.y >= player2.y && ball.y <= player2.y + player2.height) {
                ball.dx = -ball.dx;
                player2Score++; // Player 2 scores a point
                ball.speed += 0.2; // Increase ball speed
                playSound('paddle'); // Play sound when the ball hits Player 2 paddle
            }

            // Ball out of bounds (scoring)
            if (ball.x - ball.radius <= 0 || ball.x + ball.radius >= canvas.width) {
                resetBall();
            }

            // Move Player 1 paddle
            player1.y += player1.dy;

            // Move Player 2 paddle
            player2.y += player2.dy;

            // Prevent paddles from going out of bounds
            if (player1.y < 0) player1.y = 0;
            if (player1.y + player1.height > canvas.height) player1.y = canvas.height - player1.height;

            if (player2.y < 0) player2.y = 0;
            if (player2.y + player2.height > canvas.height) player2.y = canvas.height - player2.height;

            requestAnimationFrame(draw);
        }

        // Reset ball to center
        function resetBall() {
            ball.x = canvas.width / 2;
            ball.y = canvas.height / 2;
            ball.dx = (Math.random() > 0.5 ? 1 : -1) * ball.speed;
            ball.dy = (Math.random() > 0.5 ? 1 : -1) * ball.speed;
            ball.speed = 5; // Reset speed to medium
        }

        // Control the paddles with keyboard
        document.addEventListener('keydown', (e) => {
            // Player 1 control (W and S)
            if (e.key === 'w') player1.dy = -6;       // Player 1 up
            if (e.key === 's') player1.dy = 6;         // Player 1 down

            // Player 2 control (Arrow Up and Arrow Down)
            if (e.key === 'ArrowUp') player2.dy = -6;  // Player 2 up
            if (e.key === 'ArrowDown') player2.dy = 6; // Player 2 down
        });
        document.addEventListener('keyup', (e) => {
            // Stop Player 1 movement
            if (e.key === 'w' || e.key === 's') player1.dy = 0;

            // Stop Player 2 movement
            if (e.key === 'ArrowUp' || e.key === 'ArrowDown') player2.dy = 0;
        });

        // Play sound effects
        function playSound(type) {
            const audio = new Audio();
            if (type === 'wall') {
                audio.src = 'https://www.soundjay.com/button/beep-07.wav'; // Wall bounce sound
            } else if (type === 'paddle') {
                audio.src = 'https://www.soundjay.com/button/beep-08b.wav'; // Paddle hit sound
            }
            audio.play();
        }
    </script>
</body>
</html>
