# Ponderada de Transformer para o abM

- **Nome** — Caue Taddeo
- **Matrícula** — A2025.1A.0265

O modelo lê uma sequência de `a`, `b` e `c` com um marcador `M` e prevê o símbolo que está duas posições antes do marcador.

[Abrir o caderno com as respostas (PDF)](caderno.pdf)

## Como rodar os testes

Na raiz do repositório, com o ambiente virtual ativo, rode os comandos abaixo.

```powershell
python -m pip install -r ponderada-abm/requirements.txt
python -m pytest ponderada-abm/testes -q
```

Para reproduzir os experimentos, abra [`ponderada.ipynb`](ponderada-abm/ponderada.ipynb) no Jupyter, selecione o Python do ambiente virtual e execute todas as células. O notebook grava `resultados.json` na mesma pasta.
