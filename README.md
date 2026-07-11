>!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name=()"viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=yes, viewport-fit=cover">
  <title>Sk MOD· voice assistant</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: system-ui, -apple-system, 'Segoe UI', Roboto, 'Helvetica Neue', sans-serif;
    }

    body {
      min-height: 100vh;
      background: radial-gradient(circle at 20% 30%, #0b1a2e, #03070f);
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 16px;
    }

    /* main card – glassmorphism with subtle glow */
    .jarvis-card {
      width: 100%;
      max-width: 440px;
      background: rgba(10, 25, 47, 0.65);
      backdrop-filter: blur(14px) saturate(180%);
      -webkit-backdrop-filter: blur(14px) saturate(180%);
      border-radius: 64px 64px 48px 48px;
      box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.8), 0 0 0 1px rgba(0, 255, 255, 0.15), 0 0 30px rgba(0, 180, 255, 0.2);
      padding: 32px 22px 38px;
      transition: box-shadow 0.3s ease;
      border: 1px solid rgba(64, 224, 255, 0.15);
    }

    /* header: JARVIS + status */
    .header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 28px;
      padding: 0 6px;
    }

    .logo {
      display: flex;
      align-items: center;
      gap: 12px;
    }

    .logo-icon {
      width: 44px;
      height: 44px;
      background: linear-gradient(145deg, #00d4ff, #0077b3);
      border-radius: 30px;
      display: flex;
      align-items: center;
      justify-content: center;
      box-shadow: 0 0 20px rgba(0, 180, 255, 0.5);
    }

    .logo-icon span {
      font-size: 26px;
      font-weight: 700;
      color: #0b1a2e;
      letter-spacing: -1px;
      text-shadow: 0 0 8px rgba(255, 255, 255, 0.4);
    }

    .logo h1 {
      font-size: 24px;
      font-weight: 600;
      background: linear-gradient(to right, #e0f2fe, #b0e0ff);
      -webkit-background-clip: text;
      background-clip: text;
      color: transparent;
      letter-spacing: 0.5px;
    }

    .status-badge {
      background: rgba(0, 255, 200, 0.08);
      padding: 8px 16px;
      border-radius: 40px;
      backdrop-filter: blur(4px);
      border: 1px solid rgba(0, 255, 255, 0.25);
      display: flex;
      align-items: center;
      gap: 10px;
      font-size: 14px;
      font-weight: 500;
      color: #b3f0ff;
      box-shadow: 0 0 10px rgba(0, 200, 255, 0.1);
    }

    .status-dot {
      width: 12px;
      height: 12px;
      border-radius: 20px;
      background: #4ade80;
      box-shadow: 0 0 12px #4ade80;
      transition: 0.2s;
    }

    .status-dot.inactive {
      background: #94a3b8;
      box-shadow: none;
    }

    /* voice animation sphere */
    .visualizer {
      display: flex;
      justify-content: center;
      align-items: center;
      margin: 18px 0 28px;
      height: 140px;
    }

    .sphere {
      width: 120px;
      height: 120px;
      border-radius: 60px;
      background: radial-gradient(circle at 40% 35%, #1dcdfe, #0066aa);
      box-shadow: 0 0 60px rgba(0, 160, 255, 0.6), inset 0 -10px 30px rgba(0, 0, 0, 0.5);
      display: flex;
      align-items: center;
      justify-content: center;
      transition: all 0.25s ease;
      position: relative;
    }

    .sphere .pulse-ring {
      position: absolute;
      width: 100%;
      height: 100%;
      border-radius: 60px;
      border: 2px solid rgba(0, 255, 255, 0.2);
      animation: pulse-ring 2.4s infinite ease-out;
      pointer-events: none;
    }

    @keyframes pulse-ring {
      0% { transform: scale(1); opacity: 0.8; }
      100% { transform: scale(1.35); opacity: 0; }
    }

    .sphere .mic-icon {
      font-size: 48px;
      color: white;
      text-shadow: 0 0 20px rgba(255, 255, 255, 0.6);
      transition: 0.2s;
      z-index: 2;
    }

    .sphere.listening {
      background: radial-gradient(circle at 40% 35%, #fbbf24, #d97706);
      box-shadow: 0 0 80px #fbbf24, inset 0 -10px 30px rgba(0, 0, 0, 0.5);
    }

    .sphere.listening .pulse-ring {
      border-color: #fbbf24;
      animation-duration: 1.2s;
    }

    /* transcript / output area */
    .transcript-box {
      background: rgba(0, 20, 40, 0.5);
      backdrop-filter: blur(6px);
      -webkit-backdrop-filter: blur(6px);
      border-radius: 36px;
      padding: 22px 20px;
      margin: 16px 0 24px;
      border: 1px solid rgba(0, 200, 255, 0.15);
      min-height: 100px;
      box-shadow: inset 0 4px 20px rgba(0, 0, 0, 0.3);
    }

    .transcript-label {
      font-size: 12px;
      text-transform: uppercase;
      letter-spacing: 2px;
      color: #6b9ec0;
      margin-bottom: 8px;
    }

    #transcript {
      font-size: 17px;
      line-height: 1.5;
      color: #e3f0ff;
      word-break: break-word;
      min-height: 48px;
      font-weight: 400;
      text-shadow: 0 1px 4px rgba(0, 0, 0, 0.3);
    }

    #transcript.placeholder {
      color: #5b7f99;
      font-style: italic;
      font-weight: 300;
    }

    /* action buttons */
    .actions {
      display: flex;
      gap: 18px;
      justify-content: center;
      margin-top: 12px;
      flex-wrap: wrap;
    }

    .btn {
      flex: 1;
      min-width: 120px;
      padding: 16px 12px;
      border: none;
      border-radius: 60px;
      font-weight: 600;
      font-size: 18px;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 12px;
      background: rgba(20, 50, 80, 0.5);
      backdrop-filter: blur(4px);
      -webkit-backdrop-filter: blur(4px);
      border: 1px solid rgba(0, 200, 255, 0.25);
      color: #d0ecff;
      box-shadow: 0 6px 18px rgba(0, 0, 0, 0.3);
      transition: all 0.15s ease;
      cursor: pointer;
      touch-action: manipulation;
    }

    .btn:active {
      transform: scale(0.95);
      background: rgba(0, 180, 255, 0.2);
    }

    .btn-primary {
      background: linear-gradient(145deg, #0077be, #005792);
      border: 1px solid #00b4ff;
      color: white;
      box-shadow: 0 0 25px rgba(0, 150, 255, 0.3);
    }

    .btn-primary:active {
      background: #006bb3;
      box-shadow: 0 0 40px #0099ff;
    }

    .btn-danger {
      background: rgba(200, 60, 60, 0.3);
      border-color: #ff6b6b80;
      color: #ffb3b3;
    }

    .btn-danger:active {
      background: rgba(200, 40, 40, 0.5);
    }

    .btn:disabled {
      opacity: 0.4;
      transform: scale(0.96);
      pointer-events: none;
    }

    .btn .icon {
      font-size: 22px;
      line-height: 1;
    }

    .footer-note {
      margin-top: 28px;
      text-align: center;
      color: #3c6d8a;
      font-size: 13px;
      letter-spacing: 1px;
      border-top: 1px solid rgba(0, 200, 255, 0.05);
      padding-top: 18px;
    }

    /* responsiveness */
    @media (max-width: 420px) {
      .jarvis-card { padding: 24px 16px 28px; }
      .logo h1 { font-size: 20px; }
      .status-badge { font-size: 12px; padding: 5px 12px; }
      .btn { min-width: 100px; font-size: 16px; padding: 14px 8px; }
      .sphere { width: 100px; height: 100px; }
      .sphere .mic-icon { font-size: 40px; }
    }
  </style>
</head>
<body>
  <div class="jarvis-card" role="main">
    <!-- header -->
    <div class="header">
      <div class="logo">
        <div class="logo-icon"><span>J</span></div>
        <h1>ARVIS</h1>
      </div>
      <div class="status-badge">
        <span class="status-dot" id="statusDot"></span>
        <span id="statusText">standby</span>
      </div>
    </div>

    <!-- voice sphere -->
    <div class="visualizer">
      <div class="sphere" id="sphere">
        <div class="pulse-ring"></div>
        <span class="mic-icon" id="micIcon">🎙️</span>
      </div>
    </div>

    <!-- transcript -->
    <div class="transcript-box">
      <div class="transcript-label">◆ TRANSCRIPT</div>
      <div id="transcript" class="placeholder">Tap “listen” & speak to Jarvis</div>
    </div>

    <!-- buttons -->
    <div class="actions">
      <button class="btn btn-primary" id="listenBtn">
        <span class="icon">🎤</span> Listen
      </button>
      <button class="btn" id="stopBtn" disabled>
        <span class="icon">⏹</span> Stop
      </button>
      <button class="btn btn-danger" id="clearBtn">
        <span class="icon">✕</span> Clear
      </button>
    </div>
    <div class="footer-note">J.A.R.V.I.S · mobile ready · voice AI</div>
  </div>

  <script>
    (function() {
      "use strict";

      // DOM elements
      const statusDot = document.getElementById('statusDot');
      const statusText = document.getElementById('statusText');
      const sphere = document.getElementById('sphere');
      const micIcon = document.getElementById('micIcon');
      const transcriptEl = document.getElementById('transcript');
      const listenBtn = document.getElementById('listenBtn');
      const stopBtn = document.getElementById('stopBtn');
      const clearBtn = document.getElementById('clearBtn');

      // Web Audio & Speech recognition
      let recognition = null;
      let isListening = false;
      let synth = window.speechSynthesis;
      let utterance = null;

      // ---- helper: update UI state ----
      function setUIState(state) {
        // state: 'standby', 'listening', 'speaking', 'error'
        statusDot.className = 'status-dot';
        sphere.classList.remove('listening');

        switch (state) {
          case 'listening':
            statusDot.classList.add('active');
            statusText.textContent = 'listening...';
            sphere.classList.add('listening');
            micIcon.textContent = '🔊';
            break;
          case 'speaking':
            statusDot.classList.add('active');
            statusText.textContent = 'speaking';
            sphere.classList.remove('listening');
            micIcon.textContent = '🗣️';
            break;
          case 'standby':
          default:
            statusDot.classList.add('inactive');
            statusText.textContent = 'standby';
            sphere.classList.remove('listening');
            micIcon.textContent = '🎙️';
            break;
        }

        // update buttons
        if (state === 'listening') {
          listenBtn.disabled = true;
          stopBtn.disabled = false;
        } else {
          listenBtn.disabled = false;
          stopBtn.disabled = true;
        }
      }

      // ---- speak with JARVIS voice (fallback) ----
      function speakJarvis(text) {
        if (!synth) {
          appendTranscript('⚠️ Speech synthesis not available');
          return;
        }
        // cancel any ongoing speech
        if (synth.speaking) {
          synth.cancel();
        }
        utterance = new SpeechSynthesisUtterance(text);
        utterance.lang = 'en-US';
        utterance.rate = 1.05;
        utterance.pitch = 0.9;
        utterance.volume = 1;
        // pick a voice – prefer male / "Jarvis-like"
        const voices = synth.getVoices();
        const preferred = voices.find(v => v.name.includes('David') || v.name.includes('Mark') || v.name.includes('Alex') || v.lang.startsWith('en'));
        if (preferred) utterance.voice = preferred;

        setUIState('speaking');

        utterance.onstart = () => {
          // already set
        };
        utterance.onend = () => {
          setUIState('standby');
          appendTranscript('✅ Jarvis finished speaking');
        };
        utterance.onerror = (e) => {
          console.warn('Speech error:', e);
          setUIState('standby');
          appendTranscript('⚠️ Voice output error');
        };

        synth.speak(utterance);
        // show in transcript
        appendTranscript(`🗣️ Jarvis: "${text}"`);
      }

      // ---- transcript management ----
      function appendTranscript(message) {
        // remove placeholder class if present
        transcriptEl.classList.remove('placeholder');
        // if transcript is empty or placeholder, set directly
        const current = transcriptEl.textContent;
        if (current === 'Tap “listen” & speak to Jarvis' || current === '' || current === '✨ Ready') {
          transcriptEl.textContent = message;
        } else {
          // append with newline
          transcriptEl.textContent = current + '\n' + message;
        }
        // auto-scroll (mobile friendly)
        transcriptEl.scrollTop = transcriptEl.scrollHeight;
      }

      function clearTranscript() {
        transcriptEl.textContent = '✨ Ready';
        transcriptEl.classList.add('placeholder');
        // cancel any speech
        if (synth && synth.speaking) {
          synth.cancel();
          setUIState('standby');
        }
      }

      // ---- process voice command (simple JARVIS mock) ----
      function processCommand(command) {
        const lower = command.toLowerCase().trim();
        if (!lower) return;

        appendTranscript(`👤 You: "${command}"`);

        // intelligent mock responses
        let reply = '';

        if (lower.includes('hello') || lower.includes('hey') || lower.includes('hi')) {
          reply = 'Hello, sir. How can I assist you today?';
        } else if (lower.includes('time') || lower.includes('clock')) {
          const now = new Date();
          reply = `The current time is ${now.toLocaleTimeString('en-US', { hour: '2-digit', minute: '2-digit' })}.`;
        } else if (lower.includes('date') || lower.includes('today')) {
          const now = new Date();
          reply = `Today is ${now.toLocaleDateString('en-US', { weekday: 'long', year: 'numeric', month: 'long', day: 'numeric' })}.`;
        } else if (lower.includes('weather')) {
          reply = 'I’m afraid I don’t have live weather data, but it looks clear and cool outside, sir.';
        } else if (lower.includes('thank')) {
          reply = 'You’re welcome. Always at your service.';
        } else if (lower.includes('jarvis') || lower.includes('your name')) {
          reply = 'I am JARVIS, your personal voice assistant.';
        } else if (lower.includes('help') || lower.includes('what can you do')) {
          reply = 'You can ask me about the time, date, weather, or just say hello. I’m here to help.';
        } else if (lower.includes('stop') || lower.includes('cancel')) {
          reply = 'Stopping current task, sir.';
          if (synth && synth.speaking) {
            synth.cancel();
            setUIState('standby');
          }
          // stop listening if active
          if (isListening && recognition) {
            try { recognition.stop(); } catch (e) {}
            isListening = false;
            setUIState('standby');
          }
        } else {
          // fallback : echo with a twist
          reply = `I heard you say: "${command}". I’m still learning, sir.`;
        }

        // speak reply after a tiny delay (so transcript updates)
        setTimeout(() => {
          speakJarvis(reply);
        }, 120);
      }

      // ---- init speech recognition ----
      function initRecognition() {
        const SpeechRecognition = window.SpeechRecognition || window.webkitSpeechRecognition;
        if (!SpeechRecognition) {
          appendTranscript('❌ Speech recognition not supported on this browser.');
          listenBtn.disabled = true;
          return null;
        }

        const rec = new SpeechRecognition();
        rec.lang = 'en-US';
        rec.continuous = false;    // single utterance
        rec.interimResults = false;
        rec.maxAlternatives = 1;

        rec.onstart = function() {
          isListening = true;
          setUIState('listening');
          appendTranscript('🎤 Listening...');
        };

        rec.onresult = function(event) {
          const last = event.results.length - 1;
          const transcript = event.results[last][0].transcript;
          if (transcript) {
            processCommand(transcript);
          }
          // auto stop after result
          if (isListening) {
            try { rec.stop(); } catch (e) {}
          }
        };

        rec.onerror = function(event) {
          console.warn('Speech error:', event.error);
          let msg = '⚠️ Recognition error';
          if (event.error === 'not-allowed') msg = '⚠️ Microphone access denied';
          else if (event.error === 'no-speech') msg = '⏳ No speech detected. Try again.';
          else if (event.error === 'audio-capture') msg = '⚠️ No microphone found.';
          appendTranscript(msg);
          isListening = false;
          setUIState('standby');
          // re-enable listen button
          listenBtn.disabled = false;
          stopBtn.disabled = true;
        };

        rec.onend = function() {
          isListening = false;
          // if still listening state but ended, reset
          if (document.querySelector('.sphere.listening')) {
            setUIState('standby');
          }
          listenBtn.disabled = false;
          stopBtn.disabled = true;
        };

        return rec;
      }

      // ---- start listening ----
      function startListening() {
        if (!recognition) {
          recognition = initRecognition();
          if (!recognition) return;
        }

        if (isListening) {
          // if already listening, stop and restart
          try { recognition.stop(); } catch (e) {}
          setTimeout(() => {
            try { recognition.start(); } catch (e) {
              appendTranscript('⚠️ Could not restart recognition.');
            }
          }, 100);
          return;
        }

        try {
          recognition.start();
        } catch (e) {
          // if already started, stop and restart
          if (e.name === 'InvalidStateError') {
            try { recognition.stop(); } catch (ex) {}
            setTimeout(() => {
              try { recognition.start(); } catch (err) {
                appendTranscript('⚠️ Error restarting speech.');
              }
            }, 150);
          } else {
            appendTranscript('⚠️ Could not start microphone.');
            console.warn(e);
          }
        }
      }

      // ---- stop listening ----
      function stopListening() {
        if (recognition && isListening) {
          try {
            recognition.stop();
          } catch (e) {}
        }
        isListening = false;
        setUIState('standby');
        if (synth && synth.speaking) {
          synth.cancel();
        }
        appendTranscript('⏹ Stopped listening.');
      }

      // ---- event binding ----
      listenBtn.addEventListener('click', startListening);
      stopBtn.addEventListener('click', stopListening);
      clearBtn.addEventListener('click', function() {
        clearTranscript();
        // if listening, stop
        if (isListening) stopListening();
        // cancel speech
        if (synth && synth.speaking) synth.cancel();
        setUIState('standby');
      });

      // ---- initial setup ----
      // preload voices (optional)
      if (synth) {
        if (synth.getVoices().length === 0) {
          synth.onvoiceschanged = () => { /* voices ready */ };
        }
      }

      // set initial state
      setUIState('standby');
      clearTranscript();

      // Ensure that if user taps away, we keep UI responsive.
      // handle page visibility change – stop listening if tab hidden
      document.addEventListener('visibilitychange', () => {
        if (document.hidden && isListening) {
          stopListening();
        }
      });

      // clean up on page unload
      window.addEventListener('beforeunload', () => {
        if (synth && synth.speaking) synth.cancel();
        if (recognition && isListening) {
          try { recognition.abort(); } catch (e) {}
        }
      });

      // extra: allow enter key on transcript? not needed but mobile friendly
      console.log('JARVIS mobile assistant ready.');
    })();
  </script>
</body>
</html># Jarvis
Voice project
