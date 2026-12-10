---
name: financas-pessoais-br
description: Sistema de finanças pessoais para o Brasil — orçamento, reserva de emergência, quitação de dívidas, investimentos (Tesouro, CDB, LCI/LCA, fundos, ações, previdência), Imposto de Renda, patrimônio líquido, seguros e independência financeira. Use quando o usuário falar de dinheiro, orçamento, dívidas, investimentos, aposentadoria, IR ou pedir uma nota da saúde financeira, e ao criar funcionalidades financeiras no app Cofre.
---

# Finanças Pessoais (Brasil)

Adaptado de "Personal Finance Mastery" (AfrexAI, v1.0.0), reescrito para a realidade brasileira.

## Regras para o Claude ao usar esta skill

1. **Valores em reais (R$)** e produtos que existem no Brasil.
2. **Números que mudam todo ano** (tabela do IR, limites de isenção, Selic, CDI, IPCA, teto do INSS, alíquotas) **não estão fixados aqui de propósito**. Antes de usar um número desses numa conta, confirme o valor atual (Receita Federal, Banco Central, Tesouro Nacional) e diga ao usuário de onde veio e de quando é. Se não der para confirmar, diga que é estimativa.
3. Isto é educação financeira, não recomendação de investimento individual. Para decisões grandes (previdência de valor alto, planejamento sucessório, declaração de IR complexa), sugira um profissional (planejador CFP, contador).
4. Seja direto: se a situação é ruim, diga que é ruim e qual o primeiro passo.

---

## Checagem rápida de saúde financeira

Peça "dá uma nota para minhas finanças" e avalie:

| Sinal | Saudável (2) | Atenção (1) | Crítico (0) |
|---|---|---|---|
| Reserva de emergência | 6+ meses de gastos | 1–6 meses | < 1 mês |
| Taxa de poupança | > 20% da renda líquida | 10–20% | < 10% |
| Parcelas de dívida / renda | < 30% | 30–40% | > 40% |
| Moradia (aluguel/financ. + condomínio + IPTU) | < 30% da renda | 30–40% | > 40% |
| Dívida cara (rotativo, cheque especial) | nenhuma | pouca, com plano | existe e cresce |
| Patrimônio líquido | crescendo no trimestre | parado | caindo |
| Proteção (saúde, vida se há dependentes) | coberto | lacunas | descoberto |
| Investimentos | diversificados, metas definidas | só poupança | nada investido |

Nota: /16. Abaixo de 10 = ação imediata.

---

## Fase 1 — Retrato financeiro

### Patrimônio líquido

```yaml
patrimonio:
  data: "AAAA-MM-DD"
  ativos:
    liquidez: { conta_corrente: 0, poupanca: 0, cdb_liquidez_diaria: 0, tesouro_selic: 0 }
    investimentos: { renda_fixa: 0, fundos: 0, acoes_fiis: 0, previdencia_pgbl_vgbl: 0, cripto: 0, fgts: 0 }
    bens: { imovel: 0, veiculos: 0, outros: 0 }
  passivos:
    financiamento_imobiliario: 0
    financiamento_veiculo: 0
    cartao_de_credito: 0      # fatura atual + parcelados futuros
    cheque_especial: 0
    emprestimo_pessoal: 0
    consignado: 0
    outras: 0
  patrimonio_liquido: 0       # ativos - passivos
  renda_mensal_liquida: 0
  gastos_mensais: 0
  taxa_poupanca: 0            # (renda - gastos) / renda
```

**Atenção aos parcelados do cartão:** "12x sem juros" é dívida. Some todas as parcelas futuras ao passivo, senão o retrato fica bonito e falso.

### Mapa do fluxo de caixa (regra 50/30/20)

```
RENDA LÍQUIDA (o que cai na conta)
├── Essenciais — meta ≤ 50%: moradia, contas, transporte, mercado, saúde, parcelas mínimas
├── Objetivos — meta ≥ 20%: reserva, investimentos, amortização extra de dívida
└── Estilo de vida — meta ≤ 30%: restaurante, delivery, streaming, lazer, compras, viagens
```

Renda variável ou 13º/férias/PLR: planeje o mês com a renda fixa e dê destino definido ao extra antes que ele chegue.

---

## Fase 2 — Reserva de emergência (prioridade nº 1)

