<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=yes">
  <title>Идиль Решетникова · Квантовый нумеролог</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: system-ui, -apple-system, 'Segoe UI', Roboto, 'Helvetica Neue', sans-serif;
    }

    body {
      background-color: #faf3ea;
      color: #4a3728;
      line-height: 1.5;
      padding: 0 0 40px;
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
    }

    .container {
      max-width: 480px;
      width: 100%;
      padding: 0 18px;
      margin: 0 auto;
    }

    /* Фото и кнопка */
    .hero {
      display: flex;
      flex-direction: column;
      align-items: center;
      margin-top: 24px;
      margin-bottom: 36px;
    }

    .photo-wrapper {
      width: 140px;
      height: 140px;
      border-radius: 50%;
      background: #d9c6b0;
      display: flex;
      align-items: center;
      justify-content: center;
      overflow: hidden;
      box-shadow: 0 8px 20px rgba(90, 60, 40, 0.15);
      border: 3px solid #b8a28e;
      margin-bottom: 20px;
    }

    .photo-wrapper img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      display: block;
    }

    .photo-placeholder {
      font-size: 48px;
      color: #7a5e4a;
      opacity: 0.7;
    }

    .hero-name {
      font-size: 1.5rem;
      font-weight: 600;
      color: #4e3a2b;
      text-align: center;
      margin-bottom: 8px;
      letter-spacing: 0.3px;
    }

    .hero-subtitle {
      font-size: 0.95rem;
      color: #7a6452;
      text-align: center;
      margin-bottom: 20px;
      max-width: 340px;
      line-height: 1.5;
    }

    .btn-write {
      display: inline-block;
      background-color: #8b6f55;
      color: #fef9f2;
      font-size: 1.4rem;
      font-weight: 600;
      padding: 16px 48px;
      border-radius: 60px;
      text-decoration: none;
      letter-spacing: 0.5px;
      box-shadow: 0 8px 16px rgba(110, 70, 40, 0.25);
      transition: background 0.2s, transform 0.1s;
      border: 1px solid #a5866b;
      width: 100%;
      text-align: center;
      max-width: 280px;
    }

    .btn-write:hover,
    .btn-write:active {
      background-color: #6f5742;
      transform: scale(0.98);
    }

    /* Заголовки разделов */
    .section-title {
      font-size: 1.6rem;
      font-weight: 500;
      color: #5b4636;
      margin-bottom: 18px;
      letter-spacing: -0.3px;
      border-left: 5px solid #b3927a;
      padding-left: 16px;
    }

    /* Текстовые блоки */
    .text-block {
      background-color: #f5ede3;
      border-radius: 24px;
      padding: 22px 20px;
      margin-bottom: 32px;
      border: 1px solid #e3d5c7;
      box-shadow: 0 4px 10px rgba(140, 110, 80, 0.08);
    }

    .text-block p {
      font-size: 0.98rem;
      color: #4a3728;
      margin-bottom: 14px;
    }

    .text-block p:last-child {
      margin-bottom: 0;
    }

    .text-block strong {
      color: #6b4f39;
    }

    /* Мини-услуги по цифрам */
    .mini-services {
      display: flex;
      flex-direction: column;
      gap: 16px;
      margin-bottom: 48px;
    }

    .mini-card {
      background-color: #f5ede3;
      border-radius: 24px;
      padding: 20px;
      box-shadow: 0 4px 10px rgba(140, 110, 80, 0.08);
      border: 1px solid #e3d5c7;
      transition: box-shadow 0.2s;
    }

    .mini-card:hover {
      box-shadow: 0 8px 18px rgba(140, 110, 80, 0.12);
    }

    .mini-card-header {
      display: flex;
      justify-content: space-between;
      align-items: baseline;
      margin-bottom: 10px;
      gap: 12px;
      flex-wrap: wrap;
    }

    .mini-card-name {
      font-size: 1.25rem;
      font-weight: 600;
      color: #4e3a2b;
    }

    .mini-card-price {
      font-size: 1.5rem;
      font-weight: 700;
      color: #8b6b4b;
      white-space: nowrap;
    }

    .mini-card-desc {
      font-size: 0.95rem;
      color: #6c5b4b;
      opacity: 0.9;
    }

    /* Услуги (карточки) */
    .services-grid {
      display: flex;
      flex-direction: column;
      gap: 16px;
      margin-bottom: 48px;
    }

    .service-card {
      background-color: #f5ede3;
      border-radius: 24px;
      padding: 20px 20px;
      box-shadow: 0 4px 10px rgba(140, 110, 80, 0.08);
      border: 1px solid #e3d5c7;
      transition: box-shadow 0.2s;
    }

    .service-card:hover {
      box-shadow: 0 8px 18px rgba(140, 110, 80, 0.12);
    }

    .service-name {
      font-size: 1.3rem;
      font-weight: 600;
      color: #4e3a2b;
      margin-bottom: 6px;
    }

    .service-price {
      font-size: 1.5rem;
      font-weight: 700;
      color: #8b6b4b;
      margin: 10px 0 6px;
    }

    .service-desc {
      font-size: 0.95rem;
      color: #6c5b4b;
      opacity: 0.9;
    }

    /* Блок бесплатной консультации / канала */
    .channel-block {
      background-color: #e8dbcd;
      border-radius: 28px;
      padding: 22px 20px;
      margin-bottom: 32px;
      border: 1px solid #cbb7a4;
      text-align: center;
    }

    .channel-block p {
      font-size: 0.98rem;
      color: #3f2e21;
      margin-bottom: 16px;
    }

    .channel-link {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 10px;
      background: #fffaf3;
      color: #4f3a2a;
      text-decoration: none;
      font-size: 1.1rem;
      font-weight: 500;
      padding: 12px 28px;
      border-radius: 50px;
      border: 1px solid #c2ad98;
      box-shadow: 0 3px 8px rgba(110, 80, 50, 0.08);
      transition: background 0.2s, box-shadow 0.2s;
    }

    .channel-link:hover,
    .channel-link:active {
      background: #efe3d7;
      box-shadow: 0 6px 14px rgba(110, 80, 50, 0.15);
    }

    /* Отзывы */
    .reviews {
      margin-bottom: 48px;
    }

    .review-item {
      background: #f5ede3;
      border-radius: 24px;
      padding: 20px;
      margin-bottom: 16px;
      border: 1px solid #e3d5c7;
      box-shadow: 0 4px 8px rgba(120, 90, 60, 0.05);
    }

    .review-text {
      font-style: italic;
      font-size: 1rem;
      color: #4a3728;
      margin-bottom: 10px;
      line-height: 1.6;
    }

    .review-author {
      font-weight: 600;
      color: #7a5e44;
      font-size: 0.95rem;
      text-align: right;
      display: block;
    }

    /* Контакты */
    .contacts {
      background-color: #e8dbcd;
      border-radius: 36px;
      padding: 28px 22px;
      margin: 20px 0 30px;
      text-align: center;
      border: 1px solid #cbb7a4;
    }

    .contacts h2 {
      font-size: 1.6rem;
      font-weight: 500;
      color: #3f2e21;
      margin-bottom: 24px;
    }

    .contact-row {
      display: flex;
      flex-direction: column;
      gap: 18px;
      align-items: center;
    }

    .contact-link {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 10px;
      background: #fffaf3;
      color: #4f3a2a;
      text-decoration: none;
      font-size: 1.25rem;
      font-weight: 500;
      padding: 14px 24px;
      border-radius: 50px;
      width: 100%;
      max-width: 320px;
      transition: background 0.2s, box-shadow 0.2s;
      border: 1px solid #c2ad98;
      box-shadow: 0 3px 8px rgba(110, 80, 50, 0.08);
    }

    .contact-link:hover,
    .contact-link:active {
      background: #efe3d7;
      box-shadow: 0 6px 14px rgba(110, 80, 50, 0.15);
    }

    .contact-link span {
      font-size: 1.6rem;
      line-height: 1;
    }

    /* Дополнительная приписка */
    .footer-note {
      text-align: center;
      font-size: 0.85rem;
      color: #8e7b6a;
      margin-top: 24px;
      padding: 0 18px;
    }

    /* Адаптация для очень маленьких экранов */
    @media (max-width: 380px) {
      .btn-write {
        font-size: 1.2rem;
        padding: 14px 32px;
      }
      .service-price,
      .mini-card-price {
        font-size: 1.3rem;
      }
      .mini-card-header {
        flex-direction: column;
        align-items: flex-start;
        gap: 4px;
      }
      .hero-name {
        font-size: 1.3rem;
      }
    }
  </style>
