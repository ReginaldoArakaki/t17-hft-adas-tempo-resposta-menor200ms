# Simulador HFT · Maturidade Arquitetural N1 → N4 (Turma T17)

Material de instrução do Prof. Reginaldo Arakaki sobre a **Escala de Maturidade de ADRs**, aplicada a uma plataforma didática de negociação em alta frequência (HFT).

- **SLA:** cada negociação completa em TR ≤ 200 ms no p99.
- **Orçamento:** Fase A (0→1→2→3→4→5, decisão) ≤ 100 ms; Fase B (5→1, envio e confirmação na bolsa) ≤ 100 ms.
- **Componentes:** 0 Controlador HFT · 1 Bolsa (cotação/execução) · 2 Cotador de ativos · 3 Estratégia IA (predição) · 4 Regra lógica de negócio · 5 Execução fast.

## Como usar

Abra `index.html` em qualquer navegador; não precisa de servidor. Sem internet, as fontes caem para as genéricas do sistema e o resto funciona normalmente.

| Nível | O que o aluno faz |
|---|---|
| N1 · Vibe coding | Injeta picos; liga fila, timeout e multi-thread (força-bruta): ganho de ~20% por +73% de custo |
| N2 · Processos manuais | Vê o mesmo colapso descoberto tarde, primeiro pelo cliente e depois por um alerta de infraestrutura |
| N3 · Malha aberta | Recebe alarmes e opera os atuadores à mão, com 3 s de atraso por ação |
| N4 · Malha fechada | Degrada threads e fila: o SLA se mantém, ao custo de adiar ordens não-críticas |

A página traz também o roteiro de 60 min, a matriz ATAM com 5 paradas para reflexão e um apêndice opcional sobre ADAS (latência × safety × security).

## Exportação

O botão **Exportar sessão (.txt)** gera um relatório com:

1. os parâmetros em uso;
2. o resumo por rodada (p99 máximo e médio, % fora do SLA, ordens rejeitadas ou adiadas);
3. as hipóteses ATAM dos grupos;
4. o log de eventos;
5. a série temporal em CSV (separador `;`, uma amostra a cada 0,5 s).

Quando o download não estiver disponível (por exemplo, com o arquivo aberto localmente), use **Copiar relatório**.

## Modelo

Filas fluidas por componente (capacidade, utilização ρ e backlog), com valores calibrados para a aula e não medidos em produção. No N1/N2, a força-bruta recupera no máximo ~20% do excesso de latência e a fila cresce sem limite, de propósito.

## Referências

Bass, Clements & Kazman, *Software Architecture in Practice*, 4ª ed. (caps. 4, 8, 9, 10, 11, 21, 23 e 24); método ATAM; casos da Semana 08 (Pix de R$ 0,01 no BB; apagão por falha de tempo de resposta em usina); ISO 26262, ISO 21448, ISO/SAE 21434, UNECE R155.

## Estrutura do repositório

```
index.html        simulador (abrir no navegador)
README.md         este arquivo
docs/             desenhos de referência da aula (componentes HFT; escala de maturidade)
sessoes/          relatórios .txt exportados nas aulas (t17-hft-sessao-AAAAMMDD-HHMM.txt)
```
