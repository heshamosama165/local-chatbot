# Local Chatbot (Flask + LangChain + your own model servers)

A small chat app in the same shape as your course project: one Flask file, one
model file, one HTML page, one stylesheet, one script. The difference is that it
answers your question in the chat window instead of returning a support-analysis
JSON object.

Runs fully offline against the OpenAI-compatible servers you already have on
ports 8080, 8081 and 8082.

## Run it on Windows in VS Code

1. Unzip so the folder looks like `...\local-chatbot\app.py`.
2. In VS Code: **File > Open Folder** and pick `local-chatbot`.
3. **Terminal > New Terminal** (PowerShell).
4. Create and activate a virtual environment:

   ```powershell
   python -m venv .venv
   .venv\Scripts\Activate.ps1
   ```

   If PowerShell blocks the script:
   `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass` and run the
   activate line again.

5. Install the packages:

   ```powershell
   pip install -r requirements.txt
   ```

6. Start your model servers first:

   ```
   8080  MiniCPM5-2B
   8081  .\llama-server.exe -m LFM2.5-1.2B-Thinking-Q6_K.gguf --threads 4 -c 8192 --n-gpu-layers 0 --port 8081
   8082  LFM2.5-1.2B-Instruct
   ```

   The Thinking model answers with its reasoning first, so if replies come back
   empty or cut off, raise `CHATBOT_MAX_TOKENS` (for example 1024).
7. Run the app:

   ```powershell
   python app.py
   ```

8. Open **http://127.0.0.1:5000/** in the browser. There is no `/chat` page.
   The course's "Test your application" button opens the same root URL.

Shortcut: double-click `start.bat`. It creates the environment, installs the
packages and starts the app.

### Try the page with no model servers running

```powershell
$env:CHATBOT_MOCK = "1"
python app.py
```

The page works, replies are canned, and a yellow banner says mock mode is on.
Close that terminal (or `Remove-Item Env:CHATBOT_MOCK`) to talk to the real models.

### If port 5000 is already in use

```powershell
netstat -ano | findstr :5000
taskkill /PID <the-pid-on-the-right> /F
```

Kill only that PID, not every `python.exe`, or your model servers die with it.

## What is different from the course version

- **It answers.** `model.py` returns the model's reply as plain text
  (`StrOutputParser`), and the page shows that reply. The course version asked
  for `summary` / `sentiment` / `category` / `action`, so the chat had no answer
  to display.
- **Nothing runs on import.** The course `model.py` called all three models at
  the bottom of the file, so every reload ran the tests again before Flask could
  serve the page. Here the model only runs when you send a message.
- **Conversation history.** The last 12 turns are sent with each message, so
  follow-up questions work. The course version sent one message at a time.
- **Safe text rendering.** Replies are inserted with `textContent`, so a model
  reply containing HTML or a `<script>` tag shows up as text instead of running.
- **The send button has its icon and spinner.** In the course HTML those
  elements did not exist, so `setLoadingState` threw and Send appeared to hang.
- **Readable errors.** A stopped server shows "Can't reach MiniCPM5-2B (8080) at
  http://127.0.0.1:8080/v1" instead of a Python stack trace in the browser.
- **Server status.** Under the model dropdown: "2 of 3 model servers reachable".
- **Timeout, no retries.** A hung server returns an error after
  `CHATBOT_TIMEOUT` seconds instead of spinning forever.

## Files

| File | What it does |
| --- | --- |
| `app.py` | Flask routes: `GET /` (page), `POST /api/chat` (reply), `GET /api/status` (which servers answer) |
| `model.py` | Model list, prompt, LangChain chain, error messages, mock mode |
| `templates/index.html` | Chat page |
| `static/script.js` | Sends messages, renders replies as text |
| `static/styles.css` | Styling |
| `tests/test_app.py` | Offline checks (mock mode, no model server needed) |
| `start.bat` | One-click start on Windows |

## Settings

All optional; the defaults match the course ports. Set them in PowerShell before
`python app.py`, or edit the constants at the top of `model.py`.

| Variable | Default | Meaning |
| --- | --- | --- |
| `MINICPM_2B_URL` | `http://127.0.0.1:8080/v1` | Base URL of the first server |
| `LFM_THINKING_URL` | `http://127.0.0.1:8081/v1` | Second server (LFM2.5-1.2B-Thinking) |
| `LFM_INSTRUCT_URL` | `http://127.0.0.1:8082/v1` | Third server |
| `MINICPM_2B_MODEL`, `LFM_THINKING_MODEL`, `LFM_INSTRUCT_MODEL` | the loaded model names | Model id the server expects |
| `CHATBOT_TEMPERATURE` | `0.7` | Higher is more varied |
| `CHATBOT_MAX_TOKENS` | `512` | Reply length cap |
| `CHATBOT_TIMEOUT` | `120` | Seconds to wait for one reply |
| `CHATBOT_MOCK` | off | `1` = canned replies, no model calls |
| `PORT` | `5000` | Flask port |
| `FLASK_DEBUG` | off | `1` = auto-reload while you edit |

Use `127.0.0.1`, not `localhost`. On Windows `localhost` can resolve to the IPv6
address `::1`, and servers that only listen on IPv4 then look "down".

## Troubleshooting

| What you see | What it means |
| --- | --- |
| "Can't reach ... at http://127.0.0.1:8080/v1" | That server is not running, is on another port, or is still loading the model |
| "not on that model name (404)" | The base URL must end in `/v1`, and the model name must match the server's id. Check `http://127.0.0.1:8080/v1/models` in the browser |
| "The model sent an empty reply" | The server answered with nothing. Look at that server's console |
| First reply takes a long time | The model is loading into memory. Later replies are faster. Raise `CHATBOT_TIMEOUT` if needed |
| "Could not reach the Flask server" | `app.py` stopped. Check the terminal, start it again |
| Page still shows an old placeholder | Another program still holds port 5000. Use the `netstat` step above |
| Reply looks like your question restated | That model is weak at answering. Try the Thinking model, or lower `CHATBOT_TEMPERATURE` |

## Tests

```powershell
python -m unittest discover -s tests -v
```

These run in mock mode, so they do not touch your model servers.

## Optional: put the course's structured fields back

If you want `summary`, `sentiment`, `category` and `action` again next to a real
answer: add a `response: str` field to a Pydantic model, add a line to the system
prompt telling the model to answer in `response`, parse with
`PydanticOutputParser`, and return `parsed.response` as the reply text. Small
local models sometimes emit broken JSON, which is why this starter asks for plain
text first..
