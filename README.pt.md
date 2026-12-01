# arckhe-AI-CONSULT — ARCKHÉ AI

> Tradução para português do README original. [English](README.md)

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.9+-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Flask-3.0+-000000?style=for-the-badge&logo=flask&logoColor=white" alt="Flask">
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="License">
  <img src="https://img.shields.io/badge/Platform-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey?style=for-the-badge" alt="Platform">
</p>

<h1 align="center">AI Strategy Factory</h1>

<p align="center">
  <strong>Generate comprehensive AI strategy deliverables for any company in minutes, not weeks.</strong>
</p>

<p align="center">
  <a href="#-quick-start">Quick Start</a> •
  <a href="#-features">Features</a> •
  <a href="#-how-it-works">How It Works</a> •
  <a href="#-deliverables">Deliverables</a> •
  <a href="#-installation">Installation</a> •
  <a href="#-usage">Usage</a>
</p>

---

## What Is This?

Insira o nome de uma empresa → Obtenha um pacote completo de estratégia de IA:

| Output | Description |
|--------|-------------|
| **15 Strategic Documents** | Tech inventory, pain points, roadmaps, ROI analysis |
| **Architecture Diagrams** | Auto-generated Mermaid visualizations |
| **Executive Presentations** | PowerPoint decks ready for stakeholders |
| **Implementation Reports** | Detailed Word documents with recommendations |

**Custo por análise: ~US$ 0,05–0,50** usando as APIs do Perplexity e do Gemini

---

## Complete Beginner? Start Here

<details>
<summary><strong>Click here if you're new to coding or feeling intimidated</strong></summary>

### Don't Panic! Here's What This Actually Does

Esta ferramenta é como ter uma empresa de consultoria em uma caixa. Você digita o nome de uma empresa (como "Nike" ou "sua padaria local") e ela automaticamente:

1. **Pesquisa** a empresa usando IA (como ter um assistente de pesquisa) 2. **Escreve** 15 documentos de estratégia profissionais (como se tivesse um consultor) 3. **Cria** apresentações em PowerPoint e documentos em Word (como se tivesse um analista)

**É isso.** Você não precisa entender o código. Você só precisa executá-lo.

### What You Need (The Actual Requirements)

| What | Why | How Long to Get |
|------|-----|-----------------|
| A computer | Windows, Mac, or Linux all work | You probably have this |
| Python installed | The programming language this runs on | 5 minutes |
| Two free API keys | To use Perplexity and Gemini AI | 10 minutes |
| Claude Code (optional) | Makes everything 10x easier | 2 minutes |

### The Absolute Easiest Way (Using Claude Code)

