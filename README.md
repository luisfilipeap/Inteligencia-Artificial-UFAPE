# Inteligência Artificial — UFAPE

Laboratórios práticos (Jupyter Notebooks) da disciplina **Introdução à Inteligência Artificial**.

| Laboratório | Notebook | Tema |
|---|---|---|
| 01 | [`IA-LAB01-Agentes-Inteligentes.ipynb`](IA-LAB01-Agentes-Inteligentes.ipynb) | Agentes inteligentes: ciclo percepção–ação, medida de desempenho, agentes reflexivos, agentes com memória e o ambiente Taxi do Gymnasium |
| 02 | [`IA-LAB02-Resolucao-de-Problemas-por-Busca.ipynb`](IA-LAB02-Resolucao-de-Problemas-por-Busca.ipynb) | Resolução de problemas por busca: 8-puzzle, BFS, DFS e A\* passo a passo, heurísticas, comparação experimental e planejamento no Taxi do Gymnasium |
| 03 | [`IA-LAB03-Aprendizado-por-Reforco.ipynb`](IA-LAB03-Aprendizado-por-Reforco.ipynb) | Aprendizado por reforço: recompensa, retorno, valor-Q, ε-greedy e Q-learning tabular passo a passo (rato e queijo), desenho de recompensa e Taxi do Gymnasium aprendendo sem modelo |

Os notebooks rodam no seu computador, em **Linux** ou **Windows**:

