**Nome:** Registar no sistema

**Ator Principal:** Utilizadores e Administradores

**Comportamento normal:** 
> 1. O ator ira entrar no sistema
> 2. Seleciona o botão de registo
> 3. Preenche os campos do registo(Email, Username, Password,...)
> 4. O sistema verifica se já existe um ator com o mesmo Email ou Username
> 5. O sistema confirma a realização do registo

**Comportamento alternativo:**
> 4a: O sistema averigua que já existe um ator com esse Username/Email 
> > 1. O ator vai alterar o Username/Email


***


**Nome:** Log-in no sistema

**Ator Principal** Utilizadores e Administradores 

**Comportamento normal:** 
> 1. O ator entra no sistema
> 2. O autor preenche os campos do log-in 
> 3. O sistema verifica se as credenciais estão corretas
> 4. O sistema autoriza o log-in
> 5. O ator entra na sua conta

**Comportamento alternativo:**
> 4a: O sistema não autoriza o log-in
> > 1. O ator insere as credenciais de novo ou altera email/password


***


**Nome:** Criar um Evento no sistema

**Ator Principal** Organizadores

**Comportamento normal:** 
> 1. O ator entra dentro do sistema e entra na pagina de eventos
> 2. O ator clica no botão de criar um novo evento
> 3. O ator devera inserir qual o tipo de evento
> 4. O ator insere a data do evento
> 5. O ator irá inserir onde irá decorrer o evento
> 6. O ator limita o maximo de participantes
> 7. O sistema realizará a verificação dos dados
> 8. O sistema confirma a criação do evento

**Comportamento alternativo:**
> 3a: O tipo de evento inserido já existe a decorrer
> > 1. O sistema irá notificar a existencia do evento a decorrer

> 4a: O evento que está a tentar criar naquela data já existe
> > 1. O sistema irá questionar se quer alterar a data da criação do evento ou se quer cancelar a criação do evento, pois já existe aquele mesmo evento

> 5a: O local onde deseja que o evento ocorra já se encontra ocupado
> > 1. O sistema avisa que o local que deseja para a criação do evento se encontra ocupado e se deseja inserir um novo local ou se deseja cancelar a criação do evento