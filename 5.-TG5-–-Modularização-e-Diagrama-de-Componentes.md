<html>
<body>
<!--StartFragment--><html><head></head><body><h1>TG5 – Modularização e Diagrama de Componentes</h1>
<h2>1. Visão de Alto Nível do Sistema</h2>
<img width="660" height="558" alt="U9nzayzEma0GnkzzYWaNuG0QZuGGf0JIH1Aq4YzSndOa3TlTPdSnujjuuW6CJz0NSxPGA7_igUtCRxxzPcOxC1QrNQV2iuaL1AC4bnfJX9Z0Lscc94bBfWl-ynJ6caYWZ4XxdbabCaD68Ignq6vOWRNkFUyGX4R00leT8u9NUbl8vbWhZiWORc4Uj1g0Xf_LWWbfab62iT8BoJvcMc" src="https://github.com/user-attachments/assets/04fc7f5a-c3e5-4cce-bf7b-62b90a7e8b60" />
<h2>2. Descrição dos Componentes e Motivo das Conexões</h2>
<p>De acordo com as boas práticas de projeto de software (padrões GRASP e SOLID), cada componente foi projetado para ter <strong>uma única razão para mudar</strong> (SRP). As interfaces nomeadas entre os componentes evidenciam a aplicação do <strong>Princípio da Inversão de Dependência (DIP)</strong>: os módulos de negócio dependem de abstrações, não de implementações concretas.</p>
<h3>2.1 Interface Web (Frontend / UI)</h3>
<p><strong>O que é:</strong> camada de apresentação com a qual o ator <em>Freelancer</em> interage (telas, botões, formulários).</p>
<p><strong>Motivo das conexões:</strong> a Interface se conecta via dependência de uso <code>&lt;&lt;use&gt;&gt;</code> aos componentes de Gerenciamento de Propostas, Clientes e Catálogo de Serviços para enviar comandos do usuário (ex.: "Criar Cliente", "Adicionar Item ao Orçamento"). Ela <strong>não</strong> se conecta diretamente ao banco de dados, respeitando a separação de interesses e o padrão <strong>Controlador</strong> (GRASP).</p>
<hr>
<h3>2.2 Gerenciador de Propostas</h3>
<p><strong>O que é:</strong> núcleo comercial do sistema. Responsável por orquestrar a criação, o cálculo e a validação das propostas.</p>
<p><strong>Motivo das conexões:</strong></p>

Interface | Componente Alvo | Justificativa
-- | -- | --
ICliente | Gerenciador de Clientes | Para gerar uma proposta é necessário consultar os dados cadastrais do cliente selecionado.
ITemplate | Catálogo de Serviços | Busca as informações padrão do serviço (escopo base e valor) para compor os itens do orçamento.
IPagamento | Módulo Financeiro | Ao marcar uma proposta como Aprovada, aciona o financeiro para gerar o registro de cobrança.
IArmazenamento | SGBD | Persiste e recupera os dados das propostas.


