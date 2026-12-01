# Registro de prompts do projeto

Este registro reúne os principais pedidos feitos à LLM (Large Language Model) durante o trabalho de Sistemas de Informação para Engenharia sobre a gestão da integridade dos risers da Petrobras. Os textos são versões editadas dos pedidos. Quando várias mensagens tratavam da mesma tarefa, elas foram reunidas em um único prompt. As datas indicam quando os pedidos foram feitos, no horário de Brasília.

O agente de IA apoiou a pesquisa, sugeriu alternativas, produziu primeiras versões de diagramas, slides e da planilha e incorporou ajustes solicitados. O grupo definiu a Petrobras como objeto do estudo, adotou o caso da P-52, orientou o escopo e pediu revisões específicas. A conversa registra intervenções em versões editadas pelo grupo e pedidos para preservar essas mudanças. A conferência das fontes e a aprovação do material são descritas no relatório como responsabilidades do grupo.

[Histórico compartilhado da conversa](https://claude.ai/share/e488a2f8-32a1-435b-9511-d345bf6e35c0) · [Fontes e premissas](FONTES.md)

## 1. Seleção e apresentação do caso da P-52

**Data:** 26 e 27 de outubro de 2026  
**Técnica:** pesquisa orientada por fontes e aplicação do modelo de Laudon e Laudon.  
**Material:** [Gestão de integridade](Projeto_SI_Petrobras_Gestao_de_Integridade.pptx).

> A Petrobras é a empresa escolhida pelo grupo. Levante casos documentados em que um sistema de informação poderia melhorar uma decisão ou um processo da empresa. Para cada caso, apresente a evidência, a informação que falta e uma alternativa de solução. Desenvolva uma primeira versão do diagrama de Laudon e Laudon para o caso mais bem sustentado, relacionando o problema às dimensões de gestão, organização e tecnologia. No caso da P-52, explique o que a plataforma faz, para que serve o riser de gas lift e o que as fontes permitem afirmar sobre a falha. Use um esquema simples para explicar a relação entre plataforma, riser e poço.

O grupo adotou a P-52 como caso de estudo e pediu ajustes para tornar a explicação técnica compreensível antes da apresentação do sistema.

## 2. Mapeamento dos processos AS-IS e TO-BE

**Data:** 2 de novembro de 2026  
**Técnica:** comparação entre processos atuais e propostos, com revisão de notação BPMN.  
**Material:** [Mapeamento AS-IS e TO-BE](Projeto_SI_Petrobras_Mapeamento_AS_IS_TO_BE.pptx).

> Modele em BPMN os processos da Petrobras afetados pelo sistema proposto. Descreva a situação atual e a situação após a implantação para o mesmo conjunto de processos. Use as evidências públicas para apoiar a reconstrução do AS-IS e identifique as etapas inferidas. Numere os problemas do AS-IS e reutilize os mesmos números nas atividades do TO-BE que os tratam. Revise os seis diagramas quanto ao uso de eventos, decisões, fluxos de sequência e fluxos de mensagem.

O grupo esclareceu que essa entrega deveria mapear os processos da empresa, pediu a ligação entre os problemas numerados e as mudanças propostas e solicitou a revisão da notação.

## 3. Solução, escopo e viabilidade do piloto

**Data:** 7 de novembro de 2026  
**Técnica:** detalhamento por módulos, rastreabilidade dos problemas e pesquisa de precedentes técnicos.  
**Material:** [Solução proposta e escopo](Projeto_SI_Petrobras_Solucao_Proposta_e_Escopo.pptx).

> Use o diagnóstico e os diagramas já produzidos para estruturar a próxima apresentação. Retome os problemas numerados e vincule-os aos sete módulos do sistema. Defina objetivos com indicadores que possam ser calculados e mostre, em um esquema, o caminho dos dados entre sensores, análise e decisões de manutenção. Explique o que entra no piloto, quais atividades ficam fora do escopo e que apoio a Petrobras precisaria fornecer. Busque precedentes para os componentes propostos e indique quais integrações e resultados ainda dependeriam de validação no piloto.

O grupo pediu indicadores objetivos, reorganizou a sequência da apresentação e delimitou até onde valia detalhar a especificação técnica.

## 4. Plano de implantação e modelo financeiro

**Data:** 14 de novembro de 2026  
**Técnica:** decomposição em fases e entregas, modelagem por premissas e análise de cenários.  
**Materiais:** [Plano de implementação e análise financeira](Projeto_SI_%20Petrobras%20_%20Plano%20de%20Implementa%C3%A7%C3%A3o%20e%20An%C3%A1lise%20Financeira_Final.pptx) e [modelo financeiro](Modelo_Financeiro_SI_Petrobras.xlsx).

> Consolide as duas próximas entregas em uma apresentação e uma planilha financeira. Use o escopo já estabelecido para propor fases, duração, entregas, equipe da consultoria e recursos que a Petrobras precisaria mobilizar. Separe o preço da consultoria do custo total para a Petrobras e mostre como cada um foi calculado. Modele os benefícios esperados, o fluxo de caixa, o VPL e o prazo de retorno em cenários comparáveis. Identifique a origem das entradas e explicite os riscos e os limites da proposta.

O grupo definiu os dois produtos da entrega, orientou a separação dos custos e indicou os pontos que deveriam aparecer na proposta comercial.

## 5. Revisão dos slides e da análise financeira

**Data:** 15 de novembro de 2026  
**Técnica:** revisão dirigida sobre a versão editada pelo grupo e conferência entre planilha e slides.  
**Materiais:** [Plano de implementação e análise financeira](Projeto_SI_%20Petrobras%20_%20Plano%20de%20Implementa%C3%A7%C3%A3o%20e%20An%C3%A1lise%20Financeira_Final.pptx) e [modelo financeiro](Modelo_Financeiro_SI_Petrobras.xlsx).

> Trabalhe sobre a versão que o grupo já ajustou e preserve as edições feitas. Simplifique a explicação da equipe e dos recursos do piloto. Mostre de forma direta como investimento e despesas compõem o desembolso do primeiro ano. Explique os custos indiretos da consultoria e apresente os três cenários em uma tabela legível. Confira se os valores dos slides correspondem aos da planilha e resuma como o cenário base chega aos barris preservados, à margem por barril e ao benefício anual.

O grupo enviou versões revisadas e apontou quais justificativas, números e visualizações precisavam de esclarecimento.

## 6. Consolidação do relatório final em A3

**Data:** 29 de novembro de 2026  
**Técnica:** síntese de materiais existentes e organização do relato do processo de trabalho.  
**Material:** [Proposta de consultoria final](Projeto_SI_%20Petrobras%20Final.pptx).

> Adapte os materiais consolidados para uma proposta A3 de dez páginas. Use as sete primeiras para apresentar, em sequência, o caso da P-52, os processos atuais, a solução, os processos propostos, o plano de implantação e a avaliação financeira. Use as três últimas para documentar como o grupo trabalhou, incluindo a orientação das buscas, a verificação das fontes, as revisões de cada entrega e o uso do Claude. Estruture uma proposta de distribuição dos papéis entre os integrantes para conferência do grupo.

O grupo definiu o formato e a estrutura. O agente condensou o conteúdo e sugeriu a distribuição individual. O chat compartilhado registra a sugestão, e a confirmação das atribuições cabe aos integrantes.
