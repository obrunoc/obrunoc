# Bruno Carvalho

**Desenvolvimento de Software · Inteligência Artificial · Automação**

Construo software e automações que eliminam trabalho manual e repetitivo. Gosto de entender o processo antes de escrever código, para resolver o problema certo.

## 🚀 Projeto principal: [Ápice Clips](https://apiceclips.com)

Plataforma SaaS que acompanha lives, identifica os melhores momentos pela reação do chat e gera cortes verticais legendados, prontos para publicar. Repositório privado.

**Pipeline**

1. **Captura:** gravação da live e do chat (Streamlink, yt-dlp)
2. **Detecção:** ranking de picos de reação no chat, com filtro de spam
3. **Análise:** transcrição com Whisper (faster-whisper) e enquadramento com YOLOX (ONNX) + rastreador próprio
4. **Renderização:** FFmpeg/x264 em 1080x1920, com formatos extras 1:1 e 16:9
5. **Entrega:** upload para o Cloudflare R2, links temporários e notificação Web Push

**Arquitetura**

- **Web:** Next.js na Vercel
- **Dados:** Supabase (PostgreSQL) com Row Level Security
- **Processamento:** worker em Python com fila de pedidos e inferência local em GPU (CUDA), sem APIs de IA pagas
- **IA generativa:** LLM local (Qwen via llama.cpp) para títulos, descrições e hashtags
- **Pagamentos:** assinaturas e Pix via Asaas, com webhooks

**Desafios de engenharia**

- **33% menos tempo** de processamento em uma live de teste, com leituras paralelas e YOLOX na GPU, mantendo o mesmo resultado
- Fila sobreposta (preparo na GPU, codificação na CPU): **24% menos tempo** em medição posterior, com vídeos idênticos byte a byte
- Verificação automática de qualidade que rejeita cortes com barras pretas, com testes no pre-push

## O que faço

- **Automação:** fluxos que integram sistemas e executam tarefas operacionais
- **IA aplicada:** LLMs, visão computacional e transcrição de áudio
- **Integrações e software sob medida:** APIs, conectores e ferramentas internas

## Stack

**Linguagens:** Python · JavaScript · SQL<br>
**Web e dados:** Next.js · Node.js · FastAPI · PostgreSQL / Supabase · Cloudflare R2 · Vercel<br>
**IA e mídia:** LLMs & Prompt Engineering · Agentes de IA · Whisper · YOLOX / ONNX · OpenCV · FFmpeg<br>
**Automação:** n8n / Make · APIs REST · Git

## Formação

Bacharelado em Sistemas de Informação, Uninter (em andamento).

## Contato

📧 bruno@socdefense.com

![giphy](https://github.com/user-attachments/assets/1593b83b-31be-48d2-aa7f-ce282ee4586c)
