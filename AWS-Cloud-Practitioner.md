# Anotações - AWS Cloud Practitioner

## Módulo 1 — Introdução à Nuvem AWS
- **Conceitos-chave:** Computação sob demanda, pay-as-you-go, modelos de implantação (Cloud, híbrido e on-premises), 6 vantagens da nuvem (CapEx (Gasto alto e antecipado em infra física) vs. OpEx(Gasto contínuo e sob demanda conforme utilizaçao), agilidade, economia de escala) e Modelo de Responsabilidade Compartilhada (AWS = segurança da nuvem; cliente = segurança na nuvem).
- **Serviços mencionados:**
  - **AWS Management Console / CLI / SDKs:** Formas de acessar e operar recursos na nuvem (em geral citados como porta de entrada do curso).
  - **AWS IAM (menção introdutória):** Identidades e permissões, frequentemente lembrado ao falar da parte do cliente na responsabilidade compartilhada (o foco maior vem nos módulos de segurança).

---

## Módulo 2 — Computação na Nuvem (EC2, Escala e Tráfego)
- **Conceitos-chave:** Provisionamento, famílias/tipos de instância, escalabilidade vertical (scale up/down) e horizontal (scale out/in), balanceamento de carga e filas/mensageria em arquiteturas distribuídas.
- **Serviços mencionados:**
  - **Amazon EC2 (Elastic Compute Cloud):** Máquinas virtuais sob demanda para executar aplicações, sistemas operacionais e cargas variadas.
  - **Elastic Load Balancing (ELB):** Distribui requisições entre múltiplas instâncias/alvos para evitar sobrecarga e aumentar disponibilidade.
  - **Amazon EC2 Auto Scaling (quando abordada a escala automática):** Ajusta a quantidade de instâncias EC2 automaticamente conforme métricas ou agendamentos.
  - **Serviços de mensageria/filas (ex.: Amazon SQS / SNS, quando citados no tópico de desacoplamento):** Ajudam a separar etapas de processamento para que um pico não derrube o sistema inteiro.
  (SQS = Fila de mensagens, protege contra picos e desacopla o processamento)
  (SNS = topicos de notificacao, espalha eventos para varios destinos, inclusive filas SQS no padrao fan-out)

---

## Módulo 3 — Explorando Serviços de Computação
- **Conceitos-chave:** Reduzir gerenciamento de servidores (do IaaS/EC2 ao serverless), empacotamento em contêineres, orquestração de clusters e escolha de compute por perfil de carga.
- **Serviços mencionados:**
  - **AWS Lambda:** Computação serverless orientada a eventos; você envia o código e a AWS executa e escala sem gerenciar servidores. (funcionando por requisicoes e servicos que nao precisam estar ativos o tempo todo)
  - **Amazon ECS (Elastic Container Service):** Orquestrador de contêineres nativo da AWS, organizado em clusters, serviços e tarefas.
  - **Amazon EKS (Elastic Kubernetes Service):** Serviço gerenciado de Kubernetes na AWS (control plane gerenciado pela AWS) para equipes que já usam o ecossistema Kubernetes.
  - **AWS Fargate:** Mecanismo de computação serverless para contêineres (usado com ECS ou EKS) que elimina o gerenciamento de instâncias/nós subjacentes. (voce especifica as regras e necessidades do container e a AWS cuida do resto provisionando a infraestrutura isolada, roda o container e escala automaticamente)
  - **AWS Elastic Beanstalk (quando citado como PaaS/plataforma):** Abstrai parte do provisionamento e deploy de aplicações web.

---

## Módulo 4 — Indo Global
- **Conceitos-chave:** Distribuição geográfica, isolamento de falhas, alta disponibilidade, tolerância a falhas, baixa latência e automação de infraestrutura.
- **Serviços mencionados:**
  - **Regiões e Zonas de Disponibilidade (AZs):** Não são "serviços" de aplicação, mas a base física da infraestrutura global da AWS (com Local Zones e Wavelength Zones aparecendo em cenários de latência muito baixa).
  - **Amazon CloudFront:** Rede de distribuição de conteúdo (CDN) que entrega arquivos e respostas a partir de locais de borda (edge locations) próximos ao usuário. (Cache)
  - **Amazon Route 53:** Serviço de DNS gerenciado e roteamento de tráfego (inclusive com políticas de latência e failover).
  - **AWS Outposts (quando abordado o continuum híbrido):** Leva infraestrutura e APIs da AWS para data centers locais.
  - **AWS CloudFormation (quando abordada automação/IaC):** Provisiona e atualiza conjuntos de recursos AWS de forma declarativa e repetível.

  revisado.

  .