| Etapa | Meta | Onde guardar |
|---|---|---|
| Inicial | R$ 1.000 ou 1 mês de gastos | CDB liquidez diária ≥ 100% CDI ou Tesouro Selic |
| Básica | 3 meses | idem |
| Completa | 6 meses (CLT) / 12 meses (autônomo, PJ, renda variável) | idem, pode dividir entre 2 instituições |

- **Poupança rende menos** que CDB de liquidez diária a 100% do CDI ou Tesouro Selic na maior parte do tempo. Compare com as taxas do momento.
- CDB tem garantia do FGC até o limite por CPF e por instituição (confirme o valor vigente).
- **Não é emergência:** viagem, promoção, IPVA, IPTU, matrícula escolar, presentes de fim de ano (isso é previsível e vai para o "fundo de despesas anuais").
- Usou a reserva? Repor vira prioridade nº 1 de novo.

---

## Fase 3 — Dívidas

### Ordem de ataque (da mais cara para a mais barata)

1. **Rotativo do cartão e cheque especial**: os juros mais altos do país. Sair daqui é urgente, nem que seja trocando por dívida mais barata.
2. **Empréstimo pessoal sem garantia / crediário de loja**
3. **Financiamento de veículo**
4. **Consignado** (juros menores)
5. **Financiamento imobiliário** (normalmente o mais barato; amortizar só depois de tudo acima resolvido)

### Estratégias

| Método | Como | Para quem |
|---|---|---|
| **Avalanche** | paga mínimo em todas e joga o extra na de maior juro | quem quer gastar menos no total |
| **Bola de neve** | joga o extra na de menor saldo | quem precisa de vitórias rápidas para manter o ânimo |
| **Híbrido** (recomendado) | quita primeiro as dívidas pequenas (< R$ 500) e depois segue a avalanche | a maioria |

### Regra de cruzamento
- Juro da dívida **maior** que o rendimento líquido que você conseguiria investindo → quite a dívida.
- Juro **menor** → pague em dia e invista a diferença.
- Faixa cinzenta → divida o extra meio a meio.

### Ferramentas brasileiras
- **Troca de dívida:** usar consignado, empréstimo com garantia ou portabilidade de crédito para quitar dívida cara. Só vale se o cartão for parado de vez.
- **Portabilidade de crédito:** direito garantido pelo Banco Central; peça proposta de outro banco e o atual costuma cobrir.
- **Feirões / Serasa Limpa Nome / Desenrola** (quando houver): descontos grandes para dívidas antigas.
- **Amortização no financiamento imobiliário:** prefira reduzir o **prazo** (economiza mais juros) a reduzir a parcela, salvo se o orçamento estiver apertado.
- **Score (Serasa/Boa Vista):** pagar em dia, manter o Cadastro Positivo ativo, usar pouco do limite do cartão, evitar muitos pedidos de crédito seguidos.

---

## Fase 4 — Orçamento

### Orçamento reverso (o mais simples que funciona)
1. **Dia do pagamento:** transferência automática da meta de investimento para outra conta/corretora.
2. **Débito automático** das contas fixas.
3. **O que sobra** pode gastar sem culpa.
4. **No fim do mês:** se faltou, ajuste; se sobrou, aumente a meta.

### Auditoria de assinaturas (a cada 3 meses)
Liste toda cobrança recorrente (streaming, apps, academia, clube de vinho, seguro do cartão, tarifa de pacote bancário). Nota de 1 a 5 de valor real; cancele ≤ 2, rebaixe o plano das nota 3.

### Despesas anuais previsíveis (fundo de despesas anuais)

| Mês típico | Despesa |
|---|---|
| Jan–Mar | IPVA, IPTU, matrícula e material escolar |
| Abr–Mai | IR a pagar (se houver) |
| Ao longo do ano | seguro do carro, licenciamento, manutenção |
| Nov–Dez | presentes, festas, viagens de fim de ano |

Some o total do ano, divida por 12 e guarde todo mês. Use 13º e restituição do IR para reforçar, não para gastar no impulso.

---

## Fase 5 — Investimentos

### Ordem de prioridade
1. **Reserva de emergência completa**
2. **Zerar dívida cara**
3. **Previdência da empresa com contrapartida**, se houver: é dinheiro grátis, contribua até o máximo que a empresa iguala.
4. **PGBL**, se você faz a declaração completa do IR e contribui para o INSS: permite deduzir até 12% da renda tributável (confirme a regra vigente).
5. **Renda fixa para objetivos com data** (Tesouro IPCA+, Tesouro Prefixado, CDB, LCI/LCA, debêntures incentivadas), casando o vencimento com a data do objetivo.
6. **Renda variável para o longo prazo** (ETFs, ações, FIIs), só com dinheiro que pode ficar 5+ anos sem uso.

