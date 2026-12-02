# Monitor de dados EUR/USD

Projeto educacional de processamento de séries temporais financeiras com Python. Consulta dados OHLC da API Twelve Data e identifica padrões por regras determinísticas.

## Funcionalidades

- Consulta periódica à API REST e fallback para CSV local.
- Conversão e ordenação de dados com pandas.
- Identificação de engolfos, doji, martelo e estrela cadente.
- Contexto de tendência por média móvel de 20 períodos e identificação de pivôs.
- Exibição dos resultados no terminal.

## Estrutura

- `main.py`: coleta, processamento e monitoramento.
- `eurusd_data.csv`: dados históricos para fallback.

## Execução

```bash
git clone https://github.com/TheLastRenato/projectone.git
cd projectone
python -m pip install pandas requests
```

Configure localmente a chave Twelve Data no campo indicado em `main.py`. Não publique a chave nem faça commit dela.

```bash
python main.py
```

Encerre com Ctrl+C. Respeite os limites de requisições da API.

## Limitações

Protótipo de estudo, sem validação de rentabilidade. Os pivôs usam uma janela centrada e dependem de observações posteriores; não são sinais disponíveis instantaneamente. O fallback utiliza dados históricos, não dados ao vivo. A execução não foi validada nesta revisão documental.
