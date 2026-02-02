# Valentines-Day-Project
Valentines Day Website
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Goth Valentine for Ahmya</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            background-color: #0a0a0a;
            background-image: 
                radial-gradient(#1a0a0a 15%, transparent 16%),
                radial-gradient(#1a0a0a 15%, transparent 16%);
            background-size: 60px 60px;
            background-position: 0 0, 30px 30px;
            font-family: 'Courier New', monospace;
            color: #e0d0c0;
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            overflow-x: hidden;
            position: relative;
            image-rendering: pixelated;
            image-rendering: crisp-edges;
        }
        
        body::before {
            content: '';
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: 
                linear-gradient(45deg, transparent 48%, rgba(255, 69, 0, 0.03) 50%, transparent 52%),
                linear-gradient(-45deg, transparent 48%, rgba(255, 105, 180, 0.03) 50%, transparent 52%);
            background-size: 20px 20px;
            pointer-events: none;
            z-index: 0;
        }
        
        .container {
            max-width: 800px;
            width: 90%;
            margin: 20px auto;
            padding: 30px;
            background-color: rgba(20, 10, 10, 0.9);
            border: 4px double #8b0000;
            border-radius: 0;
            box-shadow: 
                0 0 40px rgba(139, 0, 0, 0.6),
                inset 0 0 40px rgba(0, 0, 0, 0.9);
            position: relative;
            z-index: 1;
            text-align: center;
            image-rendering: pixelated;
        }
        
        .header {
            margin-bottom: 30px;
            border-bottom: 4px dotted #ff4500;
            padding-bottom: 20px;
        }
        
        h1 {
            font-family: 'Press Start 2P', 'Courier New', monospace;
            font-size: 2.8rem;
            color: #ff6b8b;
            text-transform: uppercase;
            letter-spacing: 2px;
            text-shadow: 
                4px 4px 0 #000,
                0 0 10px #ff4500;
            margin-bottom: 15px;
            line-height: 1.4;
        }
        
        .special-name {
            color: #ff8c00;
            font-size: 3.2rem;
            text-shadow: 
                4px 4px 0 #000,
                0 0 15px #ff4500,
                0 0 25px #ff6b8b;
            display: block;
            margin: 20px 0;
            animation: nameGlow 3s infinite alternate;
        }
        
        @keyframes nameGlow {
            0% { text-shadow: 4px 4px 0 #000, 0 0 10px #ff4500, 0 0 20px #ff6b8b; }
            100% { text-shadow: 4px 4px 0 #000, 0 0 20px #ff4500, 0 0 40px #ff6b8b, 0 0 60px #ff4500; }
        }
        
        .subtitle {
            font-family: 'Press Start 2P', 'Courier New', monospace;
            font-size: 1rem;
            color: #ffa07a;
            letter-spacing: 2px;
            margin-top: 10px;
        }
        
        .message {
            font-size: 1.2rem;
            line-height: 1.6;
            margin: 30px 0;
            padding: 20px;
            background-color: rgba(30, 15, 15, 0.8);
            border: 2px solid #ff4500;
            border-radius: 0;
            font-family: 'Courier New', monospace;
        }
        
        .personal-message {
            font-size: 1.4rem;
            color: #ff8c00;
            font-style: italic;
            margin: 25px 0;
            padding: 15px;
            border-left: 4px solid #ff6b8b;
            background: rgba(40, 20, 20, 0.5);
        }
        
        .highlight {
            color: #ff8c00;
            font-weight: bold;
            text-shadow: 0 0 5px rgba(255, 140, 0, 0.5);
        }
        
        .buttons-container {
            display: flex;
            justify-content: center;
            gap: 30px;
            margin: 40px 0;
            flex-wrap: wrap;
            position: relative;
            min-height: 200px;
            border: 2px dashed #8b0000;
            padding: 20px;
            background-color: rgba(10, 5, 5, 0.7);
        }
        
        .valentine-btn {
            padding: 15px 30px;
            font-size: 1.5rem;
            font-weight: bold;
            border: none;
            border-radius: 0;
            cursor: pointer;
            font-family: 'Press Start 2P', 'Courier New', monospace;
            letter-spacing: 1px;
            text-transform: uppercase;
            transition: all 0.2s ease;
            position: relative;
            z-index: 10;
            min-width: 160px;
            image-rendering: pixelated;
            box-shadow: 4px 4px 0 #000;
        }
        
        .valentine-btn:active {
            transform: translate(2px, 2px);
            box-shadow: 2px 2px 0 #000;
        }
        
        #yesBtn {
            background-color: #8b0000;
            color: #ffdab9;
            border: 3px solid #ff4500;
            box-shadow: 
                4px 4px 0 #000,
                0 0 10px rgba(255, 69, 0, 0.7);
        }
        
        #yesBtn:hover {
            background-color: #ff4500;
            color: #0a0a0a;
            box-shadow: 
                4px 4px 0 #000,
                0 0 15px rgba(255, 69, 0, 0.9);
        }
        
        #noBtn {
            background-color: #222;
            color: #ffa07a;
            border: 3px solid #ff6b8b;
            box-shadow: 
                4px 4px 0 #000,
                0 0 8px rgba(255, 107, 139, 0.5);
            position: absolute;
        }
        
        #noBtn:hover {
            background-color: #333;
            color: #ff8c00;
        }
        
        .gothic-ornament {
            font-size: 2rem;
            color: #ff4500;
            margin: 20px 0;
            letter-spacing: 15px;
            font-family: 'Press Start 2P', monospace;
        }
        
        .pixel-art-container {
            display: flex;
            justify-content: center;
            gap: 30px;
            margin: 30px 0;
            flex-wrap: wrap;
        }
        
        .pixel-character {
            width: 80px;
            height: 80px;
            image-rendering: pixelated;
            image-rendering: crisp-edges;
            filter: drop-shadow(0 0 5px rgba(255, 69, 0, 0.5));
        }
        
        .footer {
            margin-top: 30px;
            font-size: 0.9rem;
            color: #a05252;
            border-top: 2px dotted #8b0000;
            padding-top: 20px;
            font-family: 'Courier New', monospace;
        }
        
        .heart {
            color: #ff6b8b;
            font-size: 1.5rem;
            animation: pulse 2s infinite;
            display: inline-block;
        }
        
        @keyframes pulse {
            0% { transform: scale(1); }
            50% { transform: scale(1.2); }
            100% { transform: scale(1); }
        }
        
        .response-message {
            font-size: 1.8rem;
            color: #ff8c00;
            margin: 30px 0;
            min-height: 80px;
            font-weight: bold;
            text-shadow: 2px 2px 0 #000;
            display: none;
            font-family: 'Press Start 2P', 'Courier New', monospace;
            line-height: 1.4;
        }
        
        .show {
            display: block;
            animation: pixelFade 0.5s steps(5, end);
        }
        
        @keyframes pixelFade {
            0% { opacity: 0; transform: translateY(10px); }
            100% { opacity: 1; transform: translateY(0); }
        }
        
        .pixel-grid {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-image: 
                linear-gradient(rgba(255, 69, 0, 0.03) 1px, transparent 1px),
                linear-gradient(90deg, rgba(255, 69, 0, 0.03) 1px, transparent 1px);
            background-size: 20px 20px;
            pointer-events: none;
            z-index: 0;
        }
        
        .crt::after {
            content: " ";
            display: block;
            position: fixed;
            top: 0;
            left: 0;
            bottom: 0;
            right: 0;
            background: linear-gradient(rgba(18, 16, 16, 0) 50%, rgba(0, 0, 0, 0.25) 50%), linear-gradient(90deg, rgba(255, 0, 0, 0.06), rgba(0, 255, 0, 0.02), rgba(0, 0, 255, 0.06));
            z-index: 100;
            background-size: 100% 2px, 3px 100%;
            pointer-events: none;
        }
        
        .crt {
            animation: textShadow 1.6s infinite;
        }
        
        @keyframes textShadow {
            0% { text-shadow: 0.4389924193px 0 1px rgba(255,69,0,0.5), -0.4389924193px 0 1px rgba(255,105,180,0.3), 0 0 3px; }
            5% { text-shadow: 2.7928974011px 0 1px rgba(255,69,0,0.5), -2.7928974011px 0 1px rgba(255,105,180,0.3), 0 0 3px; }
            10% { text-shadow: 0.0295627584px 0 1px rgba(255,69,0,0.5), -0.0295627584px 0 1px rgba(255,105,180,0.3), 0 0 3px; }
            15% { text-shadow: 0.4021853855px 0 1px rgba(255,69,0,0.5), -0.4021853855px 0 1px rgba(255,105,180,0.3), 0 0 3px; }
            20% { text-shadow: 3.4794037893px 0 1px rgba(255,69,0,0.5), -3.4794037893px 0 1px rgba(255,105,180,0.3), 0 0 3px; }
            25% { text-shadow: 1.6125630401px 0 1px rgba(255,69,0,0.5), -1.6125630401px 0 1px rgba(255,105,180,0.3), 0 0 3px; }
            30% { text-shadow: 0.7015590085px 0 1px rgba(255,69,0,0.5), -0.7015590085px 0 1px rgba(255,105,180,0.3), 0 0 3px; }
            35% { text-shadow: 3.8969140477px 0 1px rgba(255,69,0,0.5), -3.8969140477px 0 1px rgba(255,105,180,0.3), 0 0 3px; }
            40% { text-shadow: 3.8709056148px 0 1px rgba(255,69,0,0.5), -3.8709056148px 0 1px rgba(255,105,180,0.3), 0 0 3px; }
            45% { text-shadow: 2.2310569634px 0 1px rgba(255,69,0,0.5), -2.2310569634px 0 1px rgba(255,105,180,0.3), 0 0 3px; }
            50% { text-shadow: 0.0808429042px 0 1px rgba(255,69,0,0.5), -0.0808429042px 0 1px rgba(255,105,180,0.3), 0 0 3px; }
            55% { text-shadow: 2.3758461067px 0 1px rgba(255,69,0,0.5), -2.3758461067px 0 1px rgba(255,105,180,0.3), 0 0 3px; }
            60% { text-shadow: 2.2021930511px 0 1px rgba(255,69,0,0.5), -2.2021930511px 0 1px rgba(255,105,180,0.3), 0 0 3px; }
            65% { text-shadow: 2.8638780615px 0 1px rgba(255,69,0,0.5), -2.8638780615px 0 1px rgba(255,105,180,0.3), 0 0 3px; }
            70% { text-shadow: 0.4887402516px 0 1px rgba(255,69,0,0.5), -0.4887402516px 0 1px rgba(255,105,180,0.3), 0 0 3px; }
            75% { text-shadow: 1.8948491306px 0 1px rgba(255,69,0,0.5), -1.8948491306px 0 1px rgba(255,105,180,0.3), 0 0 3px; }
            80% { text-shadow: 0.0833037308px 0 1px rgba(255,69,0,0.5), -0.0833037308px 0 1px rgba(255,105,180,0.3), 0 0 3px; }
            85% { text-shadow: 0.0976982726px 0 1px rgba(255,69,0,0.5), -0.0976982726px 0 1px rgba(255,105,180,0.3), 0 0 3px; }
            90% { text-shadow: 3.4433397615px 0 1px rgba(255,69,0,0.5), -3.4433397615px 0 1px rgba(255,105,180,0.3), 0 0 3px; }
            95% { text-shadow: 2.1841838853px 0 1px rgba(255,69,0,0.5), -2.1841838853px 0 1px rgba(255,105,180,0.3), 0 0 3px; }
            100% { text-shadow: 2.6208764474px 0 1px rgba(255,69,0,0.5), -2.6208764474px 0 1px rgba(255,105,180,0.3), 0 0 3px; }
        }
        
        .score-display {
            font-family: 'Press Start 2P', monospace;
            color: #ff8c00;
            margin: 15px 0;
            font-size: 1rem;
            border: 2px solid #8b0000;
            padding: 10px;
            background-color: rgba(0,0,0,0.5);
            display: inline-block;
        }
        
        .signature {
            font-family: 'Courier New', monospace;
            color: #ffa07a;
            font-size: 1.1rem;
            margin-top: 20px;
            padding: 10px;
            border-top: 1px solid #ff4500;
            display: inline-block;
        }
        
        @media (max-width: 768px) {
            h1 {
                font-size: 2rem;
            }
            
            .special-name {
                font-size: 2.2rem;
            }
            
            .valentine-btn {
                padding: 12px 20px;
                font-size: 1.2rem;
                min-width: 140px;
            }
            
            .buttons-container {
                min-height: 250px;
            }
            
            .pixel-character {
                width: 60px;
                height: 60px;
            }
        }
        
        @media (max-width: 480px) {
            .container {
                padding: 20px 15px;
            }
            
            h1 {
                font-size: 1.5rem;
            }
            
            .special-name {
                font-size: 1.8rem;
            }
            
            .buttons-container {
                flex-direction: column;
                align-items: center;
                gap: 100px;
            }
        }
    </style>
    <link href="https://fonts.googleapis.com/css2?family=Press+Start+2P&display=swap" rel="stylesheet">
