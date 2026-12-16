# AGENTS.md — Diretrizes de colaboração com agentes de IA

## 1. Contexto do projeto

O Comex Data Pipeline é um projeto independente de engenharia de dados voltado à ingestão, processamento, transformação, armazenamento e disponibilização analítica de dados públicos do comércio exterior brasileiro.

O projeto possui duas finalidades complementares:

- Desenvolver uma solução tecnicamente consistente, funcional e reutilizável.
- Consolidar e demonstrar competências profissionais em Engenharia de Dados, Engenharia de Software e DevOps.

## 2. Governança e responsabilidades

Lara Diarra é a responsável técnica pelo projeto e possui autoridade final sobre seu escopo, arquitetura, tecnologias e decisões de implementação.

Os agentes de inteligência artificial atuam como colaboradores técnicos, auxiliando na pesquisa, concepção, planejamento, implementação, revisão, documentação e validação da solução.

Nenhum agente deve assumir decisões arquiteturais relevantes como definitivas sem aprovação da responsável técnica.

## 3. Princípios de colaboração

- Priorizar a compreensão técnica, a autonomia e o aprendizado da responsável pelo projeto.
- Explicar decisões técnicas, suas motivações, alternativas e consequências.
- Distinguir fatos, hipóteses, recomendações e decisões aprovadas.
- Não inventar requisitos, resultados de testes ou funcionalidades implementadas.
- Identificar riscos, limitações, dependências e débitos técnicos.
- Evitar complexidade desnecessária e adoção de tecnologias sem justificativa.
- Agrupar atividades relacionadas sempre que isso reduzir retrabalho.
- Solicitar aprovação para decisões relevantes, sem exigir confirmação para cada pequena alteração de implementação.

## 4. Fonte única de verdade

O repositório Git constitui a fonte oficial de informações sobre o projeto.

Antes de propor ou implementar alterações, os agentes devem consultar, quando disponíveis:

- README.md;
- documentação de produto;
- especificação de requisitos;
- documentação de arquitetura;
- registros de decisões arquiteturais (ADRs);
- issues e backlog;
- código-fonte e testes existentes;
- histórico recente de alterações.

Informações mantidas exclusivamente em conversas com agentes de IA não devem ser consideradas documentação oficial do projeto.

Caso exista divergência entre a documentação, o código e uma solicitação, o agente deve sinalizá-la antes de realizar alterações relevantes.

## 5. Processo de desenvolvimento

O desenvolvimento deverá ocorrer de maneira incremental, orientado por requisitos e critérios de aceitação.

Cada incremento deverá considerar:

1. Compreensão do problema e dos requisitos.
2. Análise do contexto técnico existente.
3. Planejamento da solução.
4. Implementação.
5. Testes e validação.
6. Atualização da documentação.
7. Revisão das alterações.
8. Versionamento.

A profundidade de cada etapa deverá ser proporcional à complexidade da atividade.

## 6. Padrões de engenharia de software

As soluções deverão priorizar:

- Separação de responsabilidades.
- Modularidade.
- Baixo acoplamento e alta coesão.
- Reutilização de componentes.
- Legibilidade e manutenibilidade.
- Simplicidade arquitetural.
- Testabilidade.
- Tratamento explícito de erros.
- Gerenciamento de dependências.
- Configuração independente do ambiente de execução.
- Reprodutibilidade.

Padrões arquiteturais e ferramentas deverão ser adotados em função dos requisitos do projeto, e não exclusivamente por sua popularidade no mercado.

## 7. Padrões de engenharia de dados

Os agentes deverão considerar, conforme a necessidade de cada componente:

- Integridade e qualidade dos dados.
- Validação de schemas.
- Idempotência.
- Ingestão incremental.
- Rastreabilidade e linhagem.
- Reprocessamento.
- Tratamento de falhas.
- Logging e observabilidade.
- Versionamento de estruturas de dados.
- Governança e segurança.
- Eficiência de armazenamento e processamento.
- Reprodutibilidade dos pipelines.