</head>
<body>
  <div class="container">
    <!-- Фото + кнопка -->
    <section class="hero">
      <div class="photo-wrapper">
        <img src="https://images.unsplash.com/photo-1544005313-94ddf0286df2?w=300&auto=format&fit=crop&q=80"
             alt="Идиль Решетникова"
             style="object-fit: cover;"
             onerror="this.style.display='none'; this.parentNode.querySelector('.photo-placeholder').style.display='block';">
        <div class="photo-placeholder" style="display: none;">🧑‍🔮</div>
      </div>
      <div class="hero-name">Идиль Решетникова</div>
      <p class="hero-subtitle">Нумеролог, цифровой практик · ваш персональный проводник в мир чисел · чакролог, литотерапевт</p>
      <a href="#contact" class="btn-write">Написать</a>
    </section>

    <!-- Что такое квантовая нумерология -->
    <h2 class="section-title">Что такое квантовая нумерология</h2>
    <div class="text-block">
      <p>Квантовая нумерология — это подход, в котором числа рассматриваются как <strong>энергетические настройки</strong>, а не просто как абстрактные символы. Если квантовая психология говорит, что реальность строится из наших мыслей, то квантовая нумерология добавляет: окружающие нас числа — номер телефона, дата рождения, код — тоже настраивают нас на определённые энергии.</p>
      <p>В отличие от классической нумерологии, которая работает с цифрами от 1 до 9, здесь анализируются и двузначные, и трёхзначные числа, а также <strong>энергия слова</strong>, переведённого в числовой эквивалент. Это позволяет увидеть, какие вибрации вы усиливаете, когда пользуетесь тем или иным номером, логином или даже именем.</p>
    </div>

    <!-- Обо мне -->
    <h2 class="section-title">Обо мне</h2>
    <div class="text-block">
      <p>Меня зовут <strong>Идиль Решетникова</strong>. Я нумеролог, цифровой практик, чакролог и литотерапевт. Моя задача — помочь вам увидеть, как числа вокруг вас влияют на здоровье, финансы и отношения, и мягко скорректировать те из них, которые работают не на вас.</p>
      <p>Я рассчитываю личность по дате рождения и ФИО, рассказываю о вас по номеру телефона и автомобиля, подсказываю, какие энергии усиливают ваши логины, пароли и пин-коды. После расчётов помогаю компенсировать негативные влияния через подбор подходящих кодов и, при желании, личного ресурсного номера телефона.</p>
    </div>

    <!-- Бесплатная консультация / канал -->
    <div class="channel-block">
      <p>На моём канале по кнопке ниже можно посмотреть ежедневные прогнозы, подробности об услугах и цифровые коды на все случаи жизни. А также получить <strong>бесплатную консультацию</strong>.</p>
      <a href="https://t.me/quantum_numerolog" target="_blank" rel="noopener noreferrer" class="channel-link">
        <span>✈️</span> Перейти в канал
      </a>
    </div>

    <!-- Мини-услуги по цифрам -->
    <h2 class="section-title">Цифровая психология</h2>
    <div class="mini-services">
      <div class="mini-card">
        <div class="mini-card-header">
          <span class="mini-card-name">Телефон</span>
          <span class="mini-card-price">1 399 ₽</span>
        </div>
        <div class="mini-card-desc">Главный энергоэлемент, который мы держим в руках чаще, чем своё имя. Расчёт по номеру телефона.</div>
      </div>
      <div class="mini-card">
        <div class="mini-card-header">
          <span class="mini-card-name">ФИО</span>
          <span class="mini-card-price">545 ₽</span>
        </div>
        <div class="mini-card-desc">Материальная часть личности: показывает способность проявляться и реализоваться.</div>
      </div>
      <div class="mini-card">
        <div class="mini-card-header">
          <span class="mini-card-name">Дата рождения</span>
          <span class="mini-card-price">545 ₽</span>
        </div>
        <div class="mini-card-desc">Характер и духовная часть личности. Базовый расчёт, дающий много информации.</div>
      </div>
    </div>

    <!-- Услуги -->
    <h2 class="section-title">Мои услуги и цены</h2>
    <div class="services-grid">
      <div class="service-card">
        <div class="service-name">Квантовый нумерологический разбор</div>
        <div class="service-price">7 500 ₽</div>
        <div class="service-desc">Расчёт матрицы судьбы, личных кодов и квантовых вибраций. Подробный PDF-отчёт.</div>
      </div>
      <div class="service-card">
        <div class="service-name">Гармонизация даты рождения</div>
        <div class="service-price">4 200 ₽</div>
        <div class="service-desc">Подбор благоприятных чисел, коррекция негативных программ через нумерологические ключи.</div>
      </div>
      <div class="service-card">
        <div class="service-name">Квантовый прогноз на год</div>
        <div class="service-price">5 800 ₽</div>
        <div class="service-desc">Персональный календарь энергий, точек роста и периодов затишья.</div>
      </div>
      <div class="service-card">
        <div class="service-name">Чакрология и литотерапия</div>
        <div class="service-price">от 3 500 ₽</div>
        <div class="service-desc">Дополнительные инструменты коррекции реальности: работа с чакрами и подбор камней.</div>
      </div>
    </div>

    <!-- Мини-курсы -->
    <h2 class="section-title">Мои мини-курсы</h2>
    <div class="text-block">
      <p>Обучающие мини-курсы по квантовой нумерологии, цифровым кодам и работе с энергиями чисел. Подробности и даты стартов — в Telegram-канале.</p>
      <p><strong>Следите за анонсами</strong> — там же публикуются ежедневные прогнозы и бесплатные материалы.</p>
    </div>

    <!-- Отзывы -->
    <h2 class="section-title">Отзывы клиентов</h2>
    <div class="reviews">
      <div class="review-item">
        <div class="review-text">«После разбора я впервые поняла, откуда берутся мои повторяющиеся сценарии. Квантовая нумерология работает мягко, но точно. Рекомендую!»</div>
        <span class="review-author">— Анна, 34 года</span>
      </div>
      <div class="review-item">
        <div class="review-text">«Очень необычный подход. Цифры заиграли новыми красками. Прогноз на год сбывается на 90%, особенно в части финансов».</div>
        <span class="review-author">— Дмитрий, 41 год</span>
      </div>
      <div class="review-item">
        <div class="review-text">«Была на консультации по дате рождения. Получила конкретные рекомендации, а не просто общие слова. Атмосфера теплая, всё по делу».</div>
        <span class="review-author">— Екатерина, 29 лет</span>
      </div>
    </div>

    <!-- Контакты -->
    <div class="contacts" id="contact">
      <h2>Записаться</h2>
      <div class="contact-row">
        <a href="tel:+79991234567" class="contact-link">
          <span>📞</span> +7 (999) 123-45-67
        </a>
        <a href="https://t.me/quantum_numerolog" target="_blank" rel="noopener noreferrer" class="contact-link">
          <span>✈️</span> @quantum_numerolog
        </a>
      </div>
    </div>

    <div class="footer-note">
      Квантовая нумерология · чакрология · литотерапия · индивидуальный подход · онлайн-консультации
    </div>
  </div>
</body>
</html>
