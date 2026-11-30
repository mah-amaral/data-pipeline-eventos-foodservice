# Pipeline de dados de eventos (food service)

Notebook em pandas que transforma uma planilha de eventos corporativos, preenchida à mão pela equipe comercial, numa base pronta para BI: valores e quantidades viram números, datas viram datas, siglas das unidades são padronizadas e cada evento recebe os dados cadastrais da unidade.

## Contexto

Planilhas de eventos costumam ser preenchidas por várias pessoas. O valor vem como texto ("R$ 12.500,00"), a data vem como "15/mar", o telefone vem com espaços e parênteses e a mesma unidade aparece com siglas diferentes. Nesse estado, a planilha não entra num dashboard.

## O que o notebook faz

1. Lê o CSV de eventos (`data.csv`) detectando o separador automaticamente e ignorando linhas mal formadas, com aviso.
2. Mantém só as colunas de interesse e as renomeia: cliente, sigla, vendedor, data do evento, convidados, valor total e telefone.
3. **Texto:** remove espaços e põe as siglas em maiúsculas. Nos nomes de vendedores, junta espaços duplicados e usa iniciais maiúsculas.
4. **Números:** tira "R$", pontos de milhar e traços do valor e da quantidade de convidados, troca a vírgula decimal por ponto e converte para número. O que não for número vira vazio.
5. **Telefones:** mantém só os dígitos.
6. **Datas:** converte "dia/mês por extenso" (por exemplo, "15/mar") em `dd/mm/aaaa`.
7. Padroniza a sigla da unidade por um dicionário de mapeamento e junta a tabela de referência das unidades (categoria, vertical, marca, cidade, estado e endereço), com `validate="m:1"`.
8. Compara a contagem de linhas antes e depois da junção e exporta `eventos_tratada.xlsx`.

## Tecnologias

Python, pandas e expressões regulares.

## Como executar

A planilha de eventos não está no repositório. Para rodar, coloque um `data.csv` na mesma pasta do notebook, com as colunas `RESERVA`, `Casa`, `CLOSER`, `DATA`, `QTD. PESSOAS`, ` VALOR TOTAL ` e `Tel:`, e execute as células em ordem (no Jupyter ou no Google Colab).

## Limitações

- O ano das datas está fixo em 2025, porque a planilha de origem só traz dia e mês.
- A contagem de eventos sem categoria (sigla não mapeada) está comentada no código.
- A tabela de referência das unidades é a mesma do [tratamento de reservas](https://github.com/mah-amaral/data-cleaning-reservas-restaurantes) e está copiada nos dois notebooks.
