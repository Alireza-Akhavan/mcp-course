# MCP — مجموعه نوت‌بوک‌های فارسی

ترتیب اجرا:

| # | نوت‌بوک | موضوع |
|---|---|---|
| 00 | `00_Setup.ipynb` | نصب و آماده‌سازی (ویندوز و لینوکس)، تست کلید OpenAI |
| 01 | `01_First_Server_Raw_JSON_RPC.ipynb` | اولین سرور MCP و پیام‌های خام JSON-RPC (initialize، tools/list، tools/call، session) |
| 02 | `02_Python_Client_SDK.ipynb` | کلاینت پایتونی SDK رسمی و MCP Inspector |
| 03 | `03_Transports.ipynb` | stdio، SSE و Streamable HTTP (stateful و stateless) |
| 04 | `04_Designing_Tools.ipynb` | طراحی ابزار خوب: schema، خروجی ساختاریافته، خطا، annotation، progress |
| 05 | `05_Tools_with_OpenAI.ipynb` | حلقه‌ی فراخوانی ابزار با OpenAI به‌صورت دستی + **اولین چت‌بات** (`chat_openai.py`) |
| 06 | `06_LangChain_MCP_Tools.ipynb` | MultiServerMCPClient و create_agent با چند سرور + **چت‌بات با حافظه** (`chat_langchain.py`) |
| 07 | `07_Context_Progress_Logging.ipynb` | Context: گزارش پیشرفت، لاگ، پیام‌های خام، stateful/stateless، کشف پویا، Callbacks در LangChain |
| 08 | `08_LangChain_Resources_Prompts.ipynb` | Resource و Prompt Template در LangChain + **چت‌بات نهایی** (`chat_full.py`) |
| 09 | `09_Sampling_Roots.ipynb` | قابلیت‌های کلاینت: Sampling (LLM کلاینت) و Roots (پوشه‌های مجاز) |
| 10 | `10_Authorization.ipynb` | احراز دسترسی با OAuth 2.1 و JWT، خطاهای 401/403، scope، Auth0 (اختیاری) |

چت‌بات‌های ترمینالی (بعد از اجرای نوت‌بوک مربوط، از داخل همین پوشه):

```bash
python chat_openai.py      # notebook 05
python chat_langchain.py   # notebook 06
python chat_full.py        # notebook 08
```

شروع سریع:

```bash
python -m venv .venv
# Windows: .venv\Scripts\Activate.ps1     Linux: source .venv/bin/activate
pip install -r requirements.txt
copy .env.example .env      # Linux: cp .env.example .env   (then put your OPENAI_API_KEY in it)
jupyter lab
```

- مدل: `gpt-5.2` (در هر نوت‌بوک با متغیر `MODEL` قابل تغییر است).
- نسخه‌ها: `mcp>=1.30,<2`، چون `langchain-mcp-adapters` هنوز با mcp 2.x سازگار نیست. جزئیات در نوت‌بوک ۰۰.
- پوشه‌ی `servers/` کد سرورهاست. هر نوت‌بوک با `%%writefile` همین فایل‌ها را دوباره می‌سازد.
- `mcp_helpers.py` توابع کمکی مشترک است: اجرای سرور در پس‌زمینه و رفع مشکلات Jupyter روی ویندوز.
