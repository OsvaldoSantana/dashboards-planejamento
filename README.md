# Dashboards de Planejamento e Controle

![Estado: experimental](https://img.shields.io/badge/Estado-Experimental-8250df?style=flat-square)
![Conteúdo atual: Markdown](https://img.shields.io/badge/Conte%C3%BAdo_atual-Markdown-57606a?style=flat-square)
![Painéis: a definir](https://img.shields.io/badge/Pain%C3%A9is-A_definir-9a6700?style=flat-square)

**Concepção de painéis para acompanhar execução, produtividade e medições de obras.** Este repositório registra quem usaria cada painel, quais perguntas ele pretende responder e quais dados seriam necessários.

> [!IMPORTANT]
> O conteúdo atual é este README. Não há arquivo Power BI, modelo de dados, fórmula DAX, captura de tela ou base de exemplo publicada. As fontes e frequências abaixo são propostas documentadas, não integrações ou atualizações em funcionamento.

## 1. Propósito e público

Um dashboard é um painel que organiza indicadores para apoiar decisões. Em obras, o seu valor depende da qualidade do modelo de dados e da pertinência das perguntas que ele ajuda a responder.

A proposta é documentar a lógica dos painéis de planejamento e controle, além de sua apresentação visual. Os públicos descritos são coordenação e diretoria, engenharia de campo, planejamento, gerência e financeiro.

## 2. Estado atual

| Camada | Situação | Conteúdo disponível |
| --- | --- | --- |
| Concepção dos painéis | 🟢 Documentada | Três recortes de uso, com públicos, indicadores e fontes pretendidas |
| Modelo e regras de cálculo | 🟡 A definir | Tabelas, relacionamentos, fórmulas e tratamento de dados ainda ausentes |
| Implementação visual | 🟡 A definir | Nenhum painel executável ou demonstrativo publicado |
| Operação | 🟡 A definir | Não há conexão, agendamento ou processo de atualização implementado |

**Legenda comum:** 🟢 implementado ou evidenciado · 🔵 em andamento documentado · 🟡 pendente ou a definir · 🟣 experimental · 🔴 bloqueio ou cuidado concreto. A cor sempre acompanha o significado em texto.

## 3. Como consultar

1. Localize abaixo o painel associado à sua necessidade de acompanhamento.
2. Confira seu público, seus indicadores e suas fontes pretendidas.
3. Consulte as definições em aberto antes de tratar um indicador como especificação pronta.

Não há instalação ou execução nesta etapa. O [README.md](README.md) reúne todo o acervo atual.

## 4. Mapa dos painéis previstos

### 01 — Acompanhamento físico-financeiro

| Pergunta | Concepção registrada |
| --- | --- |
| **O que acompanhar?** | Execução em comparação com o planejamento |
| **Para quem?** | Coordenação de obras e diretoria |
| **Indicadores pretendidos** | Percentual executado × previsto, curva S e desvio acumulado |
| **Fontes pretendidas** | Cronograma do MS Project, medições em SIENGE ou Excel e orçamento |
| **Frequência proposta** | Semanal |
| **Definições pendentes** | Pesos do avanço, data de referência, critérios de medição e fórmulas |

### 02 — Produtividade e equipes

| Pergunta | Concepção registrada |
| --- | --- |
| **O que acompanhar?** | Produção das equipes e distribuição da mão de obra |
| **Para quem?** | Engenharia de campo e planejamento |
| **Indicadores pretendidos** | Produtividade por equipe, como m²/dia ou m³/dia, e histograma de mão de obra |
| **Fontes pretendidas** | Apontamentos de campo e controle de efetivo |
| **Frequência proposta** | Diária |
| **Definições pendentes** | Unidade por serviço, tratamento dos dias trabalhados e granularidade dos apontamentos |

### 03 — Controle de medições

| Pergunta | Concepção registrada |
| --- | --- |
| **O que acompanhar?** | Valores medidos por contrato e desembolsos projetados |
| **Para quem?** | Gerência e financeiro |
| **Indicadores pretendidos** | Medições por contrato, valores acumulados e projeção de desembolso |
| **Fontes pretendidas** | Planilhas de medição e contratos |
| **Frequência proposta** | Mensal, após a medição |
| **Definições pendentes** | Critério de competência, vínculo entre medição e pagamento e regra da projeção |

## 5. Modelo de dados e funcionamento

O modelo de dados ainda está **a definir**. Não há tabelas, relacionamentos ou fórmulas para executar. O Power BI é a ferramenta pretendida para os painéis, mas não é uma dependência de uso do conteúdo atual.

Para avançar da concepção para um painel reproduzível, será necessário registrar as definições abaixo. Esta tabela identifica lacunas da proposta; não representa uma arquitetura implementada.

| Definição | Por que o leitor precisa dela | Situação |
| --- | --- | --- |
| Dicionário de dados | Entender cada coluna, sua unidade e sua origem | 🟡 A definir |
| Relacionamentos | Saber como contratos, serviços, datas e medições se conectam | 🟡 A definir |
| Fórmulas dos indicadores | Reproduzir o mesmo resultado a partir dos mesmos dados | 🟡 A definir |
| Exemplo de entrada e saída | Conferir o cálculo e a leitura do painel | 🟡 A definir |
| Rotina de atualização | Entender quem atualiza, quando e como verifica os dados | 🟡 A definir |

## 6. Visão e planejamento

A visão documentada é tornar a lógica dos dashboards compreensível para quem planeja, acompanha ou toma decisões sobre obras.

| Etapa | Situação | Próxima definição |
| --- | --- | --- |
| Delimitar os três painéis | 🟢 Concepção registrada | — |
| Priorizar um primeiro painel | 🟡 A definir | Qual público e decisão serão atendidos primeiro |
| Especificar dados e indicadores | 🟡 A definir | Fonte de exemplo, modelo e fórmulas |
| Implementar e demonstrar | 🟡 A definir | Escopo, critérios de conferência e forma de publicar o exemplo |

Não há calendário, versão de entrega ou confirmação de atividade atual. **Experimental** indica o estágio de concepção do repositório.

## 7. Glossário breve

| Termo | Significado neste contexto |
| --- | --- |
| **Curva S** | Representação acumulada do avanço ao longo do tempo; a medida e os pesos precisam ser definidos. |
| **Histograma de mão de obra** | Distribuição da quantidade de pessoas ao longo dos períodos. |
| **Medição** | Registro de quantidades ou valores de serviços reconhecidos em determinado período. |
| **Granularidade** | Nível de detalhe de cada registro, como serviço por equipe e dia. |
| **DAX** | Linguagem de expressões do Power BI; nenhuma fórmula foi publicada aqui. |

## 8. Contribuição e licença

Para contribuir, abra uma [issue](https://github.com/OsvaldoSantana/dashboards-planejamento/issues) identificando o painel, a pergunta que precisa ser respondida e um exemplo fictício de dado ou cálculo. Correções podem ser propostas por pull request, isto é, uma alteração submetida à revisão.

Preserve a diferença entre concepção e entrega. Evite anexar dados de clientes ou capturas de sistemas que contenham informações restritas.

**Licença: a definir.** Não há arquivo `LICENSE` neste repositório.
