# 🐧 Linux Incident Response: billing-api degradada

Investigação e correção de um incidente em produção **usando só Linux básico**, num laboratório com Docker.
É a minha documentação do lab **[Linux Básico para DevOps](https://github.com/marialazara/linux-essentials)**, da [Maria Lazara](https://www.youtube.com/@marialazaradev).

> **O incidente (fictício):** a `billing-api`, que processa pagamentos, estava **rodando mas rejeitando transações**. A causa era uma migração de dados feita na noite anterior que copiou arquivos corrompidos. A correção foi um **rollback** da configuração, seguindo o plano da própria mudança.

## 📂 O que tem aqui

| Arquivo | O que é |
|---|---|
| [`postmortem.md`](postmortem.md) | O relatório do incidente: linha do tempo, causa raiz, correção e o que mudar pra não acontecer de novo |
| [`runbook-investigacao.md`](runbook-investigacao.md) | O meu **passo a passo de investigação**, que serve pra qualquer servidor Linux com problema |
| [`comandos.md`](comandos.md) | Cola dos comandos que usei, com as pegadinhas que encontrei no caminho |

## 🔁 Como eu investiguei (resumo)

```
1. Reconhecer      → onde estou, quem sou, como está a máquina   (uname, whoami, df, free)
2. Sintoma         → o serviço roda? o que o log diz?             (ps aux, tail, tail -f)
3. O que mudou?    → documentação e log da mudança (GMUD)         (find, cat)
4. Causa raiz      → configuração e dados                         (cat, ls -la, diff)
5. Corrigir        → backup antes, rollback, permissões de volta  (cp, chmod, nano)
6. Validar         → o serviço voltou? os logs confirmam?         (ps, tail -f)
7. Comunicar       → o que houve, o que foi feito, próximos passos
```

## 🧠 O que eu levo desse lab

- **Olhar antes de mexer.** Os primeiros comandos não mudam nada: só respondem "onde estou e como a máquina está".
- **"Rodando" não é o mesmo que "funcionando".** O processo estava de pé, e mesmo assim o serviço estava quebrado.
- **A primeira pergunta num incidente é "o que mudou?"** A resposta estava na documentação da mudança da noite anterior.
- **Validação de mudança tem que testar o dado, não só se o serviço sobe.** Foi assim que a corrupção passou batido.
- **Backup antes de editar, permissão de volta depois.** Desfazer tem que ser fácil, e o arquivo de config voltou a ser só-leitura.

## ▶️ Rodar o lab

Precisa de Docker. As instruções completas estão no [repositório da Maria](https://github.com/marialazara/linux-essentials).

```bash
docker run -it --name devops-investigation marialazaradev/linux-essentials:latest
```

## 🙏 Créditos

O cenário, a imagem Docker e o material do curso são da **Maria Lazara** ([GitHub](https://github.com/marialazara/linux-essentials) · [YouTube](https://www.youtube.com/@marialazaradev)). Este repositório é **só a minha documentação** do que fiz e aprendi.

---
Feito por [Nathan](https://github.com/NathanCyber-Sec) · estudando **Infra Linux → DevOps/SRE**
