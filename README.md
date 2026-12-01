# WattTrack · downloads

WattTrack é um aplicativo para Windows que estima quanto o computador acrescenta à conta de energia.

Este repositório é só o canal de distribuição: os instaladores ficam em [Releases](../../releases) e o arquivo `latest.json` de cada release informa ao aplicativo quando existe uma versão nova. O código-fonte não fica aqui.

## Instalar

1. Baixe `WattTrack-Setup-<versão>.exe` na [release mais recente](../../releases/latest).
2. Confira o SHA-256 com o arquivo `SHA256-<versão>.txt` da mesma release:
   ```powershell
   Get-FileHash .\WattTrack-Setup-<versão>.exe -Algorithm SHA256
   ```
3. Execute o instalador. Para atualizar, instale por cima da versão existente; o histórico é preservado.

Requisitos: Windows 10 22H2 ou Windows 11, x64.
