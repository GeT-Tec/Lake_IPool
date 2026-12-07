# Lake IPool - DeFi & Pool Intelligence

**Seu saldo não conta a história toda.**
Descubra, em segundos, se suas pools de liquidez estão realmente dando lucro.

> Painel **somente leitura** para quem provê liquidez em **Solana (Meteora DLMM)** e **EVM (Uniswap v3)**. Sem cadastro, sem custódia e com cada número verificável na fonte.
>
> Parte do ecossistema [LakeTokeniza](https://laketokeniza.vercel.app).

---

## O problema

Quem coloca dinheiro em pools de liquidez convive com estas dúvidas:

- **"Estou ganhando ou perdendo de verdade?"** Os apps mostram o saldo de hoje e um APR bonito. Não mostram quanto você colocou, quanto já tirou e qual é o resultado real.
- **"As taxas estão pagando a perda?"** Você vê as taxas subindo e acha que está ganhando, enquanto os tokens caíram e a perda impermanente comeu o lucro, sem você perceber.
- **"Minha pool saiu do range. E agora?"** A posição para de render e fica 100% no token que caiu. A reação comum é vender na baixa.
- **"Valeu a pena sair da renda fixa?"** Sem números honestos, não dá para comparar DeFi com CDI ou com a B3.

O resultado são planilhas manuais, decisões no escuro e desconfiança.

## A solução

Cole o endereço da sua carteira e veja:

| Pergunta | Resposta no painel |
|---|---|
| Quanto eu coloquei e quanto tenho hoje? | **Aportado**, **Retirado** e **Valor atual** de cada posição e do portfólio |
| Ganhei ou perdi? | **Resultado real** em USD/BRL e % |
| Por quê? | Separação clara entre **Taxas geradas** e **Movimento de mercado** |
| Valeu a pena estar na pool? | **LP vs. HODL**: comparação com simplesmente ter segurado os tokens |
| Como está cada pool? | Status do range (🟢 em range · 🟡 perto da borda · 🔴 fora abaixo · 🔵 fora acima) com explicação simples e opções |

## Como funciona

1. **Você cola o endereço** (Solana e/ou EVM) ou conecta a carteira apenas para leitura.
2. **Lemos os dados públicos** que os próprios protocolos já registram (Meteora Data API, Uniswap v3 Subgraph e a blockchain).
3. **Você vê o resultado** com a origem de cada número e um link para conferir na fonte.

## Por que confiar

- 🔒 **Somente leitura.** Nunca pedimos assinatura, aprovação ou acesso aos seus fundos.
- 🧾 **Números com origem.** Cada valor traz um selo (✓ verificado on-chain · ≈ calculado · ⚠ em verificação) e um link para o explorer e o protocolo.
- 🧮 **Matemática exata.** Cálculos financeiros com precisão decimal, sem arredondamentos silenciosos.
- 🙅 **Sem dado, sem número.** Se algo não puder ser verificado, mostramos "—" e o motivo. Nada é inventado.
- 🕵️ **Privacidade.** Sem cadastro, e no MVP nenhum dado financeiro fica armazenado.

## Para quem

- **LP iniciante** que quer entender por que o saldo não bate com as taxas.
- **LP ativo** cansado de planilhas, que quer o ROI real por posição.
- **Investidor tradicional** que quer comparar DeFi com renda fixa antes de migrar capital.

## Status do projeto

🚧 **Em desenvolvimento.** Acompanhe as fases:

- [ ] **Fase 0:** Validação técnica das fontes de dados (Spike Go/No-Go)
- [ ] **Fase 1:** MVP Solana (Meteora DLMM)
- [ ] **Fase 2:** EVM (Uniswap v3 em Polygon, Arbitrum e Base)
- [ ] **Fase 3:** Simulador B3 vs. DeFi, histórico diário e alertas de range
- [ ] **Depois (por demanda):** Kamino, Aerodrome, Raydium, Orca

A especificação completa está em [`ROADMAP_MASTER.md`](./ROADMAP_MASTER.md).

## Stack

Next.js (App Router) · React · TypeScript · Tailwind + shadcn/ui · decimal.js · zod · viem · Recharts · Vitest · Vercel

## Rodando localmente

```bash
git clone https://github.com/<org>/lake-defi-pool-intelligence.git
cd lake-defi-pool-intelligence
npm install
cp .env.example .env.local   # preencha as variáveis (ver ROADMAP_MASTER.md §8)
npm run dev
```

## Aviso legal

Conteúdo **analítico e educacional**. **Não constitui recomendação de investimento.** Rentabilidade passada não garante resultados futuros. DeFi envolve riscos, incluindo perda impermanente, falhas de contratos inteligentes e volatilidade.

---

Feito por **Lake Technology Stack** · *Opening digital horizons*