- **[Linux](#linux-ubuntu-debian-fedora)**
- **[Windows](#windows-10-e-11)**

O Jupyter roda localmente e **abre no navegador** (Chrome, Firefox, Edge…), no endereço `http://localhost:8888`. Depois da instalação, não é preciso internet.

> Só damos suporte à execução local descrita abaixo. Outras plataformas (como o Google Colab) não são suportadas.

---

## Linux (Ubuntu, Debian, Fedora…)

### 1. Instale o Python (só na primeira vez)

Abra um **Terminal** e verifique a versão:

```bash
python3 --version
```

Você precisa do **Python 3.10 ou mais recente**. Se o comando não existir ou a versão for antiga:

```bash
# Ubuntu / Debian
sudo apt update
sudo apt install python3 python3-venv python3-pip git

# Fedora
sudo dnf install python3 python3-pip git
```

### 2. Baixe o repositório (só na primeira vez)

```bash
git clone https://github.com/luisfilipeap/Inteligencia-Artificial-UFAPE.git
cd Inteligencia-Artificial-UFAPE
```

Sem `git`? No GitHub, clique em **Code → Download ZIP**, descompacte e entre na pasta com `cd`.

### 3. Crie o ambiente virtual e instale as dependências (só na primeira vez)

O ambiente virtual (`.venv`) é uma pasta com um Python separado só para este projeto, para não mexer no Python do sistema.

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
```

Depois do `source`, o início da linha do terminal mostra `(.venv)`.

> Erro `ensurepip is not available` ou `No module named venv`? Instale o pacote `python3-venv` (passo 1) e repita.

### 4. Abra o Jupyter no navegador (todas as vezes)

```bash
cd Inteligencia-Artificial-UFAPE      # se ainda não estiver na pasta
source .venv/bin/activate
jupyter notebook
```

O navegador abre sozinho em `http://localhost:8888/tree`. Clique no notebook do laboratório (por exemplo, **`IA-LAB01-Agentes-Inteligentes.ipynb`**).

- O navegador não abriu? Copie do terminal o endereço que começa com `http://localhost:8888/tree?token=...` e cole no navegador.
- Prefere a interface do JupyterLab? Use `jupyter lab` em vez de `jupyter notebook`.

### 5. Para encerrar

Salve o notebook (**Ctrl+S**), feche a aba e, no terminal, pressione **Ctrl+C** (confirme com `y` se ele perguntar). Para sair do ambiente virtual: `deactivate`.

---

## Windows 10 e 11

### 1. Instale o Python (só na primeira vez)

1. Baixe o instalador em https://www.python.org/downloads/windows/ (Python **3.10 ou mais recente**).
2. Na primeira tela do instalador, **marque a caixa “Add python.exe to PATH”** e clique em **Install Now**.
3. Abra o **PowerShell** (menu Iniciar → digite *PowerShell*) e confira:

```powershell
py --version
```

> Se `py` não for reconhecido, tente `python --version`. Se nenhum funcionar, reinstale o Python marcando “Add python.exe to PATH”. Nos comandos abaixo, troque `py` por `python` se for o seu caso.

### 2. Baixe o repositório (só na primeira vez)

- **Sem git:** no GitHub, clique em **Code → Download ZIP** e descompacte (por exemplo, em `Documentos`).
- **Com git** ([git-scm.com](https://git-scm.com/download/win)):

```powershell
git clone https://github.com/luisfilipeap/Inteligencia-Artificial-UFAPE.git
```

No PowerShell, entre na pasta (ajuste o caminho para onde você salvou):

```powershell
cd $HOME\Documents\Inteligencia-Artificial-UFAPE
```

> Dica: no Explorador de Arquivos, abra a pasta do projeto, clique na barra de endereço, digite `powershell` e tecle Enter. O PowerShell abre já dentro da pasta.

### 3. Crie o ambiente virtual e instale as dependências (só na primeira vez)

```powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

Depois da ativação, o início da linha mostra `(.venv)`.

> **Erro “a execução de scripts foi desabilitada neste sistema”** ao rodar `Activate.ps1`? Execute uma única vez:
>
> ```powershell
> Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
> ```
>
> Responda `S` (ou `Y`) e repita o comando de ativação.
>
> Usando o **Prompt de Comando (cmd)** em vez do PowerShell? Ative com `.venv\Scripts\activate.bat`.

### 4. Abra o Jupyter no navegador (todas as vezes)

```powershell
cd $HOME\Documents\Inteligencia-Artificial-UFAPE   # ajuste o caminho
.venv\Scripts\Activate.ps1
jupyter notebook
```

O navegador padrão abre em `http://localhost:8888/tree`. Clique no notebook do laboratório (por exemplo, **`IA-LAB01-Agentes-Inteligentes.ipynb`**).

- O navegador não abriu? Copie do PowerShell o endereço `http://localhost:8888/tree?token=...` e cole no navegador.
- Se o Firewall do Windows perguntar, permita o acesso em **redes privadas**.
- Prefere o JupyterLab? Use `jupyter lab`.

### 5. Para encerrar

Salve (**Ctrl+S**), feche a aba e, no PowerShell, pressione **Ctrl+C**. Para sair do ambiente virtual: `deactivate`.

---

## Executando o notebook

Com o notebook aberto no navegador:

- **Executar tudo do zero:** menu **Kernel → Restart Kernel and Run All Cells…** (ou **Run → Run All Cells**). O notebook roda do início ao fim sem pedir nada.
- **Executar uma célula:** clique nela e pressione **Shift+Enter**.
- As células com `assert` conferem os resultados com as notas de aula. Se uma delas der erro, algum código foi alterado: reinicie o kernel e execute tudo novamente.
- As células marcadas com ✏️ têm parâmetros para você alterar e experimentar.

## Usando o VS Code (alternativa)

1. Instale as extensões **Python** e **Jupyter** da Microsoft.
2. Faça os passos 1 a 3 do seu sistema (Linux ou Windows) para criar o `.venv`.
3. Abra a pasta no VS Code, abra o `.ipynb` e, no canto superior direito, em **Select Kernel**, escolha o Python de `.venv`.

## Problemas comuns

| Sintoma | Solução |
|---|---|
| `jupyter: command not found` / `'jupyter' não é reconhecido` | O ambiente virtual não está ativado. Rode `source .venv/bin/activate` (Linux) ou `.venv\Scripts\Activate.ps1` (Windows) e tente de novo. |
| `ModuleNotFoundError: No module named 'gymnasium'` | O kernel não é o do `.venv`, ou as dependências não foram instaladas. Ative o `.venv`, rode `pip install -r requirements.txt` e abra o Jupyter **a partir do terminal com o `.venv` ativado**. |
| `NameNotFound: Environment Taxi-v4 doesn't exist` | Gymnasium antigo. Rode `pip install --upgrade "gymnasium[toy-text]>=1.3.0"` e reinicie o kernel. |
| Não vejo o mapa do Taxi (Parte IV do Lab 01, Parte V do Lab 02, Parte VIII do Lab 03) | Ele aparece numa **janela separada**, fora do navegador; procure-a na barra de tarefas (pode estar atrás do navegador). Ela pode aparecer como "não respondendo" entre uma célula e outra: é normal, e ela fecha na última célula. Para ver o mapa como texto dentro do notebook, troque `RENDER_MODE = "human"` por `RENDER_MODE = "ansi"` (seção 13 do Lab 01; seção 15 do Lab 02; seção 18 do Lab 03). |
| Porta 8888 ocupada | O Jupyter escolhe outra (8889, 8890…) sozinho; use o endereço mostrado no terminal. |
| O mapa do Taxi aparece com códigos estranhos (`[43m`) | Você está vendo a saída fora do Jupyter. No navegador, as cores aparecem normalmente. |

## Dependências

- Python ≥ 3.10
- `notebook` ≥ 7 (interface no navegador)
- `gymnasium[toy-text]` ≥ 1.3.0 (somente nas partes com o Taxi: Parte IV do Laboratório 01, Parte V do Laboratório 02 e Parte VIII do Laboratório 03)

As demais partes usam apenas a biblioteca padrão do Python.

Testado em Linux com Python 3.11.8, Gymnasium 1.4.0 e Jupyter Notebook 7.6.
