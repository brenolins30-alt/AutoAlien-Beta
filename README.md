<img src="icone.png" width="96" alt="Ícone do AutoAlien">

# AutoAlien

App grátis para Mac que alinha gravações da mesma fonte feitas por microfones diferentes, como boom e lapela. Ele corrige o atraso, inclusive quando o ator se move, a polaridade e, se você quiser, a fase por frequência.

**[Baixar o AutoAlien 0.3.1](https://github.com/brenolins30-alt/AutoAlien-Beta/releases/download/v0.3.1/AutoAlien-0.3.1.zip)** · [Manual em PDF](Manual%20do%20AutoAlien.pdf)

![Tela do AutoAlien](tela.png)

> **É uma versão de teste.** Salve a sessão do Pro Tools antes de alinhar. O app foi testado com gravações artificiais, ainda não com gravações reais de set. É justamente aí que a sua ajuda conta.

## O que precisa

- Mac com chip Apple (M1 ou mais novo). Não funciona em Mac com Intel.
- macOS 12 ou superior.
- Para o botão **Align in Pro Tools**: Pro Tools aberto no mesmo Mac. Só foi testado no Pro Tools 26.11.2.

## Instalar

1. Baixe o `.zip`, abra e arraste o **AutoAlien** para a pasta **Aplicativos**.
2. Abra o AutoAlien. **O macOS vai bloquear**, porque o app ainda não tem a notarização da Apple. Feche o aviso.
3. Vá em **Ajustes do Sistema > Privacidade e Segurança**, desça até o aviso sobre o AutoAlien e clique em **Abrir Mesmo Assim**. O botão fica disponível por cerca de uma hora depois da tentativa.
4. Digite a sua senha do Mac e confirme. Isso só é preciso na primeira vez.

A Apple explica esse passo [nesta página](https://support.apple.com/pt-br/guide/mac-help/mh40616/mac).

## Usar com o Pro Tools

1. Deixe a pista da lapela **acima** da pista do boom.
2. No Pro Tools, selecione o mesmo trecho nas duas pistas. Pode pegar vários clips.
3. No AutoAlien, clique em **Align in Pro Tools**.

O boom alinhado aparece em uma pista nova, no mesmo ponto da timeline. O original não muda. Confira a saída da pista nova, porque ela nasce com a saída padrão da sessão.

## Usar com dois arquivos

1. Arraste a lapela e o boom para a janela (WAV, AIFF ou FLAC, até 10 minutos). O da esquerda é a referência. Se vierem trocados, clique em **Swap**.
2. Se o ator se move, escolha **Dynamic**.
3. Dê **Play** em **Mix** e ligue e desligue o **Bypass** para comparar.
4. Com o **Bypass** desligado, clique em **Export Aligned…** para gravar um arquivo novo.

O [manual](Manual%20do%20AutoAlien.pdf) explica cada controle, gráfico e mensagem. Ele também fala do plugin para DAWs e do `Instalar.command`, que não fazem parte deste pacote de teste.

## Contar um problema

Abra uma [issue](https://github.com/brenolins30-alt/AutoAlien-Beta/issues/new/choose) (precisa de uma conta grátis no GitHub) e diga o que você fez, o que esperava e o que aconteceu. **Esta página é pública:** não anexe áudio, imagens nem nomes de projetos de clientes.

## Licença

Grátis para usar, inclusive em trabalho pago. O programa é fornecido como está, sem garantia de nenhum tipo. O código-fonte não está incluído. A fonte Roboto segue a SIL Open Font License. Feito com [JUCE](https://juce.com).
