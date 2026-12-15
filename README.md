<!DOCTYPE html>
<html lang="zh-TW">
<head>
<meta charset="UTF-8">
<title>雙人手速大對決：空白鍵 vs 滑鼠</title>
<style>
  body {
    margin: 0;
    background-color: #1a1a1a;
    color: white;
    font-family: 'Microsoft JhengHei', sans-serif;
    display: flex;
    flex-direction: column;
    align-items: center;
    user-select: none;
  }
  h2 { margin: 15px 0 5px 0; }
  .subtitle { color: #ccc; margin-bottom: 15px; font-size: 15px; }

  /* 遊戲主畫面與背景設定 */
  #game-screen {
    position: relative;
    width: 850px;
    height: 460px;
    border: 4px solid #fff;
    border-radius: 10px;
    overflow: hidden;
    cursor: pointer;
    background: linear-gradient(to bottom, #2c3e50, #34495e);
    background-image: url('bg.png');
    background-size: cover;
    background-position: center;
  }

  /* 雙方血條區域 */
  .hud-top {
    display: flex;
    justify-content: space-between;
    padding: 20px 30px;
  }
  .player-box { width: 350px; }
  .hp-text {
    font-size: 20px;
    font-weight: bold;
    margin-bottom: 5px;
    text-shadow: 2px 2px 3px #000;
    display: flex;
    justify-content: space-between;
  }
  .hp-bar-bg {
    width: 100%;
    height: 25px;
    background-color: #333;
    border: 3px solid #fff;
    border-radius: 12px;
    overflow: hidden;
  }
  #p1-hp-bar {
    width: 100%;
    height: 100%;
    background-color: #3498db;
    transition: width 0.08s;
  }
  #p2-hp-bar {
    width: 100%;
    height: 100%;
    background-color: #e74c3c;
    transition: width 0.08s;
    float: right;
  }
  .stats-row {
    margin-top: 8px;
    display: flex;
    justify-content: space-between;
    font-size: 16px;
    font-weight: bold;
    text-shadow: 1px 1px 3px #000;
  }
  .combo-badge { color: #f1c40f; }
  .total-badge { color: #2ecc71; }

  /* 角色圖片設定 */
  .character {
    position: absolute;
    bottom: 40px;
    width: 160px;
    height: 160px;
    object-fit: contain;
    transition: transform 0.05s;
    pointer-events: none;
  }
  #p1-char {
    left: 160px;
    background-color: rgba(52, 152, 219, 0.6);
  }
  #p2-char {
    right: 160px;
    background-color: rgba(231, 76, 60, 0.6);
  }

  /* 大招與回血特效提示 */
  #ult-banner {
    position: absolute;
    top: 40%;
    left: 50%;
    transform: translate(-50%, -50%);
    font-size: 48px;
    font-weight: bold;
    color: #ffeb3b;
    text-shadow: 0 0 15px #ff0000, 3px 3px 0 #000;
    display: none;
    pointer-events: none;
    white-space: nowrap;
    z-index: 5;
  }
  #heal-banner {
    position: absolute;
    top: 26%;
    left: 50%;
    transform: translate(-50%, -50%);
    font-size: 36px;
    font-weight: bold;
    color: #2ecc71;
    text-shadow: 0 0 12px #000, 2px 2px 0 #000;
    display: none;
    pointer-events: none;
    white-space: nowrap;
    z-index: 6;
  }

  /* 結算畫面遮罩 */
  #game-over {
    position: absolute;
    inset: 0;
    background: rgba(0, 0, 0, 0.85);
    display: none;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    z-index: 10;
  }
  #winner-text { font-size: 48px; font-weight: bold; color: #f1c40f; margin-bottom: 20px; }
  button {
    padding: 12px 30px;
    font-size: 20px;
    font-weight: bold;
    border: none;
    border-radius: 8px;
    background-color: #2ecc71;
    color: white;
    cursor: pointer;
  }
  button:hover { background-color: #27ae60; }
</style>
</head>
<body>

  <h2>⚔️ 雙人手速大對決 (HP 150) ⚔️</h2>
  <div class="subtitle">【1P 藍方】狂按 <b>空白鍵</b> ｜ 【2P 紅方】狂點 <b>滑鼠左鍵</b>（20下大招 / 先達100下回15血！）</div>

  <div id="game-screen" oncontextmenu="return false;">
    <!-- 頂部血量與連擊數 -->
    <div class="hud-top">
      <div class="player-box">
        <div class="hp-text"><span>1P (空白鍵)</span><span id="p1-hp-num">150 / 150</span></div>
        <div class="hp-bar-bg"><div id="p1-hp-bar"></div></div>
        <div class="stats-row">
          <span class="combo-badge" id="p1-combo">大招蓄力: 0 / 20</span>
          <span class="total-badge" id="p1-total">累計: 0 / 100</span>
        </div>
      </div>

      <div class="player-box" style="text-align: right;">
        <div class="hp-text"><span id="p2-hp-num">150 / 150</span><span>2P (滑鼠左鍵)</span></div>
        <div class="hp-bar-bg"><div id="p2-hp-bar"></div></div>
        <div class="stats-row">
          <span class="total-badge" id="p2-total">累計: 0 / 100</span>
          <span class="combo-badge" id="p2-combo">大招蓄力: 0 / 20</span>
        </div>
      </div>
    </div>

    <!-- 雙人角色圖片 -->
    <img id="p1-char" class="character" src="p1_idle.png" alt="1P角色">
    <img id="p2-char" class="character" src="p2_idle.png" alt="2P角色">

    <!-- 特效提示字 -->
    <div id="heal-banner">💚 搶先100連擊！回復 15 滴血！</div>
    <div id="ult-banner">必殺大招！！</div>

    <!-- 勝負結算畫面 -->
    <div id="game-over">
      <div id="winner-text">1P 獲勝！</div>
      <button onclick="resetGame()">再戰一局</button>
    </div>
  </div>

<script>
  const MAX_HP = 150;
  let p1Hp = MAX_HP;
  let p2Hp = MAX_HP;
  let p1Combo = 0;
  let p2Combo = 0;
  let p1TotalClicks = 0;      // 1P 總按鍵次數
  let p2TotalClicks = 0;      // 2P 總按鍵次數
  let first100Claimed = false; // 記錄本局是否已有人搶先達成 100 下

  let isSpaceDown = false;
  let isGameOver = false;

  const gameScreen = document.getElementById('game-screen');
  const p1Char = document.getElementById('p1-char');
  const p2Char = document.getElementById('p2-char');
  const ultBanner = document.getElementById('ult-banner');
  const healBanner = document.getElementById('heal-banner');

  // 1P 偵測空白鍵
  window.addEventListener('keydown', (e) => {
    if (e.code === 'Space') {
      e.preventDefault();
      if (!isSpaceDown && !isGameOver) {
        isSpaceDown = true;
        attack(1);
      }
    }
  });

  window.addEventListener('keyup', (e) => {
    if (e.code === 'Space') {
      isSpaceDown = false;
      p1Char.src = 'p1_idle.png';
      p1Char.style.transform = 'translateX(0)';
    }
  });

  // 2P 偵測滑鼠左鍵
  gameScreen.addEventListener('mousedown', (e) => {
    if (e.button === 0 && !isGameOver) {
      attack(2);
    }
  });

  window.addEventListener('mouseup', (e) => {
    if (e.button === 0) {
      p2Char.src = 'p2_idle.png';
      p2Char.style.transform = 'translateX(0)';
    }
  });

  // 攻擊、大招與 100 下回血判定
  function attack(player) {
    if (player === 1) {
      p1Combo++;
      p1TotalClicks++;
      p1Char.src = 'p1_atk.png';
      p1Char.style.transform = 'translateX(40px) scale(1.1)';

      // 檢查是否搶先達到 100 下
      if (!first100Claimed && p1TotalClicks >= 100) {
        first100Claimed = true;
        p1Hp = Math.min(MAX_HP, p1Hp + 15);
        showHeal('💚 1P 搶先達100下！回復 15 滴血！');
      }

      // 檢查 20 下大招
      if (p1Combo >= 20) {
        p2Hp -= 25;
        p1Combo = 0;
        showUlt('🔵 1P 究極奧義！！(-25)');
      } else {
        p2Hp -= 2;
      }

    } else {
      p2Combo++;
      p2TotalClicks++;
      p2Char.src = 'p2_atk.png';
      p2Char.style.transform = 'translateX(-40px) scale(1.1)';

      // 檢查是否搶先達到 100 下
      if (!first100Claimed && p2TotalClicks >= 100) {
        first100Claimed = true;
        p2Hp = Math.min(MAX_HP, p2Hp + 15);
        showHeal('💚 2P 搶先達100下！回復 15 滴血！');
      }

      // 檢查 20 下大招
      if (p2Combo >= 20) {
        p1Hp -= 25;
        p2Combo = 0;
        showUlt('🔴 2P 毀滅重擊！！(-25)');
      } else {
        p1Hp -= 2;
      }
    }
    updateUI();
  }

  // 顯示大招特效
  function showUlt(text) {
    ultBanner.innerText = text;
    ultBanner.style.display = 'block';
    gameScreen.style.transform = 'translateY(8px)';
    setTimeout(() => {
      ultBanner.style.display = 'none';
      gameScreen.style.transform = 'translateY(0)';
    }, 350);
  }

  // 顯示回血特效
  function showHeal(text) {
    healBanner.innerText = text;
    healBanner.style.display = 'block';
    setTimeout(() => {
      healBanner.style.display = 'none';
    }, 1200);
  }

  // 更新介面與勝負判斷
  function updateUI() {
    p1Hp = Math.max(0, p1Hp);
    p2Hp = Math.max(0, p2Hp);

    document.getElementById('p1-hp-num').innerText = `${p1Hp} / ${MAX_HP}`;
    document.getElementById('p2-hp-num').innerText = `${p2Hp} / ${MAX_HP}`;
    document.getElementById('p1-hp-bar').style.width = (p1Hp / MAX_HP * 100) + '%';
    document.getElementById('p2-hp-bar').style.width = (p2Hp / MAX_HP * 100) + '%';

    document.getElementById('p1-combo').innerText = `大招蓄力: ${p1Combo} / 20`;
    document.getElementById('p2-combo').innerText = `大招蓄力: ${p2Combo} / 20`;

    // 更新 100 下進度顯示
    if (first100Claimed) {
      document.getElementById('p1-total').innerText = `累計: ${p1TotalClicks} (已搶完)`;
      document.getElementById('p2-total').innerText = `累計: ${p2TotalClicks} (已搶完)`;
    } else {
      document.getElementById('p1-total').innerText = `累計: ${p1TotalClicks} / 100`;
      document.getElementById('p2-total').innerText = `累計: ${p2TotalClicks} / 100`;
    }

    if (p1Hp <= 0 || p2Hp <= 0) {
      isGameOver = true;
      document.getElementById('game-over').style.display = 'flex';
      document.getElementById('winner-text').innerText = p1Hp > 0 ? '🏆 1P (空白鍵) 獲勝！' : '🏆 2P (滑鼠) 獲勝！';
    }
  }

  // 重新開始遊戲
  function resetGame() {
    p1Hp = MAX_HP;
    p2Hp = MAX_HP;
    p1Combo = 0;
    p2Combo = 0;
    p1TotalClicks = 0;
    p2TotalClicks = 0;
    first100Claimed = false;
    isGameOver = false;
    document.getElementById('game-over').style.display = 'none';
    updateUI();
  }
</script>
</body>
</html>
