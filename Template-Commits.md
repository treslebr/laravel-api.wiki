    <tipo>(<escopo opcional>): <descrição>
    <LINHA EM BRANCO>
    <corpo opcional>
    <LINHA EM BRANCO>
    <rodapé opcional>

## Tipo:

 1. **fix:** um commit do tipo fix soluciona um problema na sua base de código (isso se correlaciona com PATCH do versionamento semântico).
 2. **feat:** um commit do tipo feat inclui um novo recurso na sua base de código (isso se correlaciona com MINOR do versionamento semântico).
 3. **BREAKING CHANGE:** um commit que contém o texto BREAKING CHANGE:, no começo do texto do corpo opcional ou do rodapé opcional, inclui uma modificação que quebra a compatibilidade da API (isso se correlaciona com MAJOR do versionamento semântico). Uma BREAKING CHANGE pode fazer parte de commits de qualquer tipo.
 4. **ci:** Modifica ou adiciona uma configuração
 5. **refactor:**  uma alteração de código que não corrige um bug nem adiciona um recurso
 6. **test:** Alterações que não afetam o significado do código (espaço em branco, formatação, ponto e vírgula ausente, etc)

