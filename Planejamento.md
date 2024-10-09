# Atividades do Planejamento do Projeto

## Histórias de Usuário
ID | Descrição de Histórias
-- | --
H1 | Como técnico hospitalar, eu posso fazer o   upload dos exames, laudos e imagens médicas na plataforma.
H2 | Como técnico hospitalar, eu posso buscar os   pacientes pelo CPF, para associar os exames respectivos do paciente.
H3 | Como paciente, eu gostaria de acessar meu   histórico de exames, para visualizar minhas imagens e laudos.
H4 | Como técnico hospitalar, eu gostaria de poder   registrar os dados de pacientes e médicos.
H5 | Como médico, eu gostaria de ter acesso aos   registros médicos de meus pacientes.
H6 | Como técnico hospitalar, eu preciso   verificar, atualizar e corrigir possíveis erros nos dados de usuários.
H7 | Como médico, eu gostaria de fazer   um diagnóstico com base nos arquivos de imagens consultados.

## Critério de Aceite das Histórias
H1 | 
-- |
O Técnico se autentica   como funcionário responsável pelo gerenciamento da plataforma.
O Técnico Hospitalar   acessa o Sistema e vai à sessão de upload de arquivos médicos.
O Técnico Hospitalar   seleciona a imagem desejada para realizar o upload dela.
O Sistema processa a   imagem e a criptografa.
O Sistema armazena   a imagem na nuvem da Azure.
O Sistema não   obtendo sucesso no carregamento de imagem, é notificado o problema.

H2 | 
-- |
O Técnico se autentica   como funcionário responsável pelo gerenciamento da plataforma.
O Sistema dá acesso   às seções de atribuição por CPF e o Técnico entra na seção de busca e   associação de arquivos de pacientes.
O Técnico informa o   CPF do paciente.
O Sistema encontra o   paciente retornando: nome, idade, telefone e convênio. E solicita a imagem para   associar.
O Técnico seleciona   o arquivo e confirma seu acesso.
O Sistema avalia a   veracidade das informações e, caso sejam verossímeis, entrega ao Paciente uma   chave de acesso única e temporária.
O Sistema associa a   imagem ao Paciente especificado.
O sistema não   encontrando o paciente informa que o paciente não existe.

H3 | 
-- |
O Paciente acessa a   sessão de histórico de arquivos médicos do sistema.
O Sistema solicita a   chave de acesso única e temporária fornecida durante a associação do exame.
O Paciente insere o   código da chave de acesso.
O Sistema valida a   chave de acesso, verificando sua autenticidade e prazo de validade.
O Sistema exibe os   exames médicos e laudos relacionados ao paciente após a validação.
O Paciente pode   visualizar os arquivos, baixar ou compartilhar via link seguro.
O Sistema, ao não   validar a chave de acesso, bloqueia temporariamente o acesso do paciente e   informa o erro.
O Sistema registra o   acesso ao histórico no log de auditoria.

H4 | 
-- |
O Técnico se autentica   como funcionário responsável pelo gerenciamento da plataforma.
O Técnico acessa a   sessão de cadastro de pacientes e médicos no sistema.
O Técnico insere os   dados do paciente (nome, CPF, idade, convênio) ou do médico (nome, CRM,   especialidade).
O Sistema valida os   dados obrigatórios, como o formato do CPF e do CRM, e confirma o   preenchimento correto.
O Sistema realiza o   registro dos dados no banco de dados e confirma o sucesso da operação.
O Sistema gera uma   notificação de erro caso algum dado obrigatório esteja ausente ou inválido.
O Sistema registra   as alterações e o responsável pelo cadastro no log de auditoria.

H5 | 
-- |
O Médico se autentica   como profissional autorizado, realizando login na plataforma.
O Sistema valida as   credenciais do Médico e seu vínculo com a instituição de saúde.
O Médico acessa a   sessão de registros médicos de pacientes.
O Médico insere o   identificador do paciente (CPF, nome ou número do prontuário) para buscar   seus registros médicos.
O Sistema retorna os   registros médicos do paciente (exames, laudos, imagens) associados ao médico   ou à instituição.
O Sistema registra   todos os acessos e alterações nos dados do OpenMRS no log de auditoria da   plataforma.
O Médico pode   visualizar, baixar ou compartilhar os registros de forma segura, via link   criptografado, se permitido pela política da instituição.
O Sistema verifica   as permissões de acesso do Médico, garantindo que apenas pacientes vinculados   ao profissional sejam exibidos.
O Sistema registra   todos os acessos e visualizações de registros médicos no log de auditoria.
O Sistema notifica o   Médico caso o paciente solicitado não seja encontrado ou o médico não tenha   permissões suficientes para acessar os registros.

