# Python_assistent
Um assistente em Python para automatizar tarefas diárias no Windows.

# JARVIS (mençao ao genio da ficçao Stark)
### Assistente Autónomo para Windows

"Automatize qualquer coisa. Só peça."

JARVIS é um agente de IA local que roda no Windows e executa tarefas reais no seu computador, digitando comandos em linguagem natural, sem código e sem configuração.

## O que ele faz

* **Navega na web:** Abre o Chrome, pesquisa, lê páginas e preenche formulários.
* **Controla arquivos:** Cria, move, renomeia, deleta e organiza pastas.
* **Instala e executa programas:** Baixa, instala e roda softwares via terminal.
* **Tem memória:** Lembra das conversas e aprende com os erros.
* **Auto-correção:** Se errar, tenta corrigir sozinho até 3 vezes.
* **Controla o mouse e teclado:** Clica, digita e navega em qualquer janela.
* **Lê a tela:** Captura screenshots e entende o que está aberto.

##**Versão Industrial**
Existe também uma versão especializada:
**Industrial PRO**, desenvolvida para automação de **máquinas de corte a laser**
com:
Monitoramento de produção em tempo real.

Controle de fila de planos de corte.

Aviso de troca de consumíveis (bico/lente).

Consultoria técnica via IA.

Autor
Gervanio Luis Silva

Operador de laser | Desenvolvedor Python | Empenho em automação

## Tecnologia

| Componentes | Tecnologia |
| **Interface** | Tkinter / Custom Tkinter |
| **IA (Cérebro)** | Cerebras API |
| **Automação GUI** | PyAutoGUI |
| **Controle do Chrome** | Chrome DevTools Protocol (CDP) |
| **Memória** | JSON local persistente |
| **Linguagem** | Python 


## Como usar

1. **Instale as dependências** (o próprio JARVIS instala automaticamente ao iniciar):
   ```bash
   pip install requests pyautogui pyperclip pillow websocket-client customtkinter
