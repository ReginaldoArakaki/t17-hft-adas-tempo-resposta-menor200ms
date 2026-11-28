# Roteiro de Execução do Simulador Web e Avaliação ATAM: Maturidade Arquitetural N1 a N4

Este documento estabelece o guia de navegação, roteiro de execução e síntese de conclusões analíticas para a utilização da aplicação interativa de **Controle de Qualidade Arquitetural**. O roteiro foi projetado especialmente para as dinâmicas dos grupos de Aprendizado Baseado em Problemas (PBL) da **Turma T17**, sob a orientação da disciplina de Arquitetura e Qualidade de Software do Professor Reginaldo Arakaki.

---

## 1. Visão Geral da Dinâmica e Estrutura dos Temas

A atividade prática está dividida em duas dinâmicas sequenciais de 30 minutos (totalizando 60 minutos de laboratório), nas quais os alunos testam a hipótese fundamental da disciplina: **código gerado exclusivamente para atender Requisitos Funcionais ("Só RF") gera débitos arquiteturais graves (N1), que são diagnosticados pelo método ATAM como Riscos Não Controlados. A evolução para arquiteturas de Malha Fechada Cibernética (N4) transforma esses débitos em Riscos Controlados ou Não-Riscos.**

Para cobrir cenários de alta exigência de Service Level Agreement (SLA), a turma de 5 grupos está distribuída em dois contextos de missão crítica:

*   **Contexto A — Trading de Ativos em Alta Frequência (HFT)** (Grupos 1, 2 e 3): Processamento de ordens financeiras com janela estrita de SLA de **200 ms**. Atributos prioritários: Desempenho e Segurança/CIA (Integridade e Confidencialidade).
*   **Contexto B — Controle Automatizado de Veículos Inteligentes (ADAS)** (Grupos 4 e 5): Sistema de frenagem autônoma de emergência com janela estrita de SLA de **350 ms**. Atributos prioritários: Disponibilidade e Desempenho determinístico.

---

## 2. Mapeamento das Telas e Interface da Aplicação Interativa

A aplicação interativa disponibilizada no painel Studio organiza a navegação em 4 painéis operacionais. A seguir, apresenta-se a estrutura visual e os componentes de cada tela.

### Tela 1: Configuração do Grupo e Seleção do Contexto

Esta tela permite que cada grupo PBL identifique seu contexto de trabalho e estabeleça as métricas de SLA alvo.

> **PAINEL DE CONFIGURAÇÃO INICIAL**
>
> *   **Seletor de Grupo**: [ Grupo 1 (HFT) | Grupo 2 (HFT) | Grupo 3 (HFT) | Grupo 4 (ADAS) | Grupo 5 (ADAS) ]
> *   **Parâmetros de SLA Exibidos**:
>     *   *Trading HFT*: Tempo limite = 200 ms | Carga nominal = 5.000 req/s | Atributo crítico: Desempenho & CIA.
>     *   *Veículo ADAS*: Tempo limite = 350 ms | Carga nominal = Sinal de sensor óptico a 60 Hz | Atributo crítico: Disponibilidade & Resposta.
> *   **Botão de Ação**: `[ Iniciar Diagnóstico N1 ("Só RF") ]`

### Tela 2: Diagnosticador N1 ("Só RF") e Avaliação ATAM de Débitos

Exibe a execução do código de nível N1 sob estresse e gera automaticamente a matriz de riscos do ATAM.

> **PAINEL DE ESTRESSE N1 — PROGRAMAÇÃO SEM CONTROLE**
>
> | Métrica de Operação | Valor Medido (N1) | Limite do SLA | Status de SLA |
> | :--- | :--- | :--- | :--- |
> | **Tempo de Resposta Médio** | 1.200 ms (HFT) / 750 ms (ADAS) | 200 ms / 350 ms | 🔴 **ESTOURADO** |
> | **Taxa de Erro por Concorrência** | 18,4% | 0,0% | 🔴 **FALHA CRÍTICA** |
> | **Estado da Thread de IHC/LN** | Bloqueada / Timeout | Não-bloqueante | 🔴 **DEGRADADA** |
>
> **Relatório de Riscos ATAM (Código N1)**:
> *   🔴 **Risco Não Controlado 01**: Acoplamento síncrono 3-Tier gerando travamento em cascata.
> *   🔴 **Risco Não Controlado 02**: Gargalo de E/S no banco de dados por concorrência direta sem fila.
> *   🔴 **Risco Não Controlado 03**: Ausência de anonimização e cifra em trânsito (Fragilidade CIA).

