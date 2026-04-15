# Projeto Aplicado

Este repositório reúne experimentos em `PyTorch` para geração de imagens de radiografia com redes adversariais generativas (`GANs`). Os notebooks exploram diferentes configurações de treinamento a partir de imagens `.tif`, com foco em testes iniciais de geração sintética para apoio a estudos com imagens médicas.

## Objetivo

Investigar arquiteturas de GAN para aprender a distribuição de imagens de radiografia e gerar novas amostras sintéticas a partir de ruído aleatório.

## Estrutura do projeto

```text
Projeto-Aplicado/
├── notebooks/
│   ├── Cópia de Teste_GAN.ipynb
│   └── Teste_GAN_radiografia.ipynb
└── README.md
```

## Notebooks

### `notebooks/Cópia de Teste_GAN.ipynb`

Notebook de experimentação com poucas imagens, contendo:

- carregamento de imagens de radiografia em `.tif`
- criação de um `Dataset` customizado com `DataLoader`
- implementação de uma `GAN` inicial para testes
- geração e visualização de amostras sintéticas
- experimento adicional com `WGAN-GP` para treinos mais estáveis

### `notebooks/Teste_GAN_radiografia.ipynb`

Notebook mais direto para treinamento de uma GAN simples com radiografias, contendo:

- preparação do dataset com recortes (`patches`) das imagens
- definição de `Generator` e `Discriminator`
- rotina de treinamento em `PyTorch`
- visualização das imagens geradas ao final do treino

## Tecnologias utilizadas

- Python 3
- PyTorch
- Torchvision
- Matplotlib
- Pillow
- Jupyter Notebook

## Dataset

Os notebooks esperam imagens de radiografia em formato `.tif`.

## Observações

- Os experimentos usam subconjuntos do dataset com parâmetros como `max_images`, `patch_size` e `batch_size`, o que facilita testes rápidos.
- Parte do fluxo foi preparada para ambiente `Google Colab`, então pode ser necessário ajustar caminhos de arquivos.
- Como se trata de notebooks de estudo, ainda há espaço para organizar melhor métricas, salvar modelos treinados e documentar resultados quantitativos.

## Autores
Projeto desenvolvido por Mayra Carvalho e Beiker M Rueda para fins de estudo e experimentação em geração de imagens médicas com redes neurais generativas.