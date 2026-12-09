# 🐛 Delfos + Lucia - Configuração para MacBook M4

Este diretório contém a configuração limpa do ecossistema **Delfos/Lucia**, pronto para ser executado em um MacBook M4 com Apple Silicon.

## 🍎 macOS M4 com Apple Silicon

Este sistema foi configurado para rodar **localmente** no seu MacBook M4, usando:
- **Ollama** (recomendado para macOS) - Fácil de usar
- **llama.cpp** (alternativa avançada) - Máximo controle
- **MLX** (framework nativo Apple) - Otimizado para Apple Silicon

## 📦 O que está incluído

- **Configurações do Hermes** - Agentes para trabalho com ferramentas
- **Configurações do OpenClaw** - Agente para pesquisa e contexto (read-only)
- **Prompts de Lucia** - IA Companheira para apoio emocional e mapeamento de padrões
- **Documentação técnica** - Arquitetura, requisitos e protocolos
- **Scripts de instalação** - Comandos para setup no macOS

## 🍎 Requisitos para MacBook M4

| Requisito | Mínimo | Recomendado |
|-----------|--------|-------------|
| **Sistema** | macOS 14+ (Sonoma) | macOS 15+ (Sequoia) |
| **Chips** | Apple M1/M2/M3/M4 | M4 ou superior |
| **Memória RAM** | 16GB | 24GB+ |
| **Armazenamento** | 50GB livre | 100GB livre |

## 📋 Pré-requisitos

### Opção A: Ollama (Recomendado - Mais Fácil)

```bash
# 1. Instalar Homebrew
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# 2. Instalar Ollama
brew install ollama

# 3. Baixar modelo Qwen 3.5 9B (~4.5 GB)
ollama pull qwen3.5:9b

# 4. Verificar instalação
ollama list
```

### Opção B: llama.cpp (Avançado)

```bash
# 1. Instalar Homebrew
brew install cmake make git

# 2. Clonar e compilar llama.cpp
git clone https://github.com/ggerganov/llama.cpp
cd llama.cpp
make -j$(sysctl -n hw.ncpu)

# 3. Criar symlink
sudo ln -s $(pwd)/bin/llama-cli /usr/local/bin/llama-cli
```

### Opção C: MLX (Nativo Apple)

```bash
pip install mlx-lm

# Ou usar container Docker
docker pull ghcr.io/ml-explore/mlx-lm
```

## 🚀 Instalação Rápida

### Passo 1: Clonar

```bash
git clone <REPO> delfos-lucia
cd delfos-lucia
```

### Passo 2: Ambiente Virtual

```bash
python3.11 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
```

### Passo 3: Baixar Modelo (Escolha uma opção)

**Ollama:**
```bash
ollama pull qwen3.5:9b
```

**llama.cpp:**
```bash
huggingface-cli download Qwen/Qwen2.5-72B-Instruct/qwen2.5-9b-instruct-q5_k_m.gguf -O modelo.gguf
```

**MLX:**
```bash
pip install mlx-lm
mlx-lm download Qwen/Qwen2.5-72B-Instruct
```

### Passo 4: Iniciar Servidor de IA

**Com Ollama:**
```bash
ollama serve qwen3.5:9b --host 127.0.0.1 --port 8081
# Ou usar porta padrão
ollama serve --host 0.0.0.0 --port 11434
```

**Com llama.cpp:**
```bash
./server -m modelo.gguf -port 8081 -c 4096 -n 2048
```

### Passo 5: Configurar Agente

Editar `config/config.yaml` com o caminho do modelo ou usar Ollama.

### Passo 6: Iniciar Agente

```bash
source .venv/bin/activate
python -m hermes_agent
```

## 🤖 Agentes do Sistema

### Hermes (Ferramentas + Memória)
- **Função:** Acesso a ferramentas web, arquivos, terminal
- **Modelo:** Qwen 3.5 9B
- **Porta:** 8081

### OpenClaw (Pesquisa + Contexto)
- **Função:** Leitura web, busca, extração (read-only)
- **Modelo:** Qwen 3.5 9B

### Lucia (IA Companheira)
- **Função:** Apoio emocional, mapeamento de padrões
- **Modelo:** Qwen 3.5 9B
- **Protocolos:** Ciclo A-C-M-M-C

## ⚙️ Otimização Apple Silicon

```bash
# Verificar GPU
sysctl -n hw.ncpu

# Ollama usa GPU automaticamente
ollama serve qwen3.5:9b

# Verificar uso de GPU
watch -i "sudo powermetrics --samplers energy_efficient_power_usage -n 10 --interval 1"
```

## 📁 Estrutura

```
delfos-lucia/
├── config/
│   ├── config.yaml          # Hermes
│   └── openclaw-config.yaml # OpenClaw
├── docs/
│   ├── Lucia_Core_Prompt.md
│   ├── IDENTITY.md
│   ├── RISK_PROTOCOL.md
│   └── Requirements_Architecture.md
├── .hermes/
│   ├── memories/
│   ├── skills/
│   ├── plugins/
│   └── cron/
└── logs/
```

## 🆘 Troubleshooting

### Modelo não carrega
```bash
ollama list  # Verificar modelo
ollama pull qwen3.5:9b  # Baixar novamente
```

### Porta 8081 em uso
```bash
lsof -i :8081  # Verificar processo
kill $(lsof -t -i:8081)  # Matar processo
```

### Memória insuficiente
```bash
free -h  # Verificar memória
# Ollama usa ~6GB para Qwen 3.5 9B
```

---

**Licença:** Proprietária - Uso interno
**Última atualização:** 2026-11-25
