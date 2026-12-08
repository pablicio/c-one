# C One

<p align="center">
  <a href="../README.md"><img src="https://img.shields.io/badge/PT-Português-009739?style=for-the-badge" alt="Português"></a>
  &nbsp;
  <a href="../en/README.md"><img src="https://img.shields.io/badge/EN-English-6b7280?style=for-the-badge" alt="English"></a>
</p>


A cooperativa tem tanques, um modem e dois kilobytes de RAM na caixinha. C do `main` ao gateway que atende o telefone: ponteiro, heap, Makefile, bit, thread. Embarcado e IoT sem fingir que é um tutorial de `printf`.

```mermaid
flowchart LR
  CAIXA[Caixinha] --> GW[Gateway C]
  GW --> TANQUE[Tanques]
  GW --> MODEM[Modem]
```


## Como acompanhar o livro

O e-book ensina; esta pasta deixa o programa rodando. Entre em `.`, construa a imagem e abra um terminal nela. Cada capítulo do livro tem uma pasta de exemplos — a versão do arquivo **naquele ponto da história**, não a versão final.

```bash
cd .
docker build -t livro .
docker run --rm -it -v "${PWD}:/projeto" livro bash
```

No PowerShell o volume é `"${PWD}:/projeto"`. O projeto final, quando existe, é o sistema inteiro no estado do último capítulo — útil para ver o desenho completo depois de ter construído as peças.


Documentação completa: [README da série](../README.md).
