<!DOCTYPE html>
<html>
<head>
<title>Ruang Hati</title>

<style>
body{
font-family:Arial;
background:#111;
color:white;
text-align:center;
padding:40px;
}

textarea{
width:80%;
height:120px;
margin:10px;
}

button{
padding:10px 20px;
font-size:16px;
margin-top:20px;
}
</style>

</head>

<body>

<div id="awal">

<h1>Kita mulai dari awal ya.</h1>

<p>
Kadang hati hanya butuh tempat untuk bercerita.
Di sini kamu bisa menuliskan apa yang selama ini kamu pendam.
</p>

<button onclick="mulai()">Mulai</button>

</div>


<div id="pertanyaan" style="display:none;">

<h2>Ruang Hati</h2>

<p>Kenapa kamu belum mempunyai pasangan sampai saat ini?</p>
<textarea></textarea>

<p>Apakah kamu merasa kurang pantas bagi seseorang? Mengapa?</p>
<textarea></textarea>

<p>Jika orang yang kamu suka membaca ini, apa yang ingin kamu katakan?</p>
<textarea></textarea>

<br>

<button onclick="kirim()">Kirim Cerita</button>

</div>


<script>

function mulai(){
document.getElementById("awal").style.display="none";
document.getElementById("pertanyaan").style.display="block";
}

function kirim(){
alert("Terima kasih sudah berbagi cerita. Kamu tidak sendirian.");
}

</script>

</body>
</html>
