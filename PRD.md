# PRD – Kredita | Simulador de Crédito PJ com Juros Compostos

**Nome do Produto:** Kredita  
**Nome Interno/Temporário:** Plataforma de Gestão de Crédito - CCB  
**Versão do Documento:** 1.0 (MVP)  
**Data:** Fevereiro 2026  
**Status:** Rascunho / Em validação inicial  
**Produto Owner / Responsável:** [Kamyla] 
**Objetivo do MVP:** Permitir que analistas / gestores de crédito simulem rapidamente operações de financiamento para empresas (PJ), visualizem resultados financeiros chave e mantenham um histórico simples das simulações realizadas.

## 1. Visão Geral do Produto

### 1.1. Problema que resolvemos
Gestores e analistas de crédito precisam:
- Calcular rapidamente o montante final, juros totais e parcelas de uma operação de crédito PJ
- Comparar cenários com diferentes taxas, prazos e valores
- Manter um histórico organizado das simulações para análise posterior ou reuniões
- Evitar planilhas Excel descentralizadas e sujeitas a erro

Atualmente: uso intensivo de Excel → lentidão, erros de fórmula, dificuldade de compartilhamento e rastreabilidade.

### 1.2. Objetivo Principal (MVP)
Oferecer uma ferramenta web leve, rápida e visual que:
- Calcule corretamente operações com **juros compostos mensais** (sistema Price)
- Persista localmente as simulações realizadas
- Apresente dashboard resumido + detalhamento por operação
- Tenha interface limpa, intuitiva e mobile-friendly

### 1.3. Público-alvo principal (MVP)
- Analistas de crédito
- Gestores comerciais de instituições financeiras / financeiras de varejo
- Consultores de crédito PJ
- Equipes internas de financeiras / bancos digitais focados em PJ

## 2. Requisitos Funcionais – MVP (Prioridade Alta)

### 2.1. Funcionalidades principais

| ID   | Funcionalidade                              | Critérios de Aceitação (DoD)                                                                                   | Prioridade |
|------|---------------------------------------------|---------------------------------------------------------------------------------------------------------------|------------|
| F-01 | Inserir nova simulação                      | Campos: Razão Social, CNPJ (máscara + validação), Valor, Taxa mensal (%), Prazo (meses)                      | Must-have  |
| F-02 | Cálculo correto – Sistema Price             | Parcela = C × [i(1+i)^n / ((1+i)^n - 1)]; Montante total = Parcela × n; Juros = Montante - Valor             | Must-have  |
| F-03 | Exibir resultados imediatos                 | Montante Final, Total Juros, Parcela Mensal Estimada (com formatação BRL)                                     | Must-have  |
| F-04 | Persistência local das operações            | Salvar no localStorage; carregar automaticamente ao abrir a página                                            | Must-have  |
| F-05 | Dashboard resumido                          | Total Financiado, Receita Projetada de Juros, Quantidade de Operações                                         | Must-have  |
| F-06 | Tabela de histórico                         | Colunas: Data, Empresa, Valor, Taxa, Prazo, Montante Final; ordenado por data descendente                    | Must-have  |
| F-07 | Máscara e formatação automática             | CNPJ: 00.000.000/0000-00; Valor: R$ 1.234,56 (durante digitação); Taxa com 2 casas                            | Should-have|
| F-08 | Validação de CNPJ (dígito verificador)      | Bloquear envio se inválido + mensagem clara                                                                   | Should-have|
| F-09 | Feedback visual de sucesso                  | Botão muda para “Salvo com Sucesso!” + flash verde no painel de resultado por ~2s                             | Could-have |

### 2.2. Requisitos Não Funcionais (MVP)

| ID   | Requisito                                 | Critério                                                                 |
|------|-------------------------------------------|--------------------------------------------------------------------------|
| NF-01| Navegadores suportados                    | Chrome, Edge, Firefox (versões recentes) + Safari mobile                 |
| NF-02| Responsividade                            | Funcional em telas ≥ 320px (mobile) até desktop                          |
| NF-03| Performance                               | Carregamento < 2s; cálculos instantâneos (<100ms)                        |
| NF-04| Acessibilidade (básico)                   | Contraste WCAG AA, labels corretos, navegação por teclado                |
| NF-05| Segurança (MVP local)                     | Nenhum dado sensível enviado; apenas localStorage                        |
| NF-06| Idioma                                    | Português-BR (formatação monetária, datas, mensagens)                    |

## 3. Jornada do Usuário (Fluxo Principal – MVP)

1. Usuário abre a página
2. Visualiza dashboard zerado + formulário vazio + tabela vazia
3. Preenche os campos → clica em “Simular & Salvar Operação”
4. Validações rodam → se ok:
   - Painel de resultado atualiza com valores calculados
   - Dashboard atualiza totais
   - Nova linha aparece no topo da tabela
   - Feedback visual de sucesso (2 segundos)
5. Usuário pode preencher novamente para novo cenário

## 4. Roadmap – Visão Pós-MVP (Backlog)

### Próximas funcionalidades (ordem sugerida)

1. Exportar histórico (CSV / PDF)
2. Editar / Excluir operação do histórico
3. Filtros e busca no histórico (empresa, data, valor)
4. Comparador lado a lado (duas ou três simulações)
5. Tabela SAC vs Price (opção de escolha)
6. Inclusão de IOF, Taxa de Abertura, CET estimado
7. Login + sincronização em nuvem (supabase / firebase)
8. Consulta automática de dados da empresa via CNPJ (API ReceitaWS / Serasa)
9. Gráficos evolutivos (amortização, saldo devedor)
10. Modo escuro / temas
11. Multi-usuário / compartilhamento de simulações

## 5. Métricas de Sucesso (MVP)

- Taxa de retenção dia 1 → dia 7 (usuários que voltam)
- Média de simulações por sessão
- % de simulações concluídas (form enviado com sucesso)
- Tempo médio para completar uma simulação
- NPS ou feedback qualitativo inicial (se coletado)

## 6. Restrições e Suposições do MVP

- **Sem backend** → apenas frontend 
- Não há autenticação nem multi-usuário
- Não considera indexadores (Selic, IPCA, etc.)
- Não calcula carência, amortização parcial, prepagamento
- Não emite contrato nem proposta formal

## 7. Decisões de Design já tomadas

- Cálculo baseado em **juros compostos mensais pagos via Price**
- Interface clean e corporativa (azul escuro + branco + verde sucesso)
- Nome fantasia “Kredita” (marca temporária)
- Sem animações pesadas (performance em máquinas antigas)

**Próximos passos sugeridos:**
1. Validar este PRD com stakeholders / usuários reais
2. Definir prioridade exata das funcionalidades Should-have / Could-have
3. Criar protótipo de alta fidelidade (se ainda não tiver)
4. Implementar as correções sugeridas no código (Price, persistência, máscara, validação CNPJ)
