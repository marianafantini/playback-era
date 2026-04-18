# SPEC: Geo Brasil ("Onde é Isso?")

## 📌 Visão Geral

Jogo single-player de geolocalização focado no Brasil. O jogador vê uma foto de um lugar e precisa apontar no mapa onde acha que é. Pontuação baseada em distância: quanto mais perto, mais pontos.

**Pitch:** "Você conhece o Brasil de verdade? Descubra onde está cada canto, da praia ao sertão."

**Diferencial:** Foco brasileiro (nicho pouco explorado), gameplay contemplativo, valoriza cidades do interior, não depende do Google.

---

## 🎮 Mecânica de Jogo

### Fluxo básico
1. Jogador escolhe um modo (Brasil todo, Minha Região, Praia/Serra/Cidade)
2. Inicia partida de 5 rodadas (mais curta que timeline)
3. Cada rodada: mostra uma foto de um lugar
4. Jogador clica no mapa onde acha que é
5. Mostra distância e pontuação da rodada
6. Ao final: soma dos pontos + mapa com todas as tentativas

### Sistema de pontuação
- **Máximo 5000 pontos** por rodada (distância = 0 km)
- Decaimento exponencial por distância:
  - < 1 km: 5000 pts
  - < 10 km: 4500 pts
  - < 50 km: 3500 pts
  - < 200 km: 2000 pts
  - < 1000 km: 800 pts
  - > 1000 km: 100 pts
- **Total máximo:** 25.000 pontos (5 rodadas)
- Leaderboard local por modo

### Modos de jogo
- **Brasil Geral:** qualquer lugar do país
- **Minha Região:** Norte/Nordeste/Centro-Oeste/Sudeste/Sul
- **Capitais:** só capitais estaduais
- **Interior:** só cidades < 100k habitantes (mais difícil)
- **Praias:** litoral brasileiro
- **Serra & Montanhas:** regiões montanhosas
- **Desafio Diário:** 5 lugares fixos por dia

### Recursos in-game
- Zoom no mapa (precisão vs visão geral)
- Opção "chutar no escuro" (não tenho ideia)
- Dica premium: "está na região X" (custa 1000 pts)

---

## 📊 Fontes de Dados

### Imagens dos lugares

**Opção 1: Mapillary API (recomendado)**
- Street View open source
- Gratuito e comercial-friendly
- Cobertura boa em capitais, média no interior
- API bem documentada

**Opção 2: Wikimedia Commons**
- Fotos com geolocalização (coordenadas nos metadados)
- Domínio público ou CC
- Ótima pra pontos turísticos, fraca pra ruas comuns

**Opção 3: Flickr API (commons)**
- Fotos com licença Creative Commons
- Filtro por geolocalização
- Qualidade variável

**Opção 4: Dataset próprio curado (MVP)**
- Seleção manual de 200-300 lugares icônicos
- Fotos tiradas ou de fontes livres
- Garante qualidade inicial

### Estratégia recomendada: Híbrida
1. **MVP:** 150 lugares curados manualmente (Wikimedia + Flickr CC)
2. **V1.1:** integração Mapillary pra expansão automática
3. **V2.0:** contribuição da comunidade (usuários enviam fotos)

### Estrutura de dados

```json
{
  "id": "cristo-redentor",
  "name": "Cristo Redentor",
  "city": "Rio de Janeiro",
  "state": "RJ",
  "region": "sudeste",
  "coordinates": { "lat": -22.9519, "lng": -43.2105 },
  "imageUrl": "/images/places/cristo.jpg",
  "imageCredit": "Foto por X via Wikimedia Commons",
  "difficulty": "easy",
  "category": ["turistico", "capital"]
}
```

### Mapa interativo
- **Leaflet.js:** biblioteca open source, leve, gratuita
- **Tiles:** OpenStreetMap (gratuito) ou Mapbox (free tier)
- Suporte a mobile touch nativo

---

## 🛠️ Stack Técnico

### Reaproveitar do projeto atual
- ✅ Vue 3 + TypeScript + Pinia
- ✅ Estrutura de rotas (Home, Play, Win)
- ✅ Lógica de rodadas
- ❌ Lógica de timeline (não se aplica - jogo diferente)

### Componentes novos necessários
- `MapComponent` (Leaflet wrapper)
- `PlaceImageComponent` (imagem + créditos)
- `DistanceCalculator` (Haversine formula)
- `ScoreResultComponent` (resultado da rodada com mapa)
- `RegionSelector` (escolha de modo)

### Dependências novas
- `leaflet` - biblioteca de mapas
- `@vue-leaflet/vue-leaflet` - wrapper Vue
- `haversine-distance` - cálculo de distância (ou implementação própria)

### Cálculo de distância
Fórmula de Haversine (distância entre dois pontos na Terra):
```typescript
function haversineDistance(p1: Coords, p2: Coords): number {
  const R = 6371; // raio da Terra em km
  const dLat = toRad(p2.lat - p1.lat);
  const dLng = toRad(p2.lng - p1.lng);
  const a = Math.sin(dLat/2) ** 2 +
            Math.cos(toRad(p1.lat)) * Math.cos(toRad(p2.lat)) *
            Math.sin(dLng/2) ** 2;
  return R * 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1-a));
}
```

### Infraestrutura
- Deploy: Vercel (já configurado)
- Imagens: CDN do Vercel ou Cloudflare R2
- Mapas: tiles gratuitos OSM

---

## 🎯 Escopo MVP (2-3 semanas)

### Must-have
- [ ] Dataset inicial com 100 lugares brasileiros curados
- [ ] Integração Leaflet + OpenStreetMap
- [ ] Tela Home com seleção de modo
- [ ] Modo "Brasil Geral" funcionando
- [ ] Tela Play com imagem + mapa interativo
- [ ] Cálculo de distância preciso
- [ ] Sistema de pontuação por rodada
- [ ] Tela de resultado com mapa mostrando chute vs resposta
- [ ] Tela final com soma de pontos
- [ ] Responsivo mobile (mapa funciona bem em touch)

### Nice-to-have
- [ ] Modo "Minha Região"
- [ ] Leaderboard local por modo
- [ ] Zoom controls customizados
- [ ] Animação do pin "voando" pra resposta correta
- [ ] Créditos da foto visíveis

### Não fazer no MVP
- ❌ Integração Mapillary (complexo)
- ❌ Contribuição de usuários
- ❌ Desafio diário (precisa backend)
- ❌ Modo multiplayer
- ❌ Street View 360°

---

## 🚀 Roadmap Pós-MVP

**V1.1 - Mais conteúdo**
- 200 lugares adicionais
- Modo "Interior" e "Capitais"
- Integração Mapillary pra expansão automática

**V1.2 - Engajamento**
- Desafio diário (com backend Supabase)
- Leaderboard global
- Estatísticas por região ("você acerta mais no Sul")

**V1.3 - Social**
- Compartilhamento visual (mapa + pontuação)
- Modo "Desafie amigos" (seed compartilhável)
- Badges regionais ("Expert em Minas")

**V2.0 - Comunidade**
- Upload de fotos pelos usuários
- Moderação comunitária
- Temas especiais ("Patrimônio Histórico", "Festas Regionais")

**V2.1 - Expansão**
- Modo "América Latina"
- Modo "Mundo Lusófono" (Portugal, Angola, Moçambique)
- Parceria com órgãos de turismo estadual

---

## ⚠️ Riscos e Considerações

### Riscos técnicos
- **Mapas em mobile podem travar** → Testar bem, usar lazy loading
- **Imagens pesadas** → CDN + compressão WebP
- **Cobertura desigual do Brasil** → Começar com lugares icônicos, expandir depois
- **Tiles do OSM ficarem lentos** → Plano B: Mapbox free tier

### Riscos de produto
- **Nicho pequeno (Brasil only)** → Mas é um nicho mal atendido
- **Curadoria é trabalhosa** → IA pode ajudar a listar candidatos
- **Fotos desatualizadas** → Indicar ano da foto quando possível

### Considerações legais
- ✅ Dados geográficos são fatos (sem copyright)
- ✅ OpenStreetMap tiles são livres com atribuição
- ⚠️ Fotos: SEMPRE verificar licença (CC, domínio público)
- ⚠️ Sempre mostrar crédito do fotógrafo quando aplicável

### Considerações de UX
- Mobile: mapa precisa funcionar bem em touch (zoom, pan)
- Acessibilidade: alternativa textual ("Norte do MG")
- Performance: imagens otimizadas (< 200KB cada)
- Desktop: layout side-by-side (foto + mapa)
- Mobile: layout empilhado com toggle

### Considerações culturais
- Priorizar diversidade regional (não só Sudeste)
- Incluir comunidades quilombolas, indígenas, ribeirinhas
- Evitar viés de "Brasil turístico clichê"
- Consultoria cultural seria ideal pra V2.0

---

## 📈 Métricas de Sucesso

- **Engajamento:** partidas por sessão > 1.5 (jogo mais longo que timeline)
- **Retenção:** 30% voltam em 7 dias (apelo educativo)
- **Compartilhamento:** 20% compartilham resultado (visual é forte)
- **Tempo médio de sessão:** 8-12 minutos
- **Cobertura de estados:** usuários de pelo menos 15 estados nos primeiros 3 meses

---

## 🎨 Referências

- **GeoGuessr:** mecânica base de "achar onde é"
- **Wikiloc:** qualidade de dados geográficos
- **Atlas Obscura:** curadoria de lugares interessantes
- **Google Arts & Culture:** UX de exploração visual

---

## 💡 Notas Finais

Este é o projeto mais ambicioso dos três em termos de complexidade técnica (mapa interativo, cálculo geográfico, curadoria de imagens). Em compensação, tem o maior diferencial e apelo único.

**Sugestão:** se for escolher por facilidade de lançamento, começar pelo Timeline Filmes. Se for por originalidade e impacto, Geo Brasil vale o esforço extra.
