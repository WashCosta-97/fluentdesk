# Fluent Desk

Criado por **Washington Oliveira**.

Escreva em português e envie em inglês ou espanhol, no próprio campo de texto. O Fluent Desk sugere a tradução quando você para de digitar e corrige o seu inglês. Tudo roda no seu computador: nenhum texto vai para a internet.

Funciona no Microsoft Teams e em qualquer app ou site que você autorizar. Testado no Windows 11.

**[Baixar a versão mais recente](https://github.com/WashCosta-97/fluentdesk/releases/latest)**

## O que ele faz

- **Traduz enquanto você escreve.** Ao parar de digitar em português, aparece uma sugestão em inglês. Um clique em **Substituir** troca o texto no campo. O app nunca envia a mensagem por você.
- **Inglês ou espanhol.** A setinha no popup troca o idioma, e o app lembra a última escolha.
- **Tom da mensagem.** Escolha entre **Formal**, **Neutro** e **Casual**. Por exemplo, "Hi, I'm checking" vira "Hello, I am checking" no formal.
- **Corrige seu inglês.** Se você escreveu em inglês, o popup mostra o que mudou e por quê, como em "I have 30 years old" → "I am 30 years old".
- **Glossário próprio.** Defina termos da sua área, como `chamado = ticket = ticket`. Eles têm prioridade sobre o tradutor.
- **Atalhos em qualquer app.** `Ctrl+Alt+E` traduz e `Ctrl+Alt+G` corrige o campo atual. `Ctrl+Alt+T` liga ou pausa o modo automático.
- **Atualiza sozinho.** Quando sai uma versão nova, o app avisa e se atualiza com um clique, sem perder suas configurações.

## Instalação

1. Baixe `FluentDesk-Instalador.exe` na [página de versões](https://github.com/WashCosta-97/fluentdesk/releases/latest).
2. Execute o arquivo. Não precisa de administrador; o app ocupa cerca de 510 MB.
3. Aceite o aviso de privacidade e ative a sugestão automática.

> O executável não tem certificado de assinatura de código. O Windows SmartScreen ou o antivírus podem pedir confirmação ou bloquear o arquivo. Em computador da empresa, peça liberação à TI.

`FluentDesk-Atualizacao.exe` é usado só pela atualização automática e não instala o app.

## Privacidade

- **Sem internet para traduzir.** Tradução e correção usam modelos que ficam no computador. Não há conta, chave ou custo por uso.
- **Só o que você autoriza.** O app lê o trecho do cursor quando você usa um atalho. No modo automático, lê somente os apps e sites que você liberar.
- **Campos protegidos.** Senhas, terminais, gerenciadores de senha e barras de endereço nunca são lidos.
- **Nada de textos em disco.** Os logs guardam só tipos de erro. O histórico começa desativado.
- **Verificação de versão.** O app consulta este repositório ao abrir e uma vez por dia. Nenhum texto é enviado, e dá para desativar em **Configurações**.

Mensagens corporativas podem ser confidenciais. Confirme com a sua empresa se o uso é permitido.

## Atualizações seguras

Cada versão publicada aqui é assinada. O app só instala um arquivo se a assinatura e o SHA-256 conferirem. Uma versão igual ou anterior à instalada não é aceita. Quando os modelos não mudam, a atualização baixa só o aplicativo, com cerca de 65 MB.

## Limites

- A tradução é automática e pode soar literal. Revise antes de enviar.
- A correção pode deixar passar erros. Ela só explica o motivo quando uma regra o reconhece.
- Textos com várias linhas, menções ou imagens só podem ser copiados, não substituídos.
- Não funciona em apps executados como administrador, sessões remotas e apps sem suporte a acessibilidade.

## Créditos e licenças

- **Português → inglês:** OPUS-MT, de Jörg Tiedemann e Santhosh Thottingal, empacotado pelo Argos Translate. CC BY 4.0.
- **Português → espanhol:** [Helsinki-NLP/opus-mt-tc-big-itc-itc](https://huggingface.co/Helsinki-NLP/opus-mt-tc-big-itc-itc). CC BY 4.0.
- **Correção de inglês:** [Unbabel/gec-t5_small](https://huggingface.co/Unbabel/gec-t5_small). Apache 2.0.
- **Bibliotecas:** CTranslate2 (MIT), SentencePiece (Apache 2.0), Qt e PySide6 (LGPL 3.0).

A lista completa está em `LICENCAS.txt`, na pasta de instalação. Os modelos foram convertidos para CTranslate2 int8, sem outras alterações.

## Autor

© 2026 Washington Oliveira. Distribuído sob a [licença MIT](LICENSE).
