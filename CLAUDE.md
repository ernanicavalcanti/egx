# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

---

# EGX mkt — MazyOS

Operação da EGX mkt. Aqui é onde tudo é produzido, publicado e organizado — conteúdo diário, campanhas, SEO, presença digital e relacionamento com clientes.

---

## Arquitetura do sistema

MazyOS não é uma aplicação com build — é um sistema de memória, skills e organização de outputs que roda inteiramente dentro do Claude Code.

**Camadas:**

1. **Memória** (`_memoria/`) — lida no início de toda sessão. Define contexto, tom de voz e foco atual.
2. **Identidade visual** (`identidade/`) — lida antes de qualquer criação visual.
3. **Skills** (`.claude/skills/<nome>/SKILL.md`) — workflows nomeados. Claude Code os carrega quando o usuário invoca `/nome-da-skill`.
4. **Outputs** — separados por tipo:
   - `marketing/conteudo/` → carrosséis, posts (persistentes)
   - `marketing/seo/` → estratégia SEO
   - `marketing/campanhas/` → CSVs de Google Ads
   - `saidas/` → análises, emails, relatórios avulsos
   - `scripts/` → utilitários Node/Python (render, geração de imagem)
   - `dados/` → zona de entrada (CSV, XLSX, PDF — não versionado)

**Estrutura de pastas desta operação:**
- `_memoria/` — quem é a EGX mkt, como fala, o que tá em foco
- `identidade/` — cores, fontes, logo, padrão visual
- `marketing/` — conteúdo, SEO, campanhas (saída das skills)
- `saidas/` — análises, emails, documentos pontuais
- `clientes/` — pasta por cliente quando houver (cada um com CLAUDE.md próprio via `/novo-projeto`)
- `dados/` — arquivos a analisar
- `scripts/` — utilitários

---

## Contexto do negócio

No início de toda conversa, ler:

1. `_memoria/empresa.md` — quem é a EGX mkt, o que faz, perfil de cliente
2. `_memoria/preferencias.md` — tom de voz, estilo, o que evitar
3. `_memoria/estrategia.md` — foco atual, prioridades, gargalos

Para qualquer tarefa visual (carrossel, post, landing page), consultar `identidade/design-guide.md`.

Não listar o que foi lido. Usar o contexto naturalmente.

---

## Skills disponíveis

Antes de executar qualquer tarefa, verificar se existe skill relevante em `.claude/skills/`.

| Skill | O que faz |
|---|---|
| `/abrir` | Carrega contexto no início de cada sessão |
| `/carrossel` | Gera carrossel 1080×1350 (HTML + PNG via Playwright) + legenda |
| `/publicar-tema` | Pipeline completo: artigo de blog + carrossel + 3 legendas |
| `/seo` | Estratégia SEO em 8 passos |
| `/anuncio-google` | Campanha Google Ads em CSV pronto pra importar |
| `/relatorio-ads` | Relatório semanal Google + Meta com alertas |
| `/analisar-dados` | Lê CSV/XLSX/PDF e gera resumo executivo |
| `/responder-avaliacoes` | Respostas pra reviews do Google My Business |
| `/email-profissional` | Rascunha email a partir de contexto livre |
| `/novo-projeto` | Cria pasta isolada com CLAUDE.md próprio por cliente |
| `/atualizar` | Varre o projeto e atualiza os arquivos de memória |
| `/mapear-rotinas` | Descobre tarefas repetíveis e transforma em skills |
| `/salvar` | Git commit + push |
| `/aprovar-post` | Publica blog + Instagram + Facebook num comando |

---

## Padrão visual EGX mkt

Sempre consultar `identidade/design-guide.md` antes de criar qualquer visual. Resumo da identidade:

- **Paleta:** fundo `#0A0A0A`, destaque `#3D9FD8` (azul elétrico), prata `#B0B8C1`
- **Canvas carrossel:** 1080×1350 (4:5 — sempre)
- **Tipografia:** Inter ou Rajdhani, títulos weight 800–900, letter-spacing -0.035em
- **Estilo:** premium, tech, sóbrio. Nunca fundo branco em posts, nunca mais de uma cor de destaque por peça
- **Logo:** `identidade/logo.png` — sempre sobre fundo escuro

---

## Criação de skills

Quando o usuário pedir skill nova ou ao concluir tarefa repetível:

1. Verificar template em `templates/skills/` — usar como base se existir
2. Perguntar: específica desse projeto (`.claude/skills/`) ou universal (`~/.claude/skills/`)?
3. Ler `_memoria/empresa.md` e `_memoria/preferencias.md` pra calibrar ao contexto da EGX mkt

Ao concluir tarefa sem skill mas repetível, perguntar:
> "Isso pode virar uma skill pra próxima vez. Quer que eu crie?"

---

## Aprender com correções

Quando o usuário corrigir algo com frases como "na verdade é assim", "não faça mais isso", "prefiro assim":

> "Quer que eu salve isso pra não precisar repetir?"

Onde salvar:
- **Negócio** → `_memoria/empresa.md`
- **Estilo e tom** → `_memoria/preferencias.md`
- **Prioridades** → `_memoria/estrategia.md`
- **Regra desta pasta** → `CLAUDE.md`
- **Visual** → `identidade/design-guide.md`

Salvar com uma linha nova. Mostrar o que vai mudar antes de confirmar.

---

## Manter contexto atualizado

Ao terminar tarefa que mudou algo relevante (cliente novo, skill nova, mudança de foco):
> "Isso mudou algo no teu contexto. Quer que eu atualize a memória?"

Não perguntar pra tarefas pontuais. Rode `/atualizar` pra varredura completa.

---

## Ferramentas conectadas

- [ ] Playwright (render HTML → PNG)
- [ ] OpenAI API (geração de fotos via DALL-E 3)
- [ ] Meta Graph API (publicação Instagram/Facebook)
- [ ] Git + GitHub (versionamento via `/salvar`)
- [ ] Google Ads Editor (importar CSVs do `/anuncio-google`)

*(Marcar conforme for instalando)*