H6 | 
-- |
O Técnico se autentica   como funcionário responsável pelo gerenciamento da plataforma.
O Técnico acessa a   sessão de gerenciamento de dados de usuários (pacientes e médicos).
O Técnico pode   buscar usuários pelo CPF, nome ou CRM e visualizar seus dados.
O Sistema permite ao   Técnico atualizar os dados incorretos (ex.: erro no CPF ou convênio).
O Sistema valida as   atualizações realizadas, confirmando a correção dos campos obrigatórios.
O Sistema armazena   as atualizações no banco de dados e confirma o sucesso da operação.
O Sistema gera uma   notificação de erro caso as alterações não sejam salvas com sucesso.
O Sistema registra   as modificações e o responsável pela correção no log de auditoria.

H7 | 
-- |
O Médico se autentica   como profissional autorizado, realizando login na plataforma.
O Sistema valida as   credenciais do Médico e seu vínculo com a instituição de saúde.
O Médico acessa a   sessão de registros médicos de pacientes.
O Médico busca os   registros médicos do paciente (CPF, nome ou número do prontuário).
O Sistema retorna os   registros médicos do paciente, incluindo imagens.
O Médico seleciona e   visualiza as imagens.
O Médico insere suas   observações e confirma o diagnóstico.
O Sistema salva o   diagnóstico no prontuário do paciente.
O Sistema envia uma   notificação ao paciente sobre a atualização de observação médica sobre a   imagem.

## Requisitos Não Funcionais

ID | Descrição
-- | --
RNF1 | Detecção de intrusão   a partir do carregamento das imagens médicas.
RNF2 | Disponibilidade   integral (24x7) da plataforma.
RNF3 | Confiabilidade do   conteúdo das imagens médicas na plataforma.
RNF4 | Criptografia das   imagens médicas carregadas na plataforma, ao padrão de chaves AES, garantindo   privacidade dos dados.
RNF5 | Integração com o   sistema OpenMRS.
RNF6 | Integração com o   serviço de nuvem da Azure.

# Backlog Inicial do Projeto
ID | Descrição de Histórias | Funcionalidades | Priorização
-- | -- | -- | --
H1 | Como técnico   hospitalar, eu posso fazer o upload dos exames, laudos e imagens médicas na   plataforma. | Fazer upload na   nuvem. | Muito Alta.
H2 | Como técnico   hospitalar, eu posso buscar os pacientes pelo CPF, para associar os exames   respectivos do paciente. | Buscar paciente e   médico. | Muito Alta.
H3 | Como paciente, eu   gostaria de acessar meu histórico de exames, para visualizar minhas imagens e   laudos. | Visualizar exames. | Alta.
H4 | Como técnico   hospitalar, eu gostaria de poder registrar os dados de pacientes e médicos. | Registrar dados   médicos. | Alta.
H5 | Como médico, eu   gostaria de ter acesso aos registros médicos de meus pacientes. | Visualizar dados   médicos. | Muito Alta.
H6 | Como técnico   hospitalar, eu preciso verificar, atualizar e corrigir possíveis erros nos   dados de usuários. | Atualizar usuários. | Média.
H7 | Como médico, eu   gostaria de fazer um diagnóstico com base nos arquivos de imagens   consultados. | Fazer um   diagnóstico. | Média.