<hr>
<h3>2.3 Gerenciador de Clientes</h3>
<p><strong>O que é:</strong> módulo de cadastro e manutenção da carteira de clientes.</p>
<p><strong>Motivo da separação:</strong> foi isolado do Gerenciador de Propostas para evitar um objeto com baixa coesão ("God Object"), permitindo que a carteira de clientes evolua de forma independente por exemplo, a adição de campos de perfil ou integração com CRM externo não impacta a lógica de propostas.</p>
<p><strong>Conexão com SGBD</strong> (<code>IArmazenamento</code>): delega a persistência dos dados de clientes ao banco de dados por meio de interface abstrata.</p>
<hr>
<h3>2.4 Catálogo de Serviços</h3>
<p><strong>O que é:</strong> módulo que gerencia a vitrine de serviços que o freelancer oferece (tipos, escopos e valores base).</p>
<p><strong>Motivo da separação:</strong> separado do Gerenciador de Propostas pelo mesmo princípio de alta coesão o portfólio de serviços pode ser atualizado ou expandido sem afetar a lógica de orçamentação.</p>
<p><strong>Conexão com SGBD</strong> (<code>IArmazenamento</code>): persiste os templates de serviços no banco de dados.</p>
<hr>
<h3>2.5 Módulo Financeiro</h3>
<p><strong>O que é:</strong> componente isolado responsável por gerir o fluxo de pagamentos e o faturamento das propostas aprovadas.</p>
<p><strong>Motivo das conexões:</strong> fornece a interface <code>IPagamento</code> ao Gerenciador de Propostas e utiliza <code>IArmazenamento</code> para registrar e consultar os status de quitação no SGBD.</p>
<hr>
<h3>2.6 SGBD (MySQL)</h3>
<p><strong>O que é:</strong> camada de persistência física do sistema.</p>
<p><strong>Motivo das conexões:</strong> todos os componentes de negócio (Propostas, Clientes, Catálogo e Financeiro) se conectam ao SGBD exclusivamente por meio da interface abstrata <code>IArmazenamento</code>. Isso reflete a aplicação do padrão <strong>Fabricação Pura</strong> (GRASP) e do <strong>DIP</strong> (SOLID): a lógica de negócio delega a responsabilidade de salvamento a um módulo especializado, sem criar acoplamento com a tecnologia de banco de dados concreta — facilitando, por exemplo, uma futura migração de MySQL para PostgreSQL sem alterar os demais componentes.</p></body></html><!--EndFragment-->
</body>
## 1. Visão de Alto Nível do Sistema

Para garantir que o **CRM para Freelancers** seja tolerante a mudanças e fácil de manter, aplicamos os conceitos de modularização e os princípios SOLID especialmente o *Single Responsibility Principle (SRP)* e o *Dependency Inversion Principle (DIP)*. O sistema foi dividido em componentes lógicos de alto nível que se comunicam por meio de interfaces (notação *Ball-and-Socket*), garantindo baixo acoplamento.

### Diagrama de Componentes

```plantuml
@startuml
title Diagrama de Componentes: CRM Freelancer

skinparam componentStyle uml2

component "Interface Web\n(Frontend / UI)" as UI
component "Gerenciador\nde Propostas" as GestaoProposta
component "Gerenciador\nde Clientes" as GestaoCliente
component "Catálogo\nde Serviços" as Catalogo
component "Módulo\nFinanceiro" as Financeiro
component "SGBD\n(MySQL)" as SGBD

' Interações da UI
UI ..> GestaoProposta : <<use>>
UI ..> GestaoCliente  : <<use>>
UI ..> Catalogo       : <<use>>

' Conexões entre componentes (Ball-and-Socket)
GestaoProposta -(0- GestaoCliente : ICliente
GestaoProposta -(0- Catalogo      : ITemplate
GestaoProposta -(0- Financeiro    : IPagamento

' Conexões com o Banco de Dados
GestaoProposta -(0- SGBD : IArmazenamento
GestaoCliente  -(0- SGBD : IArmazenamento
Catalogo       -(0- SGBD : IArmazenamento
Financeiro     -(0- SGBD : IArmazenamento
@enduml
```

