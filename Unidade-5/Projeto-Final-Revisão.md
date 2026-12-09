# Documentação de Requisitos

Documento de Visão – Sistema de Desperdício de Alimentos em Mercados

## 1. Descrição do Problema

Muitos supermercados, padarias e restaurantes descartam alimentos que ainda estão próprios para consumo por estarem próximos do vencimento. Isso gera prejuízos financeiros e aumenta o desperdício, enquanto muitas pessoas precisam de alimentos com preços mais acessíveis.

### 1.1. Objetivos

Desenvolver um aplicativo que ajude a reduzir o desperdício de alimentos, conectando estabelecimentos a consumidores e instituições sociais.

### 1.2. Escopo

O sistema permitirá:

- Cadastro de consumidores, estabelecimentos e ONGs.
- Divulgação de alimentos com 50% de desconto.
- Busca e reserva de ofertas.
- Pagamento pelo aplicativo.
- Retirada dos produtos por QR Code.
- Doação de alimentos não vendidos.

### 1.3 Proposta de Solução

Criar uma plataforma onde os estabelecimentos possam anunciar alimentos próximos do vencimento com desconto de 50%. Os consumidores poderão comprar esses produtos por preços menores, enquanto os alimentos não vendidos poderão ser destinados a ONGs cadastradas.

### 1.4 Resultados Esperados

Reduzir o desperdício de alimentos, diminuir os prejuízos dos comerciantes, oferecer economia aos consumidores e ajudar instituições sociais.

## 2. Personas

As personas representam os principais perfis de usuários que utilizarão o Sistema de Desperdício de Alimentos em Mercados. Elas foram elaboradas de forma fictícia, com base no público-alvo e nas necessidades identificadas durante a definição do projeto.

### Persona 1 — Lucas Almeida (Consumidor)

- **Idade:** 24 anos.
- **Ocupação:** Estudante universitário.
- **Perfil:** Procura economizar nas compras e utiliza aplicativos para encontrar produtos e ofertas próximas.
- **Objetivos:**
  - Encontrar alimentos com preços mais acessíveis.
  - Localizar estabelecimentos próximos.
  - Reservar e pagar pelos produtos de maneira rápida.
  - Evitar desperdício de alimentos.
- **Necessidades:**
  - Busca por localização, categoria e preço.
  - Informações claras sobre validade e horário de retirada.
  - Confirmação da reserva e código QR para retirada.
- **Frustrações:** Ofertas desatualizadas, falta de informações sobre os produtos e dificuldades no processo de pagamento.

### Persona 2 — Mariana Costa (Estabelecimento)

- **Idade:** 38 anos.
- **Ocupação:** Proprietária de uma padaria.
- **Perfil:** Administra um pequeno estabelecimento e frequentemente possui alimentos que não são vendidos durante o expediente.
- **Objetivos:**
  - Reduzir perdas financeiras.
  - Vender produtos próximos do vencimento.
  - Controlar a quantidade e a validade dos alimentos.
  - Organizar as doações dos produtos que não forem vendidos.
- **Necessidades:**
  - Cadastro e publicação rápida de ofertas.
  - Controle de estoque e validade por lote.
  - Registro de vendas e doações.
  - Confirmação da retirada dos produtos.
- **Frustrações:** Desperdício de alimentos, falta de tempo para cadastrar produtos e dificuldade para organizar as doações.

### Persona 3 — Ana Paula Ribeiro (Instituição Social/ONG)

- **Idade:** 42 anos.
- **Ocupação:** Coordenadora de uma instituição social.
- **Perfil:** Responsável por organizar o recebimento de alimentos destinados a pessoas em situação de vulnerabilidade social.
- **Objetivos:**
  - Encontrar estabelecimentos que disponibilizam alimentos para doação.
  - Receber alimentos próprios para consumo.
  - Organizar horários e locais de retirada.
  - Aumentar a quantidade de alimentos recebidos pela instituição.
- **Necessidades:**
  - Cadastro da instituição.
  - Consulta às doações disponíveis.
  - Informações sobre quantidade, validade e tipo de alimento.
  - Confirmação e registro do recebimento.
- **Frustrações:** Falta de informações sobre doações disponíveis, dificuldades de transporte e falta de organização nos horários de retirada.

### Persona 4 — Rafael Martins (Administrador da Plataforma)

