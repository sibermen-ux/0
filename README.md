<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Sana Bir Sürprizim Var ❤️</title>
    <script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.6.0/dist/confetti.browser.min.js"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Dancing+Script:wght@700&family=Poppins:wght@300;400;600&display=swap');

        * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; }

        body, html {
            margin: 0; padding: 0; width: 100%; height: 100%;
            font-family: 'Poppins', sans-serif;
            background-color: #fff5f7; overflow: hidden;
        }

        /* EMOJİ YAĞMURU */
        .emoji-container {
            position: fixed; top: 0; left: 0; width: 100%; height: 100%;
            pointer-events: none; z-index: 1; overflow: hidden;
        }
        .emoji-yagmur {
            position: absolute; top: -50px; font-size: 24px;
            animation: dusme linear forwards;
        }
        @keyframes dusme { to { transform: translateY(110vh); } }

        /* KATMANLAR */
        .katman {
            width: 100%; height: 100vh; position: absolute; top: 0; left: 0;
            display: flex; flex-direction: column; align-items: center;
            transition: transform 0.8s cubic-bezier(0.65, 0, 0.35, 1);
            padding: 20px; z-index: 5;
        }

        #katman1 { background: #fff5f7; justify-content: center; }
        #katman2 { background: #ffffff; transform: translateY(100%); overflow-y: auto; display: block; padding-top: 40px; }
        #katman3 { background: #fffcfd; transform: translateY(100%); overflow-y: auto; display: block; padding-top: 40px; }

        /* GÖRSEL ÖĞELER */
        .romantik-cerceve {
            padding: 30px; border-radius: 25px; background: rgba(255,255,255,0.6);
            backdrop-filter: blur(5px); border: 2px solid #ffe3ec; text-align: center;
        }

        .mektup-kutu {
            max-width: 500px; margin: 20px auto; padding: 30px;
            background: rgba(255, 255, 255, 0.9); border-radius: 20px;
            box-shadow: 0 10px 25px rgba(255, 77, 109, 0.1);
            border: 1px solid #fce4ec; position: relative;
        }

        .mektup-metni { font-size: 1rem; line-height: 1.7; color: #555; white-space: pre-line; }

        /* BUTONLAR (Görüntüdeki hatayı gideren yeni stil) */
        .devam-btn {
            display: block; width: fit-content; margin: 25px auto;
            padding: 14px 40px; background: #ff4d6d; color: white;
            border: none; border-radius: 50px; font-size: 1.1rem;
            font-weight: 600; cursor: pointer; box-shadow: 0 5px 15px rgba(255, 77, 109, 0.3);
            text-decoration: none;
        }

        .siir-grid {
            display: grid; grid-template-columns: repeat(5, 1fr); gap: 10px;
            max-width: 400px; margin: 20px auto; padding-bottom: 50px;
        }
        .kutucuk {
            aspect-ratio: 1; background: #ffe3ec; color: #ff4d6d;
            display: flex; align-items: center; justify-content: center;
            border-radius: 12px; font-weight: bold; cursor: pointer;
        }

        /* MODAL */
        .modal {
            display: none; position: fixed; top: 0; left: 0; width: 100%; height: 100%;
            background: rgba(0,0,0,0.85); z-index: 1000; align-items: center; justify-content: center;
        }
        .modal-icerik {
            background: white; padding: 30px; border-radius: 25px; width: 85%;
            max-width: 400px; text-align: center; position: relative;
        }

        @media (max-width: 450px) {
            .siir-grid { grid-template-columns: repeat(4, 1fr); }
            .mektup-metni { font-size: 0.95rem; }
        }
    </style>
</head>
<body>

    <div class="emoji-container" id="emojiLayer"></div>

    <section id="katman1" class="katman">
        <div class="romantik-cerceve">
            <div id="mesaj-ekrani" style="font-family: 'Dancing Script'; font-size: 2.5rem; color: #ff4d6d;">Hoş Geldin Sevgilim...</div>
            <div id="sayac" style="font-size: 5rem; font-family: 'Dancing Script'; color: #ff4d6d; display: none;"></div>
        </div>
        <button id="btn1" class="devam-btn" style="display: none;" onclick="gec(2)">Yolculuğa Başla ✨</button>
    </section>

    <section id="katman2" class="katman">
        <div class="mektup-kutu">
            <h2 style="font-family: 'Dancing Script'; font-size: 2.2rem; color: #ff4d6d; text-align: center; margin-top: 0;">Canım Sevgilime... 💌</h2>
            <div class="mektup-metni">
                Merhaba şwmspwsm biraz heycan var kusura bakma aslında bu yazıyı çok önceden yazmıştım ama tamda hediyeni vereceğim zaman tartıştık olsun hayat işte her zaman mutlu olmuyoz hiç istemezdim doğum gününden önce tartışmak malesef oldu ama ne olursa olsun seni çok seviyorum bazen kırıyorum üzüyorum ne bilim bişiler oluyo ama ne kadar tartışsakda kavga etsekte sana olan aşkım sevgim güvenim hiç bir zaman bitmedi bitmicekte benim için o kadar kıymetlsinki kelimelere dökemem o kadar değişik, benim hakkımda düşüncelerini biliyorum insanlara olan sinirimi senden çıkarıyorum sinirlenince azarlıyorum ve daha fazlası aslında böyle yapmıyorum ama öyle anlaşılıyor seni suçlamıyorum hata bende , korkuyorum böyle bi an senin gözünden kalbinden bi anlık bile olsa çizik olmasını herşey için çok pişmanım, seni çok seviyorum be kızım 1 ay önceden başladım bu hediyeyi yapmaya bana gerçek aşkı sevgiyi güveni saf duyguyu yaşattın ne desem boş çok teşekkür ederimm bazen ne kadar salaklığım olsada beni üzmemek için yalnız kaldın yuttun hakkın ödenmez ama bu gün benim için milad oldu biliyormusun sanki bir yaşıma daha girmiş gibiyim sana söz veriyorum oturucam kendimi ölçücem herşeyi düşünücem sana karşı o eskş hatalarımı geri tekrarlamıcam buda sana İlhan sözü olsun seni çokmu çok seven adamın sözü senden ricam bana biras daha açık olman garip bir kişiliğim var biliyorum anlaması güç hala haraketlerim tavırlarım çocukca anlıyorum ama senden isteğim biras daha bana karşı açık olman, biliyormusun hayatımda ilk defa aşkı sevilmeyi yaşadım gerçek saf karşılıksız sevgiyi umarım bende sana yaşatabilmişimdir,İlk defa odamda bu kadar çok ağlıyorum bilmiyom normlade söylemem ama içimden geldi şqmspwms valla varya seni çok seviyorum be güzelim herşey için çok özür dilerim.

                Saygılarımla seni deliler gibi seven İlhan...
            </div>
            <button class="devam-btn" onclick="gec(3)">30 Günlük Şiirler ❤️</button>
        </div>
    </section>

    <section id="katman3" class="katman">
        <h2 style="font-family: 'Dancing Script'; font-size: 2.2rem; color: #ff4d6d; text-align: center;">Hergüne Bir Şiir ✨</h2>
        <div class="siir-grid" id="grid"></div>
        <p style="text-align: center; color: #ff8fa3; font-size: 0.8rem; margin-bottom: 30px;">Hepsini tek tek oku emi? ❤️</p>
    </section>

    <div id="modal" class="modal" onclick="kapat()">
        <div class="modal-icerik">
            <p id="siirMetni" style="font-size: 1.1rem; white-space: pre-line; color: #555;"></p>
            <span style="color: #ff4d6d; font-size: 1.5rem;">🌹</span>
        </div>
    </div>

    <script>
        const hitaplar = ["İYİ Kİ DOĞDUN PRENSESİM", "HAYATIMIN ANLAMI", "AŞK BAHÇEM", "YAVRUM", "CEYLAN GÖZLÜM"];
        const emojiler = ['💓','🍥','💖','🥰','🤩','🫶'];
        let yagmurAktif = false;

        window.onload = () => {
            const ekran = document.getElementById('mesaj-ekrani');
            let i = 0;
            const hitapInterval = setInterval(() => {
                if (i < hitaplar.length) {
                    ekran.style.opacity = 0;
                    setTimeout(() => { 
                        ekran.innerText = hitaplar[i]; 
                        ekran.style.opacity = 1; 
                        i++; 
                    }, 400);
                } else {
                    clearInterval(hitapInterval);
                    setTimeout(baslatSayac, 1000);
                }
            }, 1800);
        };

        function emojiYagdir() {
            if(!yagmurAktif) return;
            const container = document.getElementById('emojiLayer');
            const e = document.createElement('div');
            e.className = 'emoji-yagmur';
            e.innerText = emojiler[Math.floor(Math.random()*emojiler.length)];
            e.style.left = Math.random() * 100 + 'vw';
            e.style.animationDuration = (Math.random() * 2 + 3) + 's';
            e.style.opacity = Math.random() * 0.5 + 0.5;
            container.appendChild(e);
            setTimeout(() => e.remove(), 5000);
        }

        function baslatSayac() {
            document.getElementById('mesaj-ekrani').style.display = 'none';
            const sDiv = document.getElementById('sayac');
