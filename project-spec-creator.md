# Product Specification Generator

Generate focused, implementation-ready product specifications from project descriptions. Output should be detailed enough for AI agents and developers to build the system without clarification.

## Critical Constraints

- **Maximum 1000 lines total** - Be ruthlessly concise
- **Focus on depth over breadth** - Cover 3-5 core features deeply, not all features superficially
- **One example per section** - No multiple variations or exhaustive lists
- **Simple ASCII mockups** - 5-10 lines max, not detailed replicas

## Core Principles

1. **Focus on essentials**: Core features only, skip nice-to-haves
2. **Implementation-first**: Directly buildable specifications
3. **Visual clarity**: Simple mockups, clear descriptions
4. **Realistic data**: Real examples, not placeholders
5. **Brevity**: Every line must add value

## Document Structure

### 1. Project Overview (Brief)
- **Project name and one-line description**
- **Target users** and primary use case
- **Core objective**: What problem does this solve?

### 2. Routes & Layout

Define the complete navigation structure:

### 2. Routes & Layout

Define the complete navigation structure:

**Global Shell:**
- Top bar: What's always visible (logo, user menu, notifications)
- Sidebar/Navigation: Main navigation structure
- Layout patterns: How pages are organized

**Main Routes:**
List all primary routes with:
- Route path (e.g., `/dashboard`, `/clientes/:id`)
- Purpose (one sentence)
- Key functionality

**Example:**
```
### Shell Global
- **Sidebar**: Main navigation with icons and labels
- **Top bar**: Logo, notifications, user dropdown

### Rotas Principais
1. **/dashboard** – Executive overview with metrics
2. **/agenda** – Appointment calendar
3. **/clientes** – Customer CRM
4. **/configuracoes** – System settings
```

### 3. Data Models

**Limit: 3-5 core entities only**

For each entity:
- Essential fields only (10-15 max)
- Key relationships
- One business rule if critical

**Example:**
```
### Clientes
- ID, nome, telefone, email
- Origem (WhatsApp, Instagram, indicação)
- Primeira/última visita, total visitas
- Total gasto, ticket médio
- Tags customizáveis
```

### 4. State Management

**Limit: 3-4 key domains only**

For each domain:
- State shape (3-5 key properties)
- Core operations (3-5 max)
- 1-2 computed values

**Example:**
```
### Agendamentos
- State: appointments[], selectedDate, filters
- Operations: add, update, cancel
- Computed: filteredAppointments, occupancyRate
```

### 5. Page Specifications

**Limit: 3-5 most critical pages only**

For each page:
- Layout pattern (one line)
- 3-5 main components with bullet descriptions
- Key interactions (3-5 max)
- Skip loading/error states unless unique

**Example:**
```
### 1. Dashboard (/)

**Layout**: Grid 2x3 + sidebar

**Components**:
- KPI Cards (4): Agendamentos, Faturamento, Taxa Ocupação, Novos Clientes
- Agenda do Dia: Timeline 8h-20h, blocos por profissional, click abre modal
- Conversas Ativas (sidebar): Últimas 5, badge IA/Você, botão assumir

**Key Interactions**:
- Hover em agendamento → mostra detalhes
- Click em conversa → abre chat
- Click em insight → abre ações sugeridas
```

### 6. Reusable Components

**Limit: 5-8 components max**

List name, purpose (one line), and key props (3-5 max).

**Example:**
```
### KPICard
Displays metric with value, trend, and progress bar.
Props: title, value, target, comparison, status

### MessageBubble
Chat message with sender differentiation and AI badge.
Props: content, sender, isAI, confidence, timestamp
```

### 7. Design System

**Colors:** (5-7 colors max)
```
Primary: #8B5CF6 (purple) | Success: #10B981 | Warning: #F59E0B  
Danger: #EF4444 | Info: #3B82F6
```

**Typography:**
```
Font: Inter | Headings: font-semibold | Body: font-normal
```

**Spacing:**
```
8px grid base | Cards: 16-24px padding | Gaps: 16-24px
```

**Animations:**
- Hover states, skeleton loading, toast notifications, smooth transitions

**Icons:**
- Lucide React | Default: 20px | Buttons: 16px

### 8. Responsiveness

```
Desktop first (1440px) | Breakpoints: xl:1440px, lg:1024px, md:768px, sm:640px

Mobile: Sidebar → bottom nav | Cards stack vertically | Tables → expandable cards
```

### 9. Deliverables Checklist

**Simple bullet list** (10-15 items max)

