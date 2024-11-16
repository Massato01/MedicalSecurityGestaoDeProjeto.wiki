Esta página tem como objetivo listar os requisitos que serão testados, recomendando e descrevendo as estratégias a serem empregadas nesses testes.

# Estratégia de Teste
## Tipo de Teste: Teste de Integração
![image](https://github.com/user-attachments/assets/f01a308b-7f2a-4d47-8593-779cd408cf3c)

## Tipo de Teste: Teste de Performance
![image](https://github.com/user-attachments/assets/5b3e0091-ca9d-48b7-8316-6636e597c518)

## Tipo de Teste: Teste deEnd to End
![image](https://github.com/user-attachments/assets/100309eb-45f5-471c-8fa4-bc7b35a51327)

# Manutenção de Serviços
A manutenção de Serviços tem por objetivo manter os serviços em operação e assegurar que as políticas e SLAs definidas estejam sendo respeitadas, conforme as seguintes métricas, alertas e incidentes:

---

### Serviço: Arquivo
### Operação: Listar Arquivo

### Métricas:
* Métrica 1: Tempo Médio de Carregamento – Avaliar se o carregamento de imagens é concluído em até 2 segundos.
* Métrica 2: Taxa de Autenticidade do Arquivo – Percentual de arquivos verificados como autênticos, sem alterações.
* Métrica 3: Disponibilidade de Serviço – Percentual de disponibilidade da operação enquanto o serviço de nuvem está ativo (meta de 99,9%).
* Métrica 4: Controle de Acesso Autorizado – Percentual de acessos bem-sucedidos por usuários autorizados.

### Alertas:

* Alerta 1: Carregamento Lento – Alerta se 5% dos carregamentos excederem 2 segundos.
* Alerta 2: Falha de Autenticidade – Alerta quando a verificação de integridade falha em mais de 2% dos arquivos.
* Alerta 3: Indisponibilidade do Serviço – Notificação caso o serviço esteja indisponível por mais de 10 minutos consecutivos.
* Alerta 4: Tentativa de Acesso Não Autorizado – Alerta ao detectar três tentativas de acesso sem autorização.

### Incidentes:

* Incidente 1: Lentidão Consistente no Carregamento – Impacto na experiência do usuário devido ao tempo de carregamento elevado.
* Incidente 2: Arquivo Alterado ou Corrompido – Possível comprometimento de autenticidade e integridade do arquivo.
* Incidente 3: Indisponibilidade Prolongada – Tempo fora do SLA de disponibilidade de 99,9%.
* Incidente 4: Tentativa Repetida de Acesso Indevido – Indica possíveis ameaças à segurança do serviço.

### Ações Corretivas:

* Ação Corretiva 1: Ajuste de Desempenho do Servidor – Aumentar a capacidade de resposta para otimizar o tempo de carregamento.
* Ação Corretiva 2: Implementação de Verificação de Integridade – Configurar testes adicionais de autenticidade e reenvio de arquivos corrompidos.
* Ação Corretiva 3: Escalonamento para Equipe de Suporte – Ativar servidores de backup para restaurar disponibilidade rapidamente.
* Ação Corretiva 4: Bloqueio Temporário e Auditoria de Acesso – Bloquear IPs ou usuários com tentativas de acesso não autorizadas e gerar auditorias.

# Monitoração de Atividades de Negócio
A Monitoração de Atividades de Negócio Tem por objetivo monitorar o desempenho dos processos de negócio, avaliando as seguintes métricas:
### Métrica de Negócio 1: Taxa de Conformidade com SLAs
  * Avaliação da porcentagem de processos executados dentro dos limites definidos, garantindo que os serviços atendam às expectativas.
### Métrica de Negócio 2:  Tempo Médio de Processamento
  * Mensuração do tempo médio de upload, compartilhamento, criação de usuários etc. Útil para identificar gargalos e melhorar a eficiência.
### Métrica de Negócio 3: Taxa de Sucesso de Processamento
  * Avaliação da porcentagem de processos concluídos com sucesso sem erros.
### Métrica de Negócio 4: Taxa de Erros nos Processos
  * Avaliação da porcentagem de processos que falham em relação ao total executado.
