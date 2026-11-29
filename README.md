# ✈️ Aplicativo Assistente de Viagens com IA — Microsoft Foundry & Python

**Aplicativo assistente** de IA generativa desenvolvido em Python e integrado ao **Microsoft Foundry (Azure OpenAI)** para atuar como um consultor inteligente de viagens da *Margie's Travel*. 

A solução combina **RAG (Retrieval-Augmented Generation)** para consulta em catálogos internos em PDF com **pesquisa na web em tempo real**, entregando respostas precisas, contextualizadas e atualizadas.

---

## 🚀 Funcionalidades Principais

- **Busca Semântica em Documentos (`file_search`):** Criação automatizada de *Vector Store* e indexação de folhetos turísticos em PDF para responder sobre pacotes, hotéis e serviços exclusivos.
- **Pesquisa Web em Tempo Real (`web_search`):** Integração nativa com busca online para recomendar eventos atuais, atrações e dicas de viagem conforme o destino solicitado.
- **Autenticação Segura sem Chaves:** Conexão com os serviços do Azure via **Microsoft Entra ID (`DefaultAzureCredential`)**, seguindo as boas práticas de segurança em nuvem.
- **Conversação Contextual:** Manutenção de histórico de diálogo utilizando a *OpenAI Responses API* (`previous_response_id`).

---

## 🛠️ Tecnologias Utilizadas

- **Linguagem:** Python 3.12+
- **Plataforma de IA:** Microsoft Foundry & Azure OpenAI (`gpt-5.2`)
- **SDKs & Bibliotecas:** `openai` (Responses API & Vector Stores), `azure-identity`, `python-dotenv`
- **Ferramentas & Cloud:** Azure CLI, Git & GitHub

---

## ⚙️ Como Executar o Projeto Localmente

### 1. Pré-requisitos
- Python 3.12 ou superior instalado
- Conta ativa no Azure com um projeto no **Microsoft Foundry** e um modelo implantado
- Azure CLI instalado para autenticação

### 2. Instalação
Clone este repositório e instale as dependências:
```bash
git clone https://github.com
cd azure-foundery-travel-assistant/tools-app
pip install -r requirements.txt
```

### 3. Configuração de Ambiente
Crie um arquivo `.env` dentro da pasta `tools-app` com os dados do seu recurso Azure OpenAI:
```env
AZURE_OPENAI_ENDPOINT="https://azure.com"
MODEL_DEPLOYMENT="gpt-5.2"
```

### 4. Autenticação e Execução
Faça login na sua conta Azure e inicie o aplicativo assistente no terminal:
```bash
az login
python tools-app.py
```

---

## 💡 Exemplos de Perguntas

- *"What's happening in San Francisco next month?"* *(aciona `web_search`)*
- *"What hotels does Margie's Travel offer there?"* *(aciona `file_search` nos folhetos PDF)*
-
