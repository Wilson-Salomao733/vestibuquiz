# VestibuQuiz

> Plataforma de **estudo gamificado para ENEM e vestibular**: o aluno joga contra amigos com **questões reais do ENEM**,
> e escolas e professores acompanham a turma.

**Site:** [vestibuquiz.com.br](https://vestibuquiz.com.br) · **App:** iOS e Android (Expo / React Native)

> Este repositório é uma **vitrine pública** do projeto (documentação). O código-fonte é privado.

---

## O problema

Estudar para o vestibular é, para muita gente, **solitário, repetitivo e desmotivante**: listas de questões, apostilas
e cursinhos que dependem só de disciplina. Do outro lado, escolas e professores têm pouca visibilidade de **quem está
estudando, o quê e com que resultado**.

## A solução

O VestibuQuiz transforma questões reais do ENEM em **partidas multiplayer**:

1. O aluno **cria uma sala** e compartilha o código com os amigos.
2. Todos respondem as **mesmas questões ao mesmo tempo**, em tempo real, e o ranking aparece na hora.
3. O sistema registra desempenho por área e **adapta a trilha de estudo** ao que o aluno mais erra.
4. Escolas criam **turmas e acompanham** o progresso dos alunos.

A competição amigável vira o motivo para voltar todo dia.

## O que a plataforma faz

| Área | Descrição |
|---|---|
| **Quiz multiplayer** | Salas com código, partidas em tempo real (WebSocket), ranking por rodada |
| **Questões reais do ENEM** | Banco sincronizado automaticamente a partir de provas anteriores (2019–2023) |
| **Modos de jogo** | Além do quiz clássico, minigames educativos (matemática, geografia, história, leitura, carreiras, entre outros) |
| **Trilha adaptativa** | Progresso por competência e revisão com **flashcards** |
| **Redação** | Prática de redação com apoio de IA |
| **Academia** | Cursos, matrículas e **certificados** |
| **Guildas** | Times de alunos com temporadas e pontuação |
| **Escolas** | Organizações, campus, turmas, convites e jogos liberados por turma |
| **Planos** | Assinatura pessoal e planos para escolas (Pix e Apple) |

## Arquitetura

```mermaid
flowchart LR
  Web["Web (React + Vite)"] -->|REST + JWT| API
  Web <-->|WebSocket| Channels
  Mobile["App (Expo)"] -->|REST + JWT| API
  Mobile <-->|WebSocket| Channels
  subgraph Backend["Backend Elixir / Phoenix"]
    API["Controllers REST"]
    Channels["Phoenix Channels<br/>(salas e partidas)"]
  end
  API --> PG[("PostgreSQL")]
  Channels --> PG
  Channels <--> R[("Redis<br/>estado da rodada")]
  Sync["Tarefa de sincronização ENEM"] --> PG
```

Decisões principais:

- **Elixir/Phoenix + Channels** para partidas em tempo real com muitos jogadores simultâneos.
- **Redis** guarda o estado da rodada atual; o resultado é consolidado no **PostgreSQL** quando todos respondem.
- **Mesma API** para web e mobile.

## Stack

- **Backend:** Elixir, Phoenix (REST + Channels), Ecto, PostgreSQL, Redis, Guardian (JWT)
- **Web:** React, TypeScript, Vite, Tailwind CSS, TanStack Query, Zustand
- **Mobile:** Expo / React Native
- **IA:** Google Gemini (apoio a conteúdo e redação)
- **Pagamentos:** Asaas (Pix) e Apple (assinaturas)
- **Infra:** Cloud Run (GCP) com borda na Cloudflare

## Como experimentar

O código é privado, então a forma de ver o projeto rodando é pelo produto:

1. Acesse **[vestibuquiz.com.br](https://vestibuquiz.com.br)**.
2. Crie uma conta e **abra uma sala**.
3. Chame um amigo com o código da sala e jogue.

Quer ver o código ou uma demonstração guiada? Abra uma *issue* neste repositório.

## Status

Em produção (web e apps). Em evolução contínua: novos modos de jogo, recursos para escolas e trilhas adaptativas.

## Autor

Feito por **Wilson Salomão** — Nextoris Technology.

Outros projetos: [Bicano](https://github.com/Wilson-Salomao733/bicano) ·
[Meu Menu 3D](https://github.com/Wilson-Salomao733/meumenu3d) ·
[GuestMatching](https://github.com/Wilson-Salomao733/guestmatching) ·
[Nextoris](https://github.com/Wilson-Salomao733/nextoris)
