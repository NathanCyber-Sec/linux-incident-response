# 🐧 Linux Incident Response: a billing-api que "funcionava"

Terminei o lab **[Linux Básico para DevOps](https://github.com/marialazara/linux-essentials)**, da [Maria Lazara](https://www.youtube.com/@marialazaradev), e resolvi documentar tudo do jeito que se faz num incidente de verdade.

A ideia do lab é muito boa: você cai num container Docker que simula um servidor de produção, sem documentação nenhuma, e tem que descobrir sozinho por que a API de pagamentos parou.

## O que estava acontecendo

A `billing-api` estava **rodando**, mas rejeitando todas as transações. Isso me pegou no começo, porque o processo estava lá de pé, bonitinho, e mesmo assim nada funcionava.

Investigando, descobri que na noite anterior tinham feito uma migração dos dados pra outra pasta, e os arquivos copiados vieram **corrompidos**. A correção foi fazer o rollback da configuração, que por sorte estava previsto no plano da própria mudança.

## O que tem aqui

| Arquivo | O que é |
|---|---|
| [`postmortem.md`](postmortem.md) | O relatório do incidente: linha do tempo, causa raiz, como resolvi e o que eu mudaria |
| [`runbook-investigacao.md`](runbook-investigacao.md) | O roteiro que eu montei pra investigar qualquer servidor Linux com problema |
| [`comandos.md`](comandos.md) | Minha cola dos comandos, com as pegadinhas que eu caí no caminho |

## Como eu fui investigando

```
1. Reconhecer      → onde estou, quem sou, como está a máquina   (uname, whoami, df, free)
2. Sintoma         → o serviço roda? o que o log diz?             (ps aux, tail, tail -f)
3. O que mudou?    → documentação e log da mudança (GMUD)         (find, cat)
4. Causa raiz      → configuração e dados                         (cat, ls -la, diff)
5. Corrigir        → backup antes, rollback, permissão de volta   (cp, chmod, nano, kill)
6. Validar         → o serviço voltou mesmo? os logs confirmam?   (ps, tail -f)
7. Comunicar       → o que houve, o que foi feito, o que falta
```

## O que eu levo desse lab

- **Olhar antes de mexer.** Os primeiros comandos não mudam nada, só me dizem onde eu estou e como a máquina está.
- **Rodando não é funcionando.** Se eu tivesse olhado só o `ps`, ia achar que estava tudo certo.
- **A primeira pergunta é "o que mudou?".** A resposta estava na mudança da noite anterior.
- **Validar uma mudança é testar o dado**, não só ver se o serviço sobe. Foi exatamente isso que deixou o problema passar.
- **Backup antes de editar e permissão de volta depois.** Se der ruim, desfazer tem que ser fácil.

E uma que eu aprendi sem querer: o `ps aux | grep billing` sempre mostra uma linha a mais, que é o próprio `grep`. Já tinha visto isso acontecer num projeto meu antes. O truque do `grep [b]illing` resolve.

## Quer fazer o lab também?

Precisa de Docker. O passo a passo completo está no [repositório da Maria](https://github.com/marialazara/linux-essentials).

```bash
docker run -it --name devops-investigation marialazaradev/linux-essentials:latest
```

## Créditos

O cenário, a imagem Docker e o material são da **Maria Lazara** ([GitHub](https://github.com/marialazara/linux-essentials) · [YouTube](https://www.youtube.com/@marialazaradev)). Aqui é só a minha documentação do que eu fiz e aprendi. Valeu, Maria! 🙏

---
**Nathan** · saindo do suporte rumo a **Infra Linux e DevOps/SRE** · [GitHub](https://github.com/NathanCyber-Sec)
