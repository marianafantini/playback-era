# SPEC: Timeline Tech

## 📌 Visão Geral

Jogo single-player de ordenação cronológica focado em produtos, serviços e marcos da tecnologia. O jogador recebe itens (ex: "iPhone 1", "Orkut", "TikTok") e precisa colocá-los na linha do tempo, descobrindo o ano de lançamento por dedução.

**Pitch:** "Você sabe o que veio antes: o Orkut ou o MySpace? Prove que viveu a era de ouro da internet."

**Diferencial:** Nostalgia forte, foco em tech/cultura pop brasileira e internacional, sem dependência de APIs restritas.

---

## 🎮 Mecânica de Jogo

### Fluxo básico (adaptado do código atual)
1. Jogador inicia uma partida (10 rodadas)
2. Recebe o primeiro item automaticamente posicionado na timeline
3. A cada rodada, recebe um novo item e precisa encaixá-lo entre os já posicionados
4. Acertou → item fica verde, avança rodada
5. Errou → item é descartado (mas ano correto é revelado), perde uma vida
6. Fim de jogo: ao completar 10 rodadas OU perder 3 vidas

### Sistema de pontuação
- **+100 pontos** por acerto
- **+50 bônus** por streak (3+ acertos seguidos)
- **+200 bônus** por zerar sem erros ("Perfect Run")
- Pontuação salva em leaderboard local (localStorage)

### Modos de jogo
- **Clássico:** mix de itens de todas as épocas
- **Década:** só itens dos anos 80 / 90 / 2000 / 2010
- **Categoria:** Redes Sociais, Consoles, Smartphones, Sites BR, Memes
- **Desafio Diário:** mesma sequência pra todo mundo, ranking global
- **Hardcore:** 1 vida, sem dica de categoria

---

## 📊 Fontes de Dados

### Estratégia híbrida (recomendada)

**Fase 1 - Dataset manual curado (MVP)**
- ~150 itens em JSON estático
- Estrutura: `{ id, title, year, category, imageUrl, description }`
- Curadoria manual garante qualidade dos itens "icônicos"
- Tempo estimado: 4-6 horas com ajuda de IA

**Fase 2 - Expansão via Wikipedia**
- Wikipedia API para enriquecer descrições e imagens
- Extração de categorias tipo "2007 in technology"
- Validação manual antes de publicar

**Fase 3 - Contribuição da comunidade**
- Form pra usuários sugerirem itens
- Moderação via admin panel

### Exemplo de estrutura do dataset

```json
{
  "id": "orkut-launch",
  "title": "Lançamento do Orkut",
  "year": 2004,
  "category": "redes-sociais",
  "imageUrl": "/images/orkut.png",
  "description": "Rede social que dominou o Brasil dos anos 2000",
  "tags": ["brasil", "nostalgia", "google"]
}
```

### Fontes de imagens
- Wikimedia Commons (domínio público/CC)
- Wikipedia infobox images
- Dataset próprio de screenshots/logos

---

## 🛠️ Stack Técnico

### Reaproveitar do projeto atual
- ✅ Vue 3 + TypeScript + Pinia
- ✅ Toda a lógica de ordenação em `stores/playlist.ts`
- ✅ Componentes de card e timeline
- ✅ Roteamento (Home, Play, Win)

### Substituições necessárias
| Atual | Novo |
|-------|------|
| Spotify API | JSON estático local |
| `Song` model | `TechItem` model |
| `MusicCardComponent` | `TechItemCardComponent` |
| `PlayerComponent` | Não precisa (sem áudio) |
| Preview de áudio | Imagem + descrição curta |

### Dependências novas
- Nenhuma obrigatória pro MVP
- Opcional: `canvas-confetti` pra celebração de acertos

### Infraestrutura
- Deploy: Vercel (já configurado)
- Storage: JSON no bundle inicial, migração futura pra CMS se crescer
- Analytics: Plausible ou Umami (privacy-friendly)

---

## 🎯 Escopo MVP (1-2 semanas)

### Must-have
- [ ] Dataset inicial com 100-150 itens curados
- [ ] Adaptação do store pra trabalhar com JSON local
- [ ] Tela Home com CTA "Jogar"
- [ ] Tela Play com timeline interativa
- [ ] Tela Win/GameOver com pontuação
- [ ] Sistema de vidas (3 erros)
- [ ] Pontuação básica
- [ ] Imagens dos itens principais
- [ ] Responsivo mobile + desktop

### Nice-to-have
- [ ] Modo "Categoria"
- [ ] Leaderboard local (localStorage)
- [ ] Animações de acerto/erro
- [ ] Compartilhamento de resultado (estilo Wordle)

### Não fazer no MVP
- ❌ Multiplayer
- ❌ Contas de usuário
- ❌ Backend próprio
- ❌ Desafio diário global (exige backend)

---

## 🚀 Roadmap Pós-MVP

**V1.1 - Engajamento**
- Desafio diário (com backend mínimo em Supabase/Firebase)
- Leaderboard global
- Streak diário (jogue X dias seguidos)

**V1.2 - Conteúdo**
- Mais 200 itens (total 350+)
- Modo "Categorias" expandido
- Temas sazonais ("Tech dos anos 90 - semana especial")

**V1.3 - Social**
- Compartilhamento visual (imagem com resultado)
- Modo "Desafie um amigo" (link com seed)

**V2.0 - Comunidade**
- Sistema de sugestão de itens
- Votação da comunidade
- Packs temáticos criados por usuários

---

## ⚠️ Riscos e Considerações

### Riscos
- **Curadoria do dataset é trabalhosa** → Mitigar usando IA pra primeira versão + revisão
- **Saturação de quizzes tech** → Diferencial: formato timeline (raro) + foco BR
- **Copyright de logos/imagens** → Usar Wikimedia Commons ou criar ilustrações próprias
- **Itens "discutíveis" (qual a data real?)** → Definir regra clara: data de lançamento oficial

### Considerações de UX
- Mobile-first (maioria do público brasileiro)
- Carregamento rápido (JSON local = instantâneo)
- Acessibilidade: alt text nas imagens, navegação por teclado
- Modo escuro (tech vibe)

### Legalmente
- Logos: uso editorial/educacional geralmente aceito, mas ideal é ter ilustrações próprias
- Nomes de produtos: fato histórico, sem problema
- Imagens: sempre via Wikimedia Commons ou criadas por você

---

## 📈 Métricas de Sucesso

- **Engajamento:** partidas por sessão > 2
- **Retenção:** 20% dos usuários voltam em 7 dias
- **Compartilhamento:** 10% dos que terminam compartilham resultado
- **Tempo médio de sessão:** 5-8 minutos
