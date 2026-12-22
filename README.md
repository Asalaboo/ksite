<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Kronos - OAuth Callback</title>
<style>
*{margin:0;padding:0;box-sizing:border-box}
body{font-family:Tahoma,Arial,sans-serif;background:#0b0d1c;min-height:100vh;display:flex;align-items:center;justify-content:center;padding:20px;color:#e8eaf6}
.card{background:rgba(255,255,255,.06);border:1px solid rgba(255,255,255,.12);border-radius:20px;padding:40px;max-width:520px;width:100%;text-align:center}
h1{color:#fff;margin-bottom:20px;font-size:22px}
.code-box{background:#000;color:#0f0;padding:20px;border-radius:10px;font-family:monospace;font-size:13px;word-break:break-all;margin:20px 0;user-select:all;-webkit-user-select:all;cursor:pointer;border:1px solid #0f0}
.note{color:#a4acc8;font-size:14px;line-height:1.7;margin-bottom:15px}
.btn{display:inline-block;background:linear-gradient(135deg,#7c5cff,#2dd4bf);color:white;padding:14px 30px;border-radius:10px;text-decoration:none;margin-top:15px;font-weight:bold}
.error{color:#ff6b6b}
</style>
</head>
<body>
<div class="card">
  <h1>✅ Authorize Complete</h1>
  <div class="note">کد زیر را کپی کن و در ربات تلگرام بفرست:</div>
  <div class="code-box" id="code-box">در حال خواندن...</div>
  <div class="note">در ربات Kronos بنویس: <code style="color:#2dd4bf">/code &lt;کد بالا&gt;</code></div>
  <a class="btn" href="https://t.me/Kronos_SentinelBot">بازگشت به ربات Kronos</a>
</div>
<script>
const params = new URLSearchParams(window.location.search);
const code = params.get('code');
const error = params.get('error');
const box = document.getElementById('code-box');
if (code) {
  box.textContent = code;
  box.title = 'برای کپی، لمس کن';
} else if (error) {
  box.textContent = 'خطا: ' + error;
  box.className = 'code-box error';
} else {
  box.textContent = 'کد پیدا نشد. لطفاً دوباره تلاش کن.';
  box.className = 'code-box error';
}
</script>
</body>
</html>
