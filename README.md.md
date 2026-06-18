# CrewAI — Setup do Ambiente

Guia para criar o ambiente virtual (venv) em **Python 3.12** e rodar o notebook
`01_blog_post_crew.ipynb` no VS Code / Jupyter.

## Pré-requisitos

- macOS
- [Homebrew](https://brew.sh) instalado
- Python 3.12

> **Por que Python 3.12 e não 3.9:** o `crewai` exige Python `>=3.10` e `<3.14`.
> O Python 3.9 chegou ao fim de vida em outubro de 2025 e, além de não ser mais
> suportado, trava o `crewai` em versões antigas e o `pip` na versão 26.0.1.

## 1. Instalar o Python 3.12

```bash
brew install python@3.12
python3.12 --version
```

## 2. Criar a venv (a partir da raiz do projeto)

```bash
# Se houver uma venv antiga ativada (ex.: Python 3.9), saia dela primeiro
deactivate 2>/dev/null

# Na raiz do projeto:
rm -rf .venv                 # remove a venv antiga, se existir (apaga so a pasta .venv)
python3.12 -m venv .venv
source .venv/bin/activate

python --version             # deve mostrar 3.12.x
```

> O `rm -rf .venv` apaga apenas a pasta da venv. O `.env` e o notebook permanecem intactos.

## 3. Instalar as dependências

```bash
pip install --upgrade pip
pip install -r requirements.txt
```

## 4. Configurar a chave do LLM

Crie um arquivo `.env` na raiz do projeto com a chave do provedor usado pelo
CrewAI. Exemplo para OpenAI:

```
OPENAI_API_KEY=sua_chave_aqui
```

## 5. Registrar e selecionar o kernel no VS Code

```bash
python -m ipykernel install --user --name crewai-312 --display-name "Python 3.12 (CrewAI)"
```

No VS Code, abra o notebook e selecione o kernel **"Python 3.12 (CrewAI)"** no
canto superior direito. Em seguida, clique em **Run All**.

> Alternativa: se o VS Code exibir o aviso "requires the ipykernel package",
> o botão **Install** que ele oferece faz a mesma instalação do passo 5.

## 6. Travar as versões exatas a partir do ambiente real

Depois de instalar, gere o lock com o que está de fato instalado na venv
(em vez de versões estimadas):

```bash
pip freeze > requirements.lock.txt
```

Para conferir as versões instaladas das dependências diretas:

```bash
pip show crewai python-dotenv ipykernel | grep -E "^(Name|Version)"
```

---

## Referência rápida de comandos

```bash
brew install python@3.12
deactivate 2>/dev/null
rm -rf .venv
python3.12 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
python -m ipykernel install --user --name crewai-312 --display-name "Python 3.12 (CrewAI)"
pip freeze > requirements.lock.txt
```# asimov-crewai-blogpost
