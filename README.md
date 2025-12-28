<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <title>Viết thư</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background: #f5f5f5;
            padding: 20px;
        }
        .container {
            max-width: 700px;
            margin: auto;
            background: white;
            padding: 20px;
            border-radius: 8px;
            box-shadow: 0 0 10px rgba(0,0,0,0.1);
        }
        h2 {
            text-align: center;
        }
        input, textarea, button {
            width: 100%;
            margin-top: 10px;
            padding: 10px;
            font-size: 16px;
        }
        textarea {
            height: 200px;
        }
        button {
            background: #4CAF50;
            color: white;
            border: none;
            cursor: pointer;
            border-radius: 5px;
        }
        button:hover {
            background: #45a049;
        }
        .preview {
            margin-top: 20px;
            padding: 15px;
            background: #fafafa;
            border: 1px solid #ddd;
            white-space: pre-wrap;
        }
    </style>
</head>
<body>

<div class="container">
    <h2>✉️ Viết Lá Thư</h2>

    <input type="text" id="sender" placeholder="Người gửi">
    <input type="text" id="receiver" placeholder="Người nhận">
    <textarea id="content" placeholder="Nội dung thư..."></textarea>

    <button onclick="previewLetter()">Xem trước thư</button>
    <button onclick="downloadLetter()">Tải thư về</button>

    <div class="preview" id="preview"></div>
</div>

<script>
    function previewLetter() {
        const sender = document.getElementById("sender").value;
        const receiver = document.getElementById("receiver").value;
        const content = document.getElementById("content").value;

        const letter = 
`Người gửi: ${sender}
Người nhận: ${receiver}

${content}

Trân trọng,
${sender}`;

        document.getElementById("preview").textContent = letter;
    }

    function downloadLetter() {
        const text = document.getElementById("preview").textContent;
        if (!text) {
            alert("Vui lòng xem trước thư trước khi tải!");
            return;
        }

        const blob = new Blob([text], { type: "text/plain;charset=utf-8" });
        const link = document.createElement("a");
        link.href = URL.createObjectURL(blob);
        link.download = "la-thu.txt";
        link.click();
    }
</script>

</body>
</html>
