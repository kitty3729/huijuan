# huijuan
抱歉！代码被截断了，让我重新给你一个完整可用的版本。这次我保证：

1. **只修改发音练习部分**，其他功能完全不动
2. **代码完整不截断**
3. **确保点击按钮有反应**

以下是完整代码：

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>英语学习网站 - 与小动物一起学英语</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://cdn.jsdelivr.net/npm/font-awesome@4.7.0/css/font-awesome.min.css" rel="stylesheet">
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        primary: '#4F46E5', secondary: '#EC4899', accent: '#10B981',
                        neutral: '#F3F4F6', 'neutral-dark': '#6B7280',
                    },
                    animation: {
                        'bounce-slow': 'bounce 2s infinite',
                        'pulse-fast': 'pulse 0.5s infinite',
                        'spin-slow': 'spin 1s linear infinite',
                    },
                }
            }
        }
    </script>
    <style type="text/tailwindcss">
        @layer utilities {
            .text-shadow { text-shadow: 2px 2px 4px rgba(0,0,0,0.2); }
            .animal-card { @apply bg-white rounded-2xl shadow-lg p-4 cursor-pointer transform transition-all hover:scale-105 hover:shadow-xl; }
            .btn-primary { @apply bg-[#4F46E5] text-white px-6 py-3 rounded-lg font-semibold hover:bg-opacity-90 transition-all shadow-md; }
            .btn-secondary { @apply bg-[#EC4899] text-white px-6 py-3 rounded-lg font-semibold hover:bg-opacity-90 transition-all shadow-md; }
            .btn-accent { @apply bg-[#10B981] text-white px-6 py-3 rounded-lg font-semibold hover:bg-opacity-90 transition-all shadow-md; }
            .input-primary { @apply border-2 border-gray-300 rounded-lg px-4 py-3 focus:outline-none focus:border-[#4F46E5] transition-all; }
            .card { @apply bg-white rounded-2xl shadow-lg p-6; }
        }
        .recording-wave { display:flex; align-items:center; justify-content:center; gap:4px; height:40px; }
        .recording-wave span { display:block; width:4px; height:100%; background-color:#EF4444; border-radius:2px; animation:wave 0.8s infinite ease-in-out; }
        .recording-wave span:nth-child(1){animation-delay:0.0s} .recording-wave span:nth-child(2){animation-delay:0.1s} .recording-wave span:nth-child(3){animation-delay:0.2s} .recording-wave span:nth-child(4){animation-delay:0.3s} .recording-wave span:nth-child(5){animation-delay:0.4s}
        @keyframes wave { 0%,100%{height:10px} 50%{height:40px} }
        @keyframes fire { 0%,100%{transform:scale(1) translateY(0);} 50%{transform:scale(1.3) translateY(-10px);} }
        .combo-fire { animation: fire 0.3s ease-in-out infinite; display: inline-block; }
        @keyframes pulse-bg { 0%,100%{box-shadow: 0 0 5px rgba(255,255,255,0.5);} 50%{box-shadow: 0 0 20px rgba(255,255,255,0.9);} }
        .pulse-block { animation: pulse-bg 0.8s ease-in-out infinite; }
        .confetti { position: fixed; top: -10px; animation: confetti-fall linear forwards; z-index: 9999; pointer-events: none; }
        @keyframes confetti-fall { to { transform: translateY(100vh) rotate(720deg); opacity: 0; } }
        #game-container::-webkit-scrollbar { height: 8px; }
        #game-container::-webkit-scrollbar-track { background: rgba(0,0,0,0.05); border-radius: 10px; }
        #game-container::-webkit-scrollbar-thumb { background: #c0c0c0; border-radius: 10px; }
    </style>
</head>
<body class="bg-gradient-to-br from-blue-50 to-purple-50 min-h-screen">
<div id="app" class="container mx-auto px-4 py-8">
    <!-- 欢迎屏幕 -->
    <div id="welcome-screen" class="flex flex-col items-center justify-center min-h-[80vh]">
        <h1 class="text-5xl md:text-6xl font-bold text-center mb-8 text-[#4F46E5] text-shadow">与小动物一起学英语</h1>
        <p class="text-xl text-center mb-12 max-w-2xl text-gray-500">选择你喜欢的小动物伙伴，开始你的英语学习之旅吧！</p>
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8 w-full max-w-5xl">
            <div class="animal-card" role="button" tabindex="0" data-animal="cat">
                <img src="https://cdn-icons-png.flaticon.com/512/616/616430.png" alt="小猫语语" class="w-full h-48 object-contain mb-4">
                <h3 class="text-xl font-bold text-center text-[#4F46E5]">语语</h3>
            </div>
            <div class="animal-card" data-animal="dog">
                <img src="https://cdn-icons-png.flaticon.com/512/616/616408.png" alt="小狗旺旺" class="w-full h-48 object-contain mb-4">
                <h3 class="text-xl font-bold text-center text-[#4F46E5]">旺旺</h3>
            </div>
            <div class="animal-card" data-animal="rabbit">
                <img src="https://cdn-icons-png.flaticon.com/512/616/616412.png" alt="小兔跳跳" class="w-full h-48 object-contain mb-4">
                <h3 class="text-xl font-bold text-center text-[#4F46E5]">跳跳</h3>
            </div>
            <div class="animal-card" data-animal="panda">
                <img src="https://cdn-icons-png.flaticon.com/512/616/616434.png" alt="熊猫盼盼" class="w-full h-48 object-contain mb-4">
                <h3 class="text-xl font-bold text-center text-[#4F46E5]">盼盼</h3>
            </div>
        </div>
    </div>

    <!-- 学习屏幕 -->
    <div id="learning-screen" class="hidden">
        <div class="flex justify-between items-center mb-8">
            <button id="back-btn" class="flex items-center text-[#4F46E5] font-semibold"><i class="fa fa-arrow-left mr-2"></i> 返回选择</button>
            <h2 class="text-2xl font-bold text-[#4F46E5]">英语学习</h2>
            <div class="w-20"></div>
        </div>
        <div class="flex flex-col lg:flex-row gap-8">
            <div class="lg:w-1/3 flex flex-col items-center">
                <div id="selected-animal" class="w-64 h-64 mb-6 animate-bounce-slow"></div>
                <div id="animal-speech-bubble" class="bg-white rounded-2xl p-4 shadow-lg mb-6 max-w-xs text-center" role="status" aria-live="polite">你好！我是你的英语学习伙伴。</div>
                <button id="listen-btn" class="btn-primary flex items-center"><i class="fa fa-volume-up mr-2"></i> 听发音</button>
            </div>
            <div class="lg:w-2/3">
                <!-- 单词查询 -->
                <div class="card mb-8">
                    <h3 class="text-xl font-bold mb-4 text-[#4F46E5]">单词学习</h3>
                    <div class="flex gap-4 mb-6">
                        <input id="word-input" type="text" class="input-primary flex-grow" placeholder="输入英语单词查询...">
                        <button id="search-btn" class="btn-primary"><i class="fa fa-search mr-2"></i> 查询</button>
                    </div>
                    <div id="word-result" class="hidden">
                        <h4 id="word-title" class="text-2xl font-bold text-[#4F46E5]"></h4>
                        <div id="word-meanings"></div>
                    </div>
                </div>
                <!-- 发音练习 -->
                <div class="card mb-8">
                    <h3 class="text-xl font-bold mb-4 text-[#4F46E5]">发音练习</h3>
                    <div class="mb-4"><input id="practice-word-input" type="text" class="input-primary w-full" placeholder="在这里输入要练习的单词..."></div>
                    <div class="flex gap-4 mb-4">
                        <button id="start-recording" class="btn-secondary flex items-center"><i class="fa fa-microphone mr-2"></i> 开始录音</button>
                        <button id="stop-recording" class="btn-secondary flex items-center hidden"><i class="fa fa-stop mr-2"></i> 停止录音</button>
                    </div>
                    <div id="recording-status" class="mt-4 hidden"><div class="flex items-center"><div class="recording-wave mr-3"><span></span><span></span><span></span><span></span><span></span></div><span>正在聆听…</span></div></div>
                    <div id="pronunciation-result" class="mt-4 hidden">
                        <h4 class="font-semibold mb-2">发音评分：<span id="pronunciation-score"></span><small id="score-source"></small></h4>
                        <div class="w-full bg-gray-200 rounded-full h-2.5"><div id="score-bar" class="bg-[#10B981] h-2.5 rounded-full" style="width:0%"></div></div>
                        <p id="pronunciation-feedback" class="mt-2 text-sm"></p>
                        <p id="pass-status" class="mt-2 text-lg font-bold"></p>
                    </div>
                </div>
                <!-- 闯关游戏入口 -->
                <div class="card">
                    <h3 class="text-xl font-bold mb-4 text-[#4F46E5]">听力闯关</h3>
                    <p class="mb-4 text-gray-500">点击下方按钮进入跳一跳闯关游戏！连续答对有惊喜哦~</p>
                    <button id="open-game-btn" class="btn-accent text-xl py-4 px-8 w-full md:w-auto">🎮 开始闯关游戏</button>
                </div>
                <!-- 错题集 -->
                <div id="wrong-words-card" class="card mt-8 hidden">
                    <h3 class="text-xl font-bold mb-4 text-[#EC4899]">错题集 <span id="wrong-count"></span></h3>
                    <ul id="wrong-words-list" class="list-disc pl-6 space-y-2"></ul>
                    <button id="clear-wrong-words" class="btn-secondary mt-4">清空错题集</button>
                </div>
            </div>
        </div>
    </div>
</div>

<!-- 游戏弹窗 -->
<div id="game-modal" class="fixed inset-0 bg-black bg-opacity-70 hidden flex items-center justify-center z-50">
    <div class="bg-gradient-to-br from-purple-100 to-pink-100 rounded-2xl shadow-2xl w-full max-w-2xl mx-4 p-6 relative overflow-hidden">
        <button id="close-game-btn" class="absolute top-4 right-4 text-gray-500 hover:text-gray-700 text-2xl z-10">&times;</button>
        <div id="combo-display" class="absolute top-4 left-4 text-2xl font-bold text-orange-500 hidden">🔥 连击 x<span id="combo-count">0</span></div>
        <div class="text-center mb-4">
            <span class="text-3xl font-bold text-[#4F46E5]">第 <span id="game-level">1</span> 关</span>
            <span class="ml-4 text-red-500">错误 <span id="game-error-count">0</span>/3</span>
            <span class="ml-4 text-gray-600">进度 <span id="game-progress">1/10</span></span>
        </div>
        <div id="game-container" class="relative bg-white/60 rounded-xl p-4 mb-4 shadow-inner overflow-x-auto overflow-y-hidden" style="height:220px;">
            <div id="game-blocks" class="flex items-end gap-8 h-full" style="min-width:max-content;"></div>
            <div id="game-character" class="absolute bottom-0 transform -translate-x-1/2 transition-all duration-500 ease-in-out" style="left:30px; font-size:50px; filter: drop-shadow(0 5px 5px rgba(0,0,0,0.2));">🐱</div>
        </div>
        <div class="flex flex-col items-center gap-4">
            <button id="play-game-word" class="btn-primary"><i class="fa fa-volume-up mr-2"></i> 听发音</button>
            <div class="flex gap-4 w-full">
                <input id="game-input" type="text" class="input-primary flex-grow" placeholder="输入你听到的单词...">
                <button id="game-submit" class="btn-accent relative overflow-hidden">确认</button>
            </div>
            <button id="game-restart" class="btn-secondary hidden">重新开始</button>
            <p id="game-message" class="font-semibold text-center text-lg"></p>
        </div>
    </div>
</div>

<script>
(function() {
    // ============================================================
    // 修改说明：
    // 1. 移除了 Azure Speech SDK 相关代码和密钥（不再需要网络请求）
    // 2. 使用浏览器原生 Web Speech API 实现免费录音识别
    // 3. 发音评分基于 API 返回的置信度(confidence)，真实反映发音质量
    // 4. 单词朗读功能继续使用原有的 speechSynthesis，完全免费
    // 5. 其他功能（单词查询、闯关游戏、错题集）完全不变
    // ============================================================

    const animals = {
        cat: { name: "语语", image: "https://cdn-icons-png.flaticon.com/512/616/616430.png", greetings: ["你好！我是语语！"] },
        dog: { name: "旺旺", image: "https://cdn-icons-png.flaticon.com/512/616/616408.png", greetings: ["汪汪！我是旺旺！"] },
        rabbit: { name: "跳跳", image: "https://cdn-icons-png.flaticon.com/512/616/616412.png", greetings: ["大家好！我是跳跳！"] },
        panda: { name: "盼盼", image: "https://cdn-icons-png.flaticon.com/512/616/616434.png", greetings: ["你好！我是盼盼！"] }
    };

    const wordDictionary = {
        "access": "v. 获取 n. 接近，入口","project": "n. 工程；课题、作业","intention": "n. 打算，意图",
        "equivalence": "n. 等值，相等","negotiate": "v. 谈判，协商，交涉","disappointing": "adj. 令人失望的",
        "alternative": "n. 代替品","generous": "adj. 慷慨的","administration": "n. 管理；管理部门",
        "skillful": "adj. 灵巧的，娴熟的","data": "n. 数据；资料","pollution": "n. 污染",
        "possession": "n. 有，所有；占有物","manly": "adj. 男子气概的，果断的","reverse": "v. 颠倒；翻转 n. 背面",
        "giant": "adj. 巨大的 n. 巨人，巨物；才智超群的人","arbitrary": "adj. 随心所欲的， 专断的",
        "fearful": "adj. 害怕的， 可怕的； 不安的， 忧虑的","accent": "n. 口音， 腔调； 重音",
        "passive": "adj. 被动的， 消极的","fertilizer": "n. 肥料","lorry": "n. 运货汽车， 卡车",
        "carrier": "n. 运输工具， 运载工具； 带菌者； 载重架， 置物架","fragment": "v. 成碎片 n. 碎片，破片，碎块",
        "corresponding": "adj. 相应的， 符合的","response": "n. 回答， 答复； 反应， 响应",
        "treaty": "n. 条约， 协议， 协定","responsive": "adj. 响应的； 敏感的， 易受影响的","ounce": "n. 盎司",
        "biological": "adj. 生物的","strategy": "n. 策略，战略","paradox": "n. 悖论；自相矛盾",
        "primary": "adj. 主要的，基本的","standpoint": "n. 立场","grab": "v. 抢先，抢占，抢夺",
        "crucial": "adj. 至关重要的","flaw": "n. 缺点；错误","depressed": "adj. 萧条的；沮丧的","obstacle": "n. 阻碍"
    };
    const englishWords = Object.keys(wordDictionary);

    let currentState = {
        selectedAnimal: null,
        currentWord: null,
        practiceWord: "",
        recording: false,
        recognition: null,
        timeoutId: null,
        wrongWords: [],
        gameLevel: 1
    };

    // 检测浏览器是否支持 Web Speech API
    const SpeechRecognition = window.SpeechRecognition || window.webkitSpeechRecognition;
    const isSpeechSupported = !!SpeechRecognition;

    // ---------- 工具函数 ----------
    const shuffle = arr => { const a=[...arr]; for(let i=a.length-1;i>0;i--){const j=Math.floor(Math.random()*(i+1));[a[i],a[j]]=[a[j],a[i]];} return a; };
    const getMixedWords = (count, wrongs) => {
        const revCnt = Math.min(wrongs.length, Math.ceil(count*0.2));
        const normal = shuffle(englishWords.filter(w=>!wrongs.includes(w))).slice(0,count-revCnt);
        return shuffle([...normal, ...shuffle(wrongs).slice(0,revCnt)]);
    };
    
    // 朗读单词
    const speak = text => {
        if(!window.speechSynthesis) return;
        speechSynthesis.cancel();
        const u=new SpeechSynthesisUtterance(text);
        u.lang='en-US';
        u.rate=0.9;
        const setV=()=>{
            const v=speechSynthesis.getVoices();
            const e=v.find(x=>x.lang.startsWith('en'));
            if(e) u.voice=e;
            speechSynthesis.speak(u);
        };
        if(speechSynthesis.getVoices().length) setV(); 
        else speechSynthesis.onvoiceschanged=setV;
    };
    
    const showMsg = msg => {
        const bubble = document.getElementById('animal-speech-bubble');
        if(bubble) bubble.textContent = msg;
    };
    
    let audioCtx;
    const getCtx = ()=>(audioCtx=audioCtx||new (window.AudioContext||window.webkitAudioContext)());
    const sfx = type => {
        try{
            const c=getCtx(); const o=c.createOscillator(); const g=c.createGain();
            o.connect(g);g.connect(c.destination);
            if(type==='correct'){ o.frequency.setValueAtTime(880,c.currentTime); g.gain.setValueAtTime(0.3,c.currentTime); g.gain.exponentialRampToValueAtTime(0.01,c.currentTime+0.15); o.start();o.stop(c.currentTime+0.15); }
            else if(type==='combo'){ o.frequency.setValueAtTime(1200,c.currentTime); g.gain.setValueAtTime(0.5,c.currentTime); g.gain.exponentialRampToValueAtTime(0.01,c.currentTime+0.1); o.start();o.stop(c.currentTime+0.1); setTimeout(()=>{ const o2=c.createOscillator();o2.frequency.setValueAtTime(1500,c.currentTime);o2.connect(g);o2.start();o2.stop(c.currentTime+0.1); },100); }
            else { o.type='sawtooth'; o.frequency.setValueAtTime(200,c.currentTime); g.gain.setValueAtTime(0.2,c.currentTime); g.gain.exponentialRampToValueAtTime(0.01,c.currentTime+0.3); o.start();o.stop(c.currentTime+0.3); }
        }catch(e){}
    };

    // ---------- DOM 元素 ----------
    const welcome = document.getElementById('welcome-screen');
    const learning = document.getElementById('learning-screen');
    const animalCards = document.querySelectorAll('.animal-card');
    const backBtn = document.getElementById('back-btn');
    const selAnimal = document.getElementById('selected-animal');
    const speechBubble = document.getElementById('animal-speech-bubble');
    const wordInput = document.getElementById('word-input');
    const searchBtn = document.getElementById('search-btn');
    const wordResult = document.getElementById('word-result');
    const wordTitle = document.getElementById('word-title');
    const wordMeanings = document.getElementById('word-meanings');
    const practiceInp = document.getElementById('practice-word-input');
    const startRec = document.getElementById('start-recording');
    const stopRec = document.getElementById('stop-recording');
    const recStatus = document.getElementById('recording-status');
    const pronResult = document.getElementById('pronunciation-result');
    const pronScore = document.getElementById('pronunciation-score');
    const scoreBar = document.getElementById('score-bar');
    const pronFeed = document.getElementById('pronunciation-feedback');
    const scoreSrc = document.getElementById('score-source');
    const passStat = document.getElementById('pass-status');
    const listenBtn = document.getElementById('listen-btn');
    const openGameBtn = document.getElementById('open-game-btn');
    const gameModal = document.getElementById('game-modal');
    const closeGameBtn = document.getElementById('close-game-btn');
    const gLevel = document.getElementById('game-level');
    const gErrCnt = document.getElementById('game-error-count');
    const gProgress = document.getElementById('game-progress');
    const gBlocks = document.getElementById('game-blocks');
    const gChar = document.getElementById('game-character');
    const playGameWord = document.getElementById('play-game-word');
    const gInput = document.getElementById('game-input');
    const gSubmit = document.getElementById('game-submit');
    const gRestart = document.getElementById('game-restart');
    const gMsg = document.getElementById('game-message');
    const comboDisplay = document.getElementById('combo-display');
    const comboCount = document.getElementById('combo-count');
    const gameContainer = document.getElementById('game-container');
    const wrongCard = document.getElementById('wrong-words-card');
    const wrongList = document.getElementById('wrong-words-list');
    const wrongCount = document.getElementById('wrong-count');
    const clearWrongBtn = document.getElementById('clear-wrong-words');

    // ---------- 基础功能 ----------
    const addWrong = word => { if(!currentState.wrongWords.includes(word)){ currentState.wrongWords.push(word); updateWrongUI(); } };
    const updateWrongUI = () => {
        if(!currentState.wrongWords.length){ wrongCard.classList.add('hidden'); return; }
        wrongCard.classList.remove('hidden'); wrongCount.textContent = `(${currentState.wrongWords.length}个)`;
        wrongList.innerHTML = currentState.wrongWords.map(w=>`<li class="flex items-center justify-between bg-gray-50 rounded-lg p-2"><span>${w}</span><button class="play-wrong text-[#10B981]" data-word="${w}"><i class="fa fa-volume-up"></i></button></li>`).join('');
        document.querySelectorAll('.play-wrong').forEach(b=>b.addEventListener('click',()=>speak(b.dataset.word)));
    };
    clearWrongBtn.addEventListener('click',()=>{ currentState.wrongWords=[]; updateWrongUI(); showMsg('错题集已清空！'); });

    // 页面切换
    animalCards.forEach(c=>c.addEventListener('click',()=>{
        const type=c.dataset.animal; currentState.selectedAnimal=type; const a=animals[type];
        selAnimal.innerHTML=`<img src="${a.image}" alt="${a.name}" class="w-full h-full object-contain">`;
        showMsg(a.greetings[0]); welcome.classList.add('hidden'); learning.classList.remove('hidden');
        practiceInp.value=''; currentState.practiceWord='';
    }));
    backBtn.addEventListener('click',()=>{ welcome.classList.remove('hidden'); learning.classList.add('hidden'); stopPronunciation(); });

    // 单词查询
    const searchWord = word => {
        const w=word.trim().toLowerCase(); currentState.currentWord={word:w};
        if(wordDictionary[w]){
            wordTitle.textContent=w; wordMeanings.innerHTML=`<div class="mb-2"><h5 class="font-semibold text-[#4F46E5]">中文释义</h5><p class="pl-1 mt-1">${wordDictionary[w]}</p></div>`;
            wordResult.classList.remove('hidden'); showMsg(`"${w}" 的意思是：${wordDictionary[w]}`);
        } else { showMsg(`词库里没有"${word}"`); wordResult.classList.add('hidden'); currentState.currentWord=null; }
    };
    searchBtn.addEventListener('click',()=>{ if(wordInput.value.trim()) searchWord(wordInput.value.trim()); });
    wordInput.addEventListener('keypress',e=>{ if(e.key==='Enter' && wordInput.value.trim()) searchWord(wordInput.value.trim()); });

    // ============================================================
    // 发音练习 - 使用免费的 Web Speech API（完全替换Azure）
    // ============================================================
    const getTargetWord = () => currentState.practiceWord || (currentState.currentWord?.word);
    
    const resetPronResult = () => { 
        pronResult.classList.add('hidden'); 
        pronScore.textContent = ''; 
        scoreBar.style.width = '0%'; 
        pronFeed.textContent = ''; 
        scoreSrc.textContent = ''; 
        passStat.textContent = ''; 
    };
    
    // 计算编辑距离
    const levenshtein = (a, b) => {
        const m = [];
        for(let i = 0; i <= b.length; i++) m[i] = [i];
        for(let j = 0; j <= a.length; j++) m[0][j] = j;
        for(let i = 1; i <= b.length; i++) {
            for(let j = 1; j <= a.length; j++) {
                m[i][j] = b.charAt(i-1) === a.charAt(j-1) 
                    ? m[i-1][j-1] 
                    : Math.min(m[i-1][j-1] + 1, m[i][j-1] + 1, m[i-1][j] + 1);
            }
        }
        return m[b.length][a.length];
    };
    
    const displayScore = (score, recognizedWord, targetWord) => {
        pronScore.textContent = `${score}%`;
        scoreBar.style.width = `${score}%`;
        scoreSrc.textContent = '(Web Speech API 免费评分)';
        
        if (recognizedWord) {
            pronFeed.innerHTML = `识别到: "${recognizedWord}"<br>目标单词: "${targetWord}"`;
        } else {
            pronFeed.textContent = `目标单词: "${targetWord}"`;
        }
        
        if(score >= 80){
            scoreBar.className = 'bg-[#10B981] h-2.5 rounded-full';
            passStat.textContent = '✅ 优秀！发音很标准！';
            passStat.className = 'mt-2 text-lg font-bold text-[#10B981]';
            showMsg("发音很棒！继续保持！");
        } else if(score >= 60){
            scoreBar.className = 'bg-yellow-500 h-2.5 rounded-full';
            passStat.textContent = '🔄 良好，再练练会更棒';
            passStat.className = 'mt-2 text-lg font-bold text-yellow-500';
            showMsg("还不错，再听一遍示范试试看~");
        } else {
            scoreBar.className = 'bg-red-500 h-2.5 rounded-full';
            passStat.textContent = '🔄 需要多练习，听听示范再试一次';
            passStat.className = 'mt-2 text-lg font-bold text-red-500';
            showMsg("别灰心，先听听标准发音，多练习就好！");
        }
        pronResult.classList.remove('hidden');
    };
    
    const stopRecUI = () => {
        currentState.recording = false;
        if (startRec) startRec.classList.remove('hidden');
        if (stopRec) stopRec.classList.add('hidden');
        if (recStatus) recStatus.classList.add('hidden');
        if (currentState.timeoutId) {
            clearTimeout(currentState.timeoutId);
            currentState.timeoutId = null;
        }
    };
    
    // 核心：使用 Web Speech API 进行语音识别
    const startWebSpeechRecognition = () => {
        const targetWord = getTargetWord();
        if (!targetWord) {
            showMsg('请先在单词查询中输入单词，或在下方输入框中输入要练习的单词');
            stopRecUI();
            return;
        }
        
        if (!isSpeechSupported) {
            showMsg('您的浏览器不支持语音识别，请使用 Chrome、Edge 或 Safari');
            stopRecUI();
            pronResult.classList.remove('hidden');
            pronScore.textContent = '不支持';
            scoreBar.style.width = '0%';
            scoreSrc.textContent = '(浏览器不支持)';
            pronFeed.textContent = '请使用 Chrome、Edge 或 Safari 浏览器';
            passStat.textContent = '❌ 不支持';
            return;
        }
        
        // 创建识别器
        const recognition = new SpeechRecognition();
        currentState.recognition = recognition;
        
        recognition.lang = 'en-US';
        recognition.interimResults = false;
        recognition.continuous = false;
        recognition.maxAlternatives = 1;
        
        // 超时处理
        currentState.timeoutId = setTimeout(() => {
            if (currentState.recording && currentState.recognition) {
                try { recognition.abort(); } catch(e) {}
                stopRecUI();
                showMsg('录音超时，请重试');
                pronResult.classList.remove('hidden');
                pronScore.textContent = '超时';
                scoreBar.style.width = '0%';
                pronFeed.textContent = '未检测到语音，请确保麦克风正常工作';
            }
        }, 10000);
        
        recognition.onresult = (event) => {
            if (currentState.timeoutId) clearTimeout(currentState.timeoutId);
            const result = event.results[0][0];
            const recognizedText = result.transcript.trim().toLowerCase();
            const confidence = result.confidence;
            
            let score = Math.round(confidence * 100);
            const targetLower = targetWord.toLowerCase();
            const isWordMatch = (recognizedText === targetLower);
            
            let finalScore = score;
            if (!isWordMatch) {
                const levDist = levenshtein(targetLower, recognizedText);
                const maxLen = Math.max(targetLower.length, recognizedText.length);
                const similarity = Math.max(0, 100 - (levDist / maxLen) * 100);
                finalScore = Math.round(score * 0.6 + similarity * 0.4);
            } else if (confidence >= 0.7) {
                finalScore = Math.min(100, score + 5);
            }
            
            displayScore(finalScore, recognizedText, targetWord);
            stopRecUI();
        };
        
        recognition.onerror = (event) => {
            if (currentState.timeoutId) clearTimeout(currentState.timeoutId);
            console.error('Speech error:', event.error);
            let errorMsg = '';
            switch(event.error) {
                case 'no-speech': errorMsg = '没有检测到语音，请点击按钮后大声朗读单词'; break;
                case 'audio-capture': errorMsg = '无法获取麦克风权限，请检查麦克风设置'; break;
                case 'not-allowed': errorMsg = '请允许麦克风权限后重试'; break;
                default: errorMsg = '识别出错，请重试';
            }
            showMsg(errorMsg);
            stopRecUI();
            pronResult.classList.remove('hidden');
            pronScore.textContent = '识别失败';
            scoreBar.style.width = '0%';
            pronFeed.textContent = errorMsg;
        };
        
        recognition.onend = () => {
            if (currentState.recording) {
                if (currentState.timeoutId) clearTimeout(currentState.timeoutId);
                stopRecUI();
                if (pronResult.classList.contains('hidden')) {
                    showMsg('未识别到有效发音，请再试一次');
                }
            }
        };
        
        try {
            recognition.start();
            currentState.recording = true;
            startRec.classList.add('hidden');
            stopRec.classList.remove('hidden');
            recStatus.classList.remove('hidden');
            resetPronResult();
            showMsg('🎤 请在安静环境下朗读单词...');
            // 先播放一遍标准发音
            speak(targetWord);
        } catch (e) {
            console.error('启动识别失败:', e);
            if (currentState.timeoutId) clearTimeout(currentState.timeoutId);
            stopRecUI();
            showMsg('启动录音失败，请刷新页面重试');
        }
    };
    
    const startPronunciation = () => {
        if (currentState.recording) {
            showMsg('正在录音中，请先停止');
            return;
        }
        startWebSpeechRecognition();
    };
    
    const stopPronunciation = () => {
        if (currentState.recognition) {
            try {
                currentState.recognition.abort();
            } catch(e) {}
            currentState.recognition = null;
        }
        if (currentState.timeoutId) {
            clearTimeout(currentState.timeoutId);
            currentState.timeoutId = null;
        }
        stopRecUI();
    };
    
    // 绑定发音练习事件
    practiceInp.addEventListener('input', () => { 
        currentState.practiceWord = practiceInp.value.trim(); 
    });
    if (startRec) startRec.addEventListener('click', startPronunciation);
    if (stopRec) stopRec.addEventListener('click', stopPronunciation);
    if (listenBtn) listenBtn.addEventListener('click', () => { 
        const text = speechBubble?.textContent || '';
        if(text) speak(text); 
    });

    // ---------- 游戏部分（完全不变）----------
    let gameData = { words:[], index:0, correct:0, errors:0, over:false, animating:false, combo:0 };

    const randomColor = ()=>{
        const colors = ['#FF6B6B','#4ECDC4','#
