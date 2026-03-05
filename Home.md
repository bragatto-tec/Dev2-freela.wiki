# 1. Cenário de negócio / Concepção

## O problema ou oportunidade percebida
Profissionais independentes das áreas de tecnologia e design têm enfrentado um super acúmulo de demandas devido ao tempo gasto em partes administrativas nas quais não vão lhe dar retorno. Portanto percebemos que a oportunidade está em tirar a criação manual de propostas comerciais que são elaboradas do zero em ferramentas como Word ou PDF e substituir o controle financeiro bagunçado, que hoje depende de planilhas avulsas e descentralizadas.

## A razão ou justificativa para esta demanda
A gestão comercial manual acaba gerando um problema, atrasa o fechamento de contratos e toma um tempo que o profissional deveria dedicar à execução dos projetos. O desenvolvimento deste sistema se dá pela necessidade de centralizar e automatizar esses detalhes. Uma ferramenta dedicada profissionaliza a apresentação do freelancer ao mercado, vai acelerar o ciclo de aprovação de orçamentos e garantir um controle de contas a receber, a fim de não termos perda de histórico e de informações.

## A descrição sucinta do produto de software que será produzido
O produto será uma aplicação web voltada para a gestão comercial de freelancers, atuando como um CRM(Gestão de Relacionamento com o Cliente) simplificado e um gerador automático de propostas. A plataforma permitirá que o profissional que é o administrador gerencie sua carteira de clientes, configure sua identidade visual e crie orçamentos a partir de templates de serviços pré-cadastrados.

O sistema gerará um link que será somente dele para que o cliente final visualize e aprove a proposta online.Dentro da ferramenta ela oferecerá um painel de desempenho com métricas do negócio e um módulo para o acompanhamento dos status de pagamento de cada projeto.

## Identifique os clientes, usuários e demais envolvidos/impactados com o produto

**Cliente do Sistema:**  
Profissionais autônomos de tecnologia e design que usarão a plataforma para gerenciar seus próprios negócios.

**Usuários do Sistema:**

**Freelancer:**  
Possui controle total da aplicação. É responsável por alimentar os dados, gerar as propostas, analisar o painel de desempenho e atualizar os status financeiros.

**Cliente do Freelancer:**  
Não necessita de cadastro no sistema. Acessa a plataforma exclusivamente através do link gerado pelo administrador para ler o escopo, aprovar o orçamento ou baixar o documento.

**Demais envolvidos:**  
Em uma futura melhoria do projeto será necessário implementarmos Gateways de pagamento e que tenha instituições bancárias. Porém no momento o registro de pagamento é feito de forma manual pelo administrador.

## Identifique os principais critérios de qualidade para o produto

**Usabilidade:**  
Como o sistema visa substituir processos manuais e planilhas, a interface deve ser intuitiva e minimalista, permitindo que o freelancer não tenha dificuldades dentro da plataforma.

**Confiabilidade e Desempenho:**  
A geração do link da proposta e a exportação em PDF devem ter tempo de resposta rápido. A URL gerada para o cliente final deve estar altamente disponível, garantindo que o cliente consiga acessar o orçamento a qualquer momento sem falhas.

**Segurança:**  
Os links gerados devem possuir identificadores únicos não sequenciais, garantindo que um cliente não consiga acessar a proposta de outro alterando apenas um número na URL.