## Estimativa de Complexidade: Métrica Pontos por Casos de Uso – PUC
![casos_de_uso](https://github.com/user-attachments/assets/518de420-21d9-4a92-9289-98c271d2491c)

  | Tipo de interação | Regras de negócio | Entidades | Tipos de manipulação | Total PNAs | Coeficiente | PA | DA | PUC
-- | -- | -- | -- | -- | -- | -- | -- | -- | --
UC   01: Cadastrar Médico e Paciente | 5   (3 + 2) | 1 | 2 | 2 | 10 | 0,5 | 5 | 30 | 4,17
UC 02:   Fazer Upload de Exame Médico | 5   (3 + 2) | 1 | 1 | 2 | 9 | 0,5 | 4,5 | 30 | 3,75
UC 03:   Compartilhar Exame Médico | 6   (3 + 2 + 1) | 2 | 1 | 3 | 12 | 0,5 | 6 | 30 | 5
UC   04: Consultar Exame Médico | 3 | 1 | 1 | 1 | 6 | 0,5 | 3 | 30 | 2,5
UC   05: Diagnosticar Exame Médico | 3 | 1 | 1 | 2 | 7 | 0,5 | 3.5 | 30 | 2.92
> ### Total PUC's = 18,34

---

### UC 01: Cadastrar Médico e Paciente

Tipo de interação: 3 (Complexa) e 2 (Média)

Regras de Negócio: 1 (Simples) – Para poder cadastrar um médico ou paciente, o Técnico deve possuir os dados de CPF do paciente, ou CPF e CRM do médico.

Entidades: Médicos e Pacientes

Tipo de manipulação:  Criar usuário.

---

### UC 02: Fazer Upload de Exame Médico

Tipo de interação: 3 (Complexa) e 2 (Média)

Regras de Negócio: 1 (Simples) - Para poder fazer o upload do exame médico, o Técnico deve estar autenticado na plataforma como funcionário.

Entidades: Exames.

Tipo de manipulação: Criar envio de exame para nuvem.

---

### UC 03: Compartilhar Exame Médico

Tipo de interação: 3 (Complexa), 2 (Média) e 1 (Simples)

Regras de Negócio: 2 (Média) – Para poder compartilhar o exame médico, o Técnico deve possuir os dados de CPF do Médico e do Paciente.

Entidades: Exames, Médico, Paciente.

Tipo de manipulação: Atualizar liberação de acesso do exame.

---

### UC 04: Consultar Exame Médico

Tipo de interação: 3 (Complexa)

Regras de Negócio: 1 (Simples) – Para consultar o exame médico, o Médico ou Paciente, deve ter acesso liberado para ver os arquivos médicos na nuvem.

Entidades: Exames.

Tipo de manipulação: Ler exame médico.

---

### UC 05: Diagnosticar Imagem Médica

Tipo de interação: 3 (Complexa)

Regras de Negócio: 1 (Simples) – Para fornecer diagnóstico médico, ele deve possuir os arquivos de imagens.

Entidades: Imagens.

Tipo de manipulação: Criar imagem médica com diagnóstico anexado.

---

Esforço = 18,34 * 20 = 366,80

Prazo = 366,80 / 3 * 8 = 15,28 dias

Custo = 366,80 * R$80,00 = R$29.344,00

# Riscos de Projeto
Id | Descrição do Risco | Fonte do Risco
-- | -- | --
RISK01 | Equipe descompromissada | Procrastinação
RISK02 | Mudança na Equipe | Falta de motivação + Horários conflitantes
RISK03 | Produto não aceito | Falta de confiança em um produto inovador
RISK04 | Mudança nos requisitos do projeto | Mudança de ideia sobre o projeto vinda pelo   Cliente
RISK05 | Equipe não sabe sobre o processo | Falta de conhecimento sobre o negócio da   empresa
RISK06 | Extrapolou o dinheiro disponível | Mudança de preço repentina para comprar   hardware ou software de terceiros no mercado
RISK07 | Muitos atrasos | Absenteísmo por problemas pessoais
RISK08 | Equipe não sabe sobre as tecnologias | Falta de conhecimento prévio
RISK09 | Tecnologias obsoletas | Falta de nível computacional
RISK10 | Falha na disponibilidade com API de terceiros | Serviços de terceiros fora de ar

## Análise Qualitativa
Id Risco | Probabilidade | Impacto
-- | -- | --
RISK01 | Baixo | Médio
RISK02 | Baixo | Alto
RISK03 | Baixo | Alto
RISK04 | Médio | Alto
RISK05 | Médio | Baixo
RISK06 | Baixo | Alto
RISK07 | Médio | Médio
RISK08 | Baixo | Baixo
RISK09 | Baixo | Médio
RISK10 | Baixo | Alto

## Ações de Mitigação
Id Risco | Plano de Mitigação
-- | --
RISK02 | Melhorar local de   trabalho/Adicionar home office + Horário de trabalho flexível ; Repositório   com códigos atualizados para novos integrantes
RISK03 | Bom histórico do   produto em testes controlados ; Aumentar networking com hospitais
RISK04 | Manter reuniões   regulares com o cliente ; Repositório para controle de versões anteriores
RISK06 | Mudança de preço   repentina para comprar hardware ou software de terceiros no mercado
RISK07 | Planos de saúde e   psicólogo ; Remanejamento de tarefas para outros membros da equipe + Diminuir   escopo das tarefas do projeto
RISK10 | Contato direto com   empresas donas de tais API's ; Backup local para os arquivos em nuvem

## Ações de Contingência
Id Risco | Plano de Contingência
-- | --
RISK04 | Alterar cronograma para aumentar o prazo do   projeto

# Cronograma do Projeto
![cronograma_lista](https://github.com/user-attachments/assets/619cbf1e-d3d1-41d6-9b08-5e6c487cbdb0)
![cronograma_grafico](https://github.com/user-attachments/assets/01b4e264-f04f-45a1-bf75-c97cca4502e7)

| Use Case                          | PUC | Porcentagem | Dias   |
|-----------------------------------|-------|------------|--------|
| UC01: Cadastrar Médico e Paciente | 4,17  | 22,75%     | 4,32   |
| UC02: Fazer Upload de Exame Médico| 3,75  | 20,45%     | 3,89   |
| UC03: Compartilhar Exame Médico   | 5     | 27,29%     | 5,18   |
| UC04: Consultar Exame Médico      | 2,5   | 13,63%     | 2,59   |
| UC05: Diagnosticar Imagem Médica  | 2,92  | 15,93%     | 3,02   |

---

PUC = 18,34

Esforço = 366,80

Prazo = 15,28 dias (+ 20% = 19)

Custo = R$29.344,00

# Quadro Kanban
### Sprint 1
![sprint1](https://github.com/user-attachments/assets/8e6598cd-4326-49b7-88e7-4656c8b5f76f)

### Sprint 2
![sprint2](https://github.com/user-attachments/assets/8e918a83-08d9-4ca9-8bf3-48bc7f0af06b)

### Sprint 3
![sprint3](https://github.com/user-attachments/assets/5ffcea91-3841-49d2-b532-048e320de70e)
