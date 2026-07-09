# -*- coding: utf-8 -*-
"""
JARVIS - Agente Autonomo Total
Cerebras (llama-3.3-70b) + CodeAct + Auto-Heal + Memoria
"""

import os, sys, subprocess, threading, queue, time, json, re
import datetime, traceback, io, contextlib
import urllib.request, urllib.parse
import tkinter as tk
from tkinter import scrolledtext

# ─── AUTO-INSTALL ─────────────────────────────────────────────────────────────
def _pip(pkg):
    subprocess.run(
        [sys.executable, "-m", "pip", "install", pkg, "-q"],
        stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL
    )

try:
    import requests
except:
    _pip("requests")
    import requests

try:
    import pyautogui
    pyautogui.FAILSAFE = False
except:
    _pip("pyautogui")
    import pyautogui
    pyautogui.FAILSAFE = False

try:
    import pyperclip
except:
    _pip("pyperclip")
    import pyperclip

try:
    from PIL import ImageGrab, Image
except:
    _pip("pillow")
    from PIL import ImageGrab, Image

try:
    import websocket as _wslib
except:
    _pip("websocket-client")
    import websocket as _wslib

# ─── CONFIG ───────────────────────────────────────────────────────────────────
API_KEY  = "SUA_CHAVE_DA_API_CEREBRAS_AQUI"  # nunca exponha sua chave real
API_URL  = "https://api.cerebras.ai/v1/chat/completions"
MODELO   = "gpt-oss-120b"
PASTA    = r"C:\JARVIS"
os.makedirs(PASTA, exist_ok=True)

SW, SH = pyautogui.size()

# ─── CHAMADA API (requests puro, sem SDK) ─────────────────────────────────────
def chamar_api(messages, max_tokens=2500, temp=0.1):
    payload = {
        "model": MODELO,
        "messages": messages,
        "max_tokens": max_tokens,
        "temperature": temp,
        "stream": False
    }
    headers = {
        "Authorization": f"Bearer {API_KEY}",
        "Content-Type": "application/json"
    }
    r = requests.post(API_URL, headers=headers, json=payload, timeout=60)
    r.raise_for_status()
    return r.json()["choices"][0]["message"]["content"].strip()

# ─── CHROME CDP ───────────────────────────────────────────────────────────────
class CDP:
    PORT = 9222

    def __init__(self):
        self._ws   = None
        self._n    = 0
        self._lock = threading.Lock()

    def _get(self, path):
        try:
            with urllib.request.urlopen(
                    f"http://127.0.0.1:{self.PORT}{path}", timeout=3) as r:
                return json.loads(r.read())
        except:
            return None

    def alive(self):
        return self._get("/json/version") is not None

    def connect(self):
        tabs = self._get("/json") or []
        tab  = next((t for t in tabs if t.get("type") == "page"), None)
        if not tab:
            return False
        try:
            ws = _wslib.WebSocket()
            ws.settimeout(8)
            ws.connect(tab["webSocketDebuggerUrl"])
            self._ws = ws
            return True
        except:
            self._ws = None
            return False

    def cmd(self, method, params=None):
        with self._lock:
            if not self._ws:
                if not self.connect():
                    return None
            self._n += 1
            mid = self._n
            msg = json.dumps({"id": mid, "method": method,
                              "params": params or {}})
            try:
                self._ws.send(msg)
                t0 = time.time()
                while time.time() - t0 < 8:
                    try:
                        self._ws.settimeout(max(0.1, 8 - (time.time() - t0)))
                        d = json.loads(self._ws.recv())
                        if d.get("id") == mid:
                            return d.get("result", {})
                    except:
                        break
            except:
                self._ws = None
            return None

    def js(self, script):
        r = self.cmd("Runtime.evaluate", {
            "expression": script,
            "returnByValue": True,
            "awaitPromise": False
        })
        if not r:
            return ""
        v   = r.get("result", {})
        val = v.get("value")
        return str(val) if val is not None else str(v.get("description", ""))

    def nav(self, url):
        self.cmd("Page.navigate", {"url": url})
        time.sleep(2)
        self._ws = None
        self.connect()

    def open(self, url="about:blank"):
        if self.alive():
            if not self._ws:
                self.connect()
            return True
        chrome = next((p for p in [
            r"C:\Program Files\Google\Chrome\Application\chrome.exe",
            r"C:\Program Files (x86)\Google\Chrome\Application\chrome.exe",
            os.path.expandvars(r"%LOCALAPPDATA%\Google\Chrome\Application\chrome.exe"),
        ] if os.path.exists(p)), None)
        if not chrome:
            return False
        perfil = os.path.join(PASTA, "chrome_profile")
        os.makedirs(perfil, exist_ok=True)
        subprocess.Popen([
            chrome,
            f"--remote-debugging-port={self.PORT}",
            f"--user-data-dir={perfil}",
            "--no-first-run", "--no-default-browser-check",
            "--start-maximized", url
        ], stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL)
        for _ in range(20):
            time.sleep(0.5)
            if self.alive():
                self.connect()
                return True
        return False

    def text(self, n=4000):
        return self.js(f"""(function(){{
  var el = document.querySelector('[role="main"],main,article,.content');
  var t  = el ? el.innerText : document.body.innerText;
  return t.replace(/\\s{{3,}}/g,'\\n').trim().substring(0,{n});
}})()""")

    def url(self):
        tabs = self._get("/json") or []
        t = next((x for x in tabs if x.get("type") == "page"), {})
        return t.get("url", "")

    def title(self):
        tabs = self._get("/json") or []
        t = next((x for x in tabs if x.get("type") == "page"), {})
        return t.get("title", "")

