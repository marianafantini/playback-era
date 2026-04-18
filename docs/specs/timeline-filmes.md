# SPEC: Timeline Filmes

## 📌 Visão Geral

Jogo single-player de ordenação cronológica de filmes e séries. O jogador recebe títulos (via API do TMDB) e precisa ordená-los pelo ano de lançamento na timeline.

**Pitch:** "Matrix veio antes ou depois de Forrest Gump? Descubra o quanto você realmente conhece de cinema."

**Diferencial:** Conteúdo infinito via API gratuita, visual rico (posters), modos temáticos (década, gênero, franquia).

---

## 🎮 Mecânica de Jogo

### Fluxo básico (adaptado do código atual)
1. Jogador escolhe um modo (Clássico, Década, Gênero, Franquia)
2. Inicia partida de 10 rodadas
3. Primeiro filme posicionado automaticamente na timeline
4. A cada rodada, novo filme precisa ser encaixado entre os já posicionados
5. Acerto → poster fica destacado em verde
6. Erro → revela o ano correto e perde uma vida
7. Fim: 10 rodadas completas OU 3 vidas perdidas

### Sistema de pontuação
- **+100 pontos** por acerto
- **+50 bônus** por streak (3+ seguidos)
- **+200 bônus** por "Perfect Run" (sem erros)
- **+Bônus de dificuldade:** filmes menos populares valem mais
- Leaderboard local (localStorage)

### Modos de jogo
- **Clássico:** top 500 filmes mais populares mundialmente
- **Década:** só filmes dos anos 70, 80, 90, 2000, 2010, 2020
- **Gênero:** Terror, Comédia, Ficção Científica, Animação, Romance
- **Franquia:** Marvel (MCU), Star Wars, Pixar, Harry Potter, Studio Ghibli
- **Nacional:** só cinema brasileiro
- **Desafio Diário:** seed fixo por dia, ranking global (pós-MVP)

---

## 📊 Fontes de Dados

### TMDB API (The Movie Database)
- **Gratuita** para uso não-comercial E comercial (com atribuição)
- **50.000 requests/dia** no plano free
- **1 milhão+ de filmes** catalogados
- Dados completos: título, ano, poster, sinopse, gênero, franquia

### Endpoints principais

**Discover (busca filtrada):**
```
GET /discover/movie?sort_by=popularity.desc&vote_count.gte=1000&primary_release_year=1995
```

**Por gênero:**
```
GET /discover/movie?with_genres=27  # 27 = Terror
```

**Por franquia (collection):**
```
GET /collection/10  # 10 = Star Wars Collection
```

### Cache estratégico
- Pre-fetch dos top 1000 filmes mais populares no build
- Cache em localStorage por 7 dias
- Evita gastar requests pra jogos repetidos
- Atualização periódica via CI

### Estrutura de dados interna

```json
{
  "id": 603,
  "title": "The Matrix",
  "originalTitle": "The Matrix",
  "year": 1999,
  "posterUrl": "https://image.tmdb.org/t/p/w500/...",
  "genres": ["action", "sci-fi"],
  "popularity": 89.5
}
```

---

## 🛠️ Stack Técnico

### Reaproveitar do projeto atual
- ✅ Vue 3 + TypeScript + Pinia
- ✅ Lógica de ordenação em `stores/playlist.ts`
- ✅ Componentes de timeline e cards
- ✅ Fluxo de rodadas

### Substituições necessárias
| Atual | Novo |
|-------|------|
| Spotify API | TMDB API |
| `Song` model | `Movie` model |
| `MusicCardComponent` | `MovieCardComponent` |
| `PlayerComponent` | Não aplicável |
| Preview de áudio | Poster + título + sinopse curta |
| Playlist selection | Mode selection (década/gênero/franquia) |

### Dependências novas
- Nenhuma obrigatória
- Opcional: `vue-lazyload` pra carregamento otimizado de posters

### API Key & Segurança
- TMDB exige API key (gratuita, cadastro simples)
- **⚠️ Não expor no frontend:** usar Vercel Functions ou proxy
- Rate limiting por IP no proxy pra evitar abuso

### Infraestrutura
- Deploy: Vercel (já configurado)
- Edge Function: proxy pra TMDB (esconde API key)
- Cache: CDN do Vercel + localStorage no cliente

---

## 🎯 Escopo MVP (1-2 semanas)

### Must-have
- [ ] Integração com TMDB (via proxy)
- [ ] Adaptação do store pra filmes
- [ ] Tela Home com seleção de modo
- [ ] Modo Clássico funcionando
- [ ] Tela Play com timeline e posters
- [ ] Tela Win/GameOver
- [ ] Sistema de 3 vidas
- [ ] Pontuação básica
- [ ] Responsivo mobile + desktop
- [ ] Cache de respostas pra performance

### Nice-to-have
- [ ] Modo Década
- [ ] Modo Gênero
- [ ] Leaderboard local
- [ ] Animações de acerto/erro
- [ ] Compartilhamento estilo Wordle (grid de emojis)
- [ ] Lazy loading de posters

### Não fazer no MVP
- ❌ Modo franquia (complexo, muitas collections)
- ❌ Desafio diário (precisa backend)
- ❌ Contas de usuário
- ❌ Trailers embed

---

## 🚀 Roadmap Pós-MVP

**V1.1 - Modos avançados**
- Modo Franquia (MCU, Star Wars, Pixar)
- Modo Nacional (cinema BR)
- Modo "Ator" (filmes do mesmo ator em ordem)

**V1.2 - Engajamento**
- Desafio diário com backend mínimo
- Leaderboard global
- Dica opcional: mostrar trailer se travou

**V1.3 - Cinematic UX**
- Animações cinematográficas (transições)
- Sound design (opcional, via licenças CC)
- Modo "Cinema" (tela cheia, fundo preto)

**V2.0 - Expansão**
- Séries de TV (mesmo TMDB tem)
- Modo "Ordenar por bilheteria" em vez de data
- Modo "Ordenar por nota IMDB"

---

## ⚠️ Riscos e Considerações

### Riscos
- **TMDB mudar termos de uso** → Baixo risco, API estável há 10+ anos
- **Rate limit em produção** → Mitigar com cache agressivo + proxy
- **Posters não carregarem** → Fallback com título em texto
- **Saturação de quizzes de filme** → Diferencial: formato timeline (raro) + posters lindos

### Considerações legais
- ✅ TMDB permite uso comercial com atribuição
- ✅ Posters são de uso editorial (prática padrão na indústria)
- ✅ Título/ano são fatos, sem copyright
- ⚠️ Exibir "Powered by TMDB" no rodapé (requerido)

### Considerações de UX
- Posters são pesados → lazy loading essencial
- Mobile: posters devem ser legíveis em tela pequena
- Acessibilidade: alt text com título + ano
- Idioma: TMDB suporta pt-BR nos metadados

### Performance
- Pre-fetch dos filmes populares: ~500KB de JSON
- Posters via CDN TMDB (já otimizado)
- Meta: Lighthouse score > 90

---

## 📈 Métricas de Sucesso

- **Engajamento:** partidas por sessão > 2
- **Retenção:** 25% voltam em 7 dias (filmes tem apelo universal)
- **Compartilhamento:** 15% compartilham resultado
- **Tempo médio de sessão:** 6-10 minutos
- **Cobertura de modos:** 40% dos usuários tentam >1 modo

---

## 🎨 Referências Visuais

- **Letterboxd:** paleta escura, foco no poster
- **Wordle:** grid de compartilhamento, simplicidade
- **Hitster (inspiração original):** fluxo de timeline
- **GeoGuessr:** sistema de pontuação e modos
