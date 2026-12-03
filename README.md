# Previsão do consumo de eletricidade em habitações

Trabalho prático de Aprendizagem Automática (2026/27). Repositório de estudo e desenvolvimento.

## Organização

- `solucao.ipynb`: caderno de estudo do único modelo selecionado, regressão polinomial de grau 4, com avaliação independente, exclusão individual das variáveis e exportação das previsões.
- `consumos_estimados.csv`: 30 000 previsões experimentais, uma única coluna `consumo_kwh`, na ordem de `just_features.csv`.
- `testes/teste_modelos.ipynb`: comparação exploratória dos modelos, separada do caderno do modelo selecionado.

## Resultados internos

| Métrica | Valor |
|---|---:|
| R² de validação | 0,87277 |
| R² de teste | 0,87304 |
| RMSE de teste (kWh) | 56,42 |

## Executar

1. Colocar os dois CSVs oficiais (`dataset.csv` e `just_features.csv`) na raiz, sem os publicar.
2. Abrir `solucao.ipynb` no Jupyter ou VS Code, com NumPy, Pandas, Matplotlib e scikit-learn instalados; reiniciar o kernel e executar todas as células.
3. Para estudar a seleção de modelos, abrir `testes/teste_modelos.ipynb` com a pasta `testes` como diretório de trabalho. O caderno lê os dados da pasta superior.

## Restrições da UC

Sem pipelines, Random Forest, SVM, RNA ou funcionalidades prontas de importância das variáveis. A expansão polinomial manual deve ser confirmada com o docente. Os cadernos são exemplos de estudo produzidos com assistência de IA: devem ser reimplementados autonomamente de acordo com a documentação dos docentes e a regra de autoria do enunciado antes de qualquer submissão.

A entrega oficial exige, separadamente, `solucao.ipynb`, `consumos_estimados.csv` e `autores.txt` com os números mecanográficos e os nomes reais. O ficheiro `autores.txt` encontra-se separado dos notebooks e das previsões. Os dados oficiais de entrada não são publicados.
