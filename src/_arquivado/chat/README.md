# Chat (arquivado)

Retirado do app em 18/11/2026, a pedido do Renato. O código fica aqui só como arquivo: nada no app importa esta pasta, então ela não entra no build.

O chat era um mock visual: as mensagens eram fixas no código e nada era enviado a ninguém.

## O que está aqui

- `ChatModal.jsx`: a janela do chat (mensagens fixas, campo "Enviar sua mensagem..." e botão Continuar).
- `ChatDadosCompra.jsx`: a etapa "Envio de dados no chat" do fluxo de compra, com o botão "Abrir chat".

Os estilos `.chat-modal*` e `.chat-bubble*` continuam em `src/styles/fluxo-balcao.css`.

## O que mudou no app

- Compra (Negociar > Comprar): a etapa "Chat" saiu. O fluxo agora é Termos, PIX, Aguardo, Confirmação (4 etapas em vez de 5). Depois do PIX vai direto para Aguardo.
- Venda (Negociar > Vender): na etapa "Stepper", saíram o item "Obter dados no chat" e o botão "Abrir chat". O resto da etapa continua igual.

## Para trazer de volta

A versão anterior de `src/pages/Balcao.jsx` e `src/components/fluxo-venda/StepperVenda.jsx`, com o chat ligado, está no commit `1be5dd3`.
