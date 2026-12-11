# mongod sem AVX

Teste: compilar o MongoDB 8.2.6 (código oficial, tag `r8.2.6`) com **uma única mudança**:
em `bazel/toolchains/cc/mongo_linux/mongo_compiler_flags.bzl`, `-march=sandybridge` vira `-march=nehalem`.
Assim o compilador não gera instruções AVX, e o `mongod` pode rodar em processadores sem AVX
(anteriores a 2011, ou Celeron e Pentium antigos).

Nada aqui é oficial nem suportado pela MongoDB, Inc. Não use com dados que importam antes de testar muito.
O MongoDB é licenciado sob a SSPL; veja a licença antes de distribuir qualquer binário.

## Como rodar

Aba **Actions** > `mongod-sem-avx` > **Run workflow**. A tarefa continua sozinha em rodadas de ~5 h,
guardando o cache entre uma e outra, até terminar (no máximo 10 rodadas).

No fim, o resultado fica em **Artifacts**: `mongod` (sem símbolos de depuração), `versao.txt` e
`avx-no-binario.txt` (lista das instruções AVX que ainda aparecem no binário; o ideal é `TOTAL_VEX 0`).
