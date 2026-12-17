<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Приглашение на SMP сервер</title>
<style>
  * { margin: 0; padding: 0; box-sizing: border-box; }

  body {
    font-family: 'Segoe UI', Tahoma, sans-serif;
    background: linear-gradient(135deg, #0f0c29, #302b63, #24243e);
    color: #fff;
    min-height: 100vh;
    overflow-x: hidden;
    position: relative;
  }

  /* Летающие пиксели на фоне */
  body::before {
    content: '';
    position: fixed;
    inset: 0;
    background-image:
      radial-gradient(2px 2px at 20% 30%, #4ade80, transparent),
      radial-gradient(2px 2px at 60% 70%, #60a5fa, transparent),
      radial-gradient(1px 1px at 80% 20%, #facc15, transparent),
      radial-gradient(2px 2px at 40% 90%, #f472b6, transparent),
      radial-gradient(1px 1px at 90% 60%, #4ade80, transparent);
    background-size: 200% 200%;
    animation: float 20s linear infinite;
    opacity: 0.6;
    z-index: 0;
  }

  @keyframes float {
    0%   { background-position: 0% 0%; }
    100% { background-position: 100% 100%; }
  }

  .container {
    position: relative;
    z-index: 1;
    max-width: 900px;
    margin: 0 auto;
    padding: 40px 20px;
  }

  header {
    text-align: center;
    padding: 60px 20px 40px;
  }

  h1 {
    font-size: clamp(2rem, 6vw, 4rem);
    font-weight: 900;
    letter-spacing: 2px;
    text-transform: uppercase;
    background: linear-gradient(90deg, #4ade80, #60a5fa, #f472b6, #4ade80);
    background-size: 300% 300%;
    -webkit-background-clip: text;
    background-clip: text;
    -webkit-text-fill-color: transparent;
    animation: shine 4s linear infinite;
    text-shadow: 0 0 40px rgba(74, 222, 128, 0.3);
  }

  @keyframes shine {
    0%   { background-position: 0% 50%; }
    100% { background-position: 300% 50%; }
  }

  .subtitle {
    margin-top: 15px;
    font-size: clamp(1rem, 2.5vw, 1.3rem);
    color: #cbd5e1;
    letter-spacing: 1px;
  }

  .cards {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
    gap: 20px;
    margin: 50px 0;
  }

  .card {
    background: rgba(255, 255, 255, 0.06);
    border: 1px solid rgba(255, 255, 255, 0.12);
    border-radius: 16px;
    padding: 28px 22px;
    backdrop-filter: blur(10px);
    transition: transform 0.3s, border-color 0.3s, box-shadow 0.3s;
  }

  .card:hover {
    transform: translateY(-6px);
    border-color: #4ade80;
    box-shadow: 0 12px 40px rgba(74, 222, 128, 0.2);
  }

  .card .icon {
    font-size: 2.2rem;
    margin-bottom: 12px;
  }

  .card h3 {
    font-size: 1.15rem;
    margin-bottom: 8px;
    color: #4ade80;
  }

  .card p {
    color: #cbd5e1;
    font-size: 0.95rem;
    line-height: 1.5;
  }

  .price-block {
    text-align: center;
    background: linear-gradient(135deg, rgba(74, 222, 128, 0.15), rgba(96, 165, 250, 0.15));
    border: 2px solid rgba(74, 222, 128, 0.4);
    border-radius: 20px;
    padding: 40px 20px;
    margin: 40px 0;
    animation: pulse 2.5s ease-in-out infinite;
  }

  @keyframes pulse {
    0%, 100% { box-shadow: 0 0 20px rgba(74, 222, 128, 0.3); }
    50%      { box-shadow: 0 0 50px rgba(74, 222, 128, 0.6); }
  }

  .price-block .label {
    font-size: 1rem;
    color: #94a3b8;
    text-transform: uppercase;
    letter-spacing: 3px;
  }

  .price-block .price {
    font-size: clamp(3rem, 10vw, 5.5rem);
    font-weight: 900;
    color: #4ade80;
    line-height: 1;
    margin: 10px 0;
    text-shadow: 0 0 30px rgba(74, 222, 128, 0.5);
  }

  .price-block .note {
    color: #cbd5e1;
    font-size: 0.95rem;
    margin-top: 10px;
  }

  .cta {
    display: block;
    text-align: center;
    margin: 40px auto;
    padding: 22px 50px;
    font-size: 1.3rem;
    font-weight: 800;
    text-transform: uppercase;
    letter-spacing: 2px;
    background: linear-gradient(90deg, #4ade80, #22c55e);
    color: #0f0c29;
    border: none;
    border-radius: 50px;
    cursor: pointer;
    text-decoration: none;
    max-width: 500px;
    transition: transform 0.2s, box-shadow 0.2s;
    box-shadow: 0 8px 30px rgba(74, 222, 128, 0.4);
  }

  .cta:hover {
    transform: scale(1.05);
    box-shadow: 0 12px 45px rgba(74, 222, 128, 0.7);
  }

  .steps {
    background: rgba(255, 255, 255, 0.04);
    border-radius: 16px;
    padding: 30px 25px;
    margin: 40px 0;
    border: 1px solid rgba(255, 255, 255, 0.1);
  }

  .steps h2 {
    color: #60a5fa;
    margin-bottom: 20px;
    font-size: 1.4rem;
  }

  .steps ol {
    list-style: none;
    counter-reset: step;
  }

  .steps li {
    counter-increment: step;
    position: relative;
    padding: 12px 0 12px 55px;
    color: #cbd5e1;
    line-height: 1.5;
    border-bottom: 1px solid rgba(255, 255, 255, 0.08);
  }

  .steps li:last-child { border-bottom: none; }

  .steps li::before {
    content: counter(step);
    position: absolute;
    left: 0;
    top: 10px;
    width: 34px;
    height: 34px;
    background: linear-gradient(135deg, #4ade80, #22c55e);
    color: #0f0c29;
    font-weight: 900;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
  }

  footer {
    text-align: center;
    color: #64748b;
    padding: 40px 20px;
    font-size: 0.9rem;
  }

  footer a {
    color: #4ade80;
    text-decoration: none;
  }
</style>
</head>
<body>
<div class="container">

  <header>
    <h1>Выживи со мной</h1>
    <p class="subtitle">Приватный SMP сервер · Только свои · Без читеров</p>
  </header>

  <div class="cards">
    <div class="card">
      <div class="icon">🛡️</div>
      <h3>Без гриферов</h3>
      <p>Никаких случайных людей. Только друзья и проверенные игроки. Твой дом не тронут.</p>
    </div>
    <div class="card">
      <div class="icon">⚔️</div>
      <h3>Честное выживание</h3>
      <p>Никакого креатива для всех. Ресурсы добываем руками, строим сообща, воюем по-взрослому.</p>
    </div>
    <div class="card">
      <div class="icon">🏰</div>
      <h3>Твоя история</h3>
      <p>Строй замок, ферму или подземелье. Никто не снесёт. Всё, что построишь — останется.</p>
    </div>
    <div class="card">
      <div class="icon">⚡</div>
      <h3>Без лагов</h3>
      <p>Мощный хостинг, стабильный тик-рейт, античит. Играем в удовольствие, а не через боль.</p>
    </div>
  </div>

  <div class="price-block">
    <div class="label">Взнос за участие</div>
    <div class="price">50 ₽</div>
    <div class="note">Символическая сумма, которая идёт на оплату хостинга и защиту сервера</div>
  </div>

  <a href="https://t.me/ВАШ_НИК" class="cta" target="_blank">Хочу играть!</a>

  <div class="steps">
    <h2>Как попасть на сервер</h2>
    <ol>
      <li>Напиши мне в личку «Хочу в игру»</li>
      <li>Переведи 50 ₽ (реквизиты скину в личке)</li>
      <li>Получи IP сервера и доступ в белый список</li>
      <li>Заходи в игру — и начинай свою легенду!</li>
    </ol>
  </div>

  <footer>
    Не тяни — пока ты думаешь, кто-то уже строит свой замок 🏗️<br>
    Вопросы: <a href="https://t.me/ВАШ_НИК">@ВАШ_НИК</a>
  </footer>

</div>
</body>
</html>
