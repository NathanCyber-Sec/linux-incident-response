# 🧭 Runbook: investigar um serviço com problema num servidor Linux

Montei esse roteiro depois do lab, pensando em usar em qualquer servidor que eu não conheço. A regra que eu mais quero levar: **os primeiros passos só olham, não mudam nada.**

## 1. Reconhecer o terreno
```bash
whoami          # com qual usuário eu estou?
pwd             # em que pasta?
uname -a        # que sistema, que kernel, que máquina?
df -h           # algum disco cheio? (olhar o Use%)
free -h         # memória: olhar a coluna "available"
```
> Disco em 100% derruba banco, log e aplicação. Vale checar sempre, mesmo quando "não tem nada a ver".

## 2. O serviço está de pé?
```bash
ps aux | grep [n]ome-do-servico
```
> O `[n]` impede o `grep` de achar a si mesmo. Se não sair nada, o processo **não está rodando**.

**De pé ≠ funcionando.** Se o processo existe, o próximo lugar é o log.

## 3. O que o log diz?
```bash
find / -name "*servico*" 2>/dev/null   # se eu não sei onde estão os arquivos
ls -la /var/log/<servico>/             # qual log mudou por último?
tail -n 50 app.log                     # as últimas linhas
tail -f app.log                        # acompanhar ao vivo (Ctrl+C sai)
grep -i error app.log                  # só os erros
```

## 4. O que mudou?
A pergunta mais importante de um incidente.
- Teve deploy, GMUD ou mudança recente? Procurar a documentação e o log da mudança.
- `ls -la` mostra **a data** em que cada arquivo mudou: bate com o início do problema?
- Existe backup da config? `diff config.yml config.yml.backup` mostra **exatamente** o que mudou.

## 5. Confirmar a causa antes de corrigir
- A config aponta pra onde? (`cat` no arquivo de config, geralmente em `/etc`)
- Os dados nesse lugar estão íntegros? (`ls -la` pra tamanho e data, `cat`/`head` pro conteúdo)
- O caminho de volta (rollback) está bom? Conferir **antes** de usar.

## 6. Corrigir com segurança
```bash
cp config.yml config.yml.pre-rollback   # 1. backup ANTES de editar
ls -la config.yml                       # 2. ver a permissão atual
chmod 644 config.yml                    # 3. liberar escrita, só pro dono (444 → 644)
nano config.yml                         # 4. a mudança mínima necessária
chmod 444 config.yml                    # 5. devolver a permissão original
```
> Mudar o mínimo. Uma correção grande no meio de um incidente cria outro incidente.

## 7. Validar
- Reiniciar o serviço: com systemd, `systemctl restart <servico>`. Sem systemd (como no lab): achar o PID com `ps aux`, parar com `kill <PID>` e subir de novo pelo script de inicialização.
- Conferir se o processo voltou (`ps aux`), **com um PID novo**.
- **Ler o log ao vivo** (`tail -f`) e ver o serviço **trabalhando**, não só "no ar".

## 8. Comunicar
Três linhas resolvem: **o que aconteceu**, **o que foi feito** e **o que falta** (as ações pra não repetir). Depois, um postmortem.