### Tela 3: Estúdio de Refatoração e Elevação de Maturidade (N3 / N4)

Permite ativar táticas arquiteturais e observar a reclassificação dos riscos pelo ATAM.

> **PAINEL DE RECONSTRUÇÃO ARQUITETURAL**
>
> *   **Controles de Táticas N3 (Malha Aberta)**:
>     *   `[X]` Fila de Mensageria Assíncrona (RabbitMQ/Kafka)
>     *   `[X]` Padrão Circuit Breaker na camada de LN
>     *   `[X]` Telemetria e Observabilidade de Infraestrutura (Prometheus/Grafana)
> *   **Controles de Táticas N4 (Malha Fechada Cibernética)**:
>     *   `[X]` Sensor de Anomalia de Negócio em Tempo Real
>     *   `[X]` Atuador de Autoscaling Preditivo e Failover Ativo/Passivo
>     *   `[X]` Encriptação em Trânsito (TLS 1.3) e Anonimização Dinâmica
> *   **Botão de Reavaliação**: `[ Executar Re-Avaliação ATAM ]`

### Tela 4: Comparador Simultâneo Lado a Lado (N1 vs. N4 em Tempo Real)

Exibe o comportamento dinâmico do sistema no instante em que o estresse é injetado.

> **SIMULADOR SIMULTÂNEO EM TEMPO REAL**
>
> *   **Gráfico de Latência N1 (Linha Vermelha)**: Dispara instantaneamente para 1.200 ms (HFT) ou 750 ms (ADAS) assim que a carga atinge o pico.
> *   **Gráfico de Latência N4 (Linha Verde)**: Mantém-se estável em 35 ms (HFT) ou 95 ms (ADAS), exibindo os marcadores de ativação dos atuadores cibernéticos (*Autoscale* ativado em t = 12ms; *Queue Offload* ativado em t = 18ms).
> *   **Veredito Final ATAM**: **SISTEMA APROVADO COM ROBUSTEZ NÃO-FUNCIONAL DEMONSTRADA**.

---

## 3. Roteiro de Execução: Simulação do Grupo 1 (Tema A: Trading HFT)

### Ficha do Grupo 1
*   **Tema**: Compras de Ativos em Alta Frequência (HFT).
*   **SLA Máximo Permitido**: 200 ms.
*   **Integrantes**: Alunos do Grupo PBL 1 (Turma T17).

### Cronograma e Passos de Navegação (Total: 30 minutos)

#### Passo 1: Identificação e Parametrizar Contexto (Tempo: 3 minutos)
1. Abrir a Tela 1 da aplicação no Studio.
2. Selecionar a opção **Grupo 1 — Trading HFT**.
3. Verificar as metas de SLA na interface: Tempo de Resposta $\le 200\text{ ms}$, Processamento nominal de 5.000 ordens/segundo, Atributo CIA focado em Integridade de Ordens.
4. Clicar em `Iniciar Diagnóstico N1`.

#### Passo 2: Injeção de Carga no Código N1 ("Só RF") (Tempo: 7 minutos)
1. Na Tela 2, acionar o simulador de carga nominal (5.000 requisições simultâneas de compra/venda).
2. Observar o indicador de desempenho: a latência síncrona escala rapidamente para **1.200 ms**, violando o SLA em 500%.
3. Simular a ocorrência de micro-transações maliciosas (ex: requisições repetidas de R\$ 0,01): o banco de dados entra em *deadlock*, e a camada de interface (IHC) congela.
4. Registrar o diagnóstico gerado pelo ATAM:
   * **Débito Arquitetural Mapeado**: Chamadas blocantes entre a Interface e a Lógica de Negócio; persistência direta e síncrona em banco relacional único.
   * **Classificação ATAM**: **Risco Não Controlado** (Probabilidade de indisponibilidade total e perda de ordens de alta prioridade).

