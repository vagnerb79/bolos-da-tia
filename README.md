# 🎂 Bolos da Tia

Aplicativo de encomendas de bolos caseiros, feito para usar pelo celular — sem cadastro e sem instalar nada da loja de aplicativos.

**Usar agora:** https://vagnerb79.github.io/bolos-da-tia/

## Como funciona

Um link só, com duas áreas:

- **🍰 Encomendar (cliente):** cardápio com sabores, tamanhos e preços; o cliente escolhe os bolos, vê o total na hora, preenche nome, WhatsApp, dia e horário de retirada/entrega e envia. A encomenda cai **em tempo real** no painel de quem faz os bolos. Também há o botão **Enviar pelo WhatsApp**, com a mensagem já pronta. Depois de enviar, aparece a seção **📦 Acompanhar minha encomenda**: status atual em destaque e linha do tempo (nova → confirmada → em preparo → pronta → entregue, com horário de cada mudança). O aparelho guarda as encomendas feitas nele, então ao reabrir o link o cliente continua acompanhando; com o app aberto, cada mudança de status chega na hora, com aviso na tela, som e vibração.
- **👩‍🍳 Administrar (quem faz os bolos):** protegido por PIN (inicial `1234` — **troque nos ajustes**). Dá para:
  - ver as encomendas recebidas em tempo real, com aviso sonoro de encomenda nova;
  - mudar o status de cada uma (nova → confirmada → em preparo → pronta → entregue, ou cancelada) — o cliente vê a mudança em tempo real no acompanhamento dele, e o botão **💬 Avisar cliente no WhatsApp** abre o WhatsApp com a mensagem do novo status já pronta (nada é enviado automaticamente);
  - ver o resumo do dia (encomendas de hoje, novas esperando, total a receber);
  - montar o cardápio (adicionar, editar e excluir sabores, preço, tamanho, disponível ou não, foto por link ou emoji);
  - ajustar nome da confeitaria, WhatsApp que recebe os pedidos e o PIN;
  - exportar os clientes para a agenda do celular (arquivo `.vcf`).

O cardápio e as encomendas são compartilhados em tempo real entre todos que abrem o link: o cliente sempre vê o cardápio atualizado e a encomenda nova aparece no painel sem precisar recarregar a página.

## Instalar na tela inicial

- **Android (Chrome):** menu ⋮ → “Adicionar à tela inicial” / “Instalar app”.
- **iPhone (Safari):** botão Compartilhar → “Adicionar à Tela de Início”.

## Avisos

- Quem tem o link vê o cardápio e pode encomendar — compartilhe com os clientes.
- A área de administração é protegida só por um PIN simples: troque o PIN inicial e não divulgue.
- Os sabores, preços e o WhatsApp que vêm no aplicativo são **de exemplo** — ajuste tudo na área Administrar antes de divulgar.
- A sincronização usa brokers MQTT públicos com o estado cifrado; sem internet, o aplicativo abre, mas encomendas e cardápio só atualizam quando a conexão voltar.

Feito com HTML, CSS e JavaScript em um único arquivo, publicado no GitHub Pages.
