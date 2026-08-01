# Monitor de Inflação BR

Pipeline automatizado de coleta, tratamento e análise de dados de inflação brasileira, com relatório atualizado diariamente.

> 🚧 Projeto em construção. Acompanhe o progresso na seção [Status](#status).

## Objetivo

Centralizar as séries de inflação brasileira (IPCA, núcleos, difusão, classificações e expectativas de mercado) em uma base tratada e reprodutível, com cálculos analíticos que normalmente exigem trabalho manual em planilhas — e, na etapa final, modelos de projeção de curto prazo avaliados contra o consenso de mercado.

## Fontes de dados

| Fonte | Dados |
|---|---|
| BCB — SGS | IPCA cheio, núcleos, classificações (livres, monitorados, serviços, industriais), difusão |
| BCB — Olinda/Focus | Expectativas de mercado para IPCA, Selic e câmbio |
| IBGE — SIDRA | Componentes desagregados do IPCA (tabela 7060) e pesos |

## Arquitetura

```
fontes (APIs públicas)
        ↓
  bronze/   dados crus, um arquivo por série
        ↓
  silver/   formato longo unificado e padronizado
        ↓
   gold/    séries analíticas prontas para consumo
        ↓
 relatório  HTML interativo publicado via GitHub Pages
```

## Cálculos implementados

- Acumulados em 3 e 12 meses por indicador
- Contribuição em pontos percentuais de cada grupo para o IPCA mensal
- Dessazonalização (X-13) e média móvel de 3 meses anualizada dos núcleos
- Índice de difusão
- (Planejado) Reagregação de serviços nos critérios da Nota Técnica 57 do BCB

## Stack

Python · pandas · statsmodels · Plotly · GitHub Actions · GitHub Pages

## Status

- [x] Estrutura do repositório
- [ ] Ingestão BCB/SGS
- [ ] Ingestão IBGE/SIDRA
- [ ] Ingestão Focus
- [ ] Camada de tratamento e cálculos derivados
- [ ] Relatório HTML interativo
- [ ] Automação diária com GitHub Actions
- [ ] Publicação via GitHub Pages
- [ ] Modelos de projeção (SARIMAX, VAR, ML) com backtesting contra a mediana do Focus

## Sobre

Projeto pessoal desenvolvido por Jaqueline Mazuco, economista especializada em projeção de inflação de curto prazo.

[LinkedIn](https://www.linkedin.com/in/jaqueline-mazuco-2422a3181/)