> **Nota:** caso o repositório não renderize PlantUML nativamente, utilize [[PlantUML.com](https://www.plantuml.com/plantuml/uml/)](https://www.plantuml.com/plantuml/uml/) para gerar a imagem e faça o upload no lugar do bloco acima.

---

## 2. Descrição dos Componentes e Motivo das Conexões

De acordo com as boas práticas de projeto de software (padrões GRASP e SOLID), cada componente foi projetado para ter **uma única razão para mudar** (SRP). As interfaces nomeadas entre os componentes evidenciam a aplicação do **Princípio da Inversão de Dependência (DIP)**: os módulos de negócio dependem de abstrações, não de implementações concretas.

### 2.1 Interface Web (Frontend / UI)

**O que é:** camada de apresentação com a qual o ator *Freelancer* interage (telas, botões, formulários).

**Motivo das conexões:** a Interface se conecta — via dependência de uso `<<use>>` — aos componentes de Gerenciamento de Propostas, Clientes e Catálogo de Serviços para enviar comandos do usuário (ex.: "Criar Cliente", "Adicionar Item ao Orçamento"). Ela **não** se conecta diretamente ao banco de dados, respeitando a separação de interesses e o padrão **Controlador** (GRASP).

---

### 2.2 Gerenciador de Propostas

**O que é:** núcleo comercial do sistema. Responsável por orquestrar a criação, o cálculo e a validação das propostas.

**Motivo das conexões:**

| Interface | Componente Alvo | Justificativa |
|-----------|----------------|---------------|
| `ICliente` | Gerenciador de Clientes | Para gerar uma proposta é necessário consultar os dados cadastrais do cliente selecionado. |
| `ITemplate` | Catálogo de Serviços | Busca as informações padrão do serviço (escopo base e valor) para compor os itens do orçamento. |
| `IPagamento` | Módulo Financeiro | Ao marcar uma proposta como *Aprovada*, aciona o financeiro para gerar o registro de cobrança. |
| `IArmazenamento` | SGBD | Persiste e recupera os dados das propostas. |

---

### 2.3 Gerenciador de Clientes

**O que é:** módulo de cadastro e manutenção da carteira de clientes (operações CRUD).

**Motivo da separação:** foi isolado do Gerenciador de Propostas para evitar um objeto com baixa coesão ("God Object"), permitindo que a carteira de clientes evolua de forma independente — por exemplo, a adição de campos de perfil ou integração com CRM externo não impacta a lógica de propostas.

**Conexão com SGBD** (`IArmazenamento`): delega a persistência dos dados de clientes ao banco de dados por meio de interface abstrata.

---

### 2.4 Catálogo de Serviços

**O que é:** módulo que gerencia a vitrine de serviços que o freelancer oferece (tipos, escopos e valores base).

**Motivo da separação:** separado do Gerenciador de Propostas pelo mesmo princípio de alta coesão — o portfólio de serviços pode ser atualizado ou expandido sem afetar a lógica de orçamentação.

**Conexão com SGBD** (`IArmazenamento`): persiste os templates de serviços no banco de dados.

---

### 2.5 Módulo Financeiro

**O que é:** componente isolado responsável por gerir o fluxo de pagamentos e o faturamento das propostas aprovadas.

**Motivo das conexões:** fornece a interface `IPagamento` ao Gerenciador de Propostas e utiliza `IArmazenamento` para registrar e consultar os status de quitação no SGBD.

---

### 2.6 SGBD (MySQL)

**O que é:** camada de persistência física do sistema.

**Motivo das conexões:** todos os componentes de negócio (Propostas, Clientes, Catálogo e Financeiro) se conectam ao SGBD exclusivamente por meio da interface abstrata `IArmazenamento`. Isso reflete a aplicação do padrão **Fabricação Pura** (GRASP) e do **DIP** (SOLID): a lógica de negócio delega a responsabilidade de salvamento a um módulo especializado, sem criar acoplamento com a tecnologia de banco de dados concreta — facilitando, por exemplo, uma futura migração de MySQL para PostgreSQL sem alterar os demais componentes.<html>
<body>
<!--StartFragment--><html><head></head><body><h1>TG5 – Modularização e Diagrama de Componentes</h1>
<h2>1. Visão de Alto Nível do Sistema</h2>
<p>Para garantir que o <strong>CRM para Freelancers</strong> seja tolerante a mudanças e fácil de manter, aplicamos os conceitos de modularização e os princípios SOLID — especialmente o <em>Single Responsibility Principle (SRP)</em> e o <em>Dependency Inversion Principle (DIP)</em>. O sistema foi dividido em componentes lógicos de alto nível que se comunicam por meio de interfaces (notação <em>Ball-and-Socket</em>), garantindo baixo acoplamento.</p>
<h3>Diagrama de Componentes</h3>
<pre><code class="language-plantuml">@startuml
title Diagrama de Componentes: CRM Freelancer

skinparam componentStyle uml2

component "Interface Web\n(Frontend / UI)" as UI
component "Gerenciador\nde Propostas" as GestaoProposta
component "Gerenciador\nde Clientes" as GestaoCliente
component "Catálogo\nde Serviços" as Catalogo
component "Módulo\nFinanceiro" as Financeiro
component "SGBD\n(MySQL)" as SGBD

' Interações da UI
UI ..&gt; GestaoProposta : &lt;&lt;use&gt;&gt;
UI ..&gt; GestaoCliente  : &lt;&lt;use&gt;&gt;
UI ..&gt; Catalogo       : &lt;&lt;use&gt;&gt;

' Conexões entre componentes (Ball-and-Socket)
GestaoProposta -(0- GestaoCliente : ICliente
GestaoProposta -(0- Catalogo      : ITemplate
GestaoProposta -(0- Financeiro    : IPagamento

' Conexões com o Banco de Dados
GestaoProposta -(0- SGBD : IArmazenamento
GestaoCliente  -(0- SGBD : IArmazenamento
Catalogo       -(0- SGBD : IArmazenamento
Financeiro     -(0- SGBD : IArmazenamento
@enduml
</code></pre>
<blockquote>
<p><strong>Nota:</strong> caso o repositório não renderize PlantUML nativamente, utilize <a href="https://www.plantuml.com/plantuml/uml/">PlantUML.com</a> para gerar a imagem e faça o upload no lugar do bloco acima.</p>
</blockquote>
<hr>
<h2>2. Descrição dos Componentes e Motivo das Conexões</h2>
<p>De acordo com as boas práticas de projeto de software (padrões GRASP e SOLID), cada componente foi projetado para ter <strong>uma única razão para mudar</strong> (SRP). As interfaces nomeadas entre os componentes evidenciam a aplicação do <strong>Princípio da Inversão de Dependência (DIP)</strong>: os módulos de negócio dependem de abstrações, não de implementações concretas.</p>
<h3>2.1 Interface Web (Frontend / UI)</h3>
<p><strong>O que é:</strong> camada de apresentação com a qual o ator <em>Freelancer</em> interage (telas, botões, formulários).</p>
<p><strong>Motivo das conexões:</strong> a Interface se conecta — via dependência de uso <code>&lt;&lt;use&gt;&gt;</code> — aos componentes de Gerenciamento de Propostas, Clientes e Catálogo de Serviços para enviar comandos do usuário (ex.: "Criar Cliente", "Adicionar Item ao Orçamento"). Ela <strong>não</strong> se conecta diretamente ao banco de dados, respeitando a separação de interesses e o padrão <strong>Controlador</strong> (GRASP).</p>
<hr>
<h3>2.2 Gerenciador de Propostas</h3>
<p><strong>O que é:</strong> núcleo comercial do sistema. Responsável por orquestrar a criação, o cálculo e a validação das propostas.</p>
<p><strong>Motivo das conexões:</strong></p>

Interface | Componente Alvo | Justificativa
-- | -- | --
ICliente | Gerenciador de Clientes | Para gerar uma proposta é necessário consultar os dados cadastrais do cliente selecionado.
ITemplate | Catálogo de Serviços | Busca as informações padrão do serviço (escopo base e valor) para compor os itens do orçamento.
IPagamento | Módulo Financeiro | Ao marcar uma proposta como Aprovada, aciona o financeiro para gerar o registro de cobrança.
IArmazenamento | SGBD | Persiste e recupera os dados das propostas.


<hr>
<h3>2.3 Gerenciador de Clientes</h3>
<p><strong>O que é:</strong> módulo de cadastro e manutenção da carteira de clientes (operações CRUD).</p>
<p><strong>Motivo da separação:</strong> foi isolado do Gerenciador de Propostas para evitar um objeto com baixa coesão ("God Object"), permitindo que a carteira de clientes evolua de forma independente — por exemplo, a adição de campos de perfil ou integração com CRM externo não impacta a lógica de propostas.</p>
<p><strong>Conexão com SGBD</strong> (<code>IArmazenamento</code>): delega a persistência dos dados de clientes ao banco de dados por meio de interface abstrata.</p>
<hr>
<h3>2.4 Catálogo de Serviços</h3>
<p><strong>O que é:</strong> módulo que gerencia a vitrine de serviços que o freelancer oferece (tipos, escopos e valores base).</p>
<p><strong>Motivo da separação:</strong> separado do Gerenciador de Propostas pelo mesmo princípio de alta coesão — o portfólio de serviços pode ser atualizado ou expandido sem afetar a lógica de orçamentação.</p>
<p><strong>Conexão com SGBD</strong> (<code>IArmazenamento</code>): persiste os templates de serviços no banco de dados.</p>
<hr>
<h3>2.5 Módulo Financeiro</h3>
<p><strong>O que é:</strong> componente isolado responsável por gerir o fluxo de pagamentos e o faturamento das propostas aprovadas.</p>
<p><strong>Motivo das conexões:</strong> fornece a interface <code>IPagamento</code> ao Gerenciador de Propostas e utiliza <code>IArmazenamento</code> para registrar e consultar os status de quitação no SGBD.</p>
<hr>
<h3>2.6 SGBD (MySQL)</h3>
<p><strong>O que é:</strong> camada de persistência física do sistema.</p>
<p><strong>Motivo das conexões:</strong> todos os componentes de negócio (Propostas, Clientes, Catálogo e Financeiro) se conectam ao SGBD exclusivamente por meio da interface abstrata <code>IArmazenamento</code>. Isso reflete a aplicação do padrão <strong>Fabricação Pura</strong> (GRASP) e do <strong>DIP</strong> (SOLID): a lógica de negócio delega a responsabilidade de salvamento a um módulo especializado, sem criar acoplamento com a tecnologia de banco de dados concreta — facilitando, por exemplo, uma futura migração de MySQL para PostgreSQL sem alterar os demais componentes.</p></body></html><!--EndFragment-->
</body>
</html># TG5 – Modularização e Diagrama de Componentes

## 1. Visão de Alto Nível do Sistema

Para garantir que o **CRM para Freelancers** seja tolerante a mudanças e fácil de manter, aplicamos os conceitos de modularização e os princípios SOLID — especialmente o *Single Responsibility Principle (SRP)* e o *Dependency Inversion Principle (DIP)*. O sistema foi dividido em componentes lógicos de alto nível que se comunicam por meio de interfaces (notação *Ball-and-Socket*), garantindo baixo acoplamento.

### Diagrama de Componentes

```plantuml
@startuml
title Diagrama de Componentes: CRM Freelancer

skinparam componentStyle uml2

component "Interface Web\n(Frontend / UI)" as UI
component "Gerenciador\nde Propostas" as GestaoProposta
component "Gerenciador\nde Clientes" as GestaoCliente
component "Catálogo\nde Serviços" as Catalogo
component "Módulo\nFinanceiro" as Financeiro
component "SGBD\n(MySQL)" as SGBD

' Interações da UI
UI ..> GestaoProposta : <<use>>
UI ..> GestaoCliente  : <<use>>
UI ..> Catalogo       : <<use>>

' Conexões entre componentes (Ball-and-Socket)
GestaoProposta -(0- GestaoCliente : ICliente
GestaoProposta -(0- Catalogo      : ITemplate
GestaoProposta -(0- Financeiro    : IPagamento

' Conexões com o Banco de Dados
GestaoProposta -(0- SGBD : IArmazenamento
GestaoCliente  -(0- SGBD : IArmazenamento
Catalogo       -(0- SGBD : IArmazenamento
Financeiro     -(0- SGBD : IArmazenamento
@enduml
```

> **Nota:** caso o repositório não renderize PlantUML nativamente, utilize [[PlantUML.com](https://www.plantuml.com/plantuml/uml/)](https://www.plantuml.com/plantuml/uml/) para gerar a imagem e faça o upload no lugar do bloco acima.

---

## 2. Descrição dos Componentes e Motivo das Conexões

De acordo com as boas práticas de projeto de software (padrões GRASP e SOLID), cada componente foi projetado para ter **uma única razão para mudar** (SRP). As interfaces nomeadas entre os componentes evidenciam a aplicação do **Princípio da Inversão de Dependência (DIP)**: os módulos de negócio dependem de abstrações, não de implementações concretas.

### 2.1 Interface Web (Frontend / UI)

**O que é:** camada de apresentação com a qual o ator *Freelancer* interage (telas, botões, formulários).

**Motivo das conexões:** a Interface se conecta — via dependência de uso `<<use>>` — aos componentes de Gerenciamento de Propostas, Clientes e Catálogo de Serviços para enviar comandos do usuário (ex.: "Criar Cliente", "Adicionar Item ao Orçamento"). Ela **não** se conecta diretamente ao banco de dados, respeitando a separação de interesses e o padrão **Controlador** (GRASP).

---

### 2.2 Gerenciador de Propostas

**O que é:** núcleo comercial do sistema. Responsável por orquestrar a criação, o cálculo e a validação das propostas.

**Motivo das conexões:**

| Interface | Componente Alvo | Justificativa |
|-----------|----------------|---------------|
| `ICliente` | Gerenciador de Clientes | Para gerar uma proposta é necessário consultar os dados cadastrais do cliente selecionado. |
| `ITemplate` | Catálogo de Serviços | Busca as informações padrão do serviço (escopo base e valor) para compor os itens do orçamento. |
| `IPagamento` | Módulo Financeiro | Ao marcar uma proposta como *Aprovada*, aciona o financeiro para gerar o registro de cobrança. |
| `IArmazenamento` | SGBD | Persiste e recupera os dados das propostas. |

---

### 2.3 Gerenciador de Clientes

**O que é:** módulo de cadastro e manutenção da carteira de clientes (operações CRUD).

**Motivo da separação:** foi isolado do Gerenciador de Propostas para evitar um objeto com baixa coesão ("God Object"), permitindo que a carteira de clientes evolua de forma independente — por exemplo, a adição de campos de perfil ou integração com CRM externo não impacta a lógica de propostas.

**Conexão com SGBD** (`IArmazenamento`): delega a persistência dos dados de clientes ao banco de dados por meio de interface abstrata.

---

### 2.4 Catálogo de Serviços

**O que é:** módulo que gerencia a vitrine de serviços que o freelancer oferece (tipos, escopos e valores base).

**Motivo da separação:** separado do Gerenciador de Propostas pelo mesmo princípio de alta coesão — o portfólio de serviços pode ser atualizado ou expandido sem afetar a lógica de orçamentação.

**Conexão com SGBD** (`IArmazenamento`): persiste os templates de serviços no banco de dados.

---

### 2.5 Módulo Financeiro

**O que é:** componente isolado responsável por gerir o fluxo de pagamentos e o faturamento das propostas aprovadas.

**Motivo das conexões:** fornece a interface `IPagamento` ao Gerenciador de Propostas e utiliza `IArmazenamento` para registrar e consultar os status de quitação no SGBD.

---

### 2.6 SGBD (MySQL)

**O que é:** camada de persistência física do sistema.

**Motivo das conexões:** todos os componentes de negócio (Propostas, Clientes, Catálogo e Financeiro) se conectam ao SGBD exclusivamente por meio da interface abstrata `IArmazenamento`. Isso reflete a aplicação do padrão **Fabricação Pura** (GRASP) e do **DIP** (SOLID): a lógica de negócio delega a responsabilidade de salvamento a um módulo especializado, sem criar acoplamento com a tecnologia de banco de dados concreta — facilitando, por exemplo, uma futura migração de MySQL para PostgreSQL sem alterar os demais componentes.