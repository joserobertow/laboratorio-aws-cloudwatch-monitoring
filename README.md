# Laboratório AWS — Monitoramento com Amazon CloudWatch

Projeto de aprendizado prático sobre **observabilidade básica na AWS**. O laboratório configura um alarme do **Amazon CloudWatch** para monitorar o uso de CPU de uma instância **EC2** e envia notificação por e-mail por meio do **Amazon SNS** quando o limite definido é ultrapassado. A prática também inclui a verificação de métricas e logs no CloudWatch.

> Este repositório documenta minha prática de estudo. O conteúdo foi escrito com minhas próprias palavras e não reproduz texto protegido do material original. Nenhuma credencial, ID de conta, ARN, IP real ou e-mail pessoal é publicado aqui.

## Objetivos

- Criar uma instância EC2 de teste para gerar métricas de monitoramento.
- Configurar um alarme no CloudWatch para a métrica `CPUUtilization`.
- Criar um tópico SNS e confirmar a assinatura de e-mail.
- Conectar o alarme ao SNS para notificar quando o estado mudar para `ALARM`.
- Gerar carga de CPU na instância para provocar o disparo do alarme.
- Validar o estado do alarme no console e o recebimento do e-mail.
- Consultar métricas e logs no CloudWatch.

## Conceitos praticados

| Conceito | O que foi praticado |
|---|---|
| **Amazon CloudWatch** | Coleta de métricas, avaliação de limites e alarmes |
| **Métrica CPUUtilization** | Monitoramento do uso médio de CPU da instância EC2 |
| **Alarme de métrica** | Condição estática (maior que 70%) com avaliação por período |
| **Estados do alarme** | `OK`, `ALARM` e `INSUFFICIENT_DATA` |
| **Amazon SNS** | Tópico e assinatura por e-mail para notificações |
| **Amazon EC2** | Instância de teste usada como origem da métrica |
| **Observabilidade** | Visibilidade sobre comportamento e desempenho da infraestrutura |

## Cenário

Uma instância EC2 precisa ter o uso de CPU acompanhado para identificar picos que possam indicar problema de desempenho ou carga inesperada. Quando a CPU fica acima do limite por um período definido, o CloudWatch muda o alarme para `ALARM` e publica uma mensagem no SNS. O SNS envia o e-mail para o destinatário confirmado.

## Arquitetura

![Arquitetura do laboratório de monitoramento com CloudWatch](images/arquitetura-cloudwatch-monitoring.svg)

Fluxo resumido:

- A **instância EC2** publica métricas no CloudWatch.
- O **alarme CloudWatch** avalia a métrica `CPUUtilization` (média) a cada período.
- Quando o valor ultrapassa o limite configurado, o alarme entra em **ALARM**.
- O alarme aciona um **tópico SNS**.
- O **SNS** envia a notificação por e-mail ao assinante confirmado.

## Pré-requisitos

- Conta AWS com permissões para EC2, CloudWatch e SNS.
- VPC padrão (ou VPC/sub-rede pública disponível para a instância de teste).
- Par de chaves para acesso remoto à instância, quando necessário.
- Acesso a um e-mail para confirmar a assinatura do SNS.

> Em ambiente de laboratório, permissões podem ser limitadas. Em conta própria, revise custos e remova os recursos ao final.

## Passo a passo (resumo da prática)

### 1) Criar a instância EC2 de teste

1. No console do **EC2**, iniciar uma nova instância.
2. Selecionar uma AMI Amazon Linux e um tipo pequeno de teste (ex.: `t2.micro`).
3. Configurar rede em sub-rede pública com IP público, conforme o ambiente.
4. Criar/selecionar security group permitindo apenas o acesso administrativo necessário (SSH a partir do seu IP).
5. Iniciar a instância e aguardar a coleta inicial de métricas.

### 2) Criar o tópico SNS e confirmar a assinatura

1. No fluxo de criação do alarme (ou no console do SNS), criar um tópico.
2. Adicionar uma assinatura de e-mail.
3. Abrir o e-mail recebido e confirmar a assinatura.
4. Sem confirmação, o SNS não entrega notificações ao destinatário.

