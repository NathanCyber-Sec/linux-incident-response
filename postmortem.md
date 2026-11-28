# 📋 Postmortem: billing-api rejeitando transações

> O cenário é **fictício** (é o lab), mas eu quis treinar escrever um postmortem do jeito que as empresas fazem. Usei o formato *blameless*: o foco é em qual processo falhou, e não em quem errou.

| | |
|---|---|
| **Serviço** | `billing-api` (processamento de pagamentos) |
| **Servidor** | `prod-web-01` |
| **Severidade** | Alta: pagamentos não eram processados |
| **Estado** | Resolvido com rollback |
| **Quem investigou** | eu, no papel de DevOps de plantão |

## 1. Resumo

Depois de uma mudança programada (GMUD) que migrou os dados de transações pra um novo diretório, a `billing-api` continuou **no ar**, mas passou a **rejeitar todas as transações** com erro de integridade de dados. A migração tinha copiado **arquivos corrompidos**. A correção foi apontar a configuração de volta pro diretório original, que estava íntegro, e reiniciar o serviço.

## 2. Impacto

- Pagamentos rejeitados enquanto o serviço lia os dados corrompidos.
- O processo da aplicação continuava rodando, então um monitoramento que só checa "o processo está de pé?" **não pegaria** o problema.

## 3. Linha do tempo (horários do cenário, UTC)

| Quando | O que aconteceu |
|---|---|
| Véspera, 22:30 | Começa a GMUD: criar `/data/billing`, copiar os dados de `/opt/seeds`, trocar o `data_directory` na config |
| Véspera, 22:45 | A GMUD é dada como concluída. A validação foi **só básica** (o serviço subiu) |
| Dia seguinte, 14:25 | Alerta: a `billing-api` não processa pagamentos, dashboard em *degraded* |
| Investigação | Servidor reconhecido → processo rodando → logs com **erro de corrupção** |
| Investigação | Achei a GMUD e o log de execução dela → a mudança da véspera vira a principal suspeita |
| Causa raiz | A config aponta pra `/data/billing`, e os arquivos lá dentro **não têm dados**, só texto de erro de migração |
| Confirmação | Os dados originais em `/opt/seeds` estão **íntegros**. O `diff` com o backup da config mostra **uma linha** de diferença |
| Correção | Backup da config → permissão de escrita → rollback do `data_directory` → config volta pra só-leitura (444) → `kill` no processo antigo e reinício |
| Validação | Logs em tempo real mostram transações sendo processadas de novo |

## 4. Causa raiz

**Direta:** o `data_directory` apontava pra `/data/billing`, que tinha arquivos corrompidos pela migração.

**Os 5 porquês:**
1. **Por que as transações foram rejeitadas?** Os arquivos de dados não tinham dados válidos.
2. **Por que não tinham?** A cópia da migração gerou arquivos corrompidos.
3. **Por que isso não foi pego na hora?** A validação da GMUD só conferiu se o serviço subia, não **o conteúdo** dos dados.
4. **Por que o serviço não reclamou ao subir?** Ele só valida os dados quando processa uma transação.
5. **Por que demorou pra perceber?** O alerta veio pelo sintoma (pagamentos parados), e não por uma checagem de integridade.

## 5. Como foi corrigido

1. **Backup antes de mexer:** cópia da config com o sufixo `.pre-rollback`.
2. **Rollback conforme o plano da própria GMUD:** `data_directory` de volta pra `/opt/seeds`.
3. **Permissão de volta:** a config era só-leitura, recebeu escrita pra edição e **voltou a ser só-leitura** depois.
4. **Reinício** da aplicação.
5. **Validação** pelos logs em tempo real.

## 6. O que deu certo

- **A GMUD tinha plano de rollback**, então a correção foi rápida e segura.
- **O backup da configuração existia**, e o `diff` mostrou exatamente o que tinha mudado.
- **Os dados originais não foram apagados** depois da migração.

## 7. O que melhorar (ações)

| Ação | Por quê |
|---|---|
| Validar **o conteúdo** dos dados depois de migrar (checksum, `sha256sum` origem × destino, contagem de linhas) | Teria pego a corrupção em minutos, ainda na janela de manutenção |
| Monitorar **taxa de erro** da API, e não só se o processo está vivo | "Rodando" não é "funcionando" |
| Manter os dados de origem até a validação completa | Foi o que salvou o rollback |
| Documentar no runbook do serviço onde ficam **config, dados e logs** | O sistema era legado e sem documentação: metade da investigação foi achar arquivo |
