<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>C++ Решатель задач</title>
    <!-- Подсветка синтаксиса highlight.js -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/11.9.0/styles/github-dark.min.css">
    <script src="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/11.9.0/highlight.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/11.9.0/languages/cpp.min.js"></script>
    <style>
        :root {
            --bg: #0d1117;
            --surface: #161b22;
            --border: #30363d;
            --text: #c9d1d9;
            --accent: #58a6ff;
            --accent-hover: #79c0ff;
            --radius: 8px;
        }
        * { box-sizing: border-box; margin: 0; padding: 0; }
        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
            background: var(--bg);
            color: var(--text);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            padding: 2rem 1rem;
        }
        .container {
            width: 100%;
            max-width: 900px;
            display: flex;
            flex-direction: column;
            gap: 1.5rem;
        }
        h1 {
            font-size: 1.8rem;
            font-weight: 600;
            color: #fff;
        }
        h1 span { color: var(--accent); }
        textarea {
            width: 100%;
            min-height: 200px;
            padding: 1rem;
            background: var(--surface);
            border: 1px solid var(--border);
            border-radius: var(--radius);
            color: var(--text);
            font-family: "SFMono-Regular", Consolas, monospace;
            font-size: 0.95rem;
            line-height: 1.6;
            resize: vertical;
            outline: none;
            transition: border-color 0.2s;
        }
        textarea:focus { border-color: var(--accent); }
        button.primary {
            align-self: flex-start;
            padding: 0.7rem 2rem;
            background: var(--accent);
            color: #0d1117;
            border: none;
            border-radius: var(--radius);
            font-weight: 600;
            font-size: 1rem;
            cursor: pointer;
            transition: background 0.2s, opacity 0.2s;
        }
        button.primary:hover { background: var(--accent-hover); }
        button.primary:disabled { opacity: 0.5; cursor: not-allowed; }
        .output {
            background: var(--surface);
            border: 1px solid var(--border);
            border-radius: var(--radius);
            overflow: hidden;
            display: none; /* скрыт до первого решения */
        }
        .output.visible { display: block; }
        .code-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 0.6rem 1rem;
            background: #1c2128;
            border-bottom: 1px solid var(--border);
            font-size: 0.85rem;
            color: #8b949e;
        }
        .code-header .lang { font-weight: 600; color: var(--accent); }
        button.copy-btn {
            background: transparent;
            border: 1px solid var(--border);
            color: var(--text);
            padding: 0.3rem 0.9rem;
            border-radius: 6px;
            font-size: 0.8rem;
            cursor: pointer;
            transition: background 0.2s;
        }
        button.copy-btn:hover { background: var(--border); }
        button.copy-btn.copied { color: #3fb950; border-color: #3fb950; }
        pre {
            margin: 0;
            padding: 1rem;
            overflow-x: auto;
            font-size: 0.9rem;
            line-height: 1.5;
        }
        pre code { background: none; padding: 0; font-family: "SFMono-Regular", Consolas, monospace; }
        .explanation {
            padding: 1rem;
            border-top: 1px solid var(--border);
            font-size: 0.95rem;
            line-height: 1.6;
            color: #b1bac4;
        }
        .explanation strong { color: #fff; }
        .status {
            font-size: 0.9rem;
            color: #8b949e;
            min-height: 1.4em;
        }
        .error { color: #f85149; }
        .spinner {
            display: inline-block;
            width: 1em; height: 1em;
            border: 2px solid var(--border);
            border-top-color: var(--accent);
            border-radius: 50%;
            animation: spin 0.6s linear infinite;
            vertical-align: middle;
            margin-right: 0.4em;
        }
        @keyframes spin { to { transform: rotate(360deg); } }
        @media (max-width: 600px) {
            body { padding: 1rem 0.75rem; }
            h1 { font-size: 1.4rem; }
        }
    </style>
</head>
<body>
<div class="container">
    <h1>⚡ <span>C++</span> Решатель задач</h1>

    <textarea id="taskInput" placeholder="Вставьте условие задачи по C++...&#10;Например: 'Напишите программу, которая считывает массив целых чисел и выводит его в обратном порядке.'"></textarea>

    <button class="primary" id="solveBtn">Решить задачу</button>
    <div class="status" id="status"></div>

    <div class="output" id="output">
        <div class="code-header">
            <span class="lang">C++</span>
            <button class="copy-btn" id="copyBtn">📋 Скопировать код</button>
        </div>
        <pre><code id="codeBlock" class="language-cpp"></code></pre>
        <div class="explanation" id="explanation"></div>
    </div>
</div>

<script>
    // ============================================================
    // ⚠️ ВАЖНО: Получите бесплатный ключ OpenRouter на
    // https://openrouter.ai/keys и вставьте его ниже.
    // Модель qwen/qwen3-coder:free — бесплатна и хороша для C++.
    // ============================================================
    const API_KEY = "sk_f443100cf8e0ad5b1c5869a2d7614ade479a28f28c516d7f"; // <-- ЗАМЕНИТЕ НА СВОЙ КЛЮЧ
    const API_URL = "https://openrouter.ai/keys";
    const MODEL = "qwen/qwen3-coder:free";


    const taskInput = document.getElementById("taskInput");
    const solveBtn = document.getElementById("solveBtn");
    const statusEl = document.getElementById("status");
    const outputEl = document.getElementById("output");
    const codeBlock = document.getElementById("codeBlock");
    const explanationEl = document.getElementById("explanation");
    const copyBtn = document.getElementById("copyBtn");

    // Системный промпт: просим модель вернуть строго JSON
    const SYSTEM_PROMPT = `Ты — опытный преподаватель C++. Реши задачу пользователя.
Верни ответ СТРОГО в формате JSON без markdown-обёрток, без пояснений вокруг JSON:
{
  "code": "полный компилируемый код на C++ (экранируй кавычки и переводы строк)",
  "explanation": "краткое объяснение решения на русском языке (3–6 предложений)"
}
Требования к коду:
- используй #include <iostream> и при необходимости другие стандартные заголовки;
- не используй using namespace std; (пиши std::);
- код должен быть готов к компиляции g++ -std=c++17;
- если задача подразумевает ввод, считай его из std::cin.`;

    async function solveTask() {
        const task = taskInput.value.trim();
        if (!task) {
            statusEl.innerHTML = '<span class="error">Введите условие задачи.</span>';
            return;
        }

        solveBtn.disabled = true;
        statusEl.innerHTML = '<span class="spinner"></span> Решаю задачу...';
        outputEl.classList.remove("visible");

        try {
            const response = await fetch(API_URL, {
                method: "POST",
                headers: {
                    "Authorization": `Bearer ${API_KEY}`,
                    "Content-Type": "application/json",
                    "HTTP-Referer": window.location.href, // необязательно, но рекомендуется
                    "X-Title": "C++ Solver"
                },
                body: JSON.stringify({
                    model: MODEL,
                    messages: [
                        { role: "system", content: SYSTEM_PROMPT },
                        { role: "user", content: task }
                    ],
                    temperature: 0.3,
                    max_tokens: 1500
                })
            });

            if (!response.ok) {
                const errText = await response.text();
                throw new Error(`API ${response.status}: ${errText}`);
            }

            const data = await response.json();
            const rawContent = data.choices?.[0]?.message?.content;
            if (!rawContent) throw new Error("Пустой ответ от модели.");

            // Извлекаем JSON из ответа (модель может добавить текст вокруг)
            const parsed = extractJSON(rawContent);
            if (!parsed || !parsed.code) {
                throw new Error("Не удалось разобрать ответ модели. Попробуйте переформулировать задачу.");
            }

            // Отображаем результат
            codeBlock.textContent = parsed.code;
            hljs.highlightElement(codeBlock);
            explanationEl.innerHTML = `<strong>Объяснение:</strong> ${escapeHtml(parsed.explanation || "Объяснение не предоставлено.")}`;
            outputEl.classList.add("visible");
            statusEl.innerHTML = "";

        } catch (err) {
            console.error(err);
            statusEl.innerHTML = `<span class="error">Ошибка: ${escapeHtml(err.message)}</span>`;
        } finally {
            solveBtn.disabled = false;
        }
    }

    // Пытаемся вытащить JSON из ответа модели (на случай лишнего текста)
    function extractJSON(text) {
        // Если ответ уже чистый JSON
        try { return JSON.parse(text); } catch (_) {}

        // Ищем первую { и последнюю }
        const start = text.indexOf("{");
        const end = text.lastIndexOf("}");
        if (start !== -1 && end > start) {
            try { return JSON.parse(text.slice(start, end + 1)); } catch (_) {}
        }
        return null;
    }

    function escapeHtml(str) {
        return String(str)
            .replace(/&/g, "&amp;")
            .replace(/</g, "&lt;")
            .replace(/>/g, "&gt;")
            .replace(/"/g, "&quot;");
    }

    // Копирование кода
    copyBtn.addEventListener("click", async () => {
        const code = codeBlock.textContent;
        try {
            await navigator.clipboard.writeText(code);
            copyBtn.textContent = "✅ Скопировано";
            copyBtn.classList.add("copied");
            setTimeout(() => {
                copyBtn.textContent = "📋 Скопировать код";
                copyBtn.classList.remove("copied");
            }, 2000);
        } catch (_) {
            // Fallback для старых браузеров
            const ta = document.createElement("textarea");
            ta.value = code;
            document.body.appendChild(ta);
            ta.select();
            document.execCommand("copy");
            ta.remove();
            copyBtn.textContent = "✅ Скопировано";
            setTimeout(() => { copyBtn.textContent = "📋 Скопировать код"; }, 2000);
        }
    });

    solveBtn.addEventListener("click", solveTask);

    // Ctrl+Enter для отправки
    taskInput.addEventListener("keydown", (e) => {
        if ((e.ctrlKey || e.metaKey) && e.key === "Enter") {
            e.preventDefault();
            solveTask();
        }
    });
</script>
</body>
</html>
