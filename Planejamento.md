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

# Estimativa de Complexidade: Métrica Pontos por Casos de Uso – PUC
![casos_de_uso](https://github.com/user-attachments/assets/518de420-21d9-4a92-9289-98c271d2491c)

  | Tipo de interação | Regras de negócio | Entidades | Tipos de manipulação | Total PNAs | Coeficiente | PA | DA | PUC
-- | -- | -- | -- | -- | -- | -- | -- | -- | --
UC   01: Cadastrar Médico e Paciente | 5   (3 + 2) | 1 | 2 | 2 | 10 | 0,5 | 5 | 30 | 4,17
UC 02:   Fazer Upload de Exame Médico | 5   (3 + 2) | 1 | 1 | 2 | 9 | 0,5 | 4,5 | 30 | 3,75
UC 03:   Compartilhar Exame Médico | 6   (3 + 2 + 1) | 2 | 1 | 3 | 12 | 0,5 | 6 | 30 | 5
UC   04: Consultar Exame Médico | 3 | 1 | 1 | 1 | 6 | 0,5 | 3 | 30 | 2,5
UC   05: Diagnosticar Exame Médico | 3 | 1 | 1 | 2 | 7 | 0,5 | 3.5 | 30 | 2.92
### > Total PUC's = 18,34