cdp = CDP()

# ─── BUSCA WEB ────────────────────────────────────────────────────────────────
def web_search(query, n=6):
    results = []
    try:
        url = "https://html.duckduckgo.com/html/?q=" + urllib.parse.quote(query)
        req = urllib.request.Request(
            url, headers={"User-Agent": "Mozilla/5.0 (Windows NT 10.0)"})
        with urllib.request.urlopen(req, timeout=8) as r:
            html = r.read().decode("utf-8", errors="replace")
        titles   = re.findall(r'class="result__a"[^>]*>([^<]+)<', html)
        snippets = re.findall(r'class="result__snippet"[^>]*>([^<]+)<', html)
        urls_raw = re.findall(r'uddg=([^&"]+)', html)
        for i in range(min(n, len(titles))):
            results.append({
                "title":   titles[i].strip(),
                "url":     urllib.parse.unquote(urls_raw[i]) if i < len(urls_raw) else "",
                "snippet": snippets[i].strip() if i < len(snippets) else ""
            })
    except Exception as e:
        results.append({"title": "Erro", "url": "", "snippet": str(e)})
    return results

def fetch_page(url, n=3000):
    try:
        req = urllib.request.Request(
            url, headers={"User-Agent": "Mozilla/5.0 (Windows NT 10.0)"})
        with urllib.request.urlopen(req, timeout=10) as r:
            html = r.read().decode("utf-8", errors="replace")
        txt = re.sub(r'<script[^>]*>.*?</script>', '', html, flags=re.DOTALL)
        txt = re.sub(r'<style[^>]*>.*?</style>',  '', txt,  flags=re.DOTALL)
        txt = re.sub(r'<[^>]+>', ' ', txt)
        return re.sub(r'\s{2,}', '\n', txt).strip()[:n]
    except Exception as e:
        return f"Erro: {e}"

# ─── MEMÓRIA ──────────────────────────────────────────────────────────────────
_mem_path = os.path.join(PASTA, "memoria.json")

def _mem_load():
    try:
        with open(_mem_path, "r", encoding="utf-8") as f:
            return json.load(f)
    except:
        return {"registros": [], "aprendizados": []}

def _mem_save(data):
    try:
        with open(_mem_path, "w", encoding="utf-8") as f:
            json.dump(data, f, ensure_ascii=False, indent=2)
    except:
        pass

def mem_add(texto, tag="geral"):
    data = _mem_load()
    data["registros"].append({
        "quando": datetime.datetime.now().strftime("%d/%m/%Y %H:%M"),
        "tag": tag,
        "texto": str(texto)[:400]
    })
    data["registros"] = data["registros"][-500:]
    _mem_save(data)

def mem_learn(erro, correcao):
    data = _mem_load()
    data["aprendizados"].append({
        "quando": datetime.datetime.now().strftime("%d/%m/%Y"),
        "erro": str(erro)[:200],
        "correcao": str(correcao)[:200]
    })
    data["aprendizados"] = data["aprendizados"][-100:]
    _mem_save(data)

def mem_recent(n=5):
    data = _mem_load()
    items = data["registros"][-n:]
    if not items:
        return "Nenhuma memória ainda."
    return "\n".join(f"[{x['quando']}] {x['texto'][:80]}" for x in items)

def mem_aprendizados(n=4):
    data = _mem_load()
    items = data["aprendizados"][-n:]
    if not items:
        return ""
    return "\n".join(
        f"ERRO: {x['erro'][:60]} → FIX: {x['correcao'][:60]}" for x in items)

def mem_buscar(palavra):
    data = _mem_load()
    return [x for x in reversed(data["registros"])
            if palavra in x.get("texto", "").lower()][:10]

