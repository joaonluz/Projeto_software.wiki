## N2 — Diagrama de Sequência e Diagrama de Classes de Projeto

**Disciplina:** Projeto de Software — Universidade Presbiteriana Mackenzie  
**Grupo:** João Batista de Novais Luz (10721282) | Bruno Othavio Birolli (10721286)

---

### Caso de Uso: Assinar Serviço de Feira

---

### 1. Diagrama de Sequência

O diagrama abaixo representa a interação entre os atores (Assinante e Operadora de Cartão)
e o Sistema, cobrindo todos os 25 passos do fluxo principal.

[Link do Figma — Diagrama de Sequência]
https://www.figma.com/board/HMtvl9YU89rrQOCWaiVlcd/Mack-Feira---Diagrama-de-Sequ%C3%AAncia---Assinar-Servi%C3%A7o-de-Feira?node-id=0-1&t=NmhBC1Cwbp20vDkk-1 

| Passo | Ator | Mensagem |
|-------|------|----------|
| 1 | Assinante → Sistema | informaCelular(numeroCelular) |
| 2 | Sistema → Assinante | enviaSMS(codigoConfirmacao) |
| 3 | Assinante → Sistema | informaCodigoSMS(codigo) |
| 4 | Sistema → Assinante | validaCodigoSMS() |
| 5 | Sistema → Assinante | exibePlanos(listaDePlanos) |
| 6 | Assinante → Sistema | selecionaPlano(plano) |
| 7 | Sistema → Assinante | exibeProdutos(listFrutas) |
| 8 | Assinante → Sistema | selecionaFrutas(itensFrutas) |
| 9 | Sistema | armazenaFrutasNaCesta() |
| 10 | Sistema → Assinante | exibeProdutos(listLegumes) |
| 11 | Assinante → Sistema | selecionaLegumes(itensLegumes) |
| 12 | Sistema | armazenaLegumesNaCesta() |
| 13 | Sistema → Assinante | exibeProdutos(listVerduras) |
| 14 | Assinante → Sistema | selecionaVerduras(itensVerduras) |
| 15 | Sistema | armazenaVerdurasNaCesta() |
| 16 | Sistema → Assinante | exibeCestaESolicitaEndereco(resumoCesta) |
| 17 | Assinante → Sistema | informaEnderecoEConfirma(endereco) |
| 18 | Sistema | armazenaEnderecoECesta() |
| 19 | Sistema | mudaStatusParaAguardandoAprovacao() |
| 20 | Sistema → Assinante | exibeTotalESolicitaPagamento(valorTotal) |
| 21 | Assinante → Sistema | informaDadosCartao(dadosCartao) |
| 22.1 | Sistema → OperadoraCartao | validaPagamento(dadosCartao, valorTotal) |
| 22.2 | OperadoraCartao → Sistema | pagamentoAprovado() |
| 23 | Sistema | mudaStatusParaAprovado() + geraNumeroProtocolo() |
| 24 | Sistema → Assinante | exibeSucessoEProtocolo(numeroProtocolo) |
| 25 | Sistema | caso de uso encerrado |

---

### 2. Diagrama de Classes de Projeto

O diagrama contempla todas as classes identificadas a partir do domínio do problema,
corrigindo e expandindo o modelo anterior conforme orientação.

[Link do FigJam — Diagrama de Classes de Projeto]
https://www.figma.com/board/EsC52YcbhPHV0ULUT8wpG0/Mack-Feira---Diagrama-de-Classes-de-Projeto--ER-?node-id=0-1&t=PRJ61SjSl7ccr056-1 

| Classe | Responsabilidade |
|--------|-----------------|
| Assinante | Cliente identificado pelo celular que realiza a assinatura |
| Assinatura | Representa o contrato de assinatura, controla status e protocolo |
| PlanoAssinatura | Define o plano contratado (Básico/Completo/Família) e seus limites |
| OpcaoPlano | Detalha os limites de itens por categoria dentro de um plano |
| CestaSemanal | Agrupamento dos itens escolhidos pelo assinante para a semana |
| ItemCesta | Associação entre a cesta e o produto, com quantidade definida |
| CatalogoProduto | Catálogo de produtos disponíveis na semana corrente |
| Produto | Item do catálogo (Fruta, Legume ou Verdura) com preço e unidade |
| EnderecoEntrega | Endereço validado para entrega semanal da cesta |
| Pagamento | Registro da transação financeira com dados do cartão e status |
| OperadoraCartao | Ator secundário responsável pela validação do pagamento |
| Protocolo | Documento gerado ao final confirmando a assinatura aprovada |