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