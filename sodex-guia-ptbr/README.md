# Guia Completo de Trading na SoDEX — PT-BR 🇧🇷

> Um guia prático em português para traders brasileiros que querem operar na SoDEX e farmar SoPoints na Season 1.

![SoDEX](https://img.shields.io/badge/SoDEX-Guia%20PT--BR-00b894?style=for-the-badge)
![Season 1](https://img.shields.io/badge/Season%201-LIVE-fdcb6e?style=for-the-badge)
![License](https://img.shields.io/badge/license-MIT-blue?style=for-the-badge)

---

## Índice

1. [O que é a SoDEX?](#o-que-é-a-sodex)
2. [Primeiros Passos](#primeiros-passos)
3. [Como Funciona o Trading](#como-funciona-o-trading)
4. [Tipos de Ordens](#tipos-de-ordens)
5. [Alavancagem e Margem](#alavancagem-e-margem)
6. [Liquidação — Como Evitar](#liquidação--como-evitar)
7. [Taxas de Trading](#taxas-de-trading)
8. [SoPoints e Airdrop Season 1](#sopoints-e-airdrop-season-1)
9. [Stake de $SOSO](#stake-de-soso)
10. [Vault (SLP)](#vault-slp)
11. [Estratégias de Farming](#estratégias-de-farming)
12. [Glossário](#glossário)
13. [Links Úteis](#links-úteis)

---

## O que é a SoDEX?

A SoDEX é uma exchange descentralizada (DEX) de alta performance que utiliza um order book on-chain, diferente das AMMs (Automated Market Makers) tradicionais do DeFi. Ela combina a velocidade e eficiência de uma exchange centralizada com a segurança e transparência de uma DEX.

**Principais características:**

- Order book on-chain (não é AMM)
- Trading de Perpétuos (Perps) e Spot
- Custódia não-custodial (você mantém controle dos seus fundos)
- Roda na ValueChain, uma blockchain L1 própria
- Alavancagem de até 25x em Perpétuos

**Por que isso importa para você:**

Em exchanges centralizadas (CEXs), seus fundos ficam sob custódia da empresa — se a exchange quebrar, você perde tudo (exemplo: FTX). Na SoDEX, seus fundos ficam na blockchain e você mantém suas chaves. Ao mesmo tempo, a performance é comparável a uma CEX graças à ValueChain.

---

## Primeiros Passos

### 1. Criar uma Wallet EVM

Você precisa de uma wallet compatível com EVM (Ethereum Virtual Machine). As opções mais comuns são:

- **MetaMask** — A mais popular, funciona como extensão de navegador
- **Rabby** — Alternativa mais moderna ao MetaMask
- **OKX Wallet** — Boa opção se já usa a OKX

### 2. Conectar na SoDEX

Acesse [sodex.com](https://sodex.com) e conecte sua wallet. O processo é similar a qualquer outro dApp.

### 3. Depositar Fundos

Deposite USDC ou outros ativos suportados na sua conta SoDEX. Os depósitos são feitos on-chain pela ValueChain.

### 4. Começar a Operar

Escolha entre Spot (compra/venda direta) ou Perpétuos (contratos futuros com alavancagem).

---

## Como Funciona o Trading

### Spot Trading

Compra e venda direta de ativos. Você compra BTC com USDC, por exemplo, e recebe o ativo na sua conta. Sem alavancagem, sem risco de liquidação.

### Perpetual Trading (Perps)

Contratos perpétuos permitem apostar na direção do preço com alavancagem. Você pode abrir:

- **Long (Comprado):** Você lucra quando o preço sobe
- **Short (Vendido):** Você lucra quando o preço cai

A diferença principal em relação ao Spot é que você pode usar alavancagem (ex: 10x) para amplificar sua exposição — mas isso também amplifica as perdas.

---

## Tipos de Ordens

### Limit Order (Ordem Limitada)

Você define o preço exato que quer comprar ou vender. A ordem fica no order book esperando ser executada. Você paga **maker fee** (taxa mais barata).

**Quando usar:** Sempre que possível. É mais barato e te dá mais controle.

### Market Order (Ordem a Mercado)

Executa imediatamente ao melhor preço disponível. Você paga **taker fee** (taxa mais cara).

**Quando usar:** Quando precisa entrar ou sair rapidamente de uma posição.

### Take Profit (TP) e Stop Loss (SL)

Ordens automáticas que fecham sua posição quando o preço atinge um determinado nível:

- **Take Profit:** Fecha a posição com lucro quando o preço atinge seu alvo
- **Stop Loss:** Fecha a posição com prejuízo controlado para evitar perdas maiores

**IMPORTANTE:** Sempre use Stop Loss. Sem ele, uma posição alavancada pode ser liquidada e você perde toda a margem.

---

## Alavancagem e Margem

### O que é Alavancagem?

Alavancagem permite controlar uma posição maior do que seu capital disponível.

**Exemplo com 10x de alavancagem:**
- Você tem $1.000 de margem
- Com 10x, controla uma posição de $10.000
- Se o preço sobe 1%, você ganha $100 (10% do seu capital)
- Se o preço cai 1%, você perde $100 (10% do seu capital)

### Modos de Margem

**Cross Margin (Margem Cruzada):**
Toda a sua conta serve como colateral para todas as posições. Uma posição lucrativa pode ajudar a manter outra com prejuízo. O preço de liquidação não depende da alavancagem escolhida — depende da saúde geral do seu portfólio.

**Isolated Margin (Margem Isolada):**
Cada posição tem sua própria margem separada. Se uma posição for liquidada, as outras não são afetadas. O preço de liquidação depende diretamente da alavancagem.

### Qual Alavancagem Usar?

| Alavancagem | Margem de Liquidação | Perfil |
|-------------|---------------------|--------|
| 5x | ~10% contra você | Conservador |
| 10x | ~5% contra você | Moderado |
| 15x | ~3.3% contra você | Agressivo |
| 25x | ~2% contra você | Muito arriscado |

**Recomendação:** Para farming de SoPoints, 10x é o sweet spot — gera volume bom sem risco excessivo de liquidação.

---

## Liquidação — Como Evitar

### O que é Liquidação?

Quando suas perdas consomem sua margem até o nível mínimo de manutenção, a posição é automaticamente fechada e você perde toda a margem alocada.

### Como a SoDEX Liquida

A SoDEX usa um modelo de "tomada direta" (direct takeover):

1. Sua margem cai até a taxa mínima de manutenção
2. Um liquidador assume controle total da posição e da margem restante
3. Sua posição é zerada — sem taxas de liquidação, mas você perde toda a margem

### Exemplo Prático

- Você abre Long com $200 de margem a 25x = posição de $5.000
- Margem de manutenção: 2% = $100
- O preço cai 2%: prejuízo de $100, margem restante = $100
- Margem atinge o mínimo: **LIQUIDAÇÃO** — você perde os $200

### Como Evitar

1. **Use Stop Loss SEMPRE** — Coloque o SL antes do preço de liquidação
2. **Não use alavancagem máxima** — 10x é mais seguro que 25x
3. **Não coloque todo capital em uma posição** — Mantenha reserva
4. **Monitore o preço de liquidação** — Ele aparece na interface ao abrir a posição
5. **Cuidado com funding rates** — Podem reduzir sua margem ao longo do tempo

---

## Taxas de Trading

As taxas na SoDEX são baseadas no seu volume dos últimos 14 dias (rolling). Volume de Spot conta em dobro no cálculo do tier.

**Fórmula do volume ponderado:**
```
Volume 14D = Volume Perps + (2 × Volume Spot)
```

### Taxas de Perpétuos

| Tier | Volume 14D (USD) | Taker | Maker |
|------|-----------------|-------|-------|
| 0 | ≤ $5M | 0.040% | 0.012% |
| 1 | > $5M | 0.036% | 0.010% |
| 2 | > $25M | 0.032% | 0.006% |
| 3 | > $100M | 0.028% | 0.002% |
| 4 | > $500M | 0.026% | 0.000% |

### Taxas de Spot

| Tier | Volume 14D (USD) | Taker | Maker |
|------|-----------------|-------|-------|
| 0 | ≤ $5M | 0.065% | 0.035% |
| 1 | > $5M | 0.055% | 0.025% |
| 2 | > $25M | 0.045% | 0.015% |
| 3 | > $100M | 0.035% | 0.005% |

### Desconto por Stake de SOSO

Fazer stake do token $SOSO dá desconto adicional nas taxas:

| Desconto | SOSO em Stake |
|----------|--------------|
| 5% | ≥ 30 |
| 10% | ≥ 300 |
| 15% | ≥ 3.000 |
| 20% | ≥ 30.000 |
| 30% | ≥ 300.000 |
| 40% | ≥ 1.500.000 |

**Fórmula:** `Taxa efetiva = Taxa base × (1 - Desconto do stake)`

### Maker Rebates

Se o seu volume de maker nos últimos 14 dias atingir uma porcentagem do volume total da plataforma, você recebe rebate (a plataforma te paga):

| Tier | Volume Maker Share | Rebate |
|------|-------------------|--------|
| 1 | > 0.50% | -0.001% |
| 2 | > 1.50% | -0.002% |
| 3 | > 3.00% | -0.003% |

### Dica Prática: Limit Orders > Market Orders

A diferença entre maker (0.012%) e taker (0.040%) é de mais de 3x. Em $1M de volume, isso significa:

- Market orders (taker): $400 em taxas
- Limit orders (maker): $120 em taxas
- **Economia: $280 por cada $1M de volume**

**Sempre use limit orders quando possível!**

---

## SoPoints e Airdrop Season 1

### O que são SoPoints?

SoPoints são pontos que medem sua contribuição para o ecossistema SoDEX. Eles determinam diretamente sua alocação no futuro airdrop do token $SOSO.

**Mais SoPoints = Mais tokens no airdrop.**

### Como Ganhar SoPoints

Existem 3 formas de acumular SoPoints:

**1. Trading (principal)**
Gere volume em Spot e Perpétuos. Quanto mais volume, mais pontos.

**2. Referral (bônus gratuito)**
Convide amigos usando seu link de referral. Você ganha 25% dos pontos que eles gerarem — sem custo nenhum para você.

**3. Vault Holdings (passivo)**
Deposite liquidez nos vaults disponíveis para gerar pontos ao longo do tempo.

### Cronograma

| Evento | Quando |
|--------|--------|
| Snapshot | Todo sábado às 00:00 UTC |
| Distribuição | Toda terça às 12:00 UTC |
| Pool semanal | 1.000.000 SoPoints |
| Duração da Season 1 | Máximo 6 meses |
| Aviso de encerramento | Mínimo 2 semanas antes |

### Modelo de Peso Dinâmico

A SoDEX usa um algoritmo que é ajustado semanalmente para manter o sistema justo. A fórmula exata não é pública, mas o que sabemos:

- É baseado em volume e atividade legítima
- Ajustado com base no crescimento da plataforma
- Protege contra bots e wash trading
- Participantes genuínos são priorizados

### Anti-Gaming

A SoDEX tem **tolerância zero** para:

- Wash trading (negociar consigo mesmo)
- Farming manipulativo com bots
- Padrões suspeitos de atividade

Contas flagradas podem ter pontos deduzidos ou serem desqualificadas.

---

## Stake de $SOSO

### Como Funciona

1. Compre $SOSO no Spot da SoDEX
2. Transfira para EVM-Funding
3. Acesse o SSI Earn ([ssi.sosovalue.com/earn](https://ssi.sosovalue.com/earn))
4. Conecte a mesma wallet da SoDEX
5. Faça o stake e receba sSOSO como recibo

### Benefícios

- **Desconto nas taxas de trading** (5% a 40% dependendo do volume em stake)
- **Boost no multiplicador de SSI Points**
- **Elegibilidade para airdrops futuros de $SOSO**

### Importante

- **Cooldown de 14 dias** para sacar após unstake
- Proteja seu token sSOSO — se perder o recibo, perde o acesso ao SOSO
- Gas fees se aplicam nas transações on-chain

---

## Vault (SLP)

### O que é o SLP?

O SoDEX Liquidity Provider (SLP) é um pool de market making comunitário. Ao depositar ativos no vault, você se torna um market maker passivo.

### sMAG7.ssi Vault

Atualmente disponível para holders de sMAG7.ssi. Ao depositar:

- **Index Yield:** Continua recebendo yield do índice
- **Market Making Yield:** Ganha parte das receitas de market making da SoDEX
- **SOSO Airdrop:** Mantém elegibilidade para cálculos de airdrop
- **SoPoints:** Gera pontos passivos

### Depósitos e Saques

- Depósitos são creditados imediatamente, sem lock-up
- Saques de sMAG7.ssi são instantâneos
- Saques como MAG7.ssi tem cooldown de 14 dias

---

## Estratégias de Farming

### Estratégia Básica — Iniciante

- Use 5-10x de alavancagem
- Opere apenas com limit orders (maker fee)
- Sempre coloque Stop Loss
- Foque em 1-2 pares de alta liquidez (BTC, ETH)
- Opere nos timeframes de 1h e 4h
- Compartilhe seu link de referral

### Estratégia Intermediária — Volume Farming

- Use 10x de alavancagem
- Limit orders exclusivamente
- Timeframes de 15m, 30m e 1h
- Gere volume consistente com trades curtos
- Use trades direcionais maiores para recuperar taxas
- Deposite capital ocioso no Vault
- Faça stake de SOSO para desconto nas taxas
- Escale referrals ativamente

### Otimização de Taxas

1. **Limit orders sempre** — 3.3x mais barato que market orders
2. **Acumule volume em 14 dias** — Suba de tier o mais rápido possível
3. **Stake SOSO** — Mesmo 30 tokens já dão 5% de desconto
4. **Opere um pouco de Spot** — Conta em dobro no cálculo do tier
5. **Maker rebates** — Se atingir alto volume de maker, a plataforma te paga

### Gestão de Risco

- **Nunca arrisque mais do que pode perder**
- **Stop Loss em toda posição** — Sem exceção
- **Não use toda margem em uma posição** — Mantenha reserva
- **Se o PNL ficar negativo por 2-3 semanas, reduza volume**
- **Capital do airdrop não é garantido** — Trate como investimento de risco

---

## Glossário

| Termo | Significado |
|-------|-------------|
| **Perps** | Perpetual contracts — contratos futuros sem data de expiração |
| **Long** | Posição comprada — lucra com alta do preço |
| **Short** | Posição vendida — lucra com queda do preço |
| **Leverage** | Alavancagem — multiplicador de exposição |
| **Margin** | Margem — colateral depositado para manter posição |
| **Liquidation** | Liquidação — fechamento forçado por falta de margem |
| **Maker** | Quem coloca ordem no book (limit order) |
| **Taker** | Quem executa ordem existente (market order) |
| **Stop Loss (SL)** | Ordem que fecha posição automaticamente com prejuízo limitado |
| **Take Profit (TP)** | Ordem que fecha posição automaticamente com lucro no alvo |
| **PNL** | Profit and Loss — lucro ou prejuízo |
| **Funding Rate** | Taxa periódica entre longs e shorts para manter preço ancorado |
| **SoPoints** | Pontos de contribuição para o airdrop da SoDEX |
| **Vault (SLP)** | Pool de liquidez comunitário |
| **Wash Trading** | Negociar consigo mesmo para inflar volume (proibido) |
| **DEX** | Decentralized Exchange — exchange descentralizada |
| **EVM** | Ethereum Virtual Machine — padrão de blockchain |
| **Order Book** | Livro de ordens — lista de ofertas de compra e venda |

---

## Links Úteis

- **Plataforma SoDEX:** [sodex.com](https://sodex.com)
- **Whitepaper / Documentação:** [sodex.com/documentation](https://sodex.com/documentation)
- **SoPoints Overview:** [sodex.com/documentation/sopoints/overview](https://sodex.com/documentation/sopoints/overview)
- **Season 1 Detalhes:** [sodex.com/documentation/sopoints/season-1](https://sodex.com/documentation/sopoints/season-1)
- **Taxas de Trading:** [sodex.com/documentation/trading-mechanics/trading-fees](https://sodex.com/documentation/trading-mechanics/trading-fees)
- **Stake de SOSO:** [sodex.com/documentation/stake-usdsoso/how-to-stake-withdraw](https://sodex.com/documentation/stake-usdsoso/how-to-stake-withdraw)
- **SSI Earn (Stake):** [ssi.sosovalue.com/earn](https://ssi.sosovalue.com/earn)

---

## Contribuindo

Este guia é open source! Se encontrou algum erro ou quer adicionar algo:

1. Fork este repositório
2. Faça suas alterações
3. Abra um Pull Request

Toda contribuição é bem-vinda.

---

## Aviso Legal

Este guia é apenas educacional. Não é aconselhamento financeiro. Trading de criptomoedas envolve risco significativo de perda. Nunca invista mais do que pode perder. Faça sua própria pesquisa (DYOR) antes de operar.

---

Feito com ❤️ para a comunidade brasileira da SoDEX
