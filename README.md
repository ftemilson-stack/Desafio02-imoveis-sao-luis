# Desafio 02 — Investigue uma pergunta com Python
### Aluguel de imóveis em São Luís (MA)

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ftemilson-stack/desafio02-imoveis-sao-luis/blob/main/analise_imoveis_aluguel.ipynb)

> Análise feita com dados **fictícios**.

**Integrante:** Temilson Fernandes dos Santos
**Trilha:** Ciência de Dados — Trilhas / Mais Robotic

## A base
`imoveis_aluguel.csv`: base fictícia com 328 anúncios de imóveis para alugar em 8 bairros de São Luís. As colunas são bairro, tipo, quartos, área, mobiliado, aceita pet, aluguel e condomínio. Depois da limpeza, ficaram 320 anúncios.

## Perguntas
1. **Quais bairros são os mais caros?** (aluguel absoluto e por m²)
2. **Imóveis mobiliados têm aluguel mais caro?** Respondida com teste de hipótese.
3. **Imóveis que aceitam pet custam mais?**

## Preparação dos dados
- Remoção de 8 linhas duplicadas.
- Conversão de `aluguel` de texto (`"R$ 1.930,00"`) para número.
- Padronização de `mobiliado` (`sim`/`nao` → `Sim`/`Não`).
- Unificação de bairros escritos de dois jeitos (`Ponta da Areia` → `Ponta d'Areia`, `Renascenca` → `Renascença`).
- Correção de 2 registros com 10 quartos, um erro de digitação (kitnet de 25 m² e casa de 44 m²), para 1 quarto.
- Condomínio ausente em casas preenchido com 0. Nos apartamentos e kitnets, o valor ausente foi mantido.
- Criação da coluna `aluguel_m2`.

## Principais conclusões
1. **O bairro é o que mais pesa no preço.** Ponta d'Areia, Calhau e Renascença têm aluguel mediano acima de R$ 2.700 e metro quadrado entre R$ 41 e R$ 46. Centro, Anil, Cohab e Turu ficam entre R$ 1.150 e R$ 1.350 de mediana e entre R$ 17 e R$ 24 por m², ou seja, cerca de metade.
2. **O imóvel mobiliado custa mais, e a diferença é estatisticamente significativa.** A média é de R$ 2.480 contra R$ 1.941, uma diferença de cerca de R$ 540. O teste t de Welch deu p ≈ 0,0008 e o Mann-Whitney também deu p ≈ 0,0008, então rejeitamos H0. O IC 95% da diferença vai de R$ 235 a R$ 856, e o padrão se repete em kitnets, apartamentos e casas.
3. **Aceitar pet não encarece o aluguel.** A mediana fica em torno de R$ 1.790 nos dois grupos, com p ≈ 0,74.

**Inesperado:** uma kitnet no Calhau (mediana de R$ 1.880) custa mais que um apartamento típico no Anil, no Centro ou na Cohab.

**Limitações:** a base é fictícia e pequena, com cerca de 40 anúncios por bairro. O teste não controla bairro, área e tipo ao mesmo tempo (o ideal seria uma regressão). Os valores são de anúncio, não de contrato.

## Arquivos
- `analise_imoveis_aluguel.ipynb`: notebook com a análise completa, executado e comentado
- `dados/imoveis_aluguel.csv`: base original, sem alterações
- `dados/imoveis_aluguel_tratado.csv`: base depois da limpeza, gerada pelo notebook
- `requirements.txt`: bibliotecas necessárias para rodar o notebook

## Como rodar

### Só para ver
Clique em `analise_imoveis_aluguel.ipynb` aqui no GitHub. O notebook abre com todas as tabelas e gráficos, sem precisar instalar nada.

### No seu computador
É preciso ter o Python 3.10 ou mais novo.

1. Baixe o repositório pelo botão **Code → Download ZIP** e descompacte, ou clone com:
   ```bash
   git clone https://github.com/ftemilson-stack/desafio02-imoveis-sao-luis.git
   ```
2. Abra o terminal dentro da pasta do projeto e instale as bibliotecas:
   ```bash
   pip install -r requirements.txt
   ```
3. Abra o Jupyter:
   ```bash
   python -m jupyter lab
   ```
4. Abra `analise_imoveis_aluguel.ipynb` e use **Run → Run All Cells**.

> O notebook precisa ficar na mesma pasta que contém `dados/`, porque a base é lida por caminho relativo (`pd.read_csv("dados/imoveis_aluguel.csv")`).

### No Google Colab (sem instalar nada)
1. Clique no botão **Open in Colab** no topo desta página.
2. No Colab, use **Ambiente de execução → Executar tudo**.

O notebook baixa a base sozinho deste repositório, então não é preciso enviar nenhum arquivo.
