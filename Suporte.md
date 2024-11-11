# Escopo do Plano
O Plano de Gerenciamento de Configuração descreve todas as atividades do Gerenciamento de Controle de Configuração e Mudança que serão executadas durante o ciclo de vida do produto. Suas atividades envolvem identificar a configuração do software, manter sua integridade durante o projeto e controlar sistematicamente as mudanças.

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

# Qualidade
## Escopo
Este documento será enviado para inspetores e validadores, que serão responsáveis pela análise e certificação dos resultados e processos do projeto.
* Envolvidos: Moderadores, revisores, inspetores, equipe.

## Objetivos da Qualidade
O objetivo é assegurar que todas as entregas e processos do projeto sejam cuidadosamente revisados e validados para garantir qualidade técnica, consistência a padrões e excelência na execução.
 
Será verificado o alinhamento das funcionalidades com os requisitos definidos, a conformidade com os padrões adotados e a capacidade do software de atender às expectativas do cliente e dos usuários finais.

## Padrões 
Para desenvolvimento e gestão do projeto utilizaremos o Processo de Engenharia de Software ESOS e Técnicas de Gerenciamento de Software SCRUM e KANBAN. 

## Documentação para Revisão
* Documento de modelagem
* Documento de planejamento
* Documento de monitoramento
* Documento de ESOS

## Técnicas de Controle da Qualidade
### Técnicas estáticas:
* Revisão técnica formal
* Walkthrough
  * Será realizada uma reunião com todos os envolvidos. Apresentaremos o nosso produto, os especialistas analisarão e identificarão defeitos. A equipe fará questionamentos e irá tirar dúvidas com o autor, assim também como o cliente.
* Revisão técnica informal
  * Avaliação menos rígida e contínua ao longo do desenvolvimento, com o objetivo de identificar problemas de forma ágil e promover correções rápidas. Esta abordagem é útil para validar pequenos ajustes e garantir a qualidade ao longo do processo.

### Técnicas dinâmicas:
* Testes funcionais:
* Avaliação se o sistema cumpre os requisitos especificados e se cada funcionalidade opera conforme esperado.
* Teste unitário: verificação de componentes individualmente.
* Teste de sistema: verificação do sistema completo para verificar se cumpre os requisitos.
* Teste de aceitação do usuário: verificação se o software atende as necessidades do cliente.

## Ferramentas
Selenium e Cypress: automação de testes de funcionalidades na web em vários navegadores.
JUnit: framework para testes automatizados em Java para verificar a execução dos métodos e classes do código-fonte.

## Registros de Qualidade
Será disponibilizado versionamento das documentações em PDF no github.