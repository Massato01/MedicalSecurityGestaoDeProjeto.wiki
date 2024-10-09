# Escopo do Plano
O Plano de Gerenciamento de Configuração descreve todas as atividades do Gerenciamento de Controle de Configuração e Mudança que serão executadas durante o ciclo de vida do produto. Suas atividades envolvem identificar a configuração do software, manter sua integridade durante o projeto e controlar sistematicamente as mudanças.

A estrutura de visualização das imagens criptografadas pode ser acessada por:
Analista de Configuração, responsável por fazer revisões técnicas dos Itens de Configuração (ICs) e solicitar alterações; Gestor de projeto e equipe desenvolvedora, responsável por analisar a solicitação de mudança, e realizar as alterações necessárias nas IC’s.

# Gerência de Configuração de Software
## Itens de Configuração

Item | Descrição
-- | --
Canvas | Visual que organiza e relaciona   as diversas áreas de um projeto de forma simplificada e colaborativa.
Backlog | Documento de   requisitos funcionais e não funcionais.
Relatório de   Progresso | Documento que comunica o andamento do projeto em relação   aos seus objetivos e metas.
Frameworks/Biblioteca | Sistema de criptografia AES.
LPS | Desenvolvimento da plataforma baseada no Moodle, OpenMRS,   Azure.
Hardware | Alto nível computacional.
Código-Fonte | Módulos na programação.
Arquitetura do   Sistema | Diagrama de Arquitetura de Software.
Configurações   de Infraestrutura | Configurações da plataforma em nuvem (Azure).
Relatório de   Testes de Serviços | Plano de teste de integração e de segurança.
Relatório de   Gerenciamento de Projeto | Plano de Projeto (Cronograma, calendário de atividades,   registro de premissas, restrições e riscos).
Licenças e   Contratos de Serviços | Licenças de software (OpenMRS, Azure).
Acordos de Nível de Serviço | Para o acompanhamento do funcionamento do produto.

## Identificação dos itens de Configuração
Acrônimos | Significado
-- | --
GCS | Gestão de   Configuração de Software
GQS | Gestão de   Qualidade de Software
AES | Advanced Encryption Standard
LCS | Licenças e Contratos de Serviços
CI | Configurações de Infraestrutura
RTS | Relatório de Testes de Serviços
SLA | Acordos de Nível de Serviço

## Armazenamento dos Itens de Configuração
Os ICs serão armazenados em um repositório no GitHub. O mesmo irá conter código, documentação, e outros arquivos relevantes. O repositório do projeto, organizará a equipe ou qualquer outra estrutura necessária que será armazenas na wiki, e organizadas por tópicos e fases de gestão de projetos de software.

Para a documentação atualizada no repositório, utilizaremos arquivos Markdown (.md) para facilitar a leitura e edição. E por fim, para a política de acesso, utilizaremos o controle de acesso baseado em funções que defina permissões específicas para diferentes usuários e equipes.

## Controle de Configuração e Mudança
### Processo de Solicitações de Mudança
Para o controle de mudança, o processo inicia com a visualização do repositório do projeto da parte do cliente, e então será avaliado a viabilidade do mesmo e as vantagens de sua aplicação. Assim, serão repassadas as possíveis mudanças dos ICs.
Após esse processo, serão descritas no Relatório de Solicitação de Mudança, presente na Documentação, as mudanças propostas, incluindo o motivo, o impacto esperado e qualquer dependência.

## Controle de Versionamento
Será utilizado o sistema de controle em docs, para facilitar a visualização do progresso e versionamento do projeto.
Link do doc: [https://docs.google.com/document/controle-de-versionamento](https://docs.google.com/document/d/1bf09KafjvxQm97i-9ixbn1cLXYe3ljuCBw0ndZEf0QE/edit?usp=sharing)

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
<img src="https://github.com/Massato01/MedicalSecurityGestaoDeProjeto/blob/main/casos_de_uso.png" alt="Medical Project Sprint 1"/>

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
