<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>趣味中文跟读练习</title>
  <link href="https://fonts.googleapis.com/css2?family=Ma+Shan+Zheng&family=Noto+Sans+SC:wght@400;700&display=swap" rel="stylesheet">
  <style>
    :root {
      --sky: #fef9f0;
      --cloud: #ffffff;
      --peach: #ffb347;
      --coral: #ff7043;
      --mint: #4caf8a;
      --mint-dark: #388e6a;
      --lavender: #9c77d4;
      --lavender-dark: #7b5bbb;
      --text: #3a2e2e;
      --soft: #a09090;
      --card-shadow: 0 8px 32px rgba(60,30,10,0.10);
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      background: var(--sky);
      font-family: 'Noto Sans SC', sans-serif;
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      padding: 24px 16px;
      background-image:
        radial-gradient(circle at 10% 20%, #ffe0b2 0%, transparent 40%),
        radial-gradient(circle at 85% 80%, #e8f5e9 0%, transparent 40%),
        radial-gradient(circle at 50% 50%, #fce4ec 0%, transparent 60%);
    }

    /* 启动遮罩：解决浏览器发声权限问题 */
    #welcome-shield {
      position: fixed; inset: 0; background: var(--peach); z-index: 100;
      display: flex; flex-direction: column; align-items: center; justify-content: center;
      color: white; cursor: pointer; transition: opacity 0.5s;
    }

    /* 漂浮装饰 */
    .deco {
      position: fixed; font-size: 2.2rem; opacity: 0.18; pointer-events: none;
      animation: float 6s ease-in-out infinite;
    }
    .deco:nth-child(1) { top: 8%; left: 5%; animation-delay: 0s; }
    .deco:nth-child(2) { top: 15%; right: 6%; animation-delay: 1.5s; }
    .deco:nth-child(3) { bottom: 10%; left: 8%; animation-delay: 3s; }
    .deco:nth-child(4) { bottom: 18%; right: 5%; animation-delay: 4.5s; }
    @keyframes float {
      0%, 100% { transform: translateY(0) rotate(0deg); }
      50% { transform: translateY(-14px) rotate(8deg); }
    }

    .card {
      background: var(--cloud); border-radius: 28px; box-shadow: var(--card-shadow);
      padding: 36px 32px 32px; max-width: 520px; width: 100%; text-align: center;
      position: relative; z-index: 10;
    }

    .progress-wrap { display: flex; gap: 8px; justify-content: center; margin-bottom: 24px; }
    .progress-dot { width: 10px; height: 10px; border-radius: 50%; background: #e0d8d0; transition: all 0.3s; }
    .progress-dot.active { background: var(--peach); transform: scale(1.3); }
    .progress-dot.done { background: var(--mint); }

    #question-wrap { margin-bottom: 28px; }
    #question { font-family: 'Ma Shan Zheng', cursive; font-size: 2.2rem; color: var(--text); line-height: 1.4; }
    
    .speak-q-btn {
      background: #fff3e0; border: none; cursor: pointer; font-size: 1.4rem;
      margin-left: 10px; padding: 5px 10px; border-radius: 12px; transition: 0.2s;
    }
    .speak-q-btn:hover { transform: scale(1.1); }

    .answers { display: flex; flex-direction: column; gap: 14px; margin-bottom: 24px; }
    .answer-btn {
      font-family: 'Ma Shan Zheng', cursive; font-size: 1.6rem; padding: 16px;
      border-radius: 16px; border: 2.5px solid transparent; cursor: pointer;
      background: #f7f2ec; color: var(--text); transition: 0.2s;
    }
    .answer-btn.selected {
      background: var(--mint); color: white; border-color: var(--mint-dark);
      box-shadow: 0 6px 20px rgba(76,175,138,0.3);
    }

    #result { min-height: 2em; font-size: 1.2rem; font-weight: 700; margin-bottom: 20px; color: var(--mint-dark); }

    .controls { display: flex; gap: 12px; justify-content: center; }
    .ctrl-btn {
      font-family: 'Noto Sans SC', sans-serif; font-weight: 700; padding: 12px 24px;
      border-radius: 12px; border: none; cursor: pointer; transition: 0.2s;
    }
    .btn-next { background: linear-gradient(135deg, var(--peach), var(--coral)); color: white; }
    
    /* 朗读时的动画 */
    .reading-anim { animation: pulse-border 1.5s infinite; }
    @keyframes pulse-border {
      0% { box-shadow: 0 0 0 0px rgba(76,175,138,0.4); }
      100% { box-shadow: 0 0 0 15px rgba(76,175,138,0); }
    }
  </style>
</head>
<body>

  <div id="welcome-shield" onclick="unlockAudio()">
    <span style="font-size: 4rem;">点击开始练习</span>
    <p>Click to activate sound</p>
  </div>

  <div class="deco">🌸</div><div class="deco">⭐</div>
  <div class="deco">🐼</div><div class="deco">🌈</div>

  <div class="card">
    <div class="progress-wrap" id="progress"></div>

    <div id="question-wrap">
      <span id="question"></span>
      <button class="speak-q-btn" onclick="speakQuestion()">🔊</button>
    </div>

    <div class="answers" id="answer-container"></div>

    <p id="result"></p>

    <div class="controls">
      <button class="ctrl-btn btn-next" onclick="nextLesson()">下一句 →</button>
    </div>
  </div>

  <footer style="margin-top:20px; color:var(--soft); font-size:0.8rem;">
    点读练习 · 陪伴孩子快乐学中文
  </footer>

  <script>
    const lessonData = [
      { q: "你饿了吗？", a: ["我饿了", "我不饿"] },
      { q: "你想喝什么？", a: ["我想喝水", "我想喝牛奶"] },
      { q: "你开心吗？", a: ["我很开心", "我不开心"] },
      { q: "你叫什么名字？", a: ["我叫小明", "我叫小红"] },
      { q: "你住在哪里？", a: ["我住在Lawrence", "我住在Kansas"] }
    ];

    let currentIndex = 0;
    let synth = window.speechSynthesis;

    function unlockAudio() {
      // 激活语音权限
      const msg = new SpeechSynthesisUtterance("");
      synth.speak(msg);
      document.getElementById('welcome-shield').style.opacity = '0';
      setTimeout(() => {
        document.getElementById('welcome-shield').style.display = 'none';
        updateUI();
      }, 500);
    }

    function updateUI() {
      const current = lessonData[currentIndex];
      document.getElementById('question').textContent = current.q;
      
      // 生成进度点
      const prog = document.getElementById('progress');
      prog.innerHTML = lessonData.map((_, i) => 
        `<div class="progress-dot ${i === currentIndex ? 'active' : (i < currentIndex ? 'done' : '')}"></div>`
      ).join('');

      // 生成答案按钮
      const container = document.getElementById('answer-area'); // 纠正ID
      const ansDiv = document.getElementById('answer-container');
      ansDiv.innerHTML = '';
      current.a.forEach(text => {
        const btn = document.createElement('button');
        btn.className = 'answer-btn';
        btn.textContent = text;
        btn.onclick = () => handleChoice(text, btn);
        ansDiv.appendChild(btn);
      });
      
      document.getElementById('result').textContent = "";
      speakText(current.q);
    }

    function handleChoice(text, btn) {
      document.querySelectorAll('.answer-btn').forEach(b => b.classList.remove('selected', 'reading-anim'));
      btn.classList.add('selected', 'reading-anim');
      document.getElementById('result').textContent = `你说：${text} 🔊`;
      speakText(text, () => {
        btn.classList.remove('reading-anim');
        document.getElementById('result').textContent = `你说：${text} ✅`;
      });
    }

    function speakText(text, onEnd) {
      synth.cancel();
      const msg = new SpeechSynthesisUtterance(text);
      msg.lang = 'zh-CN';
      msg.rate = 0.85;
      
      // 自动选好声音
      const voices = synth.getVoices();
      msg.voice = voices.find(v => v.lang === 'zh-CN') || voices.find(v => v.lang.includes('zh'));
      
      if(onEnd) msg.onend = onEnd;
      synth.speak(msg);
    }

    function speakQuestion() {
      speakText(lessonData[currentIndex].q);
    }

    function nextLesson() {
      currentIndex = (currentIndex + 1) % lessonData.length;
      updateUI();
    }

    // 预热语音列表
    window.speechSynthesis.onvoiceschanged = () => synth.getVoices();
  </script>
</body>
</html>