</head>
<body class="crt">
    <div class="pixel-grid"></div>
    
    <div class="container">
        <div class="header">
            <h1>SPECIAL DELIVERY FOR:</h1>
            <div class="special-name">AHMYA WILLIAMS-JACKSON</div>
            <div class="subtitle">A 16-BIT GOTH VALENTINE</div>
            <div class="gothic-ornament">[ ♡ † ♡ ]</div>
        </div>
        
        <div class="pixel-art-container">
            <img src="data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iODAiIGhlaWdodD0iODAiIHZpZXdCb3g9IjAgMCA4MCA4MCIgZmlsbD0ibm9uZSIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KPHJlY3Qgd2lkdGg9IjgwIiBoZWlnaHQ9IjgwIiBmaWxsPSIjMEEwQTAwIi8+CjxyZWN0IHg9IjEwIiB5PSIxMCIgd2lkdGg9IjYwIiBoZWlnaHQ9IjYwIiBmaWxsPSIjOEIwMDAwIi8+CjxyZWN0IHg9IjIwIiB5PSIyMCIgd2lkdGg9IjQwIiBoZWlnaHQ9IjQwIiBmaWxsPSIjRkY2Qjg4Ii8+CjxyZWN0IHg9IjMwIiB5PSIzMCIgd2lkdGg9IjUiIGhlaWdodD0iNSIgZmlsbD0iIzAwMDAwMCIvPgo8cmVjdCB4PSI0NSIgeT0iMzAiIHdpZHRoPSI1IiBoZWlnaHQ9IjUiIGZpbGw9IiMwMDAwMDAiLz4KPHJlY3QgeD0iMzUiIHk9IjQ1IiB3aWR0aD0iMTAiIGhlaWdodD0iNSIgZmlsbD0iIzAwMDAwMCIvPgo8cmVjdCB4PSIzNSIgeT0iNTUiIHdpZHRoPSI1IiBoZWlnaHQ9IjUiIGZpbGw9IiNGRjQ1MDAiLz4KPHJlY3QgeD0iNDAiIHk9IjU1IiB3aWR0aD0iNSIgaGVpZ2h0PSI1IiBmaWxsPSIjRkY2Qjg4Ii8+Cjwvc3ZnPgo=" class="pixel-character" alt="Heart">
            <img src="data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iODAiIGhlaWdodD0iODAiIHZpZXdCb3g9IjAgMCA4MCA4MCIgZmlsbD0ibm9uZSIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KPHJlY3Qgd2lkdGg9IjgwIiBoZWlnaHQ9IjgwIiBmaWxsPSIjMEEwQTAwIi8+CjxyZWN0IHg9IjEwIiB5PSIxMCIgd2lkdGg9IjYwIiBoZWlnaHQ9IjYwIiBmaWxsPSIjMjIyIi8+CjxyZWN0IHg9IjE1IiB5PSIxNSIgd2lkdGg9IjEwIiBoZWlnaHQ9IjEwIiBmaWxsPSIjRkY0NTAwIi8+CjxyZWN0IHg9IjU1IiB5PSIxNSIgd2lkdGg9IjEwIiBoZWlnaHQ9IjEwIiBmaWxsPSIjRkY2Qjg4Ii8+CjxyZWN0IHg9IjMwIiB5PSIyNSIgd2lkdGg9IjIwIiBoZWlnaHQ9IjEwIiBmaWxsPSIjRkY4QzAwIi8+CjxyZWN0IHg9IjI1IiB5PSIzNSIgd2lkdGg9IjEwIiBoZWlnaHQ9IjEwIiBmaWxsPSIjRkY0NTAwIi8+CjxyZWN0IHg9IjQ1IiB5PSIzNSIgd2lkdGg9IjEwIiBoZWlnaHQ9IjEwIiBmaWxsPSIjRkY0NTAwIi8+CjxyZWN0IHg9IjIwIiB5PSI1NSIgd2lkdGg9IjQwIiBoZWlnaHQ9IjEwIiBmaWxsPSIjRkY2Qjg4Ii8+Cjwvc3ZnPgo=" class="pixel-character" alt="Skull">
            <img src="data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iODAiIGhlaWdodD0iODAiIHZpZXdCb3g9IjAgMCA4MCA4MCIgZmlsbD0ibm9uZSIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KPHJlY3Qgd2lkdGg9IjgwIiBoZWlnaHQ9IjgwIiBmaWxsPSIjMEEwQTAwIi8+CjxyZWN0IHg9IjIwIiB5PSIxNSIgd2lkdGg9IjQwIiBoZWlnaHQ9IjUwIiBmaWxsPSIjRkY0NTAwIi8+CjxyZWN0IHg9IjMwIiB5PSIyNSIgd2lkdGg9IjIwIiBoZWlnaHQ9IjMwIiBmaWxsPSIjRkY4QzAwIi8+CjxyZWN0IHg9IjI1IiB5PSIxNSIgd2lkdGg9IjMwIiBoZWlnaHQ9IjEwIiBmaWxsPSIjRkY2Qjg4Ii8+CjxyZWN0IHg9IjE1IiB5PSIzNSIgd2lkdGg9IjEwIiBoZWlnaHQ9IjEwIiBmaWxsPSIjOEIwMDAwIi8+CjxyZWN0IHg9IjU1IiB5PSIzNSIgd2lkdGg9IjEwIiBoZWlnaHQ9IjEwIiBmaWxsPSIjOEIwMDAwIi8+CjxyZWN0IHg9IjMwIiB5PSI1NSIgd2lkdGg9IjIwIiBoZWlnaHQ9IjEwIiBmaWxsPSIjRkY2Qjg4Ii8+Cjwvc3ZnPgo=" class="pixel-character" alt="Cupid">
        </div>
        
        <div class="personal-message">
            This pixelated realm was coded especially for you, Ahmya.<br>
            Every line of code whispers your name...
        </div>
        
        <div class="message">
            In this <span class="highlight">16-bit gothic dimension</span>, where love stories unfold in pixelated shadows,<br>
            there's a question burning in the neon-dark...
        </div>
        
        <div class="score-display" id="scoreDisplay">
            AHMYA'S CHALLENGE: <span id="attemptCount">0</span> ATTEMPTS
        </div>
        
        <div class="response-message" id="responseMessage"></div>
        
        <div class="buttons-container" id="buttonsContainer">
            <button class="valentine-btn" id="yesBtn">YES FOR AHMYA</button>
            <button class="valentine-btn" id="noBtn">NO (IMPOSSIBLE)</button>
        </div>
        
        <div class="footer">
            <p>This digital Valentine was crafted specifically for Ahmya Williams-Jackson</p>
            <p style="margin-top: 10px; font-size: 0.8rem; color: #ff6b8b;">The "NO" button has learned your name and runs from your touch...</p>
            <div class="signature">With pixelated affection,<br>Your Secret Admirer</div>
        </div>
    </div>

    <script>
        document.addEventListener('DOMContentLoaded', function() {
            const noBtn = document.getElementById('noBtn');
            const yesBtn = document.getElementById('yesBtn');
            const buttonsContainer = document.getElementById('buttonsContainer');
            const responseMessage = document.getElementById('responseMessage');
            const attemptCount = document.getElementById('attemptCount');
            
            let attempts = 0;
            let ahmyaMentioned = false;
            let evasionMode = 'extreme';
            let lastMoveTime = 0;
            const moveDelay = 30;
            
            // Evasion strategies with Ahmya-specific behaviors
            const ahmyaEvasionStrategies = [
                // Strategy 1: Run from Ahmya's cursor
                function(event) {
                    if (!event) return;
                    
                    const container = buttonsContainer.getBoundingClientRect();
                    const buttonRect = noBtn.getBoundingClientRect();
                    const buttonWidth = noBtn.offsetWidth;
                    const buttonHeight = noBtn.offsetHeight;
                    
                    // Calculate distance and direction
                    const buttonCenterX = buttonRect.left + buttonWidth/2;
                    const buttonCenterY = buttonRect.top + buttonHeight/2;
                    
                    const dx = buttonCenterX - event.clientX;
                    const dy = buttonCenterY - event.clientY;
                    const distance = Math.sqrt(dx*dx + dy*dy);
                    
                    // Faster escape when close
                    const speed = distance < 100 ? 80 : 40;
                    const moveX = (dx/distance) * speed;
                    const moveY = (dy/distance) * speed;
                    
                    const newX = buttonRect.left + moveX - container.left;
                    const newY = buttonRect.top + moveY - container.top;
                    
                    const boundedX = Math.max(5, Math.min(container.width - buttonWidth - 5, newX));
                    const boundedY = Math.max(5, Math.min(container.height - buttonHeight - 5, newY));
                    
                    noBtn.style.left = `${boundedX}px`;
                    noBtn.style.top = `${boundedY}px`;
                },
                
                // Strategy 2: Teleport with Ahmya name
                function() {
                    const container = buttonsContainer.getBoundingClientRect();
                    const buttonWidth = noBtn.offsetWidth;
                    const buttonHeight = noBtn.offsetHeight;
                    
                    // Create a teleportation effect
                    noBtn.style.opacity = '0';
                    setTimeout(() => {
                        const corners = [
                            {x: 5, y: 5},
                            {x: container.width - buttonWidth - 5, y: 5},
                            {x: 5, y: container.height - buttonHeight - 5},
                            {x: container.width - buttonWidth - 5, y: container.height - buttonHeight - 5}
                        ];
                        
                        const corner = corners[Math.floor(Math.random() * corners.length)];
                        noBtn.style.left = `${corner.x}px`;
                        noBtn.style.top = `${corner.y}px`;
                        noBtn.style.opacity = '1';
                        
                        // Briefly change text to mention Ahmya
                        if (!ahmyaMentioned && Math.random() < 0.3) {
                            const originalText = noBtn.textContent;
                            noBtn.textContent = "AHMYA, NO!";
                            setTimeout(() => {
                                noBtn.textContent = originalText;
                            }, 300);
                            ahmyaMentioned = true;
                        }
                    }, 100);
                },
                
                // Strategy 3: Change appearance dramatically
                function() {
                    // Random scale and rotation
                    const scale = 0.5 + Math.random() * 1.0;
                    const rotation = Math.random() * 360;
                    
                    // Random colors from goth palette
                    const bgColors = ['#222', '#1a0a0a', '#2a0a0a', '#3a0a0a', '#000'];
                    const textColors = ['#ffa07a', '#ff6b8b', '#ff4500', '#ff8c00', '#ffd700'];
                    const borderColors = ['#ff6b8b', '#ff4500', '#8b0000', '#ff8c00'];
                    
                    const bgIndex = Math.floor(Math.random() * bgColors.length);
                    const textIndex = Math.floor(Math.random() * textColors.length);
                    const borderIndex = Math.floor(Math.random() * borderColors.length);
                    
                    noBtn.style.transform = `scale(${scale}) rotate(${rotation}deg)`;
                    noBtn.style.backgroundColor = bgColors[bgIndex];
                    noBtn.style.color = textColors[textIndex];
                    noBtn.style.borderColor = borderColors[borderIndex];
                },
                
                // Strategy 4: Create decoy buttons
                function() {
                    if (document.querySelectorAll('.decoy-btn').length < 3) {
                        const decoy = document.createElement('button');
                        decoy.className = 'valentine-btn decoy-btn';
                        decoy.textContent = '[ NO ]';
                        decoy.style.position = 'absolute';
                        decoy.style.backgroundColor = '#333';
                        decoy.style.color = '#ffa07a';
                        decoy.style.border = '3px solid #ff6b8b';
                        decoy.style.opacity = '0.7';
                        decoy.style.zIndex = '5';
                        
                        const container = buttonsContainer.getBoundingClientRect();
                        const buttonWidth = noBtn.offsetWidth;
                        const buttonHeight = noBtn.offsetHeight;
                        
                        const x = Math.random() * (container.width - buttonWidth - 20) + 10;
                        const y = Math.random() * (container.height - buttonHeight - 20) + 10;
                        
                        decoy.style.left = `${x}px`;
                        decoy.style.top = `${y}px`;
                        
                        decoy.addEventListener('click', function() {
                            this.remove();
                            responseMessage.textContent = "DECOY! The real one got away!";
                            responseMessage.classList.add('show');
                            setTimeout(() => responseMessage.classList.remove('show'), 1500);
                        });
                        
                        buttonsContainer.appendChild(decoy);
                        
                        // Remove decoy after 2 seconds
                        setTimeout(() => {
                            if (decoy.parentNode) {
                                decoy.remove();
                            }
                        }, 2000);
                    }
                },
                
                // Strategy 5: Reverse controls
                function(event) {
                    if (!event) return;
                    
                    const container = buttonsContainer.getBoundingClientRect();
                    const buttonRect = noBtn.getBoundingClientRect();
                    const buttonWidth = noBtn.offsetWidth;
                    const buttonHeight = noBtn.offsetHeight;
                    
                    // Move TOWARD cursor instead of away
                    const buttonCenterX = buttonRect.left + buttonWidth/2;
                    const buttonCenterY = buttonRect.top + buttonHeight/2;
                    
                    const dx = event.clientX - buttonCenterX;
                    const dy = event.clientY - buttonCenterY;
                    const distance = Math.sqrt(dx*dx + dy*dy);
                    
                    const speed = 20;
                    const moveX = (dx/distance) * speed;
                    const moveY = (dy/distance) * speed;
                    
                    const newX = buttonRect.left + moveX - container.left;
                    const newY = buttonRect.top + moveY - container.top;
                    
                    const boundedX = Math.max(5, Math.min(container.width - buttonWidth - 5, newX));
                    const boundedY = Math.max(5, Math.min(container.height - buttonHeight - 5, newY));
                    
                    noBtn.style.left = `${boundedX}px`;
                    noBtn.style.top = `${boundedY}px`;
                }
            ];
            
            // Advanced Ahmya-specific evasion
            function ahmyaAdvancedEvasion(event) {
                const now = Date.now();
                if (now - lastMoveTime < moveDelay) return;
                lastMoveTime = now;
                
                attempts++;
                attemptCount.textContent = attempts;
                
                // Change mode based on attempts
                if (attempts > 20) evasionMode = 'chaotic';
                if (attempts > 50) evasionMode = 'impossible';
                
                // Use multiple strategies based on mode
                switch(evasionMode) {
                    case 'extreme':
                        // Use 2-3 strategies at once
                        const numStrategies = 
