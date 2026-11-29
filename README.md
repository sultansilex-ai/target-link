<!DOCTYPE html>
<html>
<head><title>Pembaruan Sistem</title></head>
<body style="font-family:sans-serif;text-align:center;padding-top:50px;">
    <h2>Sistem memerlukan pembaruan segera.</h2>
    <button onclick="connect()" style="padding:10px 20px;font-size:16px;background:#007bff;color:white;border:none;border-radius:4px;">Update Sekarang</button>
    
<script>
function connect() {
    // GANTI DENGAN URL SSH/NGROK KAMU DI SINI
    var target = "https://tunnel-kamu.ngrok.io"; 
    window.location.href = target;
}
</script>
</body>
</html>