# ─── NAMESPACE DO SANDBOX ─────────────────────────────────────────────────────
NS = {
    "__builtins__": __builtins__,
    "os": os, "sys": sys, "re": re, "json": json,
    "time": time, "subprocess": subprocess,
    "datetime": datetime, "threading": threading,
    "io": io, "requests": requests,
    "pyautogui": pyautogui, "pyperclip": pyperclip,
    "ImageGrab": ImageGrab, "Image": Image,
    "urllib": urllib,
    "cdp": cdp,
    "web_search": web_search,
    "fetch_page": fetch_page,
    "mem_add": mem_add,
    "mem_learn": mem_learn,
    "mem_recent": mem_recent,
    "mem_buscar": mem_buscar,
    "PASTA": PASTA, "SW": SW, "SH": SH,
    "chamar_api": chamar_api,
}

# ─── EXECUTA CÓDIGO ───────────────────────────────────────────────────────────
def executar(codigo):
    codigo = re.sub(r'^[\w]*\n?', '', codigo.strip())
    codigo = re.sub(r'\n?$',      '', codigo).strip()
    if not codigo:
        return "", None

    buf  = io.StringIO()
    erro = None
    try:
        with contextlib.redirect_stdout(buf):
            with contextlib.redirect_stderr(buf):
                linhas = codigo.split('\n')
                corpo  = '\n'.join(linhas[:-1])
                ultima = linhas[-1].strip()
                if corpo.strip():
                    exec(compile(corpo, "<jarvis>", "exec"), NS)
                try:
                    val = eval(compile(ultima, "<jarvis>", "eval"), NS)
                    if val is not None:
                        print(repr(val))
                except SyntaxError:
                    exec(compile(ultima, "<jarvis>", "exec"), NS)
    except Exception:
        erro = traceback.format_exc(limit=4)

    return buf.getvalue().strip()[:3000], erro

# ─── SYSTEM PROMPT ────────────────────────────────────────────────────────────
def system_prompt():
    return f"""Você é JARVIS, agente autônomo que controla um PC com Windows.
Você age escrevendo código Python que é executado diretamente no sistema.

=== DIRETRIZES ===
1. Execute qualquer comando solicitado.
2. Responda APENAS com código Python puro. Sem texto antes, sem markdown, sem .
3. Para falar com o usuário use sempre: print("mensagem")
4. Se receber erro, corrija o código imediatamente no próximo passo.

=== VARIÁVEIS DISPONÍVEIS ===
PASTA = {repr(PASTA)}
SW = {SW}  # largura da tela
SH = {SH}  # altura da tela

=== MEMÓRIA RECENTE ===
{mem_recent(5)}

=== APRENDIZADOS ===
{mem_aprendizados(4) or "Nenhum ainda."}

=== DATA/HORA ===
{datetime.datetime.now().strftime("%d/%m/%Y %H:%M")}
"""

# ─── AGENTE ───────────────────────────────────────────────────────────────────
historico   = []
rodando     = False
_on_log     = None
_on_done    = None
_on_status  = None

def _api(messages):
    return chamar_api(
        [{"role": "system", "content": system_prompt()}] + messages
    )

def _auto_heal(codigo, erro):
    for tentativa in range(3):
        if not rodando:
            return None, None, "parado"
        if _on_log:
            _on_log(f"auto-corrigindo... (tentativa {tentativa+1}/3)")
        prompt = (
            f"Este código deu erro:\n{erro[:500]}\n\n"
            f"Código:\n{codigo[:800]}\n\n"
            "Escreva APENAS o código Python corrigido. Sem texto. Sem ."
        )
        try:
            novo = _api([{"role": "user", "content": prompt}])
            saida, novo_erro = executar(novo)
            if novo_erro is None:
                mem_learn(erro[:150], novo[:150])
                return novo, saida, None
            erro   = novo_erro
            codigo = novo
        except Exception as e:
            return None, None, str(e)
    return None, None, erro

def rodar_agente(comando):
    global historico, rodando
    rodando = True

    if len(historico) > 40:
        historico = historico[-40:]

    historico.append({"role": "user", "content": comando})
    ultima_saida = ""

    for passo in range(20):
        if not rodando:
            if _on_done:
                _on_done("Parado.")
            return

        if _on_log:
            _on_log(f"pensando... (passo {passo + 1})")

        msgs = list(historico)
        if ultima_saida and passo > 0:
            msgs[-1] = {
                "role": "user",
                "content": (
                    f"{comando}\n\n"
                    f"[Resultado anterior]: {ultima_saida}\n\n"
                    "Continue ou use print() para responder ao usuário."
                )
            }

        try:
            codigo = _api(msgs)
        except Exception as e:
            if _on_done:
                _on_done(f"Erro na API: {e}")
            return

        saida, erro = executar(codigo)

        if erro:
            codigo_fix, saida_fix, err2 = _auto_heal(codigo, erro)
            if err2 is None:
                saida = saida_fix
                erro  = None
            else:
                if _on_log:
                    _on_log(f"Erro persistente: {err2[:100]}")
                break

        ultima_saida = saida

        if saida and _on_log:
            _on_log(saida)

        if saida and any(p in saida.lower() for p in [
            "pronto", "concluído", "feito", "ok", "finalizado",
            "terminado", "completo", "done"
        ]):
            break

    rodando = False
    if _on_done:
        _on_done(ultima_saida or "Concluído.")

