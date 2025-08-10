<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="UTF-8">
<title>LGS Sonuç Sorgulama</title>
<style>
    body {
        font-family: Arial, sans-serif;
        background: #f0f4f8;
        text-align: center;
        padding: 30px;
    }
    h1 {
        color: #007bff;
    }
    input, button {
        padding: 10px;
        font-size: 16px;
        margin: 5px;
    }
    .result {
        margin-top: 20px;
        padding: 15px;
        background: white;
        border-radius: 8px;
        box-shadow: 0 0 10px rgba(0,0,0,0.1);
        display: none;
    }
</style>
</head>
<body>

<h1>LGS Sonuç Sorgulama Sistemi</h1>
<p>Öğrenci numaranızı giriniz:</p>
<input type="text" id="numara" placeholder="Örn: 12345">
<button onclick="sonucGetir()">Sorgula</button>

<div class="result" id="sonucKutusu">
    <h2>Sonuç:</h2>
    <p id="sonucMetni"></p>
</div>

<script>
    // Örnek veri tabanı (gerçek değil)
    const veriler = {
        "12345": {isim: "Ali Yılmaz", puan: 480, derece: 1500},
        "67890": {isim: "Ayşe Demir", puan: 450, derece: 3000},
        "11111": {isim: "Yusuf Uluç", puan: 500, derece: 500}
    };

    function sonucGetir(){
        const no = document.getElementById("numara").value;
        const kutu = document.getElementById("sonucKutusu");
        const metin = document.getElementById("sonucMetni");

        if(veriler[no]){
            const ogr = veriler[no];
            metin.innerHTML = `${ogr.isim} — Puan: <b>${ogr.puan}</b> — Türkiye Derecesi: <b>${ogr.derece}</b>`;
        } else {
            metin.innerHTML = "Bu numara ile sonuç bulunamadı.";
        }
        kutu.style.display = "block";
    }
</script>

</body>
</html>