### Produtos e tributação (confirme as regras do ano)

| Produto | IR | Observação |
|---|---|---|
| Poupança | isenta | rende menos na maioria dos cenários |
| CDB, Tesouro Direto, debêntures comuns | tabela regressiva (maior em prazo curto, menor em prazo longo) | CDB tem FGC; Tesouro tem garantia do governo |
| LCI, LCA, CRI, CRA, debêntures incentivadas | em geral isentas para pessoa física | compare pela taxa "bruto equivalente" |
| Fundos de renda fixa/multimercado | regressiva + "come-cotas" semestral | olhe a taxa de administração |
| Ações | isenção para vendas até o limite mensal da regra vigente; acima, ganho tributado; DARF por conta própria | day trade tem regra própria |
| ETFs | ganho tributado, sem a isenção das ações | DARF por conta própria |
| FIIs | rendimentos geralmente isentos para PF; ganho na venda tributado | confirme regras atuais |
| Previdência PGBL/VGBL | tabela progressiva ou regressiva (escolha na contratação) | não entra em inventário; ver taxas |
| Cripto | ganho tributado conforme regra vigente | declaração obrigatória acima de certos valores |

### Alocação de referência (ajuste ao perfil de risco)

| Idade | Renda variável | Renda fixa (inclui IPCA+) |
|---|---|---|
| 20–35 | 50–80% | 20–50% |
| 35–50 | 40–60% | 40–60% |
| 50–65 | 20–40% | 60–80% |
| 65+ | 10–30% | 70–90% |

No Brasil a renda fixa paga juro real alto em boa parte do tempo, então carteiras mais conservadoras que as americanas são razoáveis. Diversifique fora do país via ETFs/BDRs se fizer sentido.

### Regras
1. Dinheiro necessário em menos de 5 anos não vai para renda variável.
2. Aporte todo mês, sem tentar adivinhar o mercado.
3. Fuja de taxa alta: taxa de administração/carregamento alta destrói o rendimento a longo prazo.
4. Desconfie de promessa de retorno garantido muito acima do CDI: é o padrão de pirâmide.
5. Rebalanceie uma vez por ano ou quando a carteira desviar mais de 5 pontos da meta.
6. Não venda no pânico.

---

## Fase 6 — Imposto de Renda

- **Simplificada vs. completa:** a completa compensa quando as deduções (dependentes, saúde sem limite, educação com limite, INSS, PGBL até 12%, pensão alimentícia judicial) passam do desconto padrão da simplificada. O programa da Receita mostra qual é melhor; peça ao usuário para comparar.
- **Guarde comprovantes** de saúde (recibos com CPF/CNPJ), educação e previdência o ano todo.
- **Renda variável:** apuração mensal; DARF até o último dia útil do mês seguinte ao ganho. Prejuízo pode compensar ganho futuro do mesmo tipo.
- **Autônomo/PJ:** separe 15–30% do que entra para impostos assim que receber. MEI tem DAS mensal fixo e declaração anual própria (DASN-SIMEI).
- **Carnê-leão:** para quem recebe de pessoa física ou do exterior.
- **Restituição:** entregar cedo e com declaração pré-preenchida tende a adiantar o lote.

---

## Fase 7 — Proteção

| Proteção | Prioridade | Nota |
|---|---|---|
| Plano de saúde (ou reserva maior se depende do SUS) | crítica | |
| Seguro de vida | crítica **se há dependentes** | cobertura de 5–10× a renda anual; prefira seguro temporário/simples |
| Seguro do carro | crítico se dirige | no mínimo cobertura de terceiros |
| Seguro residencial | importante | costuma ser barato |
| Seguro de invalidez/renda (autônomos) | importante | quem não tem INSS/afastamento depende disso |

Evite seguros "embutidos" que você não pediu (cartão, empréstimo, conta). Cote todo ano.

---

## Fase 8 — Grandes compras

### Imóvel
- Entrada de 20–30% + custos de ITBI, escritura e registro (~3–5% do valor) **sem tocar na reserva**.
- Parcela de no máximo 30% da renda.
- Pretende ficar 5+ anos? Senão, alugue.
- Compare SAC (parcela começa maior e cai, menos juros no total) e Price (parcela fixa, mais juros).
- O FGTS pode ser usado na entrada e na amortização, conforme as regras.