Se você tiver o [Claude Code](https://claude.ai/code) instalado, basta dizer:

```
Clone the repo at https://github.com/promptadvisers/ai-strategy-factory and help me set it up and run it
```

O Claude Code vai: - Baixar todos os arquivos - Instalar tudo o que for necessário - Ajudar você a obter as chaves de API - Executar o aplicativo para você

**Esse é todo o processo se você usar o Claude Code.**

### Step-by-Step for Complete Beginners (Without Claude Code)

#### Step 1: Install Python (5 minutes)

**No Mac:** 1. Abra o Terminal (pesquise "Terminal" no Spotlight) 2. Digite: `python3 --version` 3. Se você vir um número de versão, está tudo pronto! 4. Caso contrário, acesse [python.org/downloads](https://python.org/downloads) e baixe

**No Windows:** 1. Acesse [python.org/downloads](https://python.org/downloads) 2. Baixe e execute o instalador 3. **IMPORTANTE:** Marque a caixa "Adicionar Python ao PATH" 4. Clique em Instalar

#### Step 2: Get Your API Keys (10 minutes)

Você precisa de duas chaves de API gratuitas:

**Chave da API da Perplexity:** 1. Acesse [perplexity.ai](https://perplexity.ai) 2. Crie uma conta (gratuita) 3. Acesse Configurações → API 4. Clique em "Gerar chave de API" 5. Copie-a para um local seguro (parece com `pplx-abc123...`)

**Chave da API do Gemini:** 1. Acesse [aistudio.google.com/apikey](https://aistudio.google.com/apikey) 2. Faça login com o Google 3. Clique em "Criar chave de API" 4. Copie-a para um local seguro (se parece com "AIzaSy...")

#### Step 3: Download This Project (2 minutes)

**Opção A – Baixar o ZIP (a mais fácil):** 1. Clique no botão verde "Código" na parte superior desta página 2. Clique em "Baixar ZIP" 3. Descompacte a pasta em algum lugar onde você possa encontrá-la (como a área de trabalho)

**Opção B – Usar o Git:**
```bash
git clone https://github.com/promptadvisers/ai-strategy-factory.git
```

#### Step 4: Set Up the Project (3 minutes)

1. Abra o Terminal (Mac) ou o Prompt de Comando (Windows)

2. Acesse a pasta:
   ```bash
   cd Desktop/ai-strategy-factory   # or wherever you put it
   ```

3. Execute a configuração:
   ```bash
   python setup.py    # On Windows
   python3 setup.py   # On Mac
   ```

4. Adicione suas chaves de API: - Abra o arquivo `.env` em qualquer editor de texto - Substitua o texto do espaço reservado pelas suas chaves reais - Salve o arquivo

#### Step 5: Run It! (1 minute)

```bash
python -m strategy_factory.webapp    # Windows
python3 -m strategy_factory.webapp   # Mac
```

Seu navegador abrirá em **http://localhost:8888**

Digite o nome de qualquer empresa e clique em "Iniciar análise"!

### Example Commands to Give Claude Code

Depois de configurar o projeto, veja o que você pode pedir ao Claude Code para fazer:

```
"Run an AI strategy analysis for Tesla"
```

```
"Generate a comprehensive strategy report for my company [describe your company]"
```

```
"Start the web interface so I can analyze multiple companies"
```

```
"What companies have I already analyzed?"
```

```
"Help me understand the ROI calculator output for Stripe"
```

### What If Something Goes Wrong?

**"Python não encontrado"** — Verifique se o Python está instalado (etapa 1) — No Windows, verifique se você marcou a opção "Adicionar Python ao PATH" durante a instalação — Tente reiniciar o terminal/prompt de comando

**"Erro na chave da API"** — Verifique novamente se o seu arquivo `.env` contém as chaves corretas — Certifique-se de que não haja espaços extras — Certifique-se de que as chaves estejam em linhas separadas

**"Módulo não encontrado"** — Execute `pip install -r requirements.txt` novamente — Verifique se você está na pasta certa

**Ainda está com problemas?** - Abra um tíquete no GitHub - Ou pergunte ao Claude Code: "Estou recebendo este erro: [cole o erro]. Me ajude a corrigir isso."

### You've Got This!

Sério, a parte mais difícil é conseguir as chaves de API. Depois que elas estiverem configuradas, é só clicar em botões. E, se você tiver o Claude Code, ele pode literalmente fazer tudo isso por você.

</details>

---

## Quick Start

### Option 1: Docker (Recommended for VPS)

```bash
# Clone the repository
git clone https://github.com/linnoff88-dev/arckhe-AI-CONSULT.git
cd AI-CONSULT

# Create .env file with your API keys
cp .env.example .env
# Edit .env with your actual keys

# Build and run with Docker Compose
docker-compose up -d

# View logs
docker-compose logs -f
```

Abra **http://your-server-ip:8888** ou **http://localhost:8888**

```bash
# Stop the application
docker-compose down

# Rebuild after code changes
docker-compose up -d --build
```

### Option 2: Claude Code (Easiest)

Se você tiver o [Claude Code](https://claude.ai/code):

```
Just say: "Clone and run the AI Strategy Factory for me"
```

### Option 3: Manual Setup

```bash
# Clone the repository
git clone https://github.com/linnoff88-dev/arckhe-AI-CONSULT.git
cd AI-CONSULT

# Run the setup script (works on Windows, macOS, Linux)
python setup.py

# Add your API keys to .env file
# Then run the web app
python -m strategy_factory.webapp
```

Abra **http://localhost:8888** e insira o nome de uma empresa!

---

## Features

### Research Engine
- **Perplexity AI** para inteligência empresarial em tempo real - 9 a 18 consultas direcionadas por análise - Agregação automática de fontes

### Document Synthesis
- **Google Gemini 2.5 Flash** para geração de documentos - 15 modelos especializados de entregas - Resultados consistentes com qualidade de consultoria

### Export Options
- Documentos em Markdown - Apresentações em PowerPoint (PPTX) - Relatórios em Word (DOCX) - Diagramas de arquitetura (PNG)

### User Experience
- Interface web bonita - Acompanhamento do progresso em tempo real - Retomada de análises interrompidas - Suporte multiplataforma

---

## How It Works

```
┌─────────────────────────────────────────────────────────────────────┐
│                         USER INPUT                                   │
│                    "Analyze Stripe"                                  │
└─────────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    PHASE 1: RESEARCH                                 │
│                                                                      │
│   Perplexity AI queries:                                            │
│   • Company overview & business model                               │
│   • Technology stack & infrastructure                               │
│   • Industry landscape & competitors                                │
│   • AI/ML current initiatives                                       │
│   • Pain points & challenges                                        │
│   • Strategic priorities                                            │
│                                                                      │
│   Output: Comprehensive research JSON                               │
└─────────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    PHASE 2: SYNTHESIS                                │
│                                                                      │
│   Google Gemini generates:                                          │
│   • 15 markdown deliverables                                        │
│   • Mermaid diagram code                                            │
│   • Structured recommendations                                      │
│                                                                      │
│   Output: Strategy documents                                        │
└─────────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    PHASE 3: GENERATION                               │
│                                                                      │
│   Final outputs:                                                    │
│   • 2 PowerPoint presentations                                      │
│   • 2 Word documents                                                │
│   • 5+ architecture diagrams                                        │
│                                                                      │
│   Output: Executive-ready deliverables                              │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Deliverables

### Strategic Assessment
| # | Document | Description |
|:-:|----------|-------------|
| 1 | **Tech Inventory** | Current technology stack assessment |
| 2 | **Pain Points** | Department-by-department analysis |
| 3 | **Maturity Assessment** | AI readiness scoring (1-5 scale) |
| 4 | **Mermaid Diagrams** | Current & future state architecture |

### Implementation Planning
| # | Document | Description |
|:-:|----------|-------------|
| 5 | **Roadmap** | 30/60/90/180/360 day implementation plan |
| 6 | **Quick Wins** | Low-effort, high-impact opportunities |
| 7 | **Vendor Comparison** | Build vs buy framework |
| 8 | **License Consolidation** | Software optimization recommendations |
| 9 | **ROI Calculator** | Cost-benefit analysis with projections |

### Governance & Policy
| # | Document | Description |
|:-:|----------|-------------|
| 10 | **AI Policy** | Acceptable use policy template |
| 11 | **Data Governance** | Data management framework |
| 12 | **Change Management** | Training and adoption playbook |

### Resources
| # | Document | Description |
|:-:|----------|-------------|
| 13 | **Prompt Library** | Starter prompts by department |
| 14 | **Use Case Library** | Department-specific AI applications |
| 15 | **Glossary** | AI terms explained for stakeholders |

### Executive Outputs
| Type | File | Description |
|------|------|-------------|
| PPTX | Executive Summary | Board-ready presentation |
| PPTX | Full Findings | Detailed analysis deck |
| DOCX | Strategy Report | Comprehensive written report |
| DOCX | Statement of Work | Implementation proposal |

---

## Installation

### Prerequisites

| Requirement | How to Get |
|-------------|------------|
| Python 3.9+ | [python.org](https://www.python.org/downloads/) |
| Docker (for VPS) | [docker.com/get-docker](https://docs.docker.com/get-docker/) |
| Perplexity API Key | [perplexity.ai/settings/api](https://www.perplexity.ai/settings/api) |
| Gemini API Key | [aistudio.google.com/apikey](https://aistudio.google.com/apikey) |

### Docker Installation (VPS/Production)

```bash
# 1. Install Docker and Docker Compose on your VPS
# Ubuntu/Debian:
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
sudo apt install docker-compose-plugin

# 2. Clone the repository
git clone https://github.com/linnoff88-dev/arckhe-AI-CONSULT.git
cd AI-CONSULT

# 3. Set up environment
cp .env.example .env
nano .env  # Add your API keys

# 4. Run with Docker Compose
docker-compose up -d

# 5. Check logs
docker-compose logs -f ai-consult
```

### Manual Installation

```bash
# 1. Clone the repository
git clone https://github.com/linnoff88-dev/arckhe-AI-CONSULT.git
cd AI-CONSULT

# 2. Create virtual environment
python3 -m venv venv

# 3. Activate it
source venv/bin/activate        # macOS/Linux
# OR
.\venv\Scripts\activate         # Windows

# 4. Install dependencies
pip install -r requirements.txt

# 5. Set up environment
cp .env.example .env
```

### Configure API Keys

Edite o arquivo `.env` com suas chaves:

```env
PERPLEXITY_API_KEY=pplx-xxxxxxxxxxxxxxxxxxxx
GEMINI_API_KEY=AIzaSyxxxxxxxxxxxxxxxxxxxxxxxxx
```

### Docker Commands Reference

```bash
# Start application
docker-compose up -d

# Stop application
docker-compose down

# View logs
docker-compose logs -f

# Rebuild after changes
docker-compose up -d --build

# Access container shell
docker-compose exec ai-consult bash

# Remove all containers and volumes
docker-compose down -v
```

---

## Usage

### Web Interface (Recommended)

```bash
python -m strategy_factory.webapp
```

Em seguida, abra **http://localhost:8888**

### Command Line

```bash
# Quick analysis (~$0.05, 2-3 minutes)
python -m strategy_factory.main run "Stripe"

# With context
python -m strategy_factory.main run "Stripe" --context "B2B payments, fintech"

# Comprehensive analysis (~$0.50, 5-10 minutes)
python -m strategy_factory.main run "Stripe" --mode comprehensive

# Check status
python -m strategy_factory.main status "Stripe"

# Resume interrupted analysis
python -m strategy_factory.main resume "Stripe"

# List all analyses
python -m strategy_factory.main list
```

---

## Project Structure

```
ai-strategy-factory/
├── strategy_factory/           # Main package
│   ├── webapp.py              # Flask web application
│   ├── main.py                # CLI entry point
│   ├── config.py              # Configuration
│   ├── models.py              # Data models
│   ├── progress_tracker.py    # State management
│   │
│   ├── research/              # Phase 1: Research
│   │   ├── orchestrator.py
│   │   ├── perplexity_client.py
│   │   └── query_templates.py
│   │
│   ├── synthesis/             # Phase 2: Synthesis
│   │   ├── orchestrator.py
│   │   ├── gemini_client.py
│   │   └── prompts/           # 15 deliverable prompts
│   │
│   └── generation/            # Phase 3: Generation
│       ├── orchestrator.py
│       ├── pptx_generator.py
│       ├── docx_generator.py
│       └── mermaid_renderer.py
│
├── output/                    # Generated deliverables
├── docs/                      # Documentation
├── requirements.txt
├── setup.py
└── README.md
```

---

## API Costs

| API | Model | Cost | Use Case |
|-----|-------|------|----------|
| Perplexity | sonar | $0.001/1K tokens | Quick research |
| Perplexity | sonar-pro | $0.003/1K tokens | Deep research |
| Gemini | 2.5-flash | $0.075/1M input | Document synthesis |

**Custos típicos:** - Modo rápido: **US$ 0,02–0,05** por empresa - Modo completo: **US$ 0,30–0,80** por empresa

---

## Troubleshooting

<details>
<summary><strong>Port already in use</strong></summary>

O aplicativo encontra automaticamente uma porta disponível. Ou especifique uma:

```bash
python -m strategy_factory.webapp --port 9000
```

</details>

<details>
<summary><strong>API key errors</strong></summary>

1. Verifique se o arquivo `.env` existe na raiz do projeto 2. Verifique se as chaves estão corretas (sem espaços extras) 3. Verifique se as contas da API têm créditos

</details>

<details>
<summary><strong>Module not found</strong></summary>

```bash
# Make sure you're in the virtual environment
source venv/bin/activate  # macOS/Linux
.\venv\Scripts\activate   # Windows

# Reinstall dependencies
pip install -r requirements.txt
```

</details>

<details>
<summary><strong>Windows-specific issues</strong></summary>

- Use o PowerShell ou o Prompt de Comando (não o Git Bash) - Pode ser necessário executar como Administrador - Use `python` em vez de `python3`

</details>

<details>
<summary><strong>macOS-specific issues</strong></summary>

- A porta 5000 é usada pelo AirPlay Receiver (usamos a 8888 por padrão) - Instale as ferramentas do Xcode: `xcode-select --install`

</details>

---

## Contributing

As contribuições são bem-vindas! Consulte [CONTRIBUTING.md](CONTRIBUTING.md) para obter as diretrizes.

### Areas for Contribution

- [ ] Additional LLM providers (OpenAI, Anthropic)
- [ ] PDF export option
- [ ] Industry-specific templates
- [ ] Caching for repeated queries
- [ ] Batch processing multiple companies

---

## License

Licença MIT – consulte [LICENÇA](LICENSE) para obter mais informações.

---

## Acknowledgments

- [Perplexity AI](https://www.perplexity.ai/) - Research capabilities
- [Google Gemini](https://ai.google.dev/) - Document synthesis
- [python-pptx](https://python-pptx.readthedocs.io/) - PowerPoint generation
- [python-docx](https://python-docx.readthedocs.io/) - Word document generation

---

<p align="center">
  <strong>Built with Claude Code</strong><br>
  <sub>The AI-powered development assistant</sub>
</p>
