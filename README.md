# JARVIS
### Assistente Autónomo para Windows

"Automatize qualquer coisa. Só peça."

JARVIS é um agente de IA local que roda no Windows e executa tarefas reais no seu computador, digitando comandos em linguagem natural, sem código e sem configuração.

---

## O que ele faz

* **Navega na web:** Abre o Chrome, pesquisa, lê páginas e preenche formulários.
* **Controla arquivos:** Cria, move, renomeia, deleta e organiza pastas.
* **Instala e executa programas:** Baixa, instala e roda softwares via terminal.
* **Tem memória:** Lembra das conversas e aprende com os erros.
* **Auto-correção:** Se errar, tenta corrigir sozinho até 3 vezes.
* **Controla o mouse e teclado:** Clica, digita e navega em qualquer janela.
* **Lê a tela:** Captura screenshots e entende o que está aberto.

---

## Tecnologia

| Componente | Tecnologia |
| :--- | :--- |
| **Interface** | Tkinter / Custom Tkinter |
| **IA (Cérebro)** | Cerebras API |
| **Automação GUI** | PyAutoGUI |
| **Controle do Chrome** | Chrome DevTools Protocol (CDP) |
| **Memória** | JSON local persistente |
| **Linguagem** | Python 3.10+ |

---

## Como usar

1. **Instale as dependências** (o próprio JARVIS instala automaticamente ao iniciar):
   ```bash
   pip install requests pyautogui pyperclip pillow websocket-client customtkinter
