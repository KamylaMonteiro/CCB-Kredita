# Technical Specifications (SPECS) – Kredita Mini Sistema de Simulação de Crédito

**Versão do Documento:** 1.1 (atualizado para versão vanilla JS atual)  
**Data:** Fevereiro 2026  
**Status:** MVP – Frontend-only com persistência em memória (localStorage opcional)  
**Objetivo:** Simulador simples de operações de crédito PJ com juros compostos, sem backend.

## 1. Technology Stack

- **Frontend:** HTML5 + CSS3 + JavaScript Vanilla (ES6+)
  - Sem frameworks (React, Vue, etc.)
  - Estilização: CSS puro com variáveis CSS (:root) e design system simples
  - Bibliotecas externas: Nenhuma (apenas Google Fonts – Inter)
  - Formatação: Intl.NumberFormat para moeda (pt-BR) e datas
- **Persistência:** localStorage (opcional – atualmente sem persistência entre recarregamentos)
- **Hospedagem:** Netlify
- **Browser Support:** Chrome, Edge, Firefox (versões recentes) + mobile Safari

## 2. Estrutura de Dados (em memória / localStorage)

Objeto de operação (armazenado em array `operations`):

```javascript
{
  id: number,               // Date.now() ou incremental
  date: Date,               // new Date()
  company: string,          // Razão Social
  cnpj: string,             // Formatado: 00.000.000/0000-00
  amount: number,           // Valor financiado (em reais, ex: 120000.50)
  rate: number,             // Taxa mensal em % (ex: 1.2)
  term: number,             // Prazo em meses (ex: 24)
  finalAmount: number,      // Montante final calculado
  interest: number,         // Juros totais
  installment: number       // Parcela estimada (simples: finalAmount / term)
}