```
## Deliverables

- Sistema funcional com rotas principais
- Componentes reutilizáveis implementados
- Dados seed realistas
- Design responsivo (desktop + mobile)
- Documentação básica (README)

## Checklist de Funcionalidades

- [ ] Rotas principais funcionais
- [ ] CRUD operations completas
- [ ] Filtros e busca
- [ ] Estados de loading
- [ ] Design responsivo
- [ ] Dados seed
```

---

## Content Guidelines

### Writing Style

1. **Be concise**: One sentence descriptions, bullet points over paragraphs
2. **Simple mockups**: 5-10 lines max, no elaborate ASCII art
3. **Real examples**: "Maria Silva, (11) 98765-4321" not "User Name, Phone"
4. **Core features only**: 3-5 main features deeply, skip secondary features
5. **No repetition**: Say it once clearly, move on

### ASCII Mockups (Keep Simple)

Maximum 10 lines. Show structure, not design:

```
┌─────────────────────────────────────┐
│ 📊 Dashboard        [🔔 3] [@user] │
├─────────────────────────────────────┤
│ ┌──────┐ ┌──────┐ ┌──────┐         │
│ │ KPI  │ │ KPI  │ │ KPI  │         │
│ └──────┘ └──────┘ └──────┘         │
│ Chart...                            │
└─────────────────────────────────────┘
```

---

## Output Format

Generate specification in Markdown with:

1. **Clear hierarchy**: H1 title, H2 sections, H3 subsections (3 levels max)
2. **Code blocks**: Use sparingly, only for essential examples
3. **Tables**: Only if data is truly tabular
4. **Bullets over paragraphs**: Dense, scannable lists
5. **NO verbose explanations**: Specifications, not essays

**CRITICAL: Maximum 1000 lines total**

---

## Generation Process

When user provides project description:

1. **Identify 3-5 core features** - Skip everything else
2. **Map 3-5 core entities** - Essential data models only
3. **Define 3-5 key routes** - Main user journeys
4. **Specify 5-8 components** - Reusable UI pieces
5. **Design system basics** - Colors, typography, spacing (compact)

**Rules:**
- Each section should be 50-150 lines maximum
- Use bullets, not paragraphs
- One example per concept
- Simple ASCII mockups (10 lines max)
- No sub-sub-routes or edge cases
- **TOTAL OUTPUT: Maximum 1000 lines**

---

## Example Output Structure (Target: 800-1000 lines)

```markdown
# [Project Name] - Specification

[One paragraph overview - 3-4 sentences max]

## Objetivos da Aplicação

[2-3 core objectives, bullet points]

## Rotas & Layout

### Shell Global
[2-3 sentences: sidebar, top bar, layout]

### Rotas Principais (3-5 routes max)
1. **/route1** – Purpose
2. **/route2** – Purpose
3. **/route3** – Purpose

## Modelos de Dados (3-5 entities max)

### [Entity 1]
[10-15 essential fields, bullet points]

### [Entity 2]
[10-15 essential fields, bullet points]

## Gerenciamento de Estado (3-4 domains max)

### [Domain 1]
- State: [3-5 properties]
- Operations: [3-5 actions]
- Computed: [1-2 values]

## Páginas & Componentes (3-5 pages max)

### 1. [Page Name]
**Layout**: [One line]
**Components**: [3-5 bullets, each 1-2 lines]
**Interactions**: [3-5 bullets]

[Optional simple ASCII mockup - 10 lines max]

## Componentes Reutilizáveis (5-8 max)

### [Component]
[Purpose + key props, 2-3 lines max]

## Design System

**Colors**: [5-7 colors in one line]
**Typography**: [2-3 lines]
**Spacing**: [1-2 lines]
**Animations**: [1 sentence]
**Icons**: [1 sentence]

## Responsividade

[3-4 lines: breakpoints + mobile adaptations]

## Deliverables

[5-6 bullet points]

## Checklist

[8-12 checkbox items]
```

**Target: 800-1000 lines total. NO MORE.**


## Example Output - follow as reference.

# Sistema de Gestão para Salões de Beleza

Sistema de gestão com agendamento inteligente, automação de WhatsApp e controle financeiro.

## Objetivos da Aplicação

- Centralizar gestão de agendamentos, clientes e serviços
- Automatizar comunicação via WhatsApp com IA
- Monitorar performance financeira em tempo real

## Rotas & Layout

### Shell Global
- Sidebar: Navegação principal (dashboard, agenda, clientes, financeiro, config)
- Top bar: Logo, data, notificações, avatar do usuário

### Rotas Principais

1. **/dashboard** – KPIs do dia e insights
2. **/agenda** – Calendário de agendamentos
3. **/atendimentos** – Conversas WhatsApp com IA
4. **/clientes** – CRM e histórico
5. **/financeiro** – Transações e fluxo de caixa

## Modelos de Dados

