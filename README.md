<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Đi chơi với tớ nhé?</title>
    <style>
        body {
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            margin: 0;
            background-color: #f9e3e3;
            font-family: 'Arial', sans-serif;
            flex-direction: column;
            padding: 20px;
            box-sizing: border-box;
        }

        .container {
            text-align: center;
        }

        h1 {
            font-size: 2.5em;
            color: #d32f2f;
        }

        .buttons {
            margin-top: 20px;
            display: flex;
            justify-content: center;
            align-items: center;
            flex-wrap: wrap;
            gap: 12px;
        }

        .yes-button {
            font-size: 1.5em;
            padding: 10px 20px;
            background-color: #4caf50;
            color: white;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            transition: font-size 0.2s ease;
        }

        .no-button {
            font-size: 1.5em;
            padding: 10px 20px;
            background-color: #f44336;
            color: white;
            border: none;
            border-radius: 5px;
            cursor: pointer;
        }

        .gif_container img {
            max-width: 100%;
            width: 300px;
            height: auto;
            border-radius: 10px;
            margin-top: 20px;
        }

        /* Ẩn màn hình ăn mừng lúc mới mở trang */
        #yes-screen {
            display: none;
        }
    </style>
</head>
<body>

    <!-- Màn hình 1: Hỏi ý kiến -->
    <div class="container" id="question-screen">
        <h1>Làm người yêu tớ nhé? 🥺</h1>
        <div class="buttons">
            <button class="yes-button" onclick="handleYesClick()">Đồng ý</button>
            <button class="no-button" onclick="handleNoClick()">Không</button>
        </div>
        <div class="gif_container">
            <img src="https://media1.giphy.com/media/v1.Y2lkPTc5MGI3NjExbW5lenZyZHI5OXM2eW95b3pmMG40cWVrMDhtNjVuM3A4dGNxa2g2dSZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9cw/VM1fcpu2bKs1e2Kdbj/giphy.gif" alt="Cute GIF">
        </div>
    </div>

    <!-- Màn hình 2: Ăn mừng sau khi bấm Đồng ý -->
    <div class="container" id="yes-screen">
        <h1>Biết ngay là cậu sẽ đồng ý mà! 🥰</h1>
        <div class="gif_container">
            <img src="https://media4.giphy.com/media/v1.Y2lkPTc5MGI3NjExMmo3c3l5ODh3ZGN6NHhhaDE2Mjg1ZjkwOXczdDFxbWM3dTBtaW9zaiZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9cw/9XY4f3FgFTT4QlaYqa/giphy.gif" alt="Happy GIF">
        </div>
    </div>

    <script>
        const messages = [
            "Chắc chưa đó?",
            "Thật sự chắc chắn chưa??",
            "Nghĩ lại đi mà...",
            "Năn nỉ luôn á 🥺",
            "Thử suy nghĩ kỹ lại xem!",
            "Nếu cậu từ chối tớ buồn lắm đó...",
            "Rất rất buồn luôn á...",
            "Buồn tới mức khóc luôn nè...",
            "Thôi được rồi, không hỏi nữa...",
            "Đùa thôi, bấm Đồng ý đi mà! ❤️"
        ];

        let messageIndex = 0;

        function handleNoClick() {
            const noButton = document.querySelector(".no-button");
            const yesButton = document.querySelector(".yes-button");
            noButton.textContent = messages[messageIndex];
            messageIndex = (messageIndex + 1) % messages.length;
            const currentSize = parseFloat(window.getComputedStyle(yesButton).fontSize);
            yesButton.style.fontSize = `${currentSize * 1.5}px`;
        }

        function handleYesClick() {
            document.getElementById("question-screen").style.display = "none";
            document.getElementById("yes-screen").style.display = "block";
        }
    </script>

</body>
</html>
