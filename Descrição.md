# Plataforma de Armazenamento, Consulta e Compartilhamento de Imagens Médicas de Forma Segura

## Descrição
À medida que a tecnologia avança e colabora com a sociedade em diversos campos, ao mesmo tempo abre possibilidades para ações má intencionadas, colocando em risco o desenvolvimento requerido e trazendo novos desafios para contrapor esses riscos. Algumas dessas ações são estratégicas de hackers que diariamente buscam as vulnerabilidades dos sistemas de conexão digital, a fim de explorarem suas falhas em benefício próprio ou mesmo de um grupo.

Com isso, se faz necessário a criação de tecnologias e sistemas que integram Sistemas de Detecção de Intrusão (IDS) que podem contrapor tais riscos e vulnerabilidades. Isso inclui os sistemas de área médica, uma vez que tal área demanda segurança e transparência. O artigo "DICOM Images Have Been Hacked! Now What?" de B. Desjardins, et. al (2019), enfatiza a importância de proteger as imagens DICOM contra ciberatques, considerando suas vulnerabilidades e a crescente ameaça a segurança da informação nos sistemas de saúde.

Nesse contexto, o trabalho de Kaisis et al. (2020), intitulado “Secure, privacy-preserving and federated machine learning in medical Imaging” explora como o aprendizado de máquina federado pode proteger a privacidade dos dados médicos ao permitir que instituições treinem modelos de IA colaborativamente sem compartilhar os dados brutos, analisando também técnicas, vulnerabilidades e futuras aplicações na medicina.

Assim, este projeto propõe uma plataforma oferecida à área da medicina, que garante um ambiente seguro, e oferece armazenamento, compartilhamento de imagens entre profissionais da saúde e acesso a exames da parte do cliente de forma confidencial.

Para o reuso a nível de aplicação, utilizaremos o OpenMRS, uma plataforma open-source usada para gerenciar registros médicos eletrônicos (EMRs) em ambientes de cuidados de saúde, em países em desenvolvimento, para que desenvolvedores e instituições reutilizem e adaptem seus componentes e funcionalidades para diferentes contextos e necessidades médicas. Deste modo, o projeto pode se beneficiar de uma base sólida e testada, economizando tempo e recursos no desenvolvimento de um sistema de EMR personalizado. Além disso, o reuso do OpenMRS permite que a solução se mantenha alinhada com padrões de interoperabilidade e segurança exigidos na área médica.

Além disso, poderá ser estudado o reuso do conceito estrutural da plataforma Moodle, que oferece uma base robusta e extensível para a gestão de informações. A nível de componentes, será adotado o serviço de nuvem para o armazenamento das imagens médicas, como o Azure, que proporciona escalabilidade e segurança. No que tange ao reuso a nível de objetos e funções, será empregado o uso de funções de criptografia avançadas, como o AES (Advanced Encryption Standard), para garantir a integridade e confidencialidade das imagens.

Além disso, a abordagem de Engenharia de Software Orientada a Serviços será incorporada, promovendo a modularidade e a reutilização de serviços independentes para facilitar a integração e manutenção do sistema. A LPS (Localização de Processos e Serviços) será implementada para otimizar o gerenciamento e a execução de processos críticos no ambiente de armazenamento e compartilhamento de imagens médicas, assegurando eficiência e segurança em todas as operações.

## Partes interessadas

### Equipe
- Vinicius Alves Pedro (Gerente)
- Carlos Massato Horibe Chinen
- Gabriel Nunes Missima

### Cliente

- Funcionários de hospitais
- Pacientes de hospitais

### Patrocinador

- USP