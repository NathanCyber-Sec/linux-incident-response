# 📎 Cola de comandos

Os comandos que eu usei no lab, com as dicas que eu queria ter sabido antes.

## Reconhecimento
| Comando | Faz | Dica |
|---|---|---|
| `whoami` | mostra o usuário atual | root e usuário comum enxergam coisas diferentes |
| `pwd` | mostra a pasta atual | |
| `uname -a` | sistema, kernel, hostname, arquitetura | num container, o kernel é o **do host** |
| `df -h` | espaço em disco | olhar o **Use%** |
| `free -h` | memória | olhar o **available**, não o "used" (o Linux usa RAM livre como cache) |

## Processos
| Comando | Faz | Dica |
|---|---|---|
| `ps aux` | todos os processos de todos os usuários | `a` = todos, `u` = mostra dono/CPU/RAM, `x` = inclusive sem terminal |
| `ps aux \| grep billing` | filtra pelo nome | sempre aparece o próprio `grep` |
| `ps aux \| grep [b]illing` | o mesmo, sem o `grep` aparecer | o truque do colchete |

## Arquivos e busca
| Comando | Faz | Dica |
|---|---|---|
| `find / -name "*billing"` | procura pelo nome no disco inteiro | enche a tela de "Permission denied" |
| `find / -name "*billing" 2>/dev/null` | o mesmo, jogando os erros fora | `2>` = só a saída de erro; `/dev/null` = lixo |
| `find / -type d -name "seeds" 2>/dev/null` | procura só **pastas** | `-type f` = só arquivos |
| `ls -la` | lista tudo, com detalhes e ocultos | a data mostra **quando** mudou |
| `cd /caminho` | entra na pasta | `cd -` volta pra anterior |

## Ler arquivos e logs
| Comando | Faz | Dica |
|---|---|---|
| `cat arquivo` | mostra o arquivo inteiro | bom pra arquivo pequeno (config) |
| `tail arquivo` | últimas 10 linhas | `tail -n 50` = últimas 50 |
| `tail -f arquivo` | acompanha **ao vivo** | Ctrl+C sai |
| `grep -i erro arquivo` | só as linhas com "erro" | `-i` = ignora maiúscula/minúscula |
| `diff a b` | diferença entre dois arquivos | `<` = linha do primeiro, `>` = do segundo |

## Corrigir com segurança
| Comando | Faz | Dica |
|---|---|---|
| `cp config.yml config.yml.pre-rollback` | backup antes de mexer | sempre, sem exceção |
| `chmod 644 arquivo` | dono lê e escreve, o resto só lê | o mínimo pra conseguir editar |
| `chmod 444 arquivo` | só-leitura pra todos | devolve a proteção depois |
| `nano arquivo` | edita | Ctrl+O salva, Ctrl+X sai |
| `kill <PID>` | pede pro processo encerrar (sinal TERM) | `kill -9` só em último caso: mata sem deixar o programa se arrumar |

## Redirecionamentos
| | Faz |
|---|---|
| `> arquivo` | manda a saída pra um arquivo (**apaga** o que tinha) |
| `>> arquivo` | acrescenta no fim |
| `2> arquivo` | só os erros |
| `2>/dev/null` | joga os erros fora |
| `&> arquivo` | saída e erros juntos |
| `a \| b` | a saída de `a` vira a entrada de `b` (pipe) |

## Docker (o lab)
| Comando | Faz |
|---|---|
| `docker run -it --name devops-investigation marialazaradev/linux-essentials:latest` | cria e entra no lab |
| `docker start -ai devops-investigation` | volta pro lab desligado |
| `docker attach devops-investigation` | conecta num lab que está ligado |
| **Ctrl+P, Ctrl+Q** | sai **sem desligar** (o `exit` desliga) |
