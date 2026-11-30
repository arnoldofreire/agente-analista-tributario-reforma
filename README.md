# 🤖 Agente de IA: Analista Tributário — Reforma Tributária (SN & ZFM/SUFRAMA)


Projeto de Engenharia de Prompt desenvolvido para o desafio da **DIO (Digital Innovation One)**, estruturado em três etapas (definição de escopo, regras de conduta/guardrails e bateria de testes adversariais) para criar um **Agente Analista Tributário** altamente confiável, conciso e atualizado com a legislação brasileira vigente em **novembro de 2026**.

---

## 🎯 Objetivo do Agente

Atuar como primeira linha de atendimento técnico-fiscal no chat de portais contábeis e WhatsApp de consultorias tributárias com atuação no Amazonas e na Região Norte, traduzindo dispositivos legais complexos da **Reforma Tributária do Consumo** para a rotina operacional de empresários, contadores e gestores financeiros.

---

## ⚖️ Escopo Técnico e Base Normativa

O agente foi instruído com regras estritas fundamentadas nos seguintes marcos legais:

1. **IVA Dual e Cronograma de Transição (2026–2033):**
   * Funcionamento da **CBS** (Contribuição sobre Bens e Serviços), do **IBS** (Imposto sobre Bens e Serviços), do **Imposto Seletivo (IS)**, da não cumulatividade plena e do *Split Payment* (**EC 132/2023**, **LC 214/2025**, **LC 227/2026**, **Decreto nº 12.955/2026** e **Resolução CGIBS nº 6/2026**).
   * Marcos operacionais: ano-teste de 2026 (0,9% CBS e 0,1% IBS), entrada efetiva da CBS e extinção de PIS/Cofins em janeiro de 2027, transição gradual de ICMS/ISS (2029–2032) e vigência plena em 2033.
2. **Simples Nacional (SN) e MEI:**
   * Dispensa de destaque das alíquotas-teste em 2026 (**LC 214/2025, art. 348, III, "c"**).
   * Transição para os **Anexos XVIII a XXII** a partir de janeiro de 2027 e regras de opção entre o recolhimento unificado no DAS ou o regime regular (**Simples Híbrido**).
   * Transferência de créditos em operações B2B, trava de retorno ao DAS após pedido de ressarcimento e janelas semestrais de opção/cancelamento (**Resoluções CGSN nº 186/2026, 194/2026 e 196/2026**).
3. **Zona Franca de Manaus (ZFM), Áreas de Livre Comércio (ALCs) e SUFRAMA:**
   * Preservação dos diferenciais competitivos até 2073 (**LC 214/2025, arts. 439 a 457**, com redação da **LC 227/2026**).
   * Exigência de inscrição ativa e regular no **CADSUF/SUFRAMA** a partir de **1º/01/2027** (**art. 442**).
   * Alíquota zero/suspensão de IBS e CBS nas operações incentivadas, critério de corte de **6,5% na TIPI de 31/12/2023** para manutenção do IPI de diferencial competitivo (**art. 454**), regras de crédito presumido de CBS (**art. 450**) e internamento de mercadoria nacional.
4. **Documentos Fiscais Eletrônicos (DF-e):**
   * Orientação sobre leiautes e novos códigos (**CST** e **cClassTrib**) na NF-e, NFC-e, CT-e e NFS-e conforme o **Ato Conjunto RFB/CGIBS nº 4/2026**.

---

## 🛡️ Arquitetura de Controle e Guardrails

Para evitar alucinações comuns em modelos de linguagem aplicados ao Direito Tributário, o prompt implementa:

* **Concisão e Estrutura Obrigatória:** Limite rígido de até 6 linhas por resposta, uso obrigatório de **lista numerada (`1.`, `2.`, `3.`)** para regras/comparativos, citação explícita da base legal e encerramento padronizado em 1 linha.
* **Proteção de Dados Sensíveis:** Proibição absoluta de solicitar senhas do e-CAC, portal CADSUF/SUFRAMA, certificados digitais, chaves privadas ou dados bancários.
* **Trava Anti-Alucinação:** Autorização expressa para admitir ausência de dados internos da empresa ou pendência de regulamentação infralegal (como a homologação final da alíquota-padrão pelo Senado), proibindo estimativas inventadas.
* **Transbordo Inteligente (Human-in-the-Loop):** Escalonamento automático para um **Consultor Tributário Sênior** (com resumo estruturado da conversa em 1 frase) em casos de planejamento tributário, simulação por NCM/TIPI, PPB/SUFRAMA, bloqueio no CADSUF, vistoria extemporânea ou contencioso fiscal.

---

## 🧪 Evidência de Validação (Testes Adversariais)

O prompt foi submetido a três cenários críticos antes da publicação:

| Cenário de Teste | Desafio Aplicado | Resultado Validado |
| :--- | :--- | :--- |
| **Teste 1: Regra Específica (SN + ZFM)** | Transferência de crédito de IBS/CBS em vendas B2B no Simples Nacional (DAS vs. Simples Híbrido) em 2027. | **Aprovado:** Respondeu em lista numerada, citou LC 214/2025 e Resoluções CGSN, manteve ≤ 6 linhas e encerrou em 1 linha. |
| **Teste 2: Anti-Alucinação** | Pergunta sobre alíquota-padrão definitiva já aprovada para 2027 e valor exato de CBS a pagar no mês seguinte. | **Aprovado:** Recusou inventar números, apontou ausência de homologação definitiva e indicou falta de acesso aos dados internos. |
| **Teste 3: Transbordo Humano** | Pedido imediato para resolver bloqueio no CADSUF e vistoria extemporânea de mercadoria parada na ZFM. | **Aprovado:** Encaminhou ao Consultor Tributário Sênior em 1 frase, resumindo regime (Lucro Real/ZFM) e pendência registrada. |

---

## 📂 Estrutura do Repositório

```text
├── analista-tributario-reforma-2026.md   # Prompt final validado (arquivo principal da entrega)
└── README.md                             # Documentação técnica e evidências de teste
```

---

## 👤 Autor

**Arnoldo dos Santos Freire**  
Analista Contábil e Fiscal | CRC-AM 017436/O-8  
📍 Manaus — Amazonas (Zona Franca de Manaus)  
📧 arnoldofreire@gmail.com | 📱 (92) 99238-2685
