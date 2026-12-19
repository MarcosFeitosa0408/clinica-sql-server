# Clínica SQL Server | Análise de dados em saúde

Projeto de portfólio em **T-SQL para SQL Server 2019+**. A partir de agendamentos, prescrições e valores cobrados, o projeto investiga faltas, faturamento por plano de saúde e retorno de pacientes.

## Perguntas de negócio

| Pergunta | Como interpretar o resultado | Consulta |
|---|---|---|
| Como varia o comparecimento por médico e especialidade? | Compare a proporção de consultas realizadas e de faltas sobre o total agendado. A capacidade total da agenda exigiria dados de horários disponíveis. | [05 · Agenda](05_ocupacao_agenda.sql) |
| Quais medicamentos aparecem com maior frequência? | O ranking mede prescrições registradas. Um paciente pode receber várias. | [06 · Prescrições](06_prescricoes.sql) |
| Como evolui a receita por plano? | Compare os valores mensais e o acumulado anual. O valor cobrado pode diferir do valor recebido. | [07 · Faturamento](07_faturamento.sql) |
| Como os médicos se comparam dentro da especialidade? | Examine percentis de receita e volume de atendimentos, considerando cada consulta uma única vez. | [08 · Ranking médico](08_ranking_medicos.sql) |
| Quantos pacientes voltam após a primeira consulta realizada? | Cada grupo reúne pacientes que começaram no mesmo mês. Compare os pacientes ativos de cada mês com o grupo inicial. | [09 · Retenção](09_retencao_churn.sql) |

## Exemplo de análise mensal

A visão `vw_faturamento_mensal` considera consultas realizadas. A consulta abaixo consolida os planos e calcula o valor médio por consulta a partir dos totais do mês.

```sql
USE clinica_db;
GO

SELECT ano, mes,
       SUM(consultas) AS consultas_realizadas,
       SUM(receita_bruta) AS receita_bruta,
       ROUND(1.0 * SUM(receita_bruta) / NULLIF(SUM(consultas), 0), 2)
           AS valor_medio_por_consulta
FROM vw_faturamento_mensal
GROUP BY ano, mes
ORDER BY ano, mes;
```

## Modelo de dados

Cada consulta liga um paciente a um médico e pode gerar várias prescrições e exames.

```mermaid
erDiagram
    plano_saude o|--o{ paciente : cobre
    especialidade ||--o{ medico : classifica
    paciente ||--o{ consulta : agenda
    medico ||--o{ consulta : atende
    consulta ||--o{ prescricao : gera
    medicamento ||--o{ prescricao : consta_em
    consulta ||--o{ exame : solicita
    tipo_exame ||--o{ exame : classifica
```

## Como executar

Use uma instância de testes do SQL Server 2019+ e o SQL Server Management Studio (SSMS), com permissão para criar bancos e objetos. Os scripts usam `GO`. Comece em uma instância sem um banco chamado `clinica_db` e execute cada etapa uma vez. Confira as mensagens antes de avançar.

1. [01 · Estrutura](01_ddl_schema.sql) cria o banco e as nove tabelas do modelo.
2. [02 · Carga inicial](02_dml_seed.sql) insere os dados de exemplo.
3. [03 · Índices](03_indexes.sql) cria seis índices, incluindo um Columnstore não clusterizado.
4. [04 · Visões](04_views.sql) cria cinco visões analíticas. Execute o exemplo mensal acima para conferir os resultados.
5. Abra as consultas 05 a 09 pelos links da tabela de perguntas. Elas podem ser exploradas individualmente.
6. [14 · Auditoria](14_triggers_auditoria.sql) é opcional. Cria a tabela `auditoria_log` e três gatilhos para registrar alterações e proteger consultas realizadas contra exclusão. O log pode conter dados pessoais. Use dados fictícios e restrinja o acesso.

## Cuidados na interpretação

- **Ranking médico.** O script 08 soma as prescrições por consulta antes de calcular os indicadores por médico. Uma consulta de R$ 150 com duas prescrições conta como um atendimento, R$ 150 em valor cobrado e duas prescrições.
- **Período de análise.** O script 08 considera o último ano em relação a `GETDATE()`. Uma carga histórica pode ficar fora dessa janela.
- **Retenção.** O script 09 usa a data da última consulta realizada em toda a base como referência para sinalizar mais de 90 ou mais de 180 dias sem consulta realizada. Esses intervalos indicam ausência de retorno registrado. Agendamentos futuros ficam fora desse cálculo. A interpretação depende da especialidade e do período coberto pela base.

## Autor

[Marcos Feitosa](https://www.linkedin.com/in/marcosfeitosa-analista/) · Análise de Dados e Business Intelligence

Licença MIT.
