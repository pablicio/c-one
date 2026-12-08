# C One — companion source code

<p align="center">
  <a href="../README.md"><img src="https://img.shields.io/badge/PT-Português-6b7280?style=for-the-badge" alt="Português"></a>
  &nbsp;
  <a href="README.md"><img src="https://img.shields.io/badge/EN-English-1D4ED8?style=for-the-badge" alt="English"></a>
</p>


<p align="center">
  <a href="https://www.pensarbem.com.br/c-one">
    <img src="../docs/covers/c-one-en.png" alt="Cover of C One: From Zero to Embedded Systems and IoT, Editora Pensar Bem" width="280">
  </a>
</p>


<p align="center">
  [![Preview and buy](https://img.shields.io/badge/Pensar_Bem-preview-009739?style=for-the-badge)](https://www.pensarbem.com.br/c-one)
  [![Amazon](https://img.shields.io/badge/Amazon-buy-FF9900?style=for-the-badge)](https://www.amazon.com.br/dp/B0HMV972F1)
  [![Portuguese edition](https://img.shields.io/badge/Edição-português-009739?style=for-the-badge)](https://www.pensarbem.com.br/c-one)
</p>

**From Zero to Embedded Systems and IoT**

Official examples, Docker environment and final project for **C One**, from [Editora Pensar Bem](https://www.pensarbem.com.br/tecnologia). Learn by building the system in the story. The e-book is not in this repository; this is the code the page asks you to run.

Learn C by working inside a system already in production: the program monitoring milk temperatures across 212 farm tanks and sending an alert when something gets warm. Types, memory, pointers, strings, structs, files, bits, Makefiles, debugging, sockets, and threads, learned because the system needs them—and a segmentation fault that only happens at 3:17 a.m.

This archive is meant to be found by people looking for **C One source code**, chapter-by-chapter examples, a reproducible environment and the portfolio project the book finishes. Keywords: C embedded IoT pointers.

## Buy C One

Preview and purchase: [https://www.pensarbem.com.br/c-one](https://www.pensarbem.com.br/c-one). Full technology catalog: [https://www.pensarbem.com.br/tecnologia](https://www.pensarbem.com.br/tecnologia).

Amazon: [https://www.amazon.com.br/dp/B0HMV972F1](https://www.amazon.com.br/dp/B0HMV972F1).

## How to run the examples

Chapter folders keep the Portuguese slugs (`capitulos/00-antes-de-comecar`, …) because that is how the book — including the English edition — names them, except when a dedicated English tree exists.

```bash
git clone <this-repo-url> c-one
cd c-one
cd ../pt
docker build -t c-one .
docker run --rm -it -v "${PWD}:/projeto" c-one bash
```

In PowerShell the volume is `"${PWD}:/projeto"`.

## What is in this archive

- `pt/capitulos/` — one file per example, in book order
- `pt/Dockerfile` — pinned versions so the terminal output matches the page
- a final project under `pt/projeto-final/` when the volume ships a full system

### Files by chapter

| Capítulo | Arquivos |
|---|---|
| `00-antes-de-comecar` | `ola.c` |
| `01-voce-tem-certeza-que-isso-e-c` | `leitura.c`, `alarme.c` |
| `03-o-programa-comeca-no-main` | `vazio.c`, `tanque47.c`, `leituras.c` |
| `04-variaveis-nao-sao-caixas-magicas` | `variaveis.c`, `letra.c`, `tamanhos.c`, `limites.c`, `volta.c`, `converte.c` |
| `05-quando-o-programa-precisa-decidir` | `alarme1.c`, `alarme2.c`, `alarme3.c`, `status.c` |
| `06-repetir-e-facil-saber-quando-parar-e-outra-coisa` | `resfria.c`, `tanques.c`, `sms.c`, `continue.c` |
| `07-a-funcao-que-cresceu-demais` | `regras.c`, `zerar.c` |
| `08-onde-o-dado-realmente-esta` | `endereco.c`, `vizinhas.c`, `pilha.c` |
| `09-o-simbolo-que-parece-pequeno-demais` | `ponteiro.c`, `zerar.c`, `leitura.c`, `digita.c` |
| `10-o-bug-que-desaparece-quando-voce-coloca-um-printf` | `lixo.c`, `status.c` |
| `11-vinte-e-quatro-leituras` | `horas.c`, `maxima.c`, `contiguo.c`, `t213.c`, `funcao.c` |
| `12-strings-nao-sao-strings` | `tamanho.c`, `medir.c`, `sms1.c`, `sms2.c` |
| `13-o-tanque-vira-um-tipo` | `struct.c`, `cadastro.c`, `atualiza.c` |
| `14-o-arquivo-de-onze-mil-linhas` | `tanque.h`, `tanque.c`, `main.c`, `alarme.c`, `alarme.h` |
| `15-antes-de-compilar-outra-coisa-acontece` | `pre.c`, `macro.c`, `modem.c` |
| `16-eu-nao-vou-compilar-37-arquivos-na-mao` | `Makefile` |
| `17-o-programa-precisa-de-mais-memoria` | `malloc.c`, `cadastro.c`, `cresce.c` |
| `18-quem-esqueceu-de-dar-free` | `leitura.c`, `depois.c` |
| `19-a-cooperativa-precisa-lembrar` | `grava.c`, `le.c`, `cem.c`, `historico.h`, `consulta.c` |
| `20-o-programa-falhou-mas-por-que` | `motivo.c`, `historico.c`, `valida.c` |
| `21-o-programa-recebe-ordens` | `args.c`, `numero.c`, `opcoes.c` |
| `22-o-programa-esta-mentindo-para-voce` | `media.c` |
| `23-funciona-na-minha-maquina` | `tests/test_regras.c` |
| `24-o-codigo-dentro-da-caixinha` | `bits.c`, `status.h`, `mascaras.c`, `negativo.c` |
| `25-dois-kilobytes-de-ram` | `fila.h`, `fila.c`, `teste_fila.c` |
| `26-doze-bytes` | `ordem.c`, `pacote.c`, `pacote.h`, `teste_pacote.c` |
| `27-o-gateway-atende-o-telefone` | `servidor.c`, `rede.c`, `caixinha.c` |
| `28-duzentas-e-doze-caixinhas-ao-mesmo-tempo` | `threads.c`, `servidor.c`, `registro.c` |
| `29-a-falha-das-3h17` | `relatorio.c`, `tests/test_relatorio.c` |


If a file appears in more than one chapter, each chapter folder keeps the version from that point in the book.

## Series

**C One** belongs to Programming One. More titles — Java, Python, PHP, AI One, Infra One, Mobile One — live in the [technology catalog](https://www.pensarbem.com.br/tecnologia).

## License

Companion code is MIT (Thiago Nogueira / Editora Pensar Bem). Book text, covers and art belong to the publisher.

— [Editora Pensar Bem](https://www.pensarbem.com.br) · [C One](https://www.pensarbem.com.br/c-one)
