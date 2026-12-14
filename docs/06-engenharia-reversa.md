# 06 — Engenharia reversa

Engenharia reversa é entender como um programa funciona a partir do binário compilado. Usos legítimos: analisar malware em laboratório isolado, auditar software, interoperabilidade e aprendizado de baixo nível. Analise apenas binários seus, de treino (compilados por você ou de desafios oficiais) ou com autorização — e **nunca execute** amostras desconhecidas fora de VM isolada e sem rede.

## file

- **O que é:** comando que identifica o tipo real de um arquivo pelo conteúdo (não pela extensão).
- **Para que serve:** primeiro passo da triagem: é um ELF? 32 ou 64 bits? Está com símbolos ou *stripped*?
- **Dificuldade:** iniciante.
- **Comando básico e seguro:** `file arquivo-de-treino` e `man file` para o manual local.
- **Documentação (manual):** <https://man.freebsd.org/cgi/man.cgi?query=file&sektion=1&apropos=0&manpath=Debian+9.13.0>

## strings

- **O que é:** lista textos legíveis dentro do binário (ver [05 — Forense](05-forense-e-resposta.md)).
- **Para que serve:** pistas rápidas sobre funções, mensagens e bibliotecas antes de abrir um descompilador.
- **Dificuldade:** iniciante.
- **Documentação oficial (manual):** <https://man7.org/linux/man-pages/man1/strings.1.html>

## Ghidra

- **O que é:** framework de engenharia reversa gratuito e de código aberto, desenvolvido pela NSA, com desmontador, descompilador (pseudocódigo em C) e scripting.
- **Para que serve:** navegar por funções, seguir referências cruzadas, renomear variáveis/funções e reconstruir a lógica de um binário de treino.
- **Quando usar:** importe um programa simples compilado por você, rode a análise automática e compare o pseudocódigo com o seu código-fonte. É o melhor exercício inicial.
- **Dificuldade:** intermediário/avançado (exige noções de assembly e de como compiladores geram código).
- **Site oficial:** <https://ghidra-sre.org/CheatSheet.html> (folha de referência oficial)
- **Repositório oficial:** <https://github.com/NationalSecurityAgency/ghidra>
- **Recurso de estudo:** vídeos oficiais/de conferência em [recursos/videos.md](../recursos/videos.md).

## Rizin (e radare2)

- **O que é:** framework de engenharia reversa de linha de comando; o Rizin nasceu como fork do radare2, com foco em usabilidade e limpeza do código.
- **Para que serve:** análise de binários pelo terminal, automação com scripts e inspeção rápida sem interface gráfica.
- **Quando usar:** em binários de treino, para praticar navegação por funções e leitura de disassembly no terminal.
- **Dificuldade:** intermediário/avançado.
- **Repositório oficial:** <https://github.com/rizinorg/rizin>
- **Recurso de estudo:** *The Rizin Handbook* (livro oficial, online): <https://book.rizin.re>

## Roteiro de estudo seguro

1. Compile um programa seu em C (ex.: pede uma senha fictícia e compara).
2. Rode `file` e `strings` no binário.
3. Abra no Ghidra, encontre a função principal e a comparação.
4. Anote como um desenvolvedor defenderia melhor esse código (por exemplo, não embutir segredos no cliente).
5. Repita com o Rizin para conhecer o fluxo de terminal.
