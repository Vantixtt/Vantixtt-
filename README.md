<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Открытка для тебя 💛</title>
<style>
  * { box-sizing: border-box; }
  body {
    margin: 0;
    min-height: 100vh;
    display: flex;
    align-items: center;
    justify-content: center;
    background: linear-gradient(135deg, #f6d365 0%, #fda085 50%, #f093fb 100%);
    background-size: 200% 200%;
    animation: gradientMove 8s ease infinite;
    font-family: Georgia, 'Times New Roman', serif;
    overflow: hidden;
    padding: 20px;
  }
  @keyframes gradientMove {
    0% { background-position: 0% 50%; }
    50% { background-position: 100% 50%; }
    100% { background-position: 0% 50%; }
  }

  /* Парящие сердечки на фоне */
  .heart {
    position: fixed;
    bottom: -40px;
    font-size: 24px;
    color: rgba(255, 255, 255, 0.7);
    animation: floatUp linear infinite;
    pointer-events: none;
    z-index: 0;
  }
  @keyframes floatUp {
    0%   { transform: translateY(0) rotate(0deg); opacity: 0; }
    10%  { opacity: 1; }
    100% { transform: translateY(-110vh) rotate(360deg); opacity: 0; }
  }

  .card {
    position: relative;
    z-index: 1;
    background: rgba(255, 250, 243, 0.95);
    border-radius: 28px;
    padding: 44px 34px;
    max-width: 440px;
    width: 100%;
    text-align: center;
    box-shadow: 0 24px 50px rgba(0,0,0,0.25);
    animation: cardIn 1s ease-out;
  }
  @keyframes cardIn {
    from { opacity: 0; transform: translateY(30px) scale(0.95); }
    to   { opacity: 1; transform: translateY(0) scale(1); }
  }

  h1 {
    color: #c0392b;
    font-size: 30px;
    margin: 0 0 16px;
    letter-spacing: 0.5px;
  }
  p {
    color: #5d4037;
    font-size: 18px;
    line-height: 1.7;
    margin: 0 0 8px;
  }
  .signature {
    margin-top: 18px;
    font-style: italic;
    color: #a93226;
    font-size: 16px;
  }
  a.button {
    display: inline-block;
    margin-top: 26px;
    padding: 16px 34px;
    background: linear-gradient(135deg, #e74c3c, #c0392b);
    color: #fff;
    text-decoration: none;
    border-radius: 999px;
    font-size: 18px;
    font-family: Arial, sans-serif;
    font-weight: bold;
    box-shadow: 0 8px 20px rgba(192, 57, 43, 0.4);
    transition: transform 0.2s ease, box-shadow 0.2s ease;
    animation: pulse 2s ease-in-out infinite;
  }
  a.button:hover {
    transform: scale(1.06);
    box-shadow: 0 12px 28px rgba(192, 57, 43, 0.6);
  }
  @keyframes pulse {
    0%, 100% { transform: scale(1); }
    50%      { transform: scale(1.04); }
  }

  /* Кнопка копирования ссылки */
  .copy-btn {
    margin-top: 14px;
    background: none;
    border: 1px solid #c0392b;
    color: #c0392b;
    padding: 8px 18px;
    border-radius: 999px;
    cursor: pointer;
    font-size: 14px;
    transition: background 0.2s, color 0.2s;
  }
  .copy-btn:hover { background: #c0392b; color: #fff; }

  @media (max-width: 480px) {
    h1 { font-size: 24px; }
    p  { font-size: 16px; }
    a.button { font-size: 16px; padding: 14px 26px; }
  }
</style>
</head>
<body>

  <!-- Парящие сердечки создаются скриптом ниже -->

  <div class="card">
    <h1>Для тебя 💛</h1>
    <p>Эта ссылка — маленький мостик между нами.<br>
       Нажми на кнопку и знай: где бы я ни был, я думаю о тебе.</p>
    <p class="signature">Твой джипсик</p>
    <a class="button" href="ВСТАВЬ_СЮДА_ССЫЛКУ" target="_blank" rel="noopener">Открыть сюрприз</a>
    <br>
    <button class="copy-btn" onclick="copyLink()">Скопировать ссылку</button>
  </div>

<script>
  // Парящие сердечки
  const hearts = ['💛','💖','💕','🧡','💗'];
  for (let i = 0; i < 18; i++) {
    const h = document.createElement('div');
    h.className = 'heart';
    h.textContent = hearts[Math.floor(Math.random() * hearts.length)];
    h.style.left = Math.random() * 100 + 'vw';
    h.style.fontSize = (18 + Math.random() * 22) + 'px';
    h.style.animationDuration = (8 + Math.random() * 10) + 's';
    h.style.animationDelay = (Math.random() * 10) + 's';
    document.body.appendChild(h);
  }

  // Копирование ссылки из кнопки
  function copyLink() {
    const link = document.querySelector('a.button').href;
    navigator.clipboard.writeText(link).then(() => {
      const btn = document.querySelector('.copy-btn');
      const old = btn.textContent;
      btn.textContent = 'Скопировано ✓';
      setTimeout(() => btn.textContent = old, 1800);
    });
  }
</script>
</body>
</html>
