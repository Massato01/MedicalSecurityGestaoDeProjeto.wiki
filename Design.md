Este documento tem como objetivo consolidar a etapa de design de serviços da Engenharia de Software Orientada a Serviços (ESOS) para a plataforma médica proposta. Nessa fase, são especificados os esquemas de mensagens dos serviços, definidas as interfaces e estabelecidas as políticas e SLA’s para garantir a operação eficiente e segura dos serviços. Além disso, será ilustrada a realização dos serviços, a fim de compreender a interação entre os componentes e garantindo os requisitos da Plataforma.

## Esquemas de Mensagens dos Serviços

![image](https://github.com/user-attachments/assets/30795722-555f-4f44-99a4-869f5b81e2c7)

## Interfaces dos Serviços

![image](https://github.com/user-attachments/assets/c112e15e-4947-4819-b601-0beba8362e30)

![image](https://github.com/user-attachments/assets/3a0207e3-6ee8-4086-abce-f234cfe76761)

## Políticas e SLA’s das Operações dos Serviços

### Upload
* Desempenho
  * Upload deve ser realizado em até 30 segundos.
* Confiabilidade
  * Garantia de que o arquivo foi completamente carregado.
* Disponibilidade
  * 24x7. 99,9% do tempo.
* Segurança
  * Acesso restrito apenas ao técnico.
* Escalabilidade
  * Suporte para grandes quantidades de arquivos.

### Arquivo
* Desempenho
  * Carregamento da imagem para visualização em até 2 segundo.
* Confiabilidade
  * Garantia de que o arquivo é autêntico e não foi alterado.
* Disponibilidade
  * 24x7 enquanto o serviço de nuvem estiver ativo (99,9% do tempo).
* Segurança
  * Apenas usuários autorizados tem acesso ao link.
* Escalabilidade
  * O sistema possui suporte para arquivos de tamanho escalares.

### Usuário
* Desempenho
  * A criação de novos usuários (pacientes e médicos) deve ser concluída em menos de 2 segundo.
* Confiabilidade
  * Valida automaticamente o CPF, CRM e os campos críticos.
* Disponibilidade
  * 99,9% do tempo.
* Segurança
  * Dados seguros no OpenMRS.

### Validar
* Desempenho
  * Validação de dados (CPR ou CRM) deve ser realizada em até 2 segundos.
* Confiabilidade
  * Taxa de sucesso de validação de 99,5%.
* Disponibilidade
  * 99,9% de disponibilidade contínua.

### Criptografia
* Desempenho
  * Criptografia deve ser realizada em até 3 minuto.
* Confiabilidade
  * O algoritmo AES será utilizado, garantindo alta segurança.
* Disponibilidade
  * 99,9% de disponibilidade contínua.

## Diagrama de Realização de Serviços 

![image](https://github.com/user-attachments/assets/c8f20868-830c-43db-af5e-22336c99dbd8)

![image](https://github.com/user-attachments/assets/a224672b-9844-4e3c-ae45-25bb639b9715)

![image](https://github.com/user-attachments/assets/1f8b7abd-3091-4701-9729-f99df3eb2558)

![image](https://github.com/user-attachments/assets/44e9ea68-2e3a-4cf2-980f-4f1ba1cb9353)

![image](https://github.com/user-attachments/assets/1c2690fc-9156-49b2-88a9-80104e1acf25)