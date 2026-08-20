# -camera-page.<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>التقاط صورة</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      text-align: center;
      padding: 30px 15px;
      background: #f5f5f5;
    }

    video, canvas {
      width: 100%;
      max-width: 400px;
      border-radius: 15px;
      margin: 15px auto;
      display: block;
    }

    button {
      padding: 14px 25px;
      margin: 8px;
      border: 0;
      border-radius: 10px;
      font-size: 17px;
      cursor: pointer;
    }

    #start {
      background: #007aff;
      color: white;
    }

    #capture {
      background: #28a745;
      color: white;
    }
  </style>
</head>

<body>

  <h2>📷 التقاط صورة</h2>
  <p>اضغط على الزر واسمح للمتصفح باستخدام الكاميرا.</p>

  <button id="start">تشغيل الكاميرا</button>

  <video id="video" autoplay playsinline></video>

  <button id="capture" disabled>التقاط الصورة</button>

  <canvas id="canvas"></canvas>

  <script>
    const video = document.getElementById("video");
    const canvas = document.getElementById("canvas");
    const start = document.getElementById("start");
    const capture = document.getElementById("capture");

    let stream;

    start.addEventListener("click", async () => {
      try {
        stream = await navigator.mediaDevices.getUserMedia({
          video: {
            facingMode: "user"
          },
          audio: false
        });

        video.srcObject = stream;
        capture.disabled = false;
      } catch (error) {
        alert("لم يتم السماح باستخدام الكاميرا.");
        console.error(error);
      }
    });

    capture.addEventListener("click", () => {
      canvas.width = video.videoWidth;
      canvas.height = video.videoHeight;

      const ctx = canvas.getContext("2d");
      ctx.drawImage(video, 0, 0, canvas.width, canvas.height);

      // الصورة أصبحت موجودة هنا ويمكن للمستخدم حفظها
      const image = canvas.toDataURL("image/jpeg", 0.9);

      const link = document.createElement("a");
      link.href = image;
      link.download = "photo.jpg";
      link.textContent = "اضغط هنا لحفظ الصورة";
      link.style.display = "block";
      link.style.marginTop = "15px";

      document.body.appendChild(link);
    });
  </script>

</body>
</html>
