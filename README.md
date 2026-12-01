# WattTrack

**Descubra quanto o seu computador acrescenta à conta de luz.** Em reais, com a tarifa da sua distribuidora, direto no Windows.

## [⬇ Baixar o WattTrack para Windows](https://github.com/josueceleste1/watttrack-releases/releases/latest/download/WattTrack-Setup.exe)

Gratuito · Windows 10 ou 11 (64 bits) · cerca de 60 MB · sem cadastro

## Como instalar

1. **Abra o arquivo baixado** (`WattTrack-Setup.exe`).
2. Se aparecer **"O Windows protegeu o computador"**, clique em **Mais informações** e depois em **Executar assim mesmo** ([veja como](#aviso-do-windows-na-instalação)).
3. Clique em **Sim** quando o Windows pedir permissão, mantenha as opções recomendadas e clique em **Instalar**.

Pronto. O WattTrack abre ao final e fica no canto da barra de tarefas, ao lado do relógio, acompanhando o consumo.

### Aviso do Windows na instalação

Ao abrir o instalador, o Windows pode mostrar uma tela azul dizendo **"O Windows protegeu o computador"**. É normal: o aviso aparece para programas de desenvolvedores independentes que ainda não têm uma assinatura digital paga, e não significa que o arquivo tenha vírus.

![Clique em "Mais informações" e depois em "Executar assim mesmo"](images/smartscreen.png)

1. Clique em **Mais informações**.
2. Confira se o aplicativo é **WattTrack-Setup.exe** e clique em **Executar assim mesmo**.

Se o navegador avisar que o arquivo "não é baixado com frequência", clique em **⋯ → Manter** (e, se pedir, em **Manter mesmo assim**). Quer conferir o arquivo antes de instalar? Abra **Verificar a integridade do download**, no fim da página.

**No primeiro uso**, confirme sua distribuidora na tela inicial. Cliente Celesc (SC)? A tarifa é atualizada sozinha. Outros estados: informe o preço do kWh da sua conta em **Ajustes → Energia**.

## Atualizar

O WattTrack avisa quando existe uma versão nova. Baixe e instale por cima da atual: seu histórico e suas configurações são mantidos.

## Perguntas frequentes

**É seguro?** Seus dados ficam só no seu computador. O app consulta a internet apenas para buscar a tarifa oficial e verificar se há versão nova, sem enviar dados pessoais.

**O valor é exato?** É uma estimativa baseada nos sensores e nos componentes do computador. Ajuste os valores em **Ajustes → Hardware** para chegar mais perto do real.

**Como desinstalar?** Em **Configurações do Windows → Aplicativos → Aplicativos instalados → WattTrack → Desinstalar**. Seu histórico continua em `%LOCALAPPDATA%\WattTrack`, caso queira reinstalar depois.

## Suporte

Encontrou um problema, um valor estranho ou tem uma sugestão?

O jeito mais fácil é pelo próprio app: **Ajustes → Sobre → Fale com o suporte** (ou o ícone **?** na barra lateral). Escreva a mensagem e clique em **Enviar mensagem**. O diagnóstico técnico é opcional e não inclui seu histórico de consumo, nome de usuário nem nome do computador.

Não consegue abrir o app? Use o [formulário de suporte](https://docs.google.com/forms/d/e/1FAIpQLSezc-WxQQeUIYbAmu6GOp-hI3YZSsn9mEPTaebRDCK4FXiX5g/viewform).

Respondemos pelo e-mail que você informar, se quiser retorno.

<details>
<summary>Verificar a integridade do download (opcional)</summary>

Cada [release](https://github.com/josueceleste1/watttrack-releases/releases) traz um arquivo `SHA256-<versão>.txt`. No PowerShell, compare com:

```powershell
Get-FileHash "$env:USERPROFILE\Downloads\WattTrack-Setup.exe" -Algorithm SHA256
```

</details>

---

Este repositório é o canal de distribuição do WattTrack: contém só os instaladores e o arquivo `latest.json` usado pelo aviso de atualização.
