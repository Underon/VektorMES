# VktorMES
App de Inventário e Produção Industrial com Sincronização Offline (Protótipo Inicial focado para Gráficas)

**VektorMES** é uma aplicação web de gestão industrial (MES — *Manufacturing Execution System*) concebida para gráficas comerciais, unidades de embalagem e indústrias transformadoras — com foco na realidade operacional de empresas em Portugal e Cabo Verde.

A plataforma centraliza o acompanhamento de **Ordens de Produção (OP)**, **apontamento de turno** (produção boa, refugo/apara e paragens), **controlo de stock e movimentos**, **rastreabilidade completa de lotes** e **cálculo de eficiência OEE**, incluindo ainda um **Estúdio de Pitch** integrado com exportação para PowerPoint (`.pptx`) e geração de **vídeo narrado por voz feminina de IA**.

---

## Funcionalidades Principais

### 1. Gestão de Ordens de Produção (`Produção` & `Detalhe OP`)
- Visualização detalhada de cada ordem (ex.: `OP-261204-001` — *Caixa cosmética Aurora*).
- Alteração de etapa em tempo real (`Preparação`, `Em produção`, `Acabamento`, `Controlo de qualidade`, `Concluída`).
- Métricas de progresso instantâneas: quantidade planeada, produção boa com percentagem concluída, refugo/apara separado e tempo produtivo acumulado.
- Registo de novos apontamentos por turno e máquina (`Apontar produção`).
- Criação de novas ordens de produção com máquina, cliente, prioridade e data de entrega.

### 2. Inventário, Alertas de Stock e Movimentos (`Materiais` & `Movimentos`)
- Catálogo de substratos, tintas, chapas offset e acabamentos com código de lote ativo e localização em armazém.
- Deteção automática de materiais abaixo do stock mínimo (com indicador numérico dinâmico na barra lateral e notificações operacionais).
- Registo auditável de movimentos (`Consumo OP`, `Entrada`, `Ajuste`) com alocação direta aos lotes consumidos da respetiva OP.

### 3. Rastreabilidade de Lotes (`Rastreabilidade`)
- Pesquisa instantânea por código de lote (ex.: `L-2408-01`, `T-CY-091`, `CH-8812`), matéria-prima, fornecedor, máquina ou cliente final.
- Ligação direta entre a entrada de matéria-prima e a ordem de produção onde foi consumida.

### 4. Eficiência Global de Equipamentos (`Eficiência OEE`)
- Decomposição do **OEE** por centro de trabalho (`Disponibilidade × Desempenho × Qualidade`).
- Recálculo automático dos indicadores de disponibilidade e qualidade da máquina sempre que um novo apontamento é registado.

### 5. Operação Multi-Unidade & Preferências (`Visão geral` & `Definições`)
- Seletor de unidade fabril na barra lateral (ex.: *Lisboa* / *Porto*, facilmente adaptável para *Praia* / *Mindelo*).
- Suporte completo a **Modo Claro** e **Modo Escuro**, persistência automática em `localStorage` e centro de notificações operacionais.

### 6. Estúdio de Pitch, PowerPoint & Vídeo com Voz Feminina IA (`Apresentação Pitch`)
- Apresentação comercial de 7 slides (estilo Canva 16:9, duração alvo de 5 minutos) adaptada ao mercado cabo-verdiano.
- Modelo 100% editável diretamente na interface (títulos, métricas, cartões e guião de narração).
- Cronómetro regressivo de 5 minutos, roteiro de demonstração em 60 segundos e Q&A de apoio.
- Exportação direta para **PowerPoint (`.pptx`)** editável com notas do orador embutidas em cada slide (`pptxgenjs`).
- Geração de **vídeo HD 16:9 (`.webm`)** sincronizado com **voz feminina de IA** (`gemini-3.8-flash-lite-tts` via servidor Express), pronto para pré-visualizar e descarregar.

---

## Stack Tecnológica

- **Frontend:** React 19, TypeScript, Vite 8, Tailwind CSS v4, Lucide Icons
- **Backend:** Node.js, Express, `tsx`, `@google/genai` (API Gemini v1beta para Text-to-Speech no servidor)
- **Exportação & Media:** `pptxgenjs` (geração de `.pptx`), HTML5 Canvas + Web Audio API + `MediaRecorder` (geração de vídeo `.webm`)

---

## Estrutura do Projeto

```text
├── server.ts                        # Servidor Express + endpoint /api/tts/slide + Vite middleware
├── src/
│   ├── App.tsx                      # Estado global da planta, navegação e persistência local
│   ├── index.css                    # Tokens Tailwind CSS v4 e suporte Light/Dark
│   ├── types/mes.ts                 # Tipagens TypeScript (OPs, Lotes, Movimentos, OEE, Pitch)
│   ├── data/
│   │   ├── initialData.ts           # Dados iniciais da fábrica, materiais, movimentos e OEE
│   │   └── pitchData.ts             # Slides do pitch (Cabo Verde), guião 5 min e Q&A
│   ├── utils/
│   │   ├── format.ts                # Formatação numérica pt-PT e timestamps
│   │   ├── exportPitchPptx.ts       # Gerador de apresentação PowerPoint (.pptx)
│   │   └── pitchVideoGenerator.ts   # Renderizador de vídeo 16:9 + síntese de voz feminina IA
│   └── components/
│       ├── Sidebar.tsx              # Barra lateral fixa, seletor de unidade e navegação
│       ├── TopBar.tsx               # Breadcrumbs contextuais e centro de notificações
│       ├── OrderDetailView.tsx      # Ecrã Detalhe OP (métricas, lotes consumidos e apontamentos)
│       ├── ProductionOrdersView.tsx # Lista, pesquisa e filtros de Ordens de Produção
│       ├── OverviewView.tsx         # Painel executivo da unidade fabril
│       ├── MaterialsView.tsx        # Gestão de stock e alertas de reposição
│       ├── MovementsView.tsx        # Histórico de movimentos de armazém
│       ├── TraceabilityView.tsx     # Pesquisa e matriz de rastreabilidade de lotes
│       ├── OeeView.tsx              # Análise OEE por equipamento
│       ├── PitchDeckView.tsx        # Estúdio de Pitch editável, PPTX e Vídeo IA
│       ├── UserSettingsView.tsx     # Perfil do operador, tema claro/escuro e reset de dados
│       └── Modals.tsx               # Modais de apontamento, movimento de stock, nova OP e ajuda
```

---

## Configuração e Execução Local

### Pré-requisitos
- **Node.js** `>= 22`
- **npm** `>= 10`
- Chave de API Gemini (`GEMINI_API_KEY`) para a síntese de voz feminina de IA no servidor.

### 1. Instalar dependências
```bash
npm install
```

### 2. Configurar variáveis de ambiente
Crie um ficheiro `.env` na raiz a partir do exemplo:
```bash
cp .env.example .env
```
Preencha a variável `GEMINI_API_KEY` no `.env`:
```env
GEMINI_API_KEY="SUA_CHAVE_GEMINI"
```

### 3. Executar em desenvolvimento
```bash
npm run dev
```
A aplicação e a API ficam disponíveis em `http://localhost:3000`.

### 4. Build e execução em produção
```bash
npm run build
npm start
```

### 5. Verificação de tipos
```bash
npm run lint
```

---

## Notas de Segurança
- A variável `GEMINI_API_KEY` é lida exclusivamente no servidor (`server.ts`) e nunca é exposta ao código do navegador.
- Toda a geração de áudio TTS passa pelo endpoint `POST /api/tts/slide`.

---

## Licença
Projeto distribuído sob licença **Apache-2.0**.