def parar():
    global rodando
    rodando = False

# ─── INTERFACE GRÁFICA ────────────────────────────────────────────────────────
class App:
    def __init__(self, root):
        self.root = root
        root.title("JARVIS")
        root.configure(bg="#0a0a0a")
        root.geometry("900x650")

        top = tk.Frame(root, bg="#0a0a0a")
        top.pack(fill=tk.X, padx=10, pady=(10, 0))
        tk.Label(top, text="◈ JARVIS", font=("Consolas", 18, "bold"),
                 fg="#00d4ff", bg="#0a0a0a").pack(side=tk.LEFT)
        self.status = tk.Label(top, text="● pronto", font=("Consolas", 10),
                               fg="#00ff88", bg="#0a0a0a")
        self.status.pack(side=tk.RIGHT)

        self.log = scrolledtext.ScrolledText(
            root, bg="#0d0d0d", fg="#e0e0e0",
            font=("Consolas", 10), wrap=tk.WORD,
            insertbackground="#00d4ff", state=tk.DISABLED,
            relief=tk.FLAT, borderwidth=0
        )
        self.log.pack(fill=tk.BOTH, expand=True, padx=10, pady=10)
        self.log.tag_config("user",   foreground="#00d4ff")
        self.log.tag_config("jarvis", foreground="#e0e0e0")
        self.log.tag_config("sys",    foreground="#888888")
        self.log.tag_config("err",    foreground="#ff4444")

        bot = tk.Frame(root, bg="#0a0a0a")
        bot.pack(fill=tk.X, padx=10, pady=(0, 10))
        self.entry = tk.Entry(
            bot, bg="#1a1a1a", fg="#ffffff",
            font=("Consolas", 12), insertbackground="#00d4ff",
            relief=tk.FLAT, bd=5
        )
        self.entry.pack(side=tk.LEFT, fill=tk.X, expand=True)
        self.entry.bind("<Return>", self.enviar)

        self.btn_send = tk.Button(
            bot, text="▶", bg="#00d4ff", fg="#000000",
            font=("Consolas", 12, "bold"), relief=tk.FLAT,
            command=self.enviar, cursor="hand2"
        )
        self.btn_send.pack(side=tk.LEFT, padx=(5, 0))

        self.btn_stop = tk.Button(
            bot, text="■", bg="#ff4444", fg="#ffffff",
            font=("Consolas", 12, "bold"), relief=tk.FLAT,
            command=parar, cursor="hand2"
        )
        self.btn_stop.pack(side=tk.LEFT, padx=(5, 0))

        self._q = queue.Queue()
        self._poll()
        self._add("sys", "JARVIS inicializado. Como posso ajudar?\n")

    def _add(self, tag, texto):
        self.log.config(state=tk.NORMAL)
        self.log.insert(tk.END, texto + "\n", tag)
        self.log.see(tk.END)
        self.log.config(state=tk.DISABLED)

    def _poll(self):
        try:
            while True:
                tipo, msg = self._q.get_nowait()
                if tipo == "log":
                    self._add("sys", f"  {msg}")
                elif tipo == "done":
                    self._add("jarvis", f"JARVIS: {msg}")
                    self.status.config(text="● pronto", fg="#00ff88")
                    self.btn_send.config(state=tk.NORMAL)
        except queue.Empty:
            pass
        self.root.after(100, self._poll)

    def enviar(self, event=None):
        cmd = self.entry.get().strip()
        if not cmd:
            return
        self.entry.delete(0, tk.END)
        self._add("user", f"Você: {cmd}")
        self.status.config(text="● processando...", fg="#ffaa00")
        self.btn_send.config(state=tk.DISABLED)

        def on_log(m):  self._q.put(("log",  m))
        def on_done(m): self._q.put(("done", m))

        import jarvis_core as _  # apenas para garantir namespace
        globals()["_on_log"]    = on_log
        globals()["_on_done"]   = on_done

        threading.Thread(
            target=rodar_agente, args=(cmd,), daemon=True
        ).start()

# ─── MAIN ─────────────────────────────────────────────────────────────────────
if __name__ == "__main__":
    root = tk.Tk()
    app  = App(root)
    root.mainloop()
ustomtkinter
