# Reconhecedor_CAPTCHA
Projeto desenvolvido para o Trabalho Prático 3 de **Introdução à Computação Visual (UFMG)**

## Como executar
O fluxo completo está contido no notebook principal. Basta abri-lo e executar as células em sequência.
Certifique-se de que a pasta `data/` está na raiz do projeto com a seguinte estrutura:
   ```text
   ├── data/
   │   ├── treinamento/   # Imagens 00001.jpg a 08000.jpg
   │   ├── validacao/     # Imagens 08001.jpg a 09000.jpg
   │   ├── teste/         # Imagens 09001.jpg a 10000.jpg
   │   └── labels10k/     # Arquivos .txt correspondentes aos rótulos
   └── model.ipynb
   ```

## Dependências
Caso precise instalar as bibliotecas necessárias:

```bash
pip install numpy matplotlib pillow scikit-learn tensorflow keras
```

## Autor
- **Laércio Siqueira Rodrigues Borba Neto** — `laercioborba@dcc.ufmg.br`
