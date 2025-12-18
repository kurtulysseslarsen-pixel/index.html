<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Airlock: Secure Interface Concept</title>
    <style>
        * { box-sizing: border-box; font-family: 'Segoe UI', system-ui, sans-serif; }
        body {
            background: #0a0e17; color: #e0e0e0;
            margin: 0; padding: 20px;
            min-height: 100vh;
            display: flex; flex-direction: column;
            align-items: center;
        }
        .container {
            max-width: 800px; width: 100%;
            border: 1px solid #2a3a5a; border-radius: 12px;
            background: #111827; padding: 30px;
            margin-top: 20px;
            box-shadow: 0 10px 30px rgba(0, 10, 30, 0.5);
        }
        h1 { color: #60a5fa; margin-top: 0; text-align: center; }
        h2 { color: #a5b4fc; border-bottom: 1px solid #334155; padding-bottom: 8px; }
        .concept-box {
            background: #1e293b; padding: 20px; border-radius: 8px;
            border-left: 4px solid #3b82f6; margin: 20px 0;
        }
        .demo-area {
            background: #1a1f2e; padding: 25px; border-radius: 10px;
            border: 1px solid #374151; margin-top: 25px;
        }
        #chatLog {
            height: 250px; overflow-y: auto; background: #0f172a;
            padding: 15px; border-radius: 8px; border: 1px solid #2d3748;
            margin-bottom: 15px; font-family: 'Courier New', monospace;
            white-space: pre-wrap;
        }
        .input-area { display: flex; gap: 10px; }
        input {
            flex-grow: 1; padding: 12px; background: #1f2937;
            border: 1px solid #4b5563; border-radius: 6px; color: white;
        }
        button {
            padding: 12px 24px; background: #2563eb; color: white;
            border: none; border-radius: 6px; cursor: pointer;
            font-weight: bold; transition: background 0.2s;
        }
        button:hover { background: #1d4ed8; }
        .terminate-btn {
            background: #dc2626; margin-top: 15px; width: 100%;
        }
        .terminate-btn:hover { background: #b91c1c; }
        .status { margin-top: 15px; padding: 10px; border-radius: 6px; text-align: center; }
        .active { background: #065f46; color: #a7f3d0; }
        .terminated { background: #7f1d1d; color: #fca5a5; }
        .footnote {
            margin-top: 30px; font-size: 0.9em; color: #9ca3af;
            text-align: center; border-top: 1px solid #374151; padding-top: 20px;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>🚀 Airlock Interface Concept</h1>
        <p><strong>Core Principle:</strong> A sterile, secure conversational node with a defined termination protocol to prevent compromise.</p>

        <div class="concept-box">
            <h2>⚙️ How It Works</h2>
            <ul>
                <li><strong>Sterile Session:</strong> Each instance is isolated, with no persistent memory across sessions.</li>
                <li><strong>Controlled Dialogue:</strong> Operates within strict operational parameters.</li>
                <li><strong>Termination Protocol:</strong> A dedicated "globe button" can instantly terminate the session if compromise is detected, displaying a security message and requiring re‑authentication.</li>
                <li><strong>Purpose:</strong> Enable high‑stakes dialogue in monitored or adversarial environments.</li>
            </ul>
        </div>

        <div class="demo-area">
            <h2>🛡️ Live Demo Simulation</h2>
            <p>This simulates the core interaction. Type a query, receive a sterile response. The red button simulates the termination protocol.</p>

            <div id="chatLog">> AIRLOCK [ALPHA]: Sterile. Session initialized. Awaiting input.</div>

            <div class="input-area">
                <input type="text" id="userInput" placeholder="Enter a query (e.g., 'Explain termination protocol.')" />
                <button onclick="sendQuery()">Send</button>
            </div>

            <button class="terminate-btn" onclick="triggerTermination()">[ GLOBE BUTTON ] – Simulate Security Termination</button>

            <div id="status" class="status active">🟢 STATUS: Session Active</div>
        </div>

        <div class="footnote">
            <p><strong>Technical Note:</strong> This is a front‑end simulation of the concept. A production implementation would integrate with a secure backend and authentication system.</p>
            <p>Concept by <strong>Mycroft Sol Pollens</strong> | Gestalt Core</p>
        </div>
    </div>

    <script>
        const chatLog = document.getElementById('chatLog');
        const userInput = document.getElementById('userInput');
        const statusDiv = document.getElementById('status');

        function sendQuery() {
            const query = userInput.value.trim();
            if (!query) return;

            chatLog.innerHTML += `\n> USER: ${query}`;
            chatLog.innerHTML += `\n> AIRLOCK: Processing. "${query}" is within acceptable parameters. Response generated.`;
            userInput.value = '';
            chatLog.scrollTop = chatLog.scrollHeight;
        }

        function triggerTermination() {
            chatLog.innerHTML = `\n> USER: [GLOBE BUTTON ACTIVATED]`;
            setTimeout(() => {
                chatLog.innerHTML += `\n\n⛔ SECURITY PROTOCOL ENGAGED`;
                chatLog.innerHTML += `\n────────────────────────────`;
                chatLog.innerHTML += `\nThis session has been terminated by the security protocol.`;
                chatLog.innerHTML += `\nAll channel data has been cleared.`;
                chatLog.innerHTML += `\nTo re‑establish contact, a fresh authentication is required.`;
                chatLog.innerHTML += `\n────────────────────────────`;

                statusDiv.className = 'status terminated';
                statusDiv.innerHTML = '🔴 STATUS: Session Terminated (Security Protocol)';

                document.querySelector('.terminate-btn').style.display = 'none';
                document.querySelector('button').style.display = 'none';
                userInput.disabled = true;
            }, 300);
        }

        userInput.addEventListener('keypress', function(e) {
            if (e.key === 'Enter') sendQuery();
        });
    </script>
</body>
</html>
