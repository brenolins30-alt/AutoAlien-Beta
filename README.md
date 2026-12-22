<img src="icone.png" width="96" alt="Ícone do AutoAlien">

# AutoAlien

App e plugin grátis para Mac que alinham gravações da mesma fonte feitas por microfones diferentes, como boom e lapela. Corrige o atraso, inclusive quando o ator se move, a polaridade e, se você quiser, a fase por frequência.

| Você usa | Baixe |
|---|---|
| **Pro Tools**, ou quer alinhar dois arquivos sem DAW | **[App AutoAlien 0.3.3](https://github.com/brenolins30-alt/AutoAlien-Beta/releases/download/v0.3.3/AutoAlien-0.3.3.zip)** |
| **Ableton Live, Cubase, Reaper, Studio One, Logic, GarageBand** | **[Plugins VST3 e Audio Unit 0.3.3](https://github.com/brenolins30-alt/AutoAlien-Beta/releases/download/v0.3.3/AutoAlien-0.3.3-plugins.zip)** |

[Manual em PDF](Manual%20do%20AutoAlien.pdf)

![Tela do AutoAlien](tela.png)

> **É uma versão de teste.** Salve a sessão do Pro Tools antes de alinhar. O AutoAlien foi testado com gravações artificiais, ainda não com gravações reais de set. Os plugins passaram em testes automáticos, mas ainda não foram usados em uma DAW de verdade. É justamente aí que a sua ajuda conta.

## O que precisa

- Mac com chip Apple ou Intel. No Intel, só foi testado por emulação. Não funciona em Windows.
- macOS 12 ou superior.
- Para o botão **Align in Pro Tools**: Pro Tools 2025.6 ou mais novo, aberto no mesmo Mac. Só foi testado no 26.11.2.
- Não existe versão VST2 dos plugins.

## Instalar o app

1. Baixe o `.zip`, abra e arraste o **AutoAlien** para a pasta **Aplicativos**.
2. Abra o AutoAlien. **O macOS vai bloquear**, porque o app ainda não tem a notarização da Apple. Feche o aviso.
3. Vá em **Ajustes do Sistema > Privacidade e Segurança**, desça até o aviso sobre o AutoAlien e clique em **Abrir Mesmo Assim**. O botão fica disponível por cerca de uma hora depois da tentativa.
4. Digite a sua senha do Mac e confirme. Isso só é preciso na primeira vez de cada versão.

Já tem uma versão antiga? Feche o AutoAlien antes e, ao arrastar, escolha **Substituir**.

A Apple explica esse passo [nesta página](https://support.apple.com/pt-br/guide/mac-help/mh40616/mac).

## Instalar os plugins

1. Baixe o `.zip` dos plugins, abra e feche a DAW.
2. No Finder, abra o menu **Ir > Ir para a Pasta** e cole o endereço da pasta:
   - VST3 (Ableton Live, Cubase, Reaper, Studio One): `~/Library/Audio/Plug-Ins/VST3`
   - Audio Unit (Logic, GarageBand): `~/Library/Audio/Plug-Ins/Components`
3. Arraste para lá o `AutoAlien.vst3` ou o `AutoAlien.component`.
4. Abra a DAW e mande procurar plugins de novo. No Ableton Live, ligue o VST3 em **Settings > Plug-Ins**.
5. Procure **AutoAlien**. O fabricante também aparece como **AutoAlien**.

Se você usava a 0.3.1, a DAW vê este como um plugin novo. Nas sessões salvas com ela, insira o AutoAlien de novo e refaça o **Capture**.

Se o macOS bloquear, libere em **Ajustes do Sistema > Privacidade e Segurança > Abrir Mesmo Assim**, como no app, e reabra a DAW.

## Usar com o Pro Tools

O Pro Tools não abre VST3 nem Audio Unit. Use o app ao lado dele:

1. Abra a sessão no Pro Tools e depois o AutoAlien. A luz na base da janela fica **verde**, com o nome da sessão.
2. Deixe a pista da lapela **acima** da pista do boom.
3. No Pro Tools, selecione o mesmo trecho nas duas pistas. Pode pegar vários clips.
4. No AutoAlien, clique em **Align in Pro Tools**.

O boom alinhado aparece em uma pista nova, no mesmo ponto da timeline. O original não muda. Confira a saída da pista nova, porque ela nasce com a saída padrão da sessão.

### Se não funcionar

Quando algo falha, a faixa da base fica **amarela** e diz o motivo. Os mais comuns:

- **A luz não está verde:** a própria faixa diz se o Pro Tools está fechado, abrindo, sem responder ou sem sessão aberta.
- **Pista sem saída ativa:** é comum em sessão que veio de outro estúdio. Escolha uma saída que exista ali, nas duas pistas.
- **O Pro Tools não respondeu:** procure uma janela aberta nele e feche.

## Usar com dois arquivos

1. Arraste a lapela e o boom para a janela (WAV, AIFF ou FLAC, até 10 minutos). O da esquerda é a referência. Se vierem trocados, clique em **Swap**.
2. Se o ator se move, escolha **Dynamic**.
3. Dê **Play** em **Mix** e ligue e desligue o **Bypass** para comparar.
4. Com o **Bypass** desligado, clique em **Export Aligned…** para gravar um arquivo novo.

O [manual](Manual%20do%20AutoAlien.pdf) explica cada controle, gráfico e mensagem. Ele cita um `Instalar.command`, que não vem nestes pacotes: siga a instalação desta página.

## Usar como plugin

1. Coloque o AutoAlien como **primeiro insert** na lapela e no boom.
2. Na lapela, clique em **Reference**. No boom, deixe **Target**.
3. Clique em **Capture**, toque o trecho e pare.
4. No boom, clique em **Auto Align**.

No Logic e no GarageBand, as pistas podem não se enxergar. Nesse caso, envie a lapela para o sidechain do AutoAlien no boom, como explica o manual.

## Contar um problema

Abra uma [issue](https://github.com/brenolins30-alt/AutoAlien-Beta/issues/new/choose) (precisa de uma conta grátis no GitHub) e diga o que você fez, o que esperava e o que aconteceu. Copie a mensagem da faixa da base, se houver. **Esta página é pública:** não anexe áudio, imagens nem nomes de projetos de clientes. O arquivo do botão **Show Log** pode conter nomes de clips e pistas, então não o publique aqui.

## Licença

Grátis para usar, inclusive em trabalho pago. O programa é fornecido como está, sem garantia de nenhum tipo. O código-fonte não está incluído. A fonte Roboto segue a SIL Open Font License. Feito com [JUCE](https://juce.com).
