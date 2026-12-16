# Mistura Aí

App de pedidos para açougues e casas de carne, da família Comanda Aí. Mesmo jeito do Comanda Aí: uma página só, funciona offline, dados guardados só no aparelho (chaves `ma_` no localStorage, separadas do Comanda Aí).

## O que faz (v0.1)

- **Pedidos do dia:** cliente, WhatsApp e horário de retirada; lista por status (a separar, pesado, pago, retirado).
- **Grupos do catálogo:** Churrasco, Feijoada e Dia a dia. Um produto pode estar em mais de um grupo. Os grupos são editáveis em Ajustes.
- **Kits:** listas prontas (kit churrasco, kit feijoada, mistura da semana) que entram no pedido num toque. As quantidades são sugestões e o atendente ajusta.
- **Pesagem:** o atendente digita o peso real de cada item (em kg, `1,240`, ou em gramas, `1240`) e o total se recalcula. Com tudo pesado, o pedido vira "Pesado".
- **WhatsApp:** antes de pesar manda o resumo com valor estimado; depois de pesar manda a conta com os pesos, o total e o Pix copia e cola.
- **Cobrança:** QR Code Pix com o valor certo (BR Code gerado no aparelho, mesmo código do Comanda Aí), dinheiro ou cartão. O app não confere o Pix: o atendente confere no banco.
- **Produtos e kits:** preço por kg ou por unidade, preparos (moído, bife, cubos, peça…), ativar/desativar.
- **Backup e restauração** em arquivo.

Os produtos e preços que vêm no primeiro uso são de exemplo.

## Ainda não tem

- Liberação por convite (a planilha de acessos do Comanda Aí): por ora o app abre direto.
- Cardápio público com carrinho para o cliente pedir sozinho (os grupos viram as abas).
- Entrega, vários aparelhos, controle de estoque.
