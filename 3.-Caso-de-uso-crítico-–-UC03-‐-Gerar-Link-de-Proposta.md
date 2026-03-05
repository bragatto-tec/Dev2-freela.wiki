## Caso de uso crítico – UC03 - Gerar Link de Proposta

**Caso de Uso:** UC03 - Gerar Link de Proposta  

**Ator Principal:** Freelancer  

**Atores de Suporte:** Nenhum neste fluxo.

**Resumo:**  
Composição ágil de uma proposta comercial unindo cliente e serviços, resultando na geração automática de uma URL pública exclusiva para envio.

---

### Pré-condições

1. Freelancer deve estar autenticado no sistema.
2. O Cliente destino já deve estar cadastrado no sistema (UC01).
3. As configurações de perfil (UC06) devem estar preenchidas para compor o cabeçalho da proposta.

---

### Pós-condições

1. A "Proposta" é salva no banco de dados vinculada ao cliente.
2. Uma URL pública e criptografada é gerada e ativada.
3. O status da proposta é definido como "Aguardando Aprovação".

---

### Fluxo Principal

1. Freelancer: Solicita a criação de uma nova proposta.
2. Sistema: Apresenta o formulário de criação de proposta.
3. Freelancer: Informa os dados de pesquisa do Cliente.
4. Sistema: Retorna o Cliente correspondente e o vincula à proposta atual.
5. Freelancer: Adiciona os Templates de Serviços desejados, altera os valores se necessário e informa a data de validade.
6. Sistema: Atualiza o resumo da proposta exibindo o valor total consolidado.
7. Freelancer: Confirma a ação de "Gerar Link".
8. Sistema: Valida a obrigatoriedade dos dados e registra a proposta no banco de dados com o status "Aguardando Aprovação".
9. Sistema: Gera e exibe a URL pública exclusiva da proposta, disponibilizando a opção de cópia.

---

### Fluxos Alternativos e de Exceção

**Cliente não encontrado (Fluxo Alternativo - Cadastro Rápido)**

1. Freelancer: Aciona a opção de "Novo Cliente".
2. Sistema: Apresenta um formulário simplificado sobreposto.
3. Freelancer: Preenche os dados básicos e confirma.
4. Sistema: Salva o novo registro no banco de dados.
5. Sistema: Retorna o fluxo para o Passo 5 do fluxo principal.

---

**Cliente não selecionado (Fluxo de Exceção)**

1. Sistema: Detecta a ausência do cliente.
2. Sistema: Interrompe a geração, emite a mensagem "Selecione um cliente para continuar".
3. Freelancer: Seleciona o cliente.

---

**Nenhum serviço adicionado (Fluxo de Exceção)**

1. Sistema: Detecta a ausência de serviços.
2. Sistema: Interrompe a geração, emite a mensagem "Adicione pelo menos um serviço para continuar".
3. Freelancer: Adiciona ao menos um serviço.