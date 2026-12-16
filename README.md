# Comex Data Pipeline

Pipeline que extrai mensalmente dados públicos de exportação do agronegócio (soja, café e carnes) da API do Comex Stat, trata falhas da fonte, valida a qualidade dos dados e entrega um painel interativo.

> **Sobre este projeto**
> Projeto autoral e independente, desenvolvido para fins de estudo e portfólio. Usa apenas dados públicos do Comex Stat (MDIC).

🚧 **Status:** em construção. Etapa atual: exploração da API.

## O problema

Os dados de comércio exterior do Brasil são públicos, mas usá-los de forma recorrente dá trabalho:

- a API pode ficar lenta ou falhar durante a extração;
- os registros vêm com códigos (NCM, país, UF, via, unidade aduaneira) que precisam das tabelas auxiliares para ter significado;
- a classificação de produtos muda ao longo do tempo;
- cada analista acaba repetindo a mesma extração e o mesmo tratamento.

Este pipeline faz esse trabalho uma vez, de forma automática, confiável e rastreável, e mantém uma cópia dos dados que continua disponível mesmo quando a API está fora do ar.

## Recorte do MVP

- **Fluxo:** exportações
- **Produtos:** soja, café e carnes
- **Dimensões:** período, produto, país de destino, UF e, se disponível na fonte, município e unidade aduaneira

A granularidade real de cada dimensão será confirmada na exploração da API.

## Perguntas que o painel pretende responder

- Como evoluíram o volume, o valor e o preço médio exportado de cada produto?
- Quais países concentram as compras de cada produto, e como isso mudou?
- Quais UFs e municípios mais exportam cada produto?

## Arquitetura planejada

```
API do Comex Stat
        │
        ▼
EXTRAÇÃO     Python · retentativas · extração incremental por mês
        │
        ▼
BRONZE       dados brutos em Parquet, com data de extração
        │
        ▼
SILVER       códigos traduzidos · tipos padronizados · duplicados removidos
        │
        ▼
GOLD         tabelas analíticas · métricas · testes de qualidade
        │
        ▼
PAINEL       Dash
```

## Qualidade e confiabilidade

- **Falhas da API:** novas tentativas com espera crescente; registro de cada falha.
- **Idempotência:** reprocessar o mesmo mês não gera registros duplicados.
- **Testes de dados:** campos obrigatórios, valores negativos, chaves sem correspondência.
- **Atualização:** alerta quando os dados estão desatualizados em relação à fonte.

## Tecnologias consideradas

Python · SQL · Parquet · DuckDB · dbt · Dash

As escolhas finais de armazenamento, transformação e orquestração serão registradas em `docs/decisoes/`. Restrição do projeto: custo zero.

## Roteiro

- [ ] Explorar a API: endpoints, campos, granularidade e comportamento das falhas
- [ ] Definir as perguntas e métricas finais do painel
- [ ] Extração incremental e camada Bronze
- [ ] Transformações e validações (Silver)
- [ ] Modelagem analítica (Gold)
- [ ] Painel interativo
- [ ] Execução agendada
- [ ] Documentação de arquitetura, decisões e limitações da fonte

## Fonte

- Comex Stat, Ministério do Desenvolvimento, Indústria, Comércio e Serviços (MDIC). Documentação da API: https://api-comexstat.mdic.gov.br/docs

## Autora

Lara Diarra
