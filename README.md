<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Kolay Gelsin Paneli</title>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" rel="stylesheet">
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <style>
        :root {
            --primary: #34a853; 
            --bg-color: #f8f9fa;
            --card-bg: #ffffff;
            --text-dark: #333333;
            --text-gray: #888888;
            --border: #eaedf1;
            --danger: #e74c3c;
            --blue: #1976d2; 
            --light-blue: #f0f4f8;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: Arial, sans-serif;
            -webkit-tap-highlight-color: transparent;
        }

        body {
            background-color: var(--bg-color);
            color: var(--text-dark);
            padding-bottom: 80px; 
            min-height: 100vh;
        }

        /* Çökmeyecek Şeffaf Arka Plan Logosu */
        .bg-watermark {
            position: fixed;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            font-size: 250px;
            color: rgba(52, 168, 83, 0.04);
            z-index: -1;
            pointer-events: none;
        }

        header {
            background-color: #ffffff;
            padding: 15px 20px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-bottom: 1px solid var(--border);
        }

        .header-logo {
            display: flex;
            align-items: center;
            gap: 10px;
            color: var(--primary);
            font-size: 1.4rem;
            font-weight: bold;
        }

        .settings-btn {
            background: none;
            border: none;
            font-size: 1.4rem;
            color: var(--text-gray);
            cursor: pointer;
        }

        /* Alt Gezinme Çubuğu */
        .bottom-nav {
            position: fixed;
            bottom: 0;
            left: 0;
            width: 100%;
            background-color: #ffffff;
            display: flex;
            justify-content: space-around;
            padding: 10px 0;
            border-top: 1px solid var(--border);
            z-index: 1000;
            box-shadow: 0 -2px 10px rgba(0,0,0,0.05);
        }

        .nav-item {
            display: flex;
            flex-direction: column;
            align-items: center;
            color: var(--text-gray);
            font-size: 12px;
            cursor: pointer;
            width: 20%;
        }

        .nav-item i { font-size: 20px; margin-bottom: 4px; }
        .nav-item.active { color: var(--blue); font-weight: bold; }

        .container { padding: 20px; max-width: 800px; margin: 0 auto; }

        /* Sekmeler İlk Başta Gizli */
        .section { display: none; }

        .card {
            background-color: var(--card-bg);
            border-radius: 12px;
            padding: 20px;
            margin-bottom: 20px;
            box-shadow: 0 2px 8px rgba(0,0,0,0.04);
            border: 1px solid var(--border);
        }

        h2 { margin-bottom: 20px; color: var(--blue); font-size: 18px; display: flex; align-items: center; gap: 10px; }
        
        .status-grid { display: flex; gap: 15px; margin-bottom: 15px; }
        .status-box { flex: 1; background-color: var(--light-blue); padding: 15px; border-radius: 8px; text-align: center; }
        .status-box h4 { font-size: 13px; color: var(--text-gray); margin-bottom: 8px; font-weight: normal; }
        .status-box p { font-size: 24px; font-weight: bold; }
        .status-kazanc { color: var(--blue); }
        .status-gider { color: var(--danger); }

        .secondary-stats { display: flex; justify-content: space-around; border-top: 1px solid var(--border); padding-top: 15px; margin-top: 5px; }
        .sec-stat { text-align: center; font-size: 14px; color: var(--text-gray); }
        .sec-stat strong { color: var(--text-dark); font-size: 18px; display: block; margin-top: 2px;}

        .form-group { margin-bottom: 15px; }
        .form-group label { display: block; font-size: 13px; color: var(--text-gray); margin-bottom: 5px; font-weight: bold;}
        .form-control { width: 100%; padding: 12px; border: 1px solid var(--border); border-radius: 8px; font-size: 16px; background: #fff;}
        .form-row { display: flex; gap: 15px; }
        .form-row .form-group { flex: 1; }

        .btn {
            width: 100%; padding: 15px; background-color: var(--blue); color: white;
            border: none; border-radius: 8px; font-size: 16px; font-weight: bold;
            display: flex; justify-content: center; align-items: center; gap: 10px;
        }
        .btn-green { background-color: var(--primary); }
        .btn-danger { background-color: var(--danger); }

        .history-card { background: white; border-radius: 12px; padding: 15px; margin-bottom: 15px; border: 1px solid var(--border); }
        .history-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 15px; padding-bottom: 10px; border-bottom: 1px solid var(--border); }
        .history-actions button { background: none; border: none; font-size: 18px; margin-left: 15px; }
        .btn-share { color: #25D366; } 
        .btn-del { color: var(--danger); }
        .history-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 10px; text-align: center; }
        .hg-item { background: var(--bg-color); padding: 8px; border-radius: 8px; }
        .hg-item span { display: block; font-size: 11px; color: var(--text-gray); margin-bottom: 3px; }
        .hg-item strong { font-size: 16px; color: var(--blue); }

        .report-hero { background: linear-gradient(135deg, var(--blue), #2980b9); color: white; padding: 25px; border-radius: 12px; text-align: center; margin-bottom: 20px; }
        .report-hero h3 { font-size: 14px; margin-bottom: 10px; font-weight: normal;}
        .report-hero h1 { font-size: 32px; margin-bottom: 10px; }
        .progress-container { background: #e0e0e0; border-radius: 10px; height: 12px; width: 100%; margin: 15px 0; }
        .progress-bar { background: var(--primary); height: 100%; width: 0%; border-radius: 10px; }
        
        .quick-tags { display: flex; gap: 8px; flex-wrap: wrap; margin-bottom: 15px; }
        .tag-btn { padding: 8px 14px; border: 1px solid var(--border); background: white; border-radius: 20px; font-size: 14px; color: var(--text-gray); }
        .tag-btn.active { background: var(--blue); color: white; border-color: var(--blue); }
        .expense-item { display: flex; justify-content: space-between; padding: 12px 0; border-bottom: 1px solid var(--border); align-items: center; }
    </style>
</head>
<body>

    <i class="fas fa-map-marker-alt bg-watermark"></i>

    <header>
        <div class="header-logo">
            <i class="fas fa-map-marker-alt"></i> kolay gelsin
        </div>
        <button class="settings-btn" onclick="sekmeDegistir('ayarlar', null)">
            <i class="fas fa-cog"></i>
        </button>
    </header>

    <div class="container">
        
        <div id="dashboard" class="section">
            <div class="card">
                <h2><i class="fas fa-chart-line"></i> Genel Durum</h2>
                <div class="status-grid">
                    <div class="status-box">
                        <h4>Toplam Kazanç</h4>
                        <p id="dash-kazanc" class="status-kazanc">0 ₺</p>
                    </div>
                    <div class="status-box">
                        <h4>Toplam Gider</h4>
                        <p id="dash-gider" class="status-gider">0 ₺</p>
                    </div>
                </div>
                <div class="secondary-stats">
                    <div class="sec-stat">Bu Ay Net Görev<strong id="dash-net-gorev">0</strong></div>
                    <div class="sec-stat" style="border-left: 1px solid var(--border); padding-left: 15px;">Bu Ay Net Parça<strong id="dash-net-parca">0</strong></div>
                </div>
            </div>
            <div class="card">
                <h2><i class="fas fa-truck"></i> Son Teslimatlar Grafiği</h2>
                <canvas id="deliveryChart"></canvas>
            </div>
        </div>

        <div id="teslimat" class="section">
            <div class="card">
                <h2><i class="fas fa-edit"></i> Operasyon Girişi</h2>
                <div class="form-group">
                    <label>TARİH</label>
                    <input type="date" id="t-tarih" class="form-control">
                </div>
                <div class="form-row">
                    <div class="form-group"><label>GÖREV</label><input type="number" id="t-gorev" class="form-control" value="0"></div>
                    <div class="form-group"><label>PARÇA</label><input type="number" id="t-parca" class="form-control" value="0"></div>
                </div>
                <div class="form-row">
                    <div class="form-group"><label>DEVİR</label><input type="number" id="t-devir" class="form-control" value="0"></div>
                    <div class="form-group"><label>TOPLAMA</label><input type="number" id="t-toplama" class="form-control" value="0"></div>
                </div>
                <div class="form-group">
                    <label>GÜNLÜK KM</label><input type="number" id="t-km" class="form-control" value="0">
                </div>
                <button class="btn" onclick="kaydetTeslimat()">KAYDET</button>
            </div>
        </div>

        <div id="gecmis" class="section">
            <div id="gecmis-liste"></div>
        </div>

        <div id="raporlar" class="section">
            <div class="report-hero">
                <h3>AYLIK NET DURUMU</h3>
                <h1 id="rep-g-p">0 G / 0 P</h1>
                <p>Kazanç: <span id="rep-kazanc">0</span> ₺</p>
                <small id="rep-brut">Brüt: 0 | Devir: 0 | Toplama: 0</small>
            </div>
            <div class="card">
                <h2 style="color:var(--text-dark)"><i class="fas fa-bullseye" style="color:var(--danger)"></i> Hedef İlerleme</h2>
                <div style="display: flex; justify-content: space-between; font-size: 14px; color: var(--text-gray);">
                    <span id="rep-current-g">0 Adet</span><span id="rep-target-g">Hedef: 0</span>
                </div>
                <div class="progress-container"><div class="progress-bar" id="rep-progress"></div></div>
                <div style="background: var(--light-blue); padding: 15px; border-radius: 8px; margin-bottom: 20px;">
                    <div style="display: flex; align-items: center; gap: 10px; margin-bottom: 8px; color: var(--blue);">
                        <i class="fas fa-chart-line"></i> <span style="color: var(--text-dark)">Kalan Kargo: <strong id="rep-kalan">0 Adet</strong></span>
                    </div>
                    <div style="display: flex; align-items: center; gap: 10px; color: var(--danger);">
                        <i class="fas fa-map-pin"></i> <span style="color: var(--text-dark)">Günlük Gereken: <strong id="rep-gunluk">0 Adet</strong></span>
                    </div>
                </div>
                <button class="btn btn-green" onclick="paylasAylikOzet()"><i class="fab fa-whatsapp"></i> AYLIK ÖZETİ PAYLAŞ</button>
            </div>
        </div>

        <div id="finans" class="section">
            <div class="card">
                <h2><i class="fas fa-coins"></i> Gider Ekle</h2>
                <div class="quick-tags" id="expense-tags">
                    <button class="tag-btn active" onclick="setKategori('Yakıt', this)">Yakıt</button>
                    <button class="tag-btn" onclick="setKategori('Market', this)">Market</button>
                    <button class="tag-btn" onclick="setKategori('Bakım', this)">Bakım</button>
                    <button class="tag-btn" onclick="setKategori('Avans', this)">Avans</button>
                    <button class="tag-btn" onclick="setKategori('Diğer', this)">Diğer</button>
                </div>
                <input type="hidden" id="f-kategori" value="Yakıt">
                <div class="form-row">
                    <div class="form-group" style="flex: 2;"><input type="number" id="f-tutar" class="form-control" placeholder="Tutar (₺)"></div>
                    <div class="form-group" style="flex: 1;"><button class="btn btn-danger" onclick="kaydetGider()" style="padding: 12px;">EKLE</button></div>
                </div>
            </div>
            <div class="card">
                <h2>Gider Özeti (Bu Ay)</h2>
                <div id="gider-liste" style="margin-bottom: 15px;"></div>
                <div style="text-align: right; border-top: 1px solid var(--border); padding-top: 15px; font-size: 18px;">
                    Toplam: <strong id="toplam-gider-text" style="color: var(--danger)">0 ₺</strong>
                </div>
            </div>
        </div>

        <div id="ayarlar" class="section">
            <div class="card">
                <h2><i class="fas fa-cog"></i> Sistem Ayarları</h2>
                <div class="form-group"><label>Parça Başı Fiyat (₺)</label><input type="number" id="a-fiyat" class="form-control"></div>
                <div class="form-group"><label>KDV Oranı (%)</label><input type="number" id="a-kdv" class="form-control"></div>
                <div class="form-group"><label>Aylık Hedef (Adet)</label><input type="number" id="a-hedef" class="form-control"></div>
                <button class="btn btn-green" onclick="kaydetAyarlar()">KAYDET</button>
            </div>
        </div>

    </div>

    <nav class="bottom-nav">
        <div class="nav-item" id="nav-dash" onclick="sekmeDegistir('dashboard', this)">
            <i class="fas fa-home"></i><span>Ana Sayfa</span>
        </div>
        <div class="nav-item" id="nav-teslimat" onclick="sekmeDegistir('teslimat', this)">
            <i class="fas fa-edit"></i><span>Giriş</span>
        </div>
        <div class="nav-item" id="nav-gecmis" onclick="sekmeDegistir('gecmis', this)">
            <i class="fas fa-history"></i><span>Geçmiş</span>
        </div>
        <div class="nav-item" id="nav-raporlar" onclick="sekmeDegistir('raporlar', this)">
            <i class="fas fa-chart-pie"></i><span>Raporlar</span>
        </div>
        <div class="nav-item" id="nav-finans" onclick="sekmeDegistir('finans', this)">
            <i class="fas fa-coins"></i><span>Gelir/Gider</span>
        </div>
    </nav>

    <script>
        // En temel JavaScript yapısı kullanıldı
        var veriler = {
            ayarlar: { fiyat: 10, kdv: 20, hedef: 2800 },
            teslimatlar: [], 
            giderler: []     
        };
        var deliveryChartInstance = null;

        // Sayfa Açıldığında Güvenli Başlangıç
        window.onload = function() {
            verileriYukle();
            try { 
                var bugun = new Date().toISOString().split('T')[0];
                document.getElementById('t-tarih').value = bugun; 
            } catch(e) {}
            // Ana ekranı zorla aç
            sekmeDegistir('dashboard', document.getElementById('nav-dash'));
        };

        // Kilitlenmez Sekme Değiştirici
        function sekmeDegistir(hedefId, element) {
            // Tüm sayfaları gizle
            var sayfalar = document.getElementsByClassName('section');
            for(var i = 0; i < sayfalar.length; i++) {
                sayfalar[i].style.display = 'none';
            }
            
            // İstenen sayfayı göster
            var hedefSayfa = document.getElementById(hedefId);
            if(hedefSayfa) {
                hedefSayfa.style.display = 'block';
            }

            // Menü renklerini sıfırla
            if(element) {
                var menuler = document.getElementsByClassName('nav-item');
                for(var j = 0; j < menuler.length; j++) {
                    menuler[j].className = 'nav-item';
                }
                element.className = 'nav-item active';
            }

            verileriEkranaBas();
        }

        // Çerez (Hafıza) Koruması
        function verileriYukle() {
            try {
                var kayit = localStorage.getItem('kuryeData');
                if (kayit) {
                    var gecici = JSON.parse(kayit);
                    if(gecici.ayarlar) veriler.ayarlar = gecici.ayarlar;
                    if(gecici.teslimatlar) veriler.teslimatlar = gecici.teslimatlar;
                    if(gecici.giderler) veriler.giderler = gecici.giderler;
                }
            } catch(e) { console.log("Hafıza okunamadı"); }

            document.getElementById('a-fiyat').value = veriler.ayarlar.fiyat;
            document.getElementById('a-kdv').value = veriler.ayarlar.kdv;
            document.getElementById('a-hedef').value = veriler.ayarlar.hedef;
        }

        function verileriKaydet() {
            try {
                localStorage.setItem('kuryeData', JSON.stringify(veriler));
            } catch(e) { console.log("Hafızaya yazılamadı"); }
            verileriEkranaBas();
        }

        function kaydetAyarlar() {
            veriler.ayarlar.fiyat = parseFloat(document.getElementById('a-fiyat').value) || 0;
            veriler.ayarlar.kdv = parseFloat(document.getElementById('a-kdv').value) || 0;
            veriler.ayarlar.hedef = parseInt(document.getElementById('a-hedef').value) || 0;
            verileriKaydet();
            alert('Ayarlar kaydedildi.');
            sekmeDegistir('dashboard', document.getElementById('nav-dash'));
        }

        function kaydetTeslimat() {
            var t = document.getElementById('t-tarih').value;
            var g = parseInt(document.getElementById('t-gorev').value) || 0;
            var p = parseInt(document.getElementById('t-parca').value) || 0;
            var d = parseInt(document.getElementById('t-devir').value) || 0;
            var top = parseInt(document.getElementById('t-toplama').value) || 0;
            var k = parseInt(document.getElementById('t-km').value) || 0;

            if(!t) return alert("Tarih seçiniz!");

            var kayit = {
                id: new Date().getTime(),
                tarih: t, gorev: g, parca: p, devir: d, toplama: top, km: k, 
                netGorev: g - d, netParca: p
            };

            // Aynı güne yazılırsa üstüne yaz
            var eklendi = false;
            for(var i=0; i<veriler.teslimatlar.length; i++){
                if(veriler.teslimatlar[i].tarih === t) {
                    veriler.teslimatlar[i] = kayit;
                    eklendi = true;
                    break;
                }
            }
            if(!eklendi) veriler.teslimatlar.push(kayit);

            // Tarihe göre sırala
            veriler.teslimatlar.sort(function(a,b){ return new Date(b.tarih) - new Date(a.tarih); });
            verileriKaydet();
            
            document.getElementById('t-gorev').value = 0;
            document.getElementById('t-parca').value = 0;
            document.getElementById('t-devir').value = 0;
            document.getElementById('t-toplama').value = 0;
            document.getElementById('t-km').value = 0;
            
            sekmeDegistir('gecmis', document.getElementById('nav-gecmis'));
        }

        function silTeslimat(id) {
            if(confirm('Kayıt silinsin mi?')) {
                var yeniListe = [];
                for(var i=0; i<veriler.teslimatlar.length; i++){
                    if(veriler.teslimatlar[i].id !== id) yeniListe.push(veriler.teslimatlar[i]);
                }
                veriler.teslimatlar = yeniListe;
                verileriKaydet();
            }
        }

        function setKategori(is