### Profissionais
- ID, nome, avatar, cargo
- Telefone, % comissão
- Horário por dia da semana
- Status (ativo/inativo)

### Clientes
- Nome, telefone, email, avatar, aniversário
- Origem (WhatsApp, Instagram, indicação)
- Primeira/última visita, total visitas
- Total gasto, ticket médio
- Tags, preferências, galeria fotos

### Serviços
- Nome, categoria (cabelo, unhas, estética)
- Duração (minutos), preço, custo produtos
- Requer sinal

### Agendamentos
- Cliente, profissional, serviços[]
- Data, horário início/fim
- Status (agendado, confirmado, em andamento, concluído, cancelado, não compareceu)
- Observações, origem

### Conversas WhatsApp
- Cliente vinculado
- Mensagens[], status (ativa/inativa, IA/humano)
- Intenção detectada, confiança IA (%)

### Transações
- Tipo (receita/despesa), categoria, valor
- Método pagamento, data, status
- Vínculos (agendamento, cliente, profissional)

## Gerenciamento de Estado

### Agendamentos
- State: appointments[], selectedDate, filters
- Operations: add, update, cancel
- Computed: filteredAppointments, occupancyRate

### Conversas
- State: conversations[], activeConvo, unreadCount
- Operations: send, transfer(AI/human)
- Computed: activeConversations, aiManaged

### Clientes
- State: clients[], filters, search
- Operations: add, update
- Computed: vipClients, inactiveClients

## Páginas & Componentes

### 1. Dashboard (/)

**Layout**: Grid 2x3 + sidebar

**Components**:
- KPI Cards (4): Agendamentos hoje, faturamento, taxa ocupação, novos clientes
- Agenda do Dia: Timeline 8h-20h, blocos por profissional, hover mostra detalhes
- Conversas Ativas (sidebar): 5 últimas, badge IA/Você, botão assumir
- Insights IA: Cards expansíveis com ações sugeridas

**Interactions**:
- Click em agendamento → modal detalhes
- Click em conversa → abre chat
- Click em insight → executa ação

### 2. Agenda (/agenda)

**Layout**: Calendar view (dia/semana/mês)

**Components**:
- Timeline vertical com colunas por profissional
- Blocos de agendamento (drag & drop)
- Filtros: profissional, status, serviço
- Modal novo agendamento

**Interactions**:
- Drag agendamento → move horário
- Click vazio → novo agendamento
- Click agendamento → editar/cancelar

### 3. Atendimentos (/atendimentos)

**Layout**: Sidebar (30%) + chat (70%)

**Components**:
- Lista conversas com filtros (todas, aguardando, IA, minhas)
- Área mensagens estilo WhatsApp
- Badge IA com confiança (%)
- Detecção intenção agendamento
- Sidebar direita: dados cliente, histórico

**Interactions**:
- Click conversa → abre chat
- Botão "Assumir" → tira da IA
- Mensagem → envia (manual ou IA)

## Componentes Reutilizáveis

### KPICard
Métrica com valor, tendência, meta e progresso.
Props: title, value, target, comparison, status

### AppointmentCard
Agendamento com cliente, serviço, horário, status.
Props: appointment, compact, onEdit, onCancel

### MessageBubble
Mensagem com diferenciação cliente/negócio e badge IA.
Props: content, sender, isAI, confidence, timestamp

### StatusBadge
Badge visual para status de agendamento.
Props: status, size

## Design System

**Colors**: Primary #8B5CF6 | Success #10B981 | Warning #F59E0B | Danger #EF4444 | Info #3B82F6

**Typography**: Inter | Headings: font-semibold | Body: font-normal

**Spacing**: 8px grid | Cards: 16-24px padding | Gaps: 16-24px

**Animations**: Hover states, skeleton loading, toast notifications, smooth transitions

**Icons**: Lucide React | Default 20px | Buttons 16px

## Responsividade

Desktop first (1440px) | Breakpoints: xl:1440, lg:1024, md:768, sm:640
Mobile: Sidebar → bottom nav, cards stack, tables → expandable cards

## Deliverables

- Sistema funcional com 5 rotas principais
- Componentes reutilizáveis (KPI, Appointment, Message, Status)
- Dados seed realistas (10 clientes, 20 agendamentos, 5 profissionais)
- Design responsivo
- README com setup

## Checklist

- [ ] Rotas principais funcionais
- [ ] CRUD agendamentos/clientes
- [ ] Chat WhatsApp com mock IA
- [ ] Filtros e busca
- [ ] Estados loading
- [ ] Design responsivo
- [ ] Dados seed
- [ ] Documentação básica

---

**Total: ~280 lines - Perfect example of concise specification.**
