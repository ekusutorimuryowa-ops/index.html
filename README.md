# index.html
<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>タップ・チャレンジ</title>
    <style>
        body { text-align: center; font-family: sans-serif; touch-action: manipulation; }
        #game-area { margin-top: 50px; }
        #tap-btn { width: 200px; height: 200px; font-size: 24px; border-radius: 50%; border: none; background: #ff4757; color: white; box-shadow: 0 5px #c0392b; }
        #tap-btn:active { transform: translateY(4px); box-shadow: none; }
    </style>
</head>
<body>
    <h1>タップ・チャレンジ！</h1>
    <div id="game-area">
        <p>スコア: <span id="score">0</span></p>
        <p>残り時間: <span id="time">10</span>秒</p>
        <button id="tap-btn">タップ！</button>
    </div>

    <script>
        let score = 0;
        let timeLeft = 10;
        let gameActive = false;

        const scoreEl = document.getElementById('score');
        const timeEl = document.getElementById('time');
        const btn = document.getElementById('tap-btn');

        btn.addEventListener('click', () => {
            if (!gameActive) {
                gameActive = true;
                const timer = setInterval(() => {
                    timeLeft--;
                    timeEl.textContent = timeLeft;
                    if (timeLeft <= 0) {
                        clearInterval(timer);
                        gameActive = false;
                        alert('終了！あなたのスコアは ' + score + ' 回です！');
                        score = 0;
                        timeLeft = 10;
                        scoreEl.textContent = score;
                        timeEl.textContent = timeLeft;
                    }
                }, 1000);
            }
            score++;
            scoreEl.textContent = score;
        });
    </script>
</body>
</html>

