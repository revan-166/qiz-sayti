<!DOCTYPE html>
<html lang="az">
<head>
  <meta charset="UTF-8">
  <title>Xüsusi Sayt</title>
  <style>
    body {
      margin: 0;
      height: 100vh;
      background: linear-gradient(135deg, #ffdde1, #ee9ca7);
      display: flex;
      justify-content: center;
      align-items: center;
      flex-direction: column;
      font-family: 'Arial', sans-serif;
      color: white;
      overflow: hidden;
    }
    h1 {
      font-size: 2em;
      text-align: center;
      animation: fadeIn 3s ease-in-out forwards;
      opacity: 0;
    }
    h1:nth-child(2) { animation-delay: 3s; }
    h1:nth-child(3) { animation-delay: 6s; }
    h1:nth-child(4) { animation-delay: 9s; }
    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(30px); }
      to { opacity: 1; transform: translateY(0); }
    }
    .heart {
      position: absolute;
      width: 150px;
      height: 150px;
      background: red;
      transform: rotate(-45deg);
      animation: pulse 1.5s infinite;
    }
    .heart::before,
    .heart::after {
      content: "";
      position: absolute;
      width: 150px;
      height: 150px;
      background: red;
      border-radius: 50%;
    }
    .heart::before { top: -75px; left: 0; }
    .heart::after { left: 75px; top: 0; }
    @keyframes pulse {
      0% { transform: scale(1) rotate(-45deg); }
      50% { transform: scale(1.1) rotate(-45deg); }
      100% { transform: scale(1) rotate(-45deg); }
    }
  </style>
</head>
<body>
  <div class="heart"></div>

  <h1>Sən mənim üçün çox dəyərlisən ✨</h1>
  <h1>Sənin varlığın həyatımda özəldir 💫</h1>
  <h1>Həmişə hörmətlə yanaşıram 🤍</h1>
  <h1>Bu sayt sadəcə sənə özəl hazırlandı 🌹</h1>

  <!-- Musiqi -->
  <audio autoplay loop>
    <source src="https://www.soundhelix.com/examples/mp3/SoundHelix-Song-1.mp3" type="audio/mpeg">
    Sənin brauzerin audio dəstəkləmir.
  </audio>
</body>
</html>