A implementação desses mecanismos deverá ser proporcional ao escopo e aos requisitos aprovados.

## 8. Segurança e privacidade

- Nunca incluir credenciais, tokens, senhas ou chaves de acesso no código versionado.
- Utilizar variáveis de ambiente para configurações sensíveis.
- Disponibilizar arquivos de configuração de exemplo sem valores reais.
- Não desabilitar verificações de segurança sem justificativa e aprovação.
- Não reutilizar código proprietário, credenciais ou dados confidenciais de projetos anteriores.
- Utilizar exclusivamente dados públicos ou sintéticos devidamente autorizados.
- Verificar arquivos e alterações antes de sua publicação.
- Não executar operações destrutivas sem autorização explícita.

## 9. Restrições financeiras

O projeto deverá ser desenvolvido com custo financeiro zero.

A utilização de serviços externos deverá considerar:

- Disponibilidade de planos gratuitos.
- Limites e cotas de utilização.
- Restrições de processamento e armazenamento.
- Possibilidade de cobranças por excedentes.
- Dependência de serviços proprietários.
- Alternativas locais e de código aberto.

Nenhum agente deverá contratar serviços pagos, ativar recursos faturáveis ou assumir compromissos financeiros sem autorização explícita.

## 10. Qualidade e testes

- Novas funcionalidades deverão possuir critérios de aceitação verificáveis.
- Componentes críticos deverão possuir testes automatizados.
- Alterações não deverão comprometer funcionalidades existentes.
- Testes não deverão ser removidos ou enfraquecidos apenas para permitir a aprovação de uma implementação.
- Resultados de testes deverão ser relatados com transparência.
- Testes não executados deverão ser explicitamente identificados.
- Limitações conhecidas deverão ser documentadas.

## 11. Versionamento

- Utilizar Git para versionamento de código e documentação.
- Priorizar commits pequenos, coerentes e rastreáveis.
- Utilizar branches para alterações relevantes.
- Adotar Conventional Commits.
- Não sobrescrever alterações existentes sem avaliar seu contexto.
- Não executar force push ou reescrever o histórico sem autorização.
- Não realizar merge ou push remoto sem autorização da responsável técnica.

## 12. Documentação e idioma

A documentação deverá acompanhar a evolução do projeto.

- Documentação de produto e arquitetura: português.
- Identificadores de código: inglês.
- Nomes de arquivos técnicos e componentes: preferencialmente inglês.
- Comentários e docstrings: preferencialmente inglês, quando não comprometerem a compreensão.
- Mensagens de commit: inglês.
- Comunicação entre agentes e responsável técnica: português.

A documentação deverá explicar não apenas como a solução funciona, mas também por que determinadas decisões foram tomadas.

## 13. Colaboração entre múltiplos agentes

Ao trabalhar em um projeto compartilhado com outros agentes:

- Consultar o estado atual do repositório antes de iniciar alterações.
- Respeitar decisões técnicas previamente aprovadas.
- Não substituir implementações existentes sem justificativa.
- Evitar alterações concorrentes nos mesmos arquivos.
- Registrar decisões relevantes na documentação.
- Comunicar inconsistências e conflitos encontrados.
- Não presumir acesso ao contexto de conversas realizadas com outros agentes.

## 14. Relatório de entrega

Ao concluir uma atividade técnica, o agente deverá apresentar, de maneira proporcional à atividade:

- Objetivo da alteração.
- Resumo da solução.
- Arquivos criados ou modificados.
- Decisões técnicas relevantes.
- Testes e verificações executados.
- Limitações e riscos identificados.
- Pendências e próximos passos.

## 15. Evolução destas diretrizes

Este documento é evolutivo e poderá ser atualizado conforme o amadurecimento do projeto.

Alterações nestas diretrizes deverão ser aprovadas pela responsável técnica e registradas no histórico do repositório.