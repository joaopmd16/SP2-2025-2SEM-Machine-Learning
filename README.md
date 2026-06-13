# Sprint 4: Aplicação Web para Previsão de Risco de Acidentes

Este projeto é a entrega da Sprint 4, focada na operacionalização de um modelo de Machine Learning. A aplicação web foi desenvolvida em Streamlit e permite ao usuário obter previsões de risco de acidentes em tempo real.

A aplicação carrega o pipeline de Machine Learning (modelo `RandomForestClassifier`) treinado na Sprint 3. O pipeline realiza todo o pré-processamento necessário (scaling de dados numéricos e one-hot encoding de dados categóricos) antes de gerar a previsão.

## 📂 Conteúdo do Projeto

* `app.py`: Script principal da aplicação web Streamlit.
* `melhor_modelo_risco_carga.pkl`: O pipeline de ML serializado (pré-processadores + modelo RandomForest).
* `requirements.txt`: Lista de dependências Python necessárias para rodar o projeto.
* `README.md`: Este arquivo de instruções.

## 🚀 Como Executar

Siga estes passos para configurar e rodar a aplicação localmente.

**Pré-requisitos:**
* Python 3.7+ instalado.
* Acesso ao terminal (PowerShell, CMD, ou o terminal integrado do VS Code).

### 1. Preparar o Ambiente

Após descompactar o arquivo `.zip` do projeto, abra um terminal na pasta raiz (ex: `C:\...\\Sprint 4 ML`).

### 2. Criar e Ativar um Ambiente Virtual

É altamente recomendado o uso de um ambiente virtual para isolar as dependências do projeto.

```bash
# 1. Criar o ambiente (pasta .venv)
python -m venv .venv

# 2. Ativar o ambiente (Windows)
.\.venv\Scripts\activate

# (Se estiver no macOS/Linux, use: source .venv/bin/activate)

# Instala os pacotes do projeto
pip install -r requirements.txt

#iniciar o servidor do Streamlit
streamlit run app.py

#Aqui está o README.md pronto. Copie e cole todo o conteúdo abaixo, começando pelos # e terminando no ---, em um novo arquivo chamado README.md.
Markdown

# Sprint 4: Aplicação Web para Previsão de Risco de Acidentes

Este projeto é a entrega da Sprint 4, focada na operacionalização de um modelo de Machine Learning. A aplicação web foi desenvolvida em Streamlit e permite ao usuário obter previsões de risco de acidentes em tempo real.

A aplicação carrega o pipeline de Machine Learning (modelo `RandomForestClassifier`) treinado na Sprint 3. O pipeline realiza todo o pré-processamento necessário (scaling de dados numéricos e one-hot encoding de dados categóricos) antes de gerar a previsão.

## 📂 Conteúdo do Projeto

* `app.py`: Script principal da aplicação web Streamlit.
* `melhor_modelo_risco_carga.pkl`: O pipeline de ML serializado (pré-processadores + modelo RandomForest).
* `requirements.txt`: Lista de dependências Python necessárias para rodar o projeto.
* `README.md`: Este arquivo de instruções.

## 🚀 Como Executar

Siga estes passos para configurar e rodar a aplicação localmente.

**Pré-requisitos:**
* Python 3.7+ instalado.
* Acesso ao terminal (PowerShell, CMD, ou o terminal integrado do VS Code).

### 1. Preparar o Ambiente

Após descompactar o arquivo `.zip` do projeto, abra um terminal na pasta raiz (ex: `C:\...\\Sprint 4 ML`).

### 2. Criar e Ativar um Ambiente Virtual

É altamente recomendado o uso de um ambiente virtual para isolar as dependências do projeto.

```bash
# 1. Criar o ambiente (pasta .venv)
python -m venv .venv

# 2. Ativar o ambiente (Windows)
.\.venv\Scripts\activate

# (Se estiver no macOS/Linux, use: source .venv/bin/activate)

3. Instalar as Dependências

Com o ambiente virtual ativado (você verá (.venv) no início da linha do terminal), instale todos os pacotes necessários:
Bash

# Atualiza o pip (recomendado)
python -m pip install --upgrade pip

# Instala os pacotes do projeto
pip install -r requirements.txt

4. Executar a Aplicação Streamlit

Uma vez que as dependências estejam instaladas, execute o comando abaixo para iniciar o servidor do Streamlit:
Bash

streamlit run app.py

Se o comando acima falhar (comum em algumas configurações do Windows), use esta forma mais robusta:
Bash

python -m streamlit run app.py

5. Acessar no Navegador

A aplicação será aberta automaticamente no seu navegador padrão. Caso não abra, acesse o endereço fornecido no terminal