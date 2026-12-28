<p align="center"><img src="assets/readme-banner.svg" alt="PORTAL DE PEDIDOS — MENU · CART · WHATSAPP CHECKOUT" width="100%"></p>

# Portal de pedidos

Interface web para consultar um cardápio, personalizar produtos e preparar um pedido para envio pelo WhatsApp.

[![Status](https://img.shields.io/badge/status-em%20desenvolvimento-orange)](#estado-atual)
[![Versão](https://img.shields.io/badge/versão-V0.3-blue)](#experiência-mobile--first--v03)
[![Plataforma](https://img.shields.io/badge/plataforma-web%20%7C%20mobile--first-2ea44f)](#funcionalidades)
[![Integração](https://img.shields.io/badge/integração-WhatsApp-25D366?logo=whatsapp&logoColor=white)](#executar)

---

## Navegação

- [Funcionalidades](#funcionalidades)
- [Experiência mobile-first — V0.3](#experiencia-mobile-first-v03)
- [Estado atual](#estado-atual)
- [Estrutura](#estrutura)
- [Dados e configuração](#dados-e-configuracao)
- [Executar](#executar)
- [Configuração e integração](#configuracao-e-integracao)
- [Próximas etapas — evolução para SaaS](#proximas-etapas-evolucao-para-saas)
- [Histórico de evolução](#historico-de-evolucao)
- [Regras do repositório](#regras-do-repositorio)

- [Visão visual](#visao-visual)
---

## Visão visual

### Experiência do produto

A interface publicada apresenta catálogo, personalização, carrinho e preparação de comanda. O envio é concluído pelo WhatsApp; esta versão não processa pagamentos nem oferece painel SaaS para o lojista.

**Acessar:** [Portal de pedidos publicado](https://eubruno-coder.github.io/menu_lanchonete/)

### Arquitetura e fluxo

```mermaid
flowchart LR
  C["Cardápio"] --> CART["Carrinho"]
  CART --> CUSTOM["Personalização e observações"]
  CUSTOM --> CHECK["Checkout · entrega/retirada"]
  CHECK --> MSG["Resumo da comanda"]
  MSG --> WA["WhatsApp da loja"]
  CART <--> LOCAL["Snapshot local no navegador"]
```

---


## Funcionalidades

- Cardápio por categorias e carrinho com controle de quantidades.
- Personalização de produtos com limites de seleção e observações.
- Seleção de PIX, cartão de crédito, cartão de débito ou dinheiro com informação de troco.
- Identificação do cliente e escolha entre entrega e retirada.
- Endereço solicitado apenas para entrega.
- Resumo de checkout e geração de comanda para envio pelo WhatsApp.
- Interface adaptada para computadores e celulares.

## Experiência mobile-first — V0.3

A interface atual usa uma direção visual acolhedora inspirada no protótipo demonstrativo “Sabor da Vila” — **sem fixar esse nome como marca do estabelecimento**. A identidade pública continua carregada de `config/estabelecimento.json`.

- Cabeçalho verde-escuro, fundo creme, área de boas-vindas e cards arredondados.
- Categorias em navegação horizontal, com cards de produtos adaptados ao celular.
- Sacola no cabeçalho com contador de itens e acesso ao carrinho.
- Barra inferior de acesso rápido ao carrinho, com contraste claro sobre fundo escuro.
- Indicador visual **Aberto** no cabeçalho; o estado é **provisório e fixo no código**. A alternância automática ou manual pelo lojista ainda não está implementada.
- Sugestão opcional de até três bebidas ao adicionar pastel ou lanche, com inclusão somente após escolha explícita. A sugestão aparece uma vez durante a sessão da página e pode ser dispensada.
- Respeito à lógica atual de personalização, carrinho, entrega/retirada, pagamento e comanda por WhatsApp.

A V0.3 é uma evolução da interface, **não** um sistema SaaS operacional.

## Estado atual

O projeto está em desenvolvimento e recebe ajustes progressivos de interface e funcionamento. Esta versão não possui painel de gestão, acompanhamento de pedidos ou processamento de pagamentos. A confirmação do pedido ocorre com a loja pelo WhatsApp.

A identificação numérica dos pedidos é local ao navegador; não representa uma sequência centralizada entre clientes ou dispositivos. Cada pedido possui UUID interno e snapshot versionado para recuperação ao recarregar a mesma aba e preparação de futura migração.

## Estrutura

- `index.html`: interface, estilos e lógica do portal, incluindo ajustes visuais da V0.3.
- `assets/mobile-first.css`: estilos responsivos complementares.
- `assets/mobile-cart.js`: barra móvel do carrinho, contador da sacola no cabeçalho e indicador provisório de funcionamento.
- `assets/drink-suggestion.js`: recomendação contextual e opcional de bebidas.
- `REGRAS_DO_REPOSITORIO.md`: regras e condições do projeto.
- `docs/HISTORICO_DE_EVOLUCAO.md`: linha do tempo, decisões e registros de publicação.
- `config/estabelecimento.json`: identidade pública da loja, logo, cor e WhatsApp.
- `docs/CONFIGURACAO_E_INTEGRACAO.md`: configuração e contrato para evolução SaaS.
- `.nojekyll`: publicação dos arquivos estáticos sem processamento pelo Jekyll.

## Dados e configuração

O repositório não inclui cadastros reais de clientes, credenciais, chaves de acesso, dados bancários ou registros de pedidos. Nome, telefone e endereço são preenchidos durante o uso e inseridos na mensagem encaminhada ao WhatsApp; esta versão salva snapshots locais no navegador para recuperação, sem banco de dados central. Esses registros podem conter dados pessoais e não são backup: limpar o navegador ou trocar de dispositivo pode impedir sua recuperação. A sequência numérica também é local.

A identidade é carregada de um JSON público separado do HTML. A versão de demonstração utiliza nome provisório e não contém número de destino fixo. O destinatário é escolhido no WhatsApp. A seleção e o envio final dependem do aplicativo e do dispositivo.

Código e configurações publicados em uma página estática são acessíveis aos visitantes. Informações sigilosas não devem ser inseridas nesses arquivos.

## Executar

Acesse o [portal publicado](https://eubruno-coder.github.io/menu_lanchonete/) ou sirva a pasta por HTTP para teste local. A configuração JSON exige HTTP; abrir apenas o HTML por `file://` pode impedir seu carregamento. A transferência para o WhatsApp exige conexão com a internet.

## Configuração e integração

Consulte [Configuração e integração futura](docs/CONFIGURACAO_E_INTEGRACAO.md) para alterar a identidade da loja e entender a recuperação local, o formato dos registros e o fluxo operacional planejado.

## Próximas etapas — evolução para SaaS

Planejado, **ainda não implementado**:

1. Separar catálogo, imagens e demais dados da loja da lógica HTML, com configuração extensível.
2. Criar painel do lojista para gerenciar produtos, preços, identidade visual e horários de funcionamento.
3. Implementar autenticação, persistência em banco e isolamento de dados entre estabelecimentos.
4. Criar gestão centralizada de pedidos e estados operacionais (recebido, preparando, pronto para retirada e saindo para entrega).
5. Validar o fluxo completo em ambiente de homologação antes de cada publicação.

A especificação visual da V0.3 está em [docs/roadmap-visual-v03.md](https://github.com/eubruno-coder/menu_lanchonete/blob/feature/mobile-first-v02/docs/roadmap-visual-v03.md), na branch experimental.

## Histórico de evolução

Consulte a [evolução do projeto](docs/HISTORICO_DE_EVOLUCAO.md), com datas, decisões, limitações e referências aos commits e à primeira publicação.

## Regras do repositório

Consulte o documento separado: [Regras do repositório](REGRAS_DO_REPOSITORIO.md).
