# TG4 — Modelos de Interação com Aplicação de Padrões GRASP

---

## 1. Identificação do Caso de Uso Principal

Fizemos com o **UC03 — Gerar Link de Proposta**, que é o caso de uso mais importante do nosso sistema. Pois é aqui que o freelancer precisa criar uma proposta comercial de forma rápida, sem abrir Word, sem montar PDF na mão, e ainda conseguir enviar um link direto para o cliente aprovar online.

- **Caso de Uso:** UC03 - Gerar Link de Proposta
- **Ator Principal:** Freelancer
- **Resumo do fluxo modelado:** O Freelancer seleciona um cliente já cadastrado, adiciona os serviços que quer incluir no orçamento, e finaliza a proposta. O sistema calcula o total, salva tudo no banco e devolve uma URL pública exclusiva para o Freelancer compartilhar com o cliente.

---

## 2. Diagrama de Sequência de Projeto


O diagrama abaixo mostra a sequência completa do UC03, desde o clique do Freelancer na tela até o momento em que a proposta é salva no banco de dados.
<img width="1541" height="525" alt="image" src="https://github.com/user-attachments/assets/07ce56a1-3a62-4257-b5e5-d99f7917d1f1" />

---

## 3. Aplicação dos Padrões GRASP

---

### 3.1 Padrão Controlador (Controller)

**Onde aplicamos:** Criamos a classe `:ControladorProposta` para ser o intermediário entre a tela e os objetos de domínio.

**Por que fizemos isso:** Quando estávamos discutindo o diagrama, percebemos que se deixássemos a `:TelaProposta` chamar diretamente os métodos de negócio, ela ficaria acumulando responsabilidades que não têm nada a ver com interface. A tela deve só mostrar coisas e capturar cliques quem decide o que fazer com esses eventos é o Controlador.

---

### 3.2 Padrão Especialista na Informação (Information Expert)

**Onde aplicamos:** O método `calcularTotal()` foi atribuído à classe `Proposta`.

**Por que fizemos isso:** No nosso modelo de domínio do TG2, a `Proposta` é a classe que contém todos os `ItemProposta`, e cada item tem o atributo `valorAjustado`. Então quem tem todas as informações para calcular o total? A `Proposta`. Não faz sentido passar esses dados para o Controlador fazer a conta se ele nem deveria ter acesso direto aos itens internos da proposta.

---

### 3.3 Padrão Criador (Creator)

**Onde aplicamos:** A classe `Proposta` é a responsável por instanciar os objetos `Item_Proposta`, representado pelo `<<create>>` no passo 7 do diagrama.

**Por que fizemos isso:** No nosso modelo de domínio, a relação entre `Proposta` e `ItemProposta` é de composição forte um item de proposta literalmente não existe fora de uma proposta. Não tem como ter um `ItemProposta` solto no sistema sem estar vinculado a alguma proposta. No GRASP Creator , nesse caso, a classe que agrega ou contém deve ser a criadora. Deixar o Controlador criar os itens diretamente quebraria essa lógica e aumentaria o acoplamento desnecessariamente.

---

### 3.4 Padrão Fabricação Pura (Pure Fabrication)

**Onde aplicamos:** Criamos a classe `:ArmazenamentoPersistente` exclusivamente para cuidar do salvamento no banco de dados (passo 11 do diagrama).

**Por que fizemos isso:** A primeira ideia era fazer a própria `Proposta` se salvar no banco, mas aí percebemos que isso violaria a coesão dela a `Proposta` é uma classe de domínio comercial, ela não deveria saber nada sobre SQL ou conexões de banco. Se ela fizesse isso, qualquer mudança no banco de dados exigiria mexer na classe `Proposta`, o que é o tipo de problema que o padrão vem resolver. A `ArmazenamentoPersistente` é uma classe que não existe no mundo real do negócio, mas criamos ela por conveniência técnica, e isso mantém a `Proposta` focada apenas nas suas regras comerciais.

---

### 3.5 Alta Coesão e Baixo Acoplamento

**Onde aparece:** É o resultado de todas as decisões acima em conjunto.

**Como vimos isso no nosso projeto:** Quando separamos as responsabilidades dessa forma `:ControladorProposta` coordena o fluxo, `Proposta` conhece suas regras e calcula seus próprios dados, `ArmazenamentoPersistente` cuida da persistência, cada classe termina com um conjunto pequeno e focado de tarefas. Nenhuma classe fica fazendo tudo. E como cada classe depende pouco das outras, temos Baixo Acoplamento. Na prática, isso significa que podemos evoluir o sistema trocar o banco de dados, mudar a interface, adicionar novos tipos de serviço sem precisar reescrever tudo do zero.