### 3) Criar o alarme no CloudWatch

1. No console do **CloudWatch**, criar um alarme de métrica.
2. Selecionar **EC2 → Per-Instance Metrics → CPUUtilization** da instância criada.
3. Configurar a métrica:
   - Estatística: **Average**
   - Período: **5 minutos**
4. Configurar a condição:
   - Tipo: **Static**
   - Condição: **Greater than 70**
   - Datapoints: **1 de 1**
5. Em ação, selecionar o estado **In alarm** e associar o tópico SNS.
6. Nomear o alarme e concluir a criação.

### 4) Gerar carga de CPU

1. Conectar à instância (SSH ou EC2 Instance Connect, conforme o ambiente).
2. Instalar uma ferramenta de teste de estresse disponível no sistema.
3. Executar uma carga de CPU por alguns minutos para elevar a utilização acima do limite.
4. Encerrar o teste após a validação.

O objetivo é apenas gerar métrica suficiente para o alarme mudar de estado em ambiente de laboratório.

### 5) Validar o alarme e a notificação

1. Aguardar o período de avaliação do alarme.
2. No CloudWatch, confirmar que o alarme mudou para **Em alarme / ALARM**.
3. Verificar a caixa de entrada e confirmar o recebimento do e-mail enviado pelo SNS.
4. Conferir também o gráfico de `CPUUtilization` e o histórico do alarme.

## Evidências

Os prints abaixo registram a avaliação do laboratório. IDs de conta, ARNs e identificadores de instância foram tarjados antes da publicação; os nomes dos recursos e os dados técnicos do alarme foram mantidos.

### R2 — Alarme CloudWatch em estado ALARM (50 pontos)

![Alarme CloudWatch em estado ALARM](images/p2-alarme-cloudwatch.png)

### R1 — Notificação enviada pelo Amazon SNS (50 pontos)

![Notificação de e-mail enviada pelo SNS](images/p1-notificacao-sns.png)

## Resultados esperados

| Verificação | Resultado esperado |
|---|---|
| Métrica da instância | `CPUUtilization` visível no CloudWatch |
| Assinatura SNS | E-mail confirmado |
| Carga de CPU | Utilização acima do limite configurado |
| Estado do alarme | Mudança para `ALARM` |
| Notificação | E-mail recebido pelo assinante |

## Boas práticas

- Monitorar apenas as métricas que fazem sentido para o workload.
- Definir limites e períodos compatíveis com o comportamento normal da aplicação.
- Evitar alarmes sensíveis demais para reduzir falsos positivos.
- Usar nomes claros para alarmes e tópicos.
- Restringir acesso SSH ao menor intervalo de IP possível.
- Não expor IDs de conta, ARNs, e-mails pessoais ou dados internos em evidências.
- Criar ações de notificação separadas por ambiente (teste, homologação, produção).
- Remover recursos de teste após a validação.

## Limpeza

1. Encerrar o teste de carga na instância.
2. Excluir o alarme do CloudWatch.
3. Remover a assinatura e o tópico SNS criados para o laboratório.
4. Encerrar/terminar a instância EC2 de teste.
5. Revisar security groups e chaves criados apenas para a prática.

## Estrutura do repositório

```text
.
├── README.md
├── LICENSE
├── .gitignore
└── images/
    ├── arquitetura-cloudwatch-monitoring.svg
    ├── p1-notificacao-sns.png
    └── p2-alarme-cloudwatch.png
```

## Créditos

Atividade prática de treinamento em AWS realizada como parte do meu aprendizado. Este repositório é um registro pessoal de estudo, escrito com minhas próprias palavras, sem reproduzir conteúdo protegido do material original.

Referência conceitual consultada: documentação oficial do Amazon CloudWatch e do Amazon SNS (AWS), disponível em https://docs.aws.amazon.com/.

---

**Data da atividade:** 20 de outubro de 2026.