#### Passo 3: Refatoração para Malha Fechada N4 (Tempo: 12 minutos)
1. Navegar para a Tela 3 (Estúdio de Refatoração).
2. Selecionar as táticas de **Malha Aberta (N3)**: desacoplamento de ordens via fila assíncrona (Event-Driven Architecture) e monitoramento de tempo de resposta.
3. Ativar as táticas de **Malha Fechada Cibernética (N4)**:
   * Inserção do *Sensor Cibernético de Latência*: detecta desvios de tempo acima de 100 ms.
   * Inserção do *Atuador Cibernético*: rota alternativa de memória em cache distribuído (*In-Memory Data Grid*) para ordenamento pré-persistência e escalonamento preditivo de pods.
   * Ativação de canal seguro TLS 1.3 para integridade CIA.
4. Clicar em `Executar Re-Avaliação ATAM`.

#### Passo 4: Validação Lado a Lado na Tela 4 e Conclusão ATAM (Tempo: 8 minutos)
1. Acessar a Tela 4 do simulador para rodar o teste simultâneo N1 vs N4.
2. Analisar os gráficos de tempo de resposta: enquanto a curva N1 atinge 1.200 ms, a curva N4 estabiliza em **35 ms** (amplamente abaixo do limite de 200 ms).
3. Verificar os eventos de controle: em t = 14 ms, o sensor N4 detecta a onda de carga e o atuador redireciona o tráfego para a malha assíncrona sem perda de mensagens.
4. Registrar as conclusões do grupo no relatório ATAM final.

### Tabela de Evolução ATAM — Grupo 1 (Trading HFT)

| Elemento Avaliado | Estado no Código N1 ("Só RF") | Tática Aplicada (N4) | Resultado ATAM no N4 |
| :--- | :--- | :--- | :--- |
| **Tempo de Processamento** | 1.200 ms (Estourou SLA) | Fila Event-Driven + In-Memory Grid | 🟢 **Não-Risco** (35 ms medidos) |
| **Sobrecarga de Concorrência** | Travamento de banco por deadlock | Isolation Pattern + Buffer de Absorção | 🟢 **Não-Risco** (0% de perda) |
| **Garantia de Integridade CIA** | Transmissão em texto claro na LN | Criptografia TLS 1.3 + Tokenização | 🟡 **Risco Controlado** (Mitigado) |

---

## 4. Roteiro de Execução: Simulação do Grupo 4 (Tema B: Frenagem ADAS)

### Ficha do Grupo 4
*   **Tema**: Controle Automatizado de Veículos Inteligentes (Frenagem Autônoma ADAS).
*   **SLA Máximo Permitido**: 350 ms (Tempo total de percepção, decisão e acionamento hidráulico do freio).
*   **Integrantes**: Alunos do Grupo PBL 4 (Turma T17).

### Cronograma e Passos de Navegação (Total: 30 minutos)

#### Passo 1: Identificação e Parametrizar Contexto (Tempo: 3 minutos)
1. Abrir a Tela 1 da aplicação no Studio.
2. Selecionar a opção **Grupo 4 — Veículo Inteligente ADAS**.
3. Confirmar a meta de SLA na interface: Tempo de resposta total $\le 350\text{ ms}$ diante de obstáculos (pedestres, animais ou veículos). Atributo crítico: Disponibilidade e Determinismo de Tempo.
4. Clicar em `Iniciar Diagnóstico N1`.

#### Passo 2: Injeção de Falha no Código N1 ("Só RF") (Tempo: 7 minutos)
1. Na Tela 2, disparar a simulação de obstáculo inesperado a 80 km/h com ruído no sensor óptico/LIDAR.
2. Observar a resposta da arquitetura N1: como o processamento da imagem do sensor é síncrono e acoplado diretamente à lógica de decisão do freio, a latência do processador salta para **750 ms**.
3. Resultado físico da falha N1: a janela de 350 ms é violada, o veículo percorre 16 metros adicionais sem frenagem, resultando em colisão simulada.
4. Diagnóstico ATAM N1:
   * **Débito Arquitetural Mapeado**: Ausência de priorização de interrupções de hardware; falta de redundância de sensores; dependência de rotinas de polling síncrono.
   * **Classificação ATAM**: 🔴 **Risco Não Controlado** (Falha catastrófica de segurança física e indisponibilidade de serviço em tempo real).