- **Idade:** 29 anos.
- **Ocupação:** Administrador do sistema.
- **Perfil:** Responsável por acompanhar o funcionamento da plataforma e gerenciar os usuários cadastrados.
- **Objetivos:**
  - Manter a plataforma organizada e segura.
  - Verificar cadastros de estabelecimentos e ONGs.
  - Acompanhar vendas, doações e indicadores de desperdício evitado.
  - Resolver problemas e denúncias.
- **Necessidades:**
  - Painel administrativo.
  - Aprovação, suspensão e bloqueio de cadastros.
  - Relatórios e indicadores.
  - Ferramentas de suporte e monitoramento.
- **Frustrações:** Cadastros falsos, informações incorretas e dificuldade para acompanhar problemas relatados pelos usuários.

---

## 3. Jornada do Usuário

A jornada do usuário representa as principais etapas de interação com o sistema, desde o primeiro acesso até a conclusão de uma ação.

### 3.1 Jornada do Consumidor

| Etapa | Ação do usuário | Resposta do sistema |
|---|---|---|
| 1. Acesso | Acessa o aplicativo. | Apresenta a tela inicial e as opções de cadastro e login. |
| 2. Cadastro | Cria uma conta ou realiza login. | Valida os dados e libera o acesso conforme o perfil. |
| 3. Busca | Pesquisa alimentos disponíveis por localização, categoria ou preço. | Exibe ofertas disponíveis e suas informações. |
| 4. Consulta | Seleciona uma oferta para visualizar os detalhes. | Apresenta preço, desconto, validade, endereço e horário de retirada. |
| 5. Reserva | Escolhe a quantidade desejada e confirma a reserva. | Atualiza a quantidade disponível e registra a reserva. |
| 6. Pagamento | Realiza o pagamento pelo aplicativo. | Processa o pagamento e confirma a transação. |
| 7. Retirada | Apresenta o código QR no estabelecimento. | Permite ao estabelecimento confirmar a retirada. |
| 8. Finalização | Conclui a compra. | Atualiza o histórico da transação. |

**Resultado esperado:** O consumidor consegue adquirir alimentos com 50% de desconto, de maneira simples e organizada.

### 3.2 Jornada do Estabelecimento

| Etapa | Ação do usuário | Resposta do sistema |
|---|---|---|
| 1. Cadastro | Realiza o cadastro do estabelecimento. | Registra os dados para análise do administrador. |
| 2. Aprovação | Aguarda a aprovação do cadastro. | Libera as funcionalidades após a aprovação. |
| 3. Publicação | Cadastra um alimento, informando descrição, quantidade, preço e validade. | Calcula o preço com 50% de desconto e publica a oferta. |
| 4. Acompanhamento | Consulta as reservas realizadas. | Atualiza a quantidade disponível. |
| 5. Retirada | Confere o código QR apresentado pelo consumidor. | Confirma a retirada e registra a venda. |
| 6. Doação | Disponibiliza os alimentos que não foram vendidos para doação. | Registra as informações da doação para consulta pelas instituições. |
| 7. Relatórios | Consulta os resultados das vendas e doações. | Apresenta os registros e indicadores disponíveis. |

**Resultado esperado:** O estabelecimento reduz o desperdício, recupera parte do valor dos produtos e organiza as doações.

### 3.3 Jornada da ONG ou Instituição Social

| Etapa | Ação do usuário | Resposta do sistema |
|---|---|---|
| 1. Cadastro | Informa os dados da instituição, tipos de alimentos aceitos e horários de recebimento. | Registra o cadastro para análise. |
| 2. Aprovação | Aguarda a aprovação do administrador. | Libera o acesso às funcionalidades. |
| 3. Consulta | Acessa as doações disponíveis. | Exibe os alimentos, quantidades, validade e locais. |
| 4. Organização | Identifica uma doação adequada às necessidades da instituição. | Apresenta as informações para organização da retirada. |
| 5. Retirada | Realiza a retirada dos alimentos no estabelecimento. | Registra a confirmação do recebimento. |
| 6. Histórico | Consulta as doações recebidas. | Apresenta os registros disponíveis. |

**Resultado esperado:** A instituição consegue localizar e receber alimentos de maneira mais organizada.

---

## 4. Backlog Estimado

O backlog reúne as principais funcionalidades do sistema, organizadas por prioridade e estimativa de esforço.

As estimativas utilizam **Story Points**, seguindo uma escala simplificada de Fibonacci: 1, 2, 3, 5, 8 e 13 pontos. Os valores representam a complexidade relativa de cada funcionalidade, não a quantidade exata de horas de trabalho.

| ID | Funcionalidade | Requisitos relacionados | Prioridade | Estimativa |
|---|---|---|---|---|
| US01 | Cadastro e login de usuários | RF01 | Must Have | 5 |
| US02 | Cadastro de estabelecimentos | RF02 | Must Have | 3 |
| US03 | Cadastro de ONGs e instituições | RF03 | Should Have | 3 |
| US04 | Controle de acesso por perfil | RF04 | Must Have | 5 |
| US05 | Aprovação e gerenciamento de cadastros | RF05 | Must Have | 5 |
| US06 | Publicação de ofertas de alimentos | RF06 | Must Have | 5 |
| US07 | Aplicação automática de desconto de 50% | RF07 | Must Have | 2 |
| US08 | Edição, pausa e cancelamento de ofertas | RF08 | Should Have | 3 |
| US09 | Atualização automática da quantidade disponível | RF09 | Must Have | 5 |
| US10 | Cadastro de produtos por lote e validade | RF10 | Should Have | 5 |
| US11 | Alertas de produtos próximos do vencimento | RF11 | Could Have | 3 |
| US12 | Busca de ofertas por localização e filtros | RF12 | Must Have | 8 |
| US13 | Visualização de ofertas em lista e mapa | RF13 | Should Have | 5 |
| US14 | Consulta aos detalhes das ofertas | RF14 | Must Have | 3 |
| US15 | Reserva de ofertas | RF15 | Must Have | 5 |
| US16 | Pagamento pelo aplicativo | RF16 | Must Have | 8 |
| US17 | Geração de código QR para retirada | RF17 | Must Have | 3 |
| US18 | Confirmação da retirada pelo estabelecimento | RF18 | Must Have | 3 |
| US19 | Cancelamento de reservas e estorno | RF19 | Should Have | 5 |
| US20 | Notificações de reservas e ofertas | RF20 | Should Have | 5 |
| US21 | Avaliação de estabelecimentos e ofertas | RF21 | Could Have | 3 |
| US22 | Favoritar estabelecimentos | RF22 | Could Have | 2 |

**Observação:** O backlog acima apresenta os requisitos RF01 a RF22 identificados na documentação do projeto. As funcionalidades de doação, relatórios e suporte também fazem parte do escopo geral e devem ser detalhadas conforme os respectivos requisitos funcionais completos.

### Critérios de priorização

- **Must Have:** funcionalidades essenciais para o funcionamento da primeira versão.
- **Should Have:** funcionalidades importantes, mas que podem ser implementadas após as essenciais.
- **Could Have:** funcionalidades complementares, que podem ser desenvolvidas em versões futuras.
- **Won't Have Now:** funcionalidades que não serão desenvolvidas na versão atual.

---

## 5. Rastreabilidade

A rastreabilidade permite relacionar os requisitos funcionais, histórias de usuário, critérios de aceitação e entregas planejadas. Dessa maneira, é possível acompanhar se cada necessidade identificada está contemplada no planejamento do sistema.

### 5.1 Matriz de Rastreabilidade

| Requisito | História de usuário | Critério de aceitação | Entrega planejada |
|---|---|---|---|
| RF01 | US01 — Como usuário, quero criar uma conta e realizar login para acessar o sistema. | O sistema deve permitir cadastro e autenticação com os dados informados. | Tela de cadastro e login. |
| RF02 | US02 — Como estabelecimento, quero cadastrar minha empresa para publicar ofertas. | O cadastro deve solicitar nome, CNPJ, endereço, horário e responsável. | Formulário de cadastro de estabelecimento. |
| RF03 | US03 — Como ONG, quero cadastrar minha instituição para receber doações. | O cadastro deve solicitar tipos de alimentos aceitos, endereço e horário de recebimento. | Formulário de cadastro de instituição. |
| RF04 | US04 — Como administrador, quero controlar os acessos conforme o perfil do usuário. | Cada perfil deve acessar somente as funcionalidades permitidas. | Sistema de controle de permissões. |
| RF05 | US05 — Como administrador, quero aprovar ou bloquear cadastros para manter a segurança da plataforma. | O administrador deve conseguir aprovar, suspender ou bloquear cadastros. | Painel administrativo. |
| RF06 e RF07 | US06 e US07 — Como estabelecimento, quero publicar alimentos com desconto para comercializá-los antes do vencimento. | A oferta deve apresentar as informações do produto e calcular automaticamente o desconto de 50%. | Tela de publicação de ofertas. |
| RF09 | US09 — Como consumidor, quero visualizar a quantidade disponível para evitar reservas de produtos esgotados. | A quantidade deve ser atualizada após cada reserva e a oferta deve ser encerrada quando esgotada. | Controle de disponibilidade. |
| RF12, RF13 e RF14 | US12 e US13 — Como consumidor, quero encontrar ofertas próximas e consultar seus detalhes. | A busca deve permitir filtros e apresentar preço, validade, localização e horário de retirada. | Tela de busca e detalhes das ofertas. |
| RF15 | US15 — Como consumidor, quero reservar uma oferta para garantir a disponibilidade do produto. | O sistema deve registrar a reserva e atualizar a quantidade disponível. | Módulo de reservas. |
| RF16 | US16 — Como consumidor, quero pagar pelo aplicativo para concluir minha compra. | O sistema deve processar o pagamento e apresentar a confirmação da transação. | Integração com gateway de pagamento. |
| RF17 e RF18 | US17 e US18 — Como consumidor e estabelecimento, quero utilizar um código QR para confirmar a retirada. | O código deve identificar a reserva e permitir a confirmação da retirada. | Geração e leitura de QR Code. |
| RF19 e RF20 | US19 e US20 — Como consumidor, quero cancelar reservas e receber notificações sobre minhas compras. | O sistema deve respeitar as regras de cancelamento e enviar notificações previstas. | Módulo de cancelamento e notificações. |

