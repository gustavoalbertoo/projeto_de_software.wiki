# N1 - Entrega 1 - Sequencia de Telas e Lista de Classes Candidatas Identificadas
Turma: 04P

## Participantes do grupo:

Nome: Gustavo Rodrigues Alberto   
RA: 10738010

Nome: Gabriel Mello Aristides   
RA: 10736402

## Link para vídeo explicativo:
https://youtu.be/UTDF-H9s0Eo
## Protótipo (Sequencia de Telas)
### Link para download do PDF: 
https://github.com/gustavoalbertoo/projeto_de_software/blob/main/Prot%C3%B3tipo%20(Sequencia%20de%20Telas).pdf

### Slides em formato PNG para visualização rápida:
<img width="896" height="504" alt="Slide1" src="https://github.com/user-attachments/assets/a3b37dfd-9872-4e53-8118-5fdc8cf0dbb6" />
<img width="896" height="504" alt="Slide2" src="https://github.com/user-attachments/assets/7dd2a7ec-bd7b-4f0e-b3b9-d25b9d6c6ab6" />
<img width="896" height="504" alt="Slide3" src="https://github.com/user-attachments/assets/dc767c1b-c62e-413a-b938-855823179bb2" />
<img width="896" height="504" alt="Slide4" src="https://github.com/user-attachments/assets/8067fe7e-20ab-4925-a2c4-42883cbf034a" />
<img width="896" height="504" alt="Slide5" src="https://github.com/user-attachments/assets/43cfa326-ebb3-46b3-9262-93b900ec59e3" />
<img width="896" height="504" alt="Slide6" src="https://github.com/user-attachments/assets/3d4398f2-56f4-4c00-a156-aa2ab2f82892" />
<img width="896" height="504" alt="Slide7" src="https://github.com/user-attachments/assets/41dc9529-9c16-4f5e-9ff3-bc6da37af511" />
<img width="896" height="504" alt="Slide8" src="https://github.com/user-attachments/assets/31900fc5-8926-43b1-b756-27653036eb93" />
<img width="896" height="504" alt="Slide9" src="https://github.com/user-attachments/assets/9b7dbb39-6467-4b2d-b81e-0f65fe14ab80" />
<img width="896" height="504" alt="Slide10" src="https://github.com/user-attachments/assets/8cd96509-d8ac-47f2-a473-bc68b62861d2" />
<img width="896" height="504" alt="Slide11" src="https://github.com/user-attachments/assets/1477372c-5eef-460d-9660-74216232858b" />
<img width="896" height="504" alt="Slide12" src="https://github.com/user-attachments/assets/34b9b5a0-22f0-4c7e-9a24-a79bed64666d" />
<img width="896" height="504" alt="Slide13" src="https://github.com/user-attachments/assets/aa6772f9-5bb4-4561-b354-cf6f7b476876" />

## Lista de Classes Candidatas

### Classes Selecionadas para o Diagrama:
| Classe | Descrição |
|---|---|
| Assinante | Cliente que contrata o plano de refeições e realiza a autenticação por celular. |
| PreferenciaAlimentar | Restrição alimentar informada pelo Assinante (tradicional, vegetariana, sem lactose). |
| PlanoAssinatura | Define quantidade de refeições, periodicidade e valor da assinatura. |
| Assinatura | Contrato ativo que liga Assinante, Plano, Endereço, Pedido e Pagamento; concentra o status e o número de protocolo. |
| EnderecoEntrega | Local de entrega das marmitas informado pelo Assinante. |
| Pedido | Conjunto de itens de cardápio escolhidos em uma assinatura. |
| ItemPedido | Liga o Pedido a um ItemCardapio, registrando a quantidade escolhida de cada item. |
| Cardapio | Conjunto de itens disponíveis para seleção em determinada semana. |
| ItemCardapio | Generalização de PratoPrincipal, Acompanhamento e Sobremesa (nome, descrição, calorias). |
| PratoPrincipal | Prato principal disponível no cardápio. |
| Acompanhamento | Acompanhamento disponível no cardápio. |
| Sobremesa | Sobremesa disponível no cardápio. |
| Pagamento | Transação de cobrança da assinatura, incluindo autorização junto à operadora. |
| CartaoCredito | Meio de pagamento informado pelo Assinante. |
| OperadoraCartaoCredito | Ator secundário responsável por autorizar o pagamento do cartão de crédito. |
