# Mistura Aí

Link de pedidos para açougues e casas de carne, da família Comanda Aí. Uma página só, sem servidor: funciona offline e guarda tudo no aparelho (chaves `ma_` no localStorage, separadas do Comanda Aí).

## Como funciona (v0.2)

O mesmo endereço tem dois lados:

**Cliente (abre pelo link que o açougue manda, `.../mistura/#c=...`)**
- O cardápio vem dentro do próprio link (comprimido no endereço). Não tem cadastro, senha nem servidor.
- Abas por grupo: Tudo, Churrasco, Feijoada, Dia a dia e Kits. Em cada grupo, o kit pronto aparece no topo.
- Toca no produto, escolhe a quantidade (atalhos de 250 g, 500 g, 1 kg, 1,5 kg, 2 kg ou ± 250 g), o preparo (moído, bife, peça…) e uma observação.
- Carrinho com estimativa. Itens por kg são estimados: o valor final sai na pesagem.
- Nome, retirada ou entrega (se o açougue faz entrega), quando, forma de pagamento preferida e observação.
- "Enviar pedido no WhatsApp" abre o WhatsApp do açougue com o pedido escrito. O cliente toca em enviar.
- Guarda o nome e o endereço, e oferece "Repetir meu último pedido".

**Açougue (endereço sem `#`)**
- **Cardápio:** produtos por kg ou unidade, preço, grupos, preparos, ligar/desligar do link; kits.
- **Link:** gera o link dos clientes, copia, manda no WhatsApp (status, grupos, listas) e mostra QR Code para o balcão.
- **Cobrar:** depois de pesar, digita o valor final e gera o Pix (QR e copia e cola) para responder o cliente no WhatsApp.
- **Ajustes:** nome, WhatsApp que recebe os pedidos, entrega, aviso no topo do link, grupos, Pix, backup.

A chave Pix não vai no link dos clientes. Os produtos e preços do primeiro uso são de exemplo.

## Limites conhecidos

- Mudou preço ou produto: é preciso mandar o link de novo (o cardápio vai no link).
- O link é longo (cerca de 900 caracteres com o cardápio de exemplo). No WhatsApp funciona; em SMS pode quebrar.
- O app não vê o pedido nem o pagamento: o pedido chega como mensagem no WhatsApp e o Pix é conferido no banco.
- Navegadores muito antigos (iOS antes do 16.4) não abrem o link comprimido.
