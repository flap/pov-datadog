Atividade POV:


📐 Arquitetura Atual – Cenário Mercadona (Visão de Alto Nível)

                       ┌───────────────────────────────┐
                       │   Usuário / Navegador / App    │
                       └───────────────┬───────────────┘
                                       │
                                       ▼
                         ┌──────────────────────────┐
                         │     Frontend Web/App     │
                         └───────────────┬──────────┘
                                         │
                                         ▼
                     ┌────────────────────────────────────┐
                     │     Gateway / API Gateway           │
                     └──────────────┬─────────────────────┘
                                    │
                                    ▼
       ┌─────────────────────────────────────────────────────────────────┐
       │                 Arquitetura Híbrida (Legado + Microsserviços)   │
       │                                                                 │
       │  ┌─────────────────────┐       ┌─────────────────────────────┐  │
       │  │ Monólito .NET On-Prem│       │ Microsserviços (AKS – Azure)│  │
       │  │  (Checkout, Frete,   │◀────▶│   Carrinho, Pagamentos, etc │  │
       │  │   Pricing, etc)      │       └─────────────────────────────┘  │
       │  └─────────┬───────────┘                                       │
       │            │                                                   │
       └────────────┼───────────────────────────────────────────────────┘
                    │
                    ▼
            ┌──────────────────────┐
            │   RabbitMQ (On-Prem) │
            │  Filas de Mensagens  │
            │   • Saturação        │
            │   • Perda de eventos │
            └──────────┬───────────┘
                       │
                       ▼
      ┌───────────────────────────────────────────────┐
      │  Webhooks do Gateway de Pagamento (3rd Party)  │
      │   • Atraso no retorno                          │
      │   • Duplicidade de ordens                      │
      └───────────────────────────────────────────────┘
                       │
                       ▼
           ┌───────────────────────────┐
           │ Sistema de Orquestração   │
           │  • Trata retorno de pago  │
           │  • Atualiza pedidos       │
           └──────────┬────────────────┘
                      │
                      ▼
        ┌──────────────────────────────────────┐
        │ Banco de Dados (On-Prem e Cloud)     │
        │  • Estado do pedido                  │
        │  • Dados de transação                │
        └──────────────────────────────────────┘




🎯 Principais Problemas Representados no Diagrama

🔥 1. Filas saturadas (RabbitMQ on-prem)

* Pintam como gargalo central entre microsserviços e monólito
* Afetam processamento de checkout e webhooks

⏱️ 2. Latência e falta de rastreamento unificado

* Logs não correlacionam com traces → perda de contexto E2E
* Frete e cálculo de valor sem rastreamento completo
* Não há visão clara da jornada do cliente

🔁 3. Webhooks atrasados/duplicados

* Gateway externo → atraso no retorno
* Gera duplicidade de ordens + estornos manuais

🧱 4. Arquitetura híbrida sem visibilidade integrada

* AKS atendendo metade do tráfego
* Monólito ainda crítico




Discovery com o CTO:

Lojas de departamento e movéis de alto padrão.

Qual o MTTR ideal no seu ponto de vista? 50% menos do que atualmente. Tempo atual foi de 1:30.

Quais ferramentas são usadas atualmente? 

    * Google Analytics. 
    * On premisses usa zabbix e elastic. Self hosted. Problema no rabbit que não é monitorado.
    * nuvem usa: stack da Azure. App Insights e Analytics. Não tem APM. 
    * IDEAL: SaaS
    * Equipes próprias: 300 pessoas entre devs e operação
    * Projeto de migração pausado por conta disso. previsão 1 ano a 1 ano e meio


Quais linguagens, frameworks e versão? .net 8 atualizada, nodejs 20, rabbit mais recente, sql server 2019.
Service now como ITSM sem integração com Zabbix. Notificação via slack e email.
LaunchDarkly como ferramenta de feature flag

Como é o processo de troubleshooting? Equipes apartadas, App insights skill diferente de quem usa Elastic. 

Quais equipes participaram e como foram as descobertas durante a war-room?
Reuniar pelo menos 2 pessoas de On Premisse e 2 Nuvem. Desenvolvedores e segurança algumas vezes.
Alertas de fila no rabbit, jobs batch sem observabilidade.
rabbit: vitrine → carrinho , carrinho → checkout, conversão, abandono
problema afetou 30 a 40 checkout, sem visão do ticket médio.
rabbit aciona os serviços e se não consegue manda para um DLQ. Isso pode ter sido a causa de duplicidade

Considerando o ambiente híbrido, por onde seria mais importante iniciar a análise? 
Serviço de frete faz parte do caminho crítico.
Serviços externos de integração com gateway de pagamento.
Integração com banco de dados.
Fila
Integração com serviços internos.
Dificuldade de correlacionar as transações da requisição.

jornada do cliente: Vitrine → busca produto → carrinho → frete → pagamento → pedido,

Quais métricas de cada serviço faz sentido acompanhar no dia-a-dia?
Visao de SLAs por microserviços, taxas de conversão relacionada com a infraestrutura, manter conversão alta e  reduzir MTTR. 
Governança e segurança.


Como mensurar o impacto de negócio qdo ocorre um problema?

    * Google Analytics: taxa conversão caindo. 


Não tem acompanhamento de custos na nuvem, Mas não vê um problema.

Medidas para recuperação de carrinho.

Dores priorizadas: 


    * Visibilidade dos pontos de falha 
    * acompanhar taxa de conversão 
    * visão de ticket médio por checkout.
    * Desejavel: batches em Airflow

Stakeholders: CTO, 1 representante de cada squad.
Próximos passos: Trial com fluxo online de conversão.



* Pontos faltaram: perguntas "do meio", sobre estratégias e sobre o que é valor. Exemplo: como afeta o negócio a taxa de conversão. Tamanho de times.

