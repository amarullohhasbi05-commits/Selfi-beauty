html<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Akses Kamera Depan</title>
    <style>
        body { text-align: center; font-family: Arial, sans-serif; padding: 20px; }
        video { width: 100%; max-width: 400px; border: 2px solid #ccc; border-radius: 8px; }
        button { padding: 10px 20px; font-size: 16px; cursor: pointer; margin-top: 10px; }
    </style>
</head>
<body>

    <h2>Akses Kamera Depan</h2>
    <video id="kamera" autoplay playsinline></video>
    <br>
    <button onclick="mulaiKamera()">Izinkan Kamera</button>

    <script>
        function mulaiKamera() {
            // Meminta izin akses kamera depan khusus
            navigator.mediaDevices.getUserMedia({
                video: { facingMode: "user" } // "user" berarti kamera depan
            })
            .then(function(stream) {
                var video = document.getElementById('kamera');
                video.srcObject = stream;
            })
            .catch(function(error) {
                console.log("Gagal mengakses kamera: ", error);
                alert("Izin kamera ditolak atau perangkat tidak mendukung.");
            });
        }
    </script>
</body>
</html>
