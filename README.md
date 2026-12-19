#
Data QA Validador

Validador automatizado de qualidade de dados em Python (Pandas) que detecta valores nulos, registros duplicados, campos obrigatórios vazios e divergências em ROI, gerando um relatório de erros em Excel.

## Sobre o projeto

Este projeto foi criado para automatizar a verificação de bases de dados antes que inconsistências impactem análises e relatórios. Ele simula a validação de uma migração de dados, comparando registros e apontando exatamente onde estão os problemas.

## Funcionalidades

- Validação de campos obrigatórios
- Detecção de valores nulos e duplicados
- Verificação de tipos de dados
- Identificação de divergências em ROI
- Geração de relatório de erros em Excel (relatorio_validacao.xlsx)

## Tecnologias utilizadas

- Python
- Pandas
- OpenPyXL

## Como executar

1. Clone o repositório: git clone https://github.com/T-DENNER/data-qa-validador.git
2. Instale as dependências: pip install pandas openpyxl
3. Execute o validador: python validador.py
4. Confira o resultado no arquivo relatorio_validacao.xlsx

## Autor

Thiago Denner — estudante de Análise e Desenvolvimento de Sistemas em transição para QA e Dados.
GitHub: https://github.com/T-DENNER
LinkedIn: https://www.linkedin.com/in/thiago-denner-168b4b174