#### Passo 3: Refatoração para Malha Fechada N4 (Tempo: 12 minutos)
1. Transitar para a Tela 3 (Estúdio de Refatoração).
2. Aplicar táticas de **Malha Aberta (N3)**: separação de barramentos de comunicação (CAN bus) e telemetria básica de saúde dos sensores.
3. Ativar táticas de **Malha Fechada Cibernética (N4)**:
   * *Sensor Cibernético de Integridade*: monitora o *heartbeat* e a taxa de quadros dos sensores a cada 5 ms.
   * *Atuador de Recuperação Passiva/Ativa*: no caso de ruído ou degradação no sensor óptico, o atuador chaveia instantaneamente para a fusão de dados com o radar ultrassônico (redundância ativa).
   * *Preempção de Lógica*: thread dedicada de tempo real com prioridade máxima para acionamento do freio de emergência (*Real-Time Operating System - RTOS kernel*).
4. Clicar em `Executar Re-Avaliação ATAM`.

#### Passo 4: Validação Lado a Lado na Tela 4 e Conclusão ATAM (Tempo: 8 minutos)
1. Acessar a Tela 4 para a execução simultânea.
2. Analisar o comportamento temporal: no exato momento em que o sensor principal sofre degradação (t = 50 ms), a curva N1 dispara para 750 ms.
3. Na curva N4, o atuador cibernético efetua o *failover* para o radar em t = 62 ms, finalizando a tomada de decisão e acionamento hidráulico em **95 ms** (amplamente seguro frente aos 350 ms).
4. Registrar as conclusões do grupo no relatório ATAM final.

### Tabela de Evolução ATAM — Grupo 4 (Frenagem ADAS)

| Elemento Avaliado | Estado no Código N1 ("Só RF") | Tática Aplicada (N4) | Resultado ATAM no N4 |
| :--- | :--- | :--- | :--- |
| **Tempo de Decisão de Freio** | 750 ms (Colisão simulada) | Priorização RTOS + Thread Dedicada | 🟢 **Não-Risco** (95 ms medidos) |
| **Tolerância a Falha de Sensor** | Trava da aplicação por timeout | Redundância Ativa + Fusão de Dados | 🟢 **Não-Risco** (Failover automático) |
| **Confiabilidade de Barramento** | Perda de mensagens por saturação | QoS de Barramento CAN + Isolamento | 🟡 **Risco Controlado** (Monitorado) |

---

## 5. Síntese de Conclusões e Diagnóstico de Maturidade (Escala Arakaki)

A realização deste roteiro de testes na aplicação interativa permite que a Turma T17 consolide as seguintes conclusões fundamentais sobre o Controle de Qualidade Arquitetural:

```
[ N1: Programação sem Controle ]
   └── Foco único em Requisitos Funcionais ("Só RF")
   └── Chamadas síncronas, acoplamento 3-Tier, sem tratamento de estresse
   └── Diagnóstico ATAM: RISCOS NÃO CONTROLADOS (Estouro de SLA)

                 │
                 ▼ (Aplicação de Táticas de Desacoplamento & Observabilidade)

[ N3: Malha Aberta Cibernética ]
   └── Filas assíncronas, Circuit Breakers, logs e métricas de infraestrutura
   └── Redução expressiva da latência média
   └── Diagnóstico ATAM: Transição para RISCOS CONTROLADOS

                 │
                 ▼ (Aplicação de Sensores e Atuadores de Autonomia)

[ N4: Malha Fechada Cibernética ]
   └── Sensores de anomalia de negócio + Atuador automático de failover/autoscale
   └── Garantia matemática e determinística de SLA sob ataque ou carga
   └── Diagnóstico ATAM: Transformação de débitos em NÃO-RISCOS e ROBUSTEZ
```

### Principais Conclusões Acadêmicas para os Grupos PBL:

1. **O Código "Só RF" é um Gerador de Débito Técnico**: Construir sistemas focados apenas em atender a funcionalidade visível cria uma ilusão de sucesso nos testes unitários, mas colapsa sob cenários reais de carga (como demonstrado pelo estouro de 1.200 ms no Trading e 750 ms no ADAS).
2. **O ATAM como Ferramenta de Governança**: O método ATAM não é apenas um relatório passivo; ele atua como o instrumento que expõe os *trade-offs* e força a equipe de engenharia a justificar a escolha de táticas não-funcionais.
3. **A Malha Fechada (N4) como Garantia de Confiabilidade**: A verdadeira maturidade arquitetural só é atingida quando a aplicação deixa de ser reativa (dependente de intervenção humana ou avisos de clientes - N2) e passa a ser auto-regenerativa, utilizando sensores de anomalia e atuadores cibernéticos para sustentar o SLA em tempo real.
