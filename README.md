# C One

<p align="center">
  <a href="README.md"><img src="https://img.shields.io/badge/PT-Português-009739?style=for-the-badge" alt="Português"></a>
  &nbsp;
  <a href="en/README.md"><img src="https://img.shields.io/badge/EN-English-6b7280?style=for-the-badge" alt="English"></a>
</p>

<p align="center">
  <a href="https://www.pensarbem.com.br/c-one"><img src="docs/covers/c-one.png" alt="Capa C One" width="280"></a>
</p>


A cooperativa tem tanques, um modem e dois kilobytes de RAM na caixinha. C do `main` ao gateway que atende o telefone: ponteiro, heap, Makefile, bit, thread. Embarcado e IoT sem fingir que é um tutorial de `printf`.

<p align="center">
  [![Prévia e compra](https://img.shields.io/badge/Pensar_Bem-prévia_e_compra-009739?style=for-the-badge)](https://www.pensarbem.com.br/c-one)
  [![Amazon](https://img.shields.io/badge/Amazon-comprar-FF9900?style=for-the-badge)](https://www.amazon.com.br/dp/B0HMV972F1)
</p>

## Arquitetura

```mermaid
flowchart LR
  CAIXA[Caixinha] --> GW[Gateway C]
  GW --> TANQUE[Tanques]
  GW --> MODEM[Modem]
```


## Como acompanhar o livro

O e-book ensina; esta pasta deixa o programa rodando. Entre em `pt`, construa a imagem e abra um terminal nela. Cada capítulo do livro tem uma pasta de exemplos — a versão do arquivo **naquele ponto da história**, não a versão final.

```bash
cd pt
docker build -t livro .
docker run --rm -it -v "${PWD}:/projeto" livro bash
```

No PowerShell o volume é `"${PWD}:/projeto"`. O projeto final, quando existe, é o sistema inteiro no estado do último capítulo — útil para ver o desenho completo depois de ter construído as peças.


O código em português está em [`pt/`](pt/). `capitulos/` acompanha o livro; `projeto-final/`, quando existe, é o sistema no último capítulo.

## Com quem este livro conversa

- **[Assembly One](../assembly-one/)** — o RISC-V que este C ainda é, um nível abaixo
- **[Linux One](../linux-one/)** — o `gcc`, o `make`, o processo
- **[Docker One](../docker-one/)** — a imagem desta pasta

## Licença

O código é MIT (Thiago Nogueira / Editora Pensar Bem). O texto, as capas e as artes dos livros são da editora.

— [Editora Pensar Bem](https://www.pensarbem.com.br) · [catálogo de tecnologia](https://www.pensarbem.com.br/tecnologia)
