# WattTrack

**Descubra quanto o seu computador acrescenta à conta de luz.** Em reais, com a tarifa da sua distribuidora, direto no Windows.

## [⬇ Baixar o WattTrack para Windows](https://github.com/josueceleste1/watttrack-releases/releases/latest/download/WattTrack-Setup.exe)

Gratuito · Windows 10 ou 11 (64 bits) · cerca de 60 MB · sem cadastro

## Como instalar

1. **Abra o arquivo baixado** (`WattTrack-Setup.exe`).
2. Se aparecer **"O Windows protegeu o computador"**, clique em **Mais informações** e depois em **Executar assim mesmo**. O aviso aparece porque o instalador ainda não tem assinatura digital.
3. Clique em **Sim** quando o Windows pedir permissão, mantenha as opções recomendadas e clique em **Instalar**.

Pronto. O WattTrack abre ao final e fica no canto da barra de tarefas, ao lado do relógio, acompanhando o consumo.

**No primeiro uso**, confirme sua distribuidora na tela inicial. Cliente Celesc (SC)? A tarifa é atualizada sozinha. Outros estados: informe o preço do kWh da sua conta em **Ajustes → Energia**.

## Atualizar

O WattTrack avisa quando existe uma versão nova. Baixe e instale por cima da atual: seu histórico e suas configurações são mantidos.

## Perguntas frequentes

**É seguro?** Seus dados ficam só no seu computador. O app consulta a internet apenas para buscar a tarifa oficial e verificar se há versão nova, sem enviar dados pessoais.

**O valor é exato?** É uma estimativa baseada nos sensores e nos componentes do computador. Ajuste os valores em **Ajustes → Hardware** para chegar mais perto do real.

**Como desinstalar?** Em **Configurações do Windows → Aplicativos → Aplicativos instalados → WattTrack → Desinstalar**. Seu histórico continua em `%LOCALAPPDATA%\WattTrack`, caso queira reinstalar depois.

<details>
<summary>Verificar a integridade do download (opcional)</summary>

Cada [release](https://github.com/josueceleste1/watttrack-releases/releases) traz um arquivo `SHA256-<versão>.txt`. No PowerShell, compare com:

```powershell
Get-FileHash "$env:USERPROFILE\Downloads\WattTrack-Setup.exe" -Algorithm SHA256
```

</details>

---

Este repositório é o canal de distribuição do WattTrack: contém só os instaladores e o arquivo `latest.json` usado pelo aviso de atualização.
