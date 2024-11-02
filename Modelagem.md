## Modelo As-Is: Medical Security
![image](https://github.com/user-attachments/assets/87e6fa9b-deb9-4180-a23e-25396e4b14e2)

---

## Modelo To-Be: Upload de Exame Médico
![image](https://github.com/user-attachments/assets/1f38bebf-c223-4552-9eb2-b68fe856136b)

### Casos de Uso
![image](https://github.com/user-attachments/assets/1f0a13f5-ed5e-4e6d-9509-fc70f9ecf328)

### Detalhamento das tarefas do projeto
#### Upload de Exame Médico
Nome da Tarefa | Faz upload do arquivo
-- | --
Dados de entrada | Arquivo Médico
Detalhamento do paso a paso da tarefa: | O Técnico seleciona o arquivo na plataforma<br>Envia o arquivo para o sistema
Dados de Saída: | Arquivo Médico

Nome da Tarefa | Envia arquivo na nuvem
-- | --
Dados de entrada | Arquivo médico
Detalhamento do paso a paso da tarefa: | Sistema acessa a núvem<br>Adiciona o arquivo na nuvem
Dados de Saída: | Processamento do arquivo

Nome da Tarefa | Criptografa arquivo
-- | --
Dados de entrada | Arquivo do exame médico
Detalhamento do paso a paso da tarefa: | Sistema criptografa o arquivo
Dados de Saída: | Arquivo criptografado

Nome da Tarefa | Disponibiliza link ao Técnico
-- | --
Dados de entrada | Arquivo criptografado
Detalhamento do paso a paso da tarefa: | Sistema disponibiliza link para acesso<br>Sistema notifica o Técnico
Dados de Saída: | Link para o arquivo na nuvem

Nome da Tarefa | Disponibiliza link ao Técnico
-- | --
Dados de entrada | Arquivo criptografado
Detalhamento do paso a paso da tarefa: | Sistema disponibiliza link para acesso<br>Sistema notifica o Técnico
Dados de Saída: | Link para o arquivo na nuvem

---

## Modelo To-Be: Compartilhamento de Exame Médico
![image](https://github.com/user-attachments/assets/98d2469a-5963-4ead-8e1c-356a429628da)

### Casos de Uso
![image](https://github.com/user-attachments/assets/01d8d6df-3371-44ed-bf2a-d3bcf9ef8f2a)

### Detalhamento das tarefas do projeto
#### Compartilhamento de Exame Médico
Nome da Tarefa | Insere informações do usuário
-- | --
Dados de entrada | Solicitação de dados do usuário
Detalhamento do paso a paso da tarefa: | O Técnico solicita o registro de um novo usuário<br>O Sistema solicita dados de usuário
Dados de Saída: | Dados de usuário

Nome da Tarefa | Cadastra informações no Banco de Dados
-- | --
Dados de entrada | Dados de usuário
Detalhamento do paso a paso da tarefa: | O Sistema armazena dados do usuário
Dados de Saída: | Usuário cadastrado na plataforma

Nome da Tarefa | Envia link aos envolvidos
-- | --
Dados de entrada | Arquivo na nuvem
Detalhamento do paso a paso da tarefa: | O Técnico envia arquivo ao médico e ao paciente
Dados de Saída: | Link para o arquivo na nuvem

Nome da Tarefa | Visualiza arquivo disponibilizado
-- | --
Dados de entrada | Arquivo na nuvem
Detalhamento do paso a paso da tarefa: | O usuário visualiza o arquivo
Dados de Saída: | Arquivo na nuvem

Nome da Tarefa | Criar diagnóstico do arquivo de imagem
-- | --
Dados de entrada | Imagem do exame
Detalhamento do paso a paso da tarefa: | O Médico faz diagnóstico com base na imagem
Dados de Saída: | Laudo

Nome da Tarefa | Atualiza o arquivo
-- | --
Dados de entrada | Laudo
Detalhamento do paso a paso da tarefa: | O Sistema adiciona laudo ao arquivo
Dados de Saída: | Exame Médico

Nome da Tarefa | Envia notificação da criação de laudo
-- | --
Dados de entrada | Mensagem de criação de laudo
Detalhamento do paso a paso da tarefa: | O Sistema envia notificação de criação de laudo
Dados de Saída: | Notificação ao paciente