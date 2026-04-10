<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>AI Video Generator</title>

<style>
body {
    margin: 0;
    font-family: Arial;
    background: black;
    color: white;
    text-align: center;
    padding: 20px;
}

.box {
    background: rgba(255,255,255,0.1);
    padding: 20px;
    border-radius: 15px;
}

textarea {
    width: 90%;
    height: 100px;
    background: #222;
    color: white;
    border-radius: 10px;
    padding: 10px;
}

button {
    background: cyan;
    color: black;
    padding: 15px;
    border: none;
    border-radius: 50px;
    width: 100%;
    margin-top: 10px;
    font-weight: bold;
}

video {
    width: 100%;
    margin-top: 20px;
    display: none;
}

.loader {
    border: 4px solid #fff;
    border-top: 4px solid cyan;
    border-radius: 50%;
    width: 30px;
    height: 30px;
    margin: 20px auto;
    display: none;
    animation: spin 1s linear infinite;
}

@keyframes spin {
    0% { transform: rotate(0deg); }
    100% { transform: rotate(360deg); }
}
</style>
</head>

<body>

<div class="box">
    <h2>AI VIDEO GENERATOR</h2>

    <textarea id="prompt" placeholder="Apna prompt likho..."></textarea>

    <button onclick="generateVideo()">Generate Video</button>

    <div class="loader" id="loader"></div>

    <video id="video" controls autoplay loop></video>

    <a id="download" style="display:none; color:cyan;" download="video.mp4">Download Video</a>
</div>

<script>
async function generateVideo() {

    const prompt = document.getElementById("prompt").value;
    const loader = document.getElementById("loader");
    const video = document.getElementById("video");
    const download = document.getElementById("download");

    // 🔴 YAHAN APNA TOKEN DAALNA HAI
    const HF_TOKEN = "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";

    if (!prompt) {
        alert("Prompt likho!");
        return;
    }

    loader.style.display = "block";
    video.style.display = "none";
    download.style.display = "none";

    try {
        const response = await fetch(
            "https://api-inference.huggingface.co/models/stabilityai/stable-video-diffusion-img2vid-xt",
            {
                method: "POST",
                headers: {
                    Authorization: `Bearer ${HF_TOKEN}`,
                    "Content-Type": "application/json",
                },
                body: JSON.stringify({
                    inputs: prompt
                }),
            }
        );

        const result = await response.blob();
        const videoURL = URL.createObjectURL(result);

        loader.style.display = "none";
        video.src = videoURL;
        video.style.display = "block";

        download.href = videoURL;
        download.style.display = "block";

        // Voice
        const speech = new SpeechSynthesisUtterance(prompt);
        speech.lang = "en-US";
        window.speechSynthesis.speak(speech);

    } catch (error) {
        loader.style.display = "none";
        alert("Error a gaya! Dobara try karo.");
    }
}
</script>

</body>
</html>