### 5.2 Rastreabilidade dos Requisitos Não Funcionais

| Requisito | Necessidade atendida | Critério de verificação |
|---|---|---|
| RNF01 | Facilidade para publicar ofertas. | Publicação em até 3 telas ou aproximadamente 1 minuto. |
| RNF02 | Rapidez na busca e reserva. | Da busca à reserva em no máximo 3 toques. |
| RNF03 | Acessibilidade da interface. | Verificar contraste, tamanho de fonte e suporte a leitor de tela. |
| RNF04 | Desempenho das telas. | Telas principais carregam em até 3 segundos em conexão 4G. |
| RNF05 | Velocidade da busca. | Resultados apresentados em até 2 segundos. |
| RNF08 | Prevenção de reservas duplicadas. | A mesma unidade não pode ser reservada por dois usuários. |
| RNF11 | Proteção dos dados pessoais. | Verificar conformidade com a LGPD. |
| RNF12 | Segurança das informações. | Utilizar HTTPS/TLS e armazenamento seguro de senhas com hash. |
| RNF13 | Segurança dos pagamentos. | Não armazenar dados completos de cartão e utilizar gateway certificado. |
| RNF19 | Segurança alimentar. | Toda oferta deve apresentar validade e aviso sobre a condição própria para consumo. |
| RNF20 | Auditoria e rastreabilidade. | Manter registros auditáveis das vendas e doações pelo período legal exigido. |
| RNF22 | Integrações externas. | Verificar integração com serviços de pagamento, mapas e notificações push. |

### 5.3 Critérios gerais de conclusão

Uma funcionalidade será considerada concluída quando:

1. Atender ao requisito funcional relacionado.
2. Cumprir os critérios de aceitação definidos.
3. Apresentar funcionamento adequado nos testes realizados.
4. Ter sua documentação atualizada.
5. Estar vinculada ao requisito correspondente no controle de tarefas do projeto.

### 5.4 Relação com as entregas do projeto

As entregas devem ser identificadas pelos mesmos códigos utilizados nos requisitos e nas histórias de usuário. Essa prática facilita a identificação da funcionalidade implementada e permite verificar quais requisitos ainda precisam ser atendidos.

| Entrega | Conteúdo | Itens relacionados |
|---|---|---|
| E01 | Cadastro, login e permissões | RF01, RF02, RF03 e RF04 |
| E02 | Gerenciamento de estabelecimentos e instituições | RF05 |
| E03 | Publicação e gerenciamento de ofertas | RF06, RF07, RF08, RF09, RF10 e RF11 |
| E04 | Busca e consulta de ofertas | RF12, RF13 e RF14 |
| E05 | Reserva e pagamento | RF15, RF16 e RF19 |
| E06 | Retirada e confirmação por QR Code | RF17 e RF18 |
| E07 | Notificações e acompanhamento | RF20, RF21 e RF22 |
| E08 | Segurança, auditoria e qualidade | Requisitos não funcionais aplicáveis |

---

## Alunos responáveis
---
João Pedro Pimentel de Freitas,
Nicolle da Silva Coelho,
Victor Gabriel Madeiro Brito Marques