### Carro
- Seminovo de 2–4 anos evita a maior desvalorização.
- Custo total (parcela + seguro + IPVA + combustível + manutenção) ≤ 15% da renda líquida.
- Consórcio não é investimento; compare com juntar o dinheiro e comprar à vista.

---

## Fase 9 — Independência financeira

```
Número da IF = gastos anuais ÷ taxa de retirada segura
```

A regra americana dos 4% vem de outro mercado. No Brasil é comum trabalhar com **3–4% de retirada real** (acima da inflação) sobre uma carteira com boa parte em títulos atrelados ao IPCA. Ex.: gastos de R$ 60.000/ano ÷ 4% = R$ 1,5 milhão.

| Taxa de poupança | Anos até a IF (aprox., juro real de ~4–5% a.a.) |
|---|---|
| 10% | ~45 |
| 20% | ~33 |
| 30% | ~26 |
| 40% | ~20 |
| 50% | ~16 |
| 60% | ~12 |
| 70% | ~8 |

Cortar gastos ajuda duas vezes: aumenta o que você poupa e diminui o número da IF. Considere também o INSS (aposentadoria pública), que reduz o quanto a carteira precisa cobrir.

---

## Fase 10 — Sucessão e organização

- **Testamento** (opcional, mas útil com filhos menores, bens ou família recomposta).
- **Beneficiários** da previdência e do seguro de vida atualizados (não entram em inventário).
- **Procuração** para alguém de confiança cuidar das finanças se você ficar incapacitado.
- **Lista de contas e investimentos** num lugar que a família saiba achar.
- **Cripto:** frases de recuperação guardadas com segurança e instruções de acesso.

---

## Rotina de revisão

- **Semanal (5 min):** conferir lançamentos estranhos no cartão e na conta.
- **Mensal (30 min):** renda x gastos, taxa de poupança, variações do orçamento, progresso das dívidas, aportes.
- **Trimestral (1 h):** patrimônio líquido, rebalanceamento, auditoria de assinaturas.
- **Anual:** declaração do IR, cotação de seguros, revisão de beneficiários, metas do próximo ano, renegociar tarifas (banco, internet, celular).

---

## Nota de 0 a 100

| Dimensão | Peso | 0–25 | 50 | 75 | 100 |
|---|---|---|---|---|---|
| Reserva de emergência | 15% | < 1 mês | 1–3 meses | 3–6 meses | 6+ meses |
| Dívidas | 15% | dívida cara sem plano | plano existe | só dívida barata | sem dívidas |
| Taxa de poupança | 15% | < 5% | 10–15% | 15–25% | > 25% |
| Investimentos | 15% | não investe | só poupança | diversificado | diversificado, eficiente em IR e taxas |
| Proteção | 10% | descoberto | básico | sólido | completo |
| Imposto de Renda | 10% | sem planejamento | declara certo | usa deduções | planeja o ano todo |
| Crescimento do patrimônio | 10% | caindo | parado | crescendo | acelerando |
| Sucessão/organização | 10% | nada | lista de contas | beneficiários + procuração | plano completo |

- 90–100: excelente, otimize. 70–89: base forte. 50–69: construindo. 30–49: começando (reserva + dívidas). 0–29: emergência (estabilizar o caixa).

---

## Erros comuns no Brasil

| Erro | Correção |
|---|---|
| Entrar no rotativo do cartão | pague a fatura inteira; se não der, troque por dívida mais barata imediatamente |
| Tratar limite do cartão/cheque especial como reserva | reserva é dinheiro aplicado, não crédito |
| Parcelar tudo "sem juros" | some as parcelas futuras ao orçamento; o salário dos próximos meses já está gasto |
| Deixar tudo na poupança | compare com Tesouro Selic e CDB de liquidez diária |
| Previdência de banco com taxa alta | compare taxa de administração e carregamento; portabilidade é possível |
| Comprar "investimento" com retorno garantido alto | é sinal clássico de golpe |
| Gastar 13º e restituição sem plano | dê destino antes de receber |

---

## Ligação com o app Cofre

O Cofre (app deste repositório) é um gestor financeiro familiar com dados criptografados de ponta a ponta e sincronização via Supabase. Ao propor funcionalidades, use as fases acima como guia (ex.: painel de patrimônio, fundo de despesas anuais, plano de quitação de dívidas, nota de saúde financeira), sempre em reais e com os textos em português do Brasil.
