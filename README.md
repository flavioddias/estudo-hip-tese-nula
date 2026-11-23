# Teste de hipótese para uma média

Notebook de estudo de inferência estatística que compara uma média amostral com uma média de referência. O exemplo TechTaste usa uma amostra de **80 observações**, definida diretamente no código.

[Explore o notebook](Estudo_sobre_Hip%C3%B3tese_Nula.ipynb)

## Conteúdo

- Construção de uma amostra com pandas e NumPy.
- Definição da hipótese nula com média de referência igual a 30.
- Nível de significância de 5%.
- Exploração de um intervalo normal sob a hipótese nula.
- Leitura da estatística do teste, do valor-p e da decisão de rejeitar ou não rejeitar a hipótese.

A saída registrada conclui pela rejeição da hipótese nula no exemplo.

## Como explorar

Abra o notebook no Jupyter ou Google Colab. Os dados estão no próprio arquivo, sem necessidade de baixar uma base externa.

```bash
pip install pandas numpy scipy jupyter
```

Leia as células e suas saídas em sequência. A execução integral e a consistência dos resultados precisam ser conferidas antes de reutilizar o exemplo.

## Pontos de atenção

O notebook declara um desvio-padrão populacional e exibe uma estatística Z e um valor-p. A revisão deve conferir a célula que calcula essas duas variáveis e a coerência com os parâmetros declarados.

O intervalo calculado em torno da média nula descreve a distribuição de referência sob H0; não deve ser confundido automaticamente com um intervalo de confiança centrado na média observada. Não rejeitar H0 também não significa comprovar que ela é verdadeira.

**Próximos passos:** explicitar o cálculo do teste, justificar seus pressupostos e tornar a execução reproduzível do início ao fim.

**Competências exploradas:** estatística descritiva, hipótese nula, significância e interpretação de valor-p.
