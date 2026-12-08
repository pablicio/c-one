# C One — código-fonte do livro

<p align="center">
  <a href="README.md"><img src="https://img.shields.io/badge/PT-Português-009739?style=for-the-badge" alt="Português"></a>
  &nbsp;
  <a href="en/README.md"><img src="https://img.shields.io/badge/EN-English-6b7280?style=for-the-badge" alt="English"></a>
</p>


<p align="center">
  <a href="https://www.pensarbem.com.br/c-one">
    <img src="docs/covers/c-one.png" alt="Capa do livro C One: Do zero ao básico em sistemas embarcados e IoT, Editora Pensar Bem" width="280">
  </a>
</p>


<p align="center">
  [![Prévia e compra](https://img.shields.io/badge/Pensar_Bem-prévia_e_compra-009739?style=for-the-badge)](https://www.pensarbem.com.br/c-one)
  [![Amazon](https://img.shields.io/badge/Amazon-comprar-FF9900?style=for-the-badge)](https://www.amazon.com.br/dp/B0HMV972F1)
</p>

**Do zero ao básico em sistemas embarcados e IoT**

Acervo oficial de exemplos, Docker e projeto final do livro **C One**, da [Editora Pensar Bem](https://www.pensarbem.com.br/tecnologia). Aprenda C construindo o sistema da história — não decorando slides. O e-book não entra neste repositório; aqui está o código que a página pede para você rodar.

C do zero, dentro de um sistema que já está em produção: o programa que vigia a temperatura do leite em duzentos e doze tanques de fazenda e manda o alarme quando alguma coisa esquenta. Tipos, memória, ponteiros, strings, structs, arquivos, bits, Makefile, depuração, sockets e threads, aprendidos porque o sistema exige — e um segmentation fault que só aparece às 3h17.

Este repositório responde buscas de quem quer **código-fonte C One**, exemplos por capítulo, ambiente reproduzível e o projeto de portfólio que o livro fecha. Palavras-chave: C embarcado IoT ponteiros.

## Comprar o livro C One

O PDF, o EPUB e a prévia grátis estão em [https://www.pensarbem.com.br/c-one](https://www.pensarbem.com.br/c-one). O catálogo completo de programação, IA e infraestrutura: [https://www.pensarbem.com.br/tecnologia](https://www.pensarbem.com.br/tecnologia).

Edição impressa/Kindle na Amazon: [https://www.amazon.com.br/dp/B0HMV972F1](https://www.amazon.com.br/dp/B0HMV972F1).

## Como executar os exemplos

```bash
git clone <url-deste-repositorio> c-one
cd c-one
cd pt
docker build -t c-one .
docker run --rm -it -v "${PWD}:/projeto" c-one bash
```

No PowerShell o volume é `"${PWD}:/projeto"`.

O código em português vive em [`pt/`](pt/). Cada capítulo do livro tem uma pasta em `pt/capitulos/` (ou o equivalente deste título). O primeiro arquivo é:

`pt/capitulos/00-antes-de-comecar/ola.c`

Abra o [README da pasta pt](pt/README.md) para o comando Docker original, sem o `cd pt`.

## O que tem neste acervo

- `pt/capitulos/` — um arquivo por exemplo, na ordem do livro **C One**
- `pt/Dockerfile` — versões fixadas, para a saída do terminal ser a da página
- projeto final em `pt/projeto-final/` quando o volume constrói um sistema completo
- `en/` — documentação em inglês (e código com nomes em inglês, se a edição existir)

### Arquivos por capítulo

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


Se um arquivo aparece em mais de um capítulo, a pasta de cada capítulo guarda a versão daquele ponto do livro.

## Série

**C One** faz parte de [Programming One](https://www.pensarbem.com.br/tecnologia). Outros títulos da editora — Java, Python, PHP, AI One, Infra One, Mobile One — estão no [catálogo de tecnologia](https://www.pensarbem.com.br/tecnologia).

## Licença

Código em MIT (Thiago Nogueira / Editora Pensar Bem). Texto, capas e artes dos livros são da editora.

— [Editora Pensar Bem](https://www.pensarbem.com.br) · [C One no site](https://www.pensarbem.com.br/c-one)
