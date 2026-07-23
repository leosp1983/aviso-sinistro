# aviso-sinistro

## Objetivo

Publica uma nova versão da aplicação Aviso de Sinistro nos servidores Windows.

## Como funciona

O playbook (`aviso.yml`) roda hoje só na parte Windows. Quando `publicacao == "deploy"`:

1. Baixa o pacote (`download`): baixa o zip de `{{ url }}`, descompacta e limpa os arquivos temporários.
2. Faz o deploy (`deploy_win`): copia os arquivos extraídos para a pasta da aplicação e reinicia o IIS (`World Wide Web Publishing Service`).

As roles `backup_win` (backup antes do deploy) e `rollback` (reverter para o backup) existem no projeto mas estão comentadas no `aviso.yml`, não são chamadas atualmente. O mesmo vale para o bloco inteiro de hosts Linux (`backup_linux`, `deploy_linux`), que também está comentado.

## Requisitos

- Ansible com suporte a `pywinrm` (conexão WinRM) na máquina de controle.
- Um arquivo `group_vars/all` local, criptografado com `ansible-vault`, com as variáveis reais.

## Uso

```bash
ansible-playbook aviso.yml \
  --vault-password-file .vault_pass \
  -e publicacao=deploy \
  -e url=https://.../pacote.zip
```

## Variáveis

- `publicacao`: `deploy` para publicar. Obrigatório.
- `url`: URL do pacote a baixar (role `download`).
- `user` e `pass`: credencial do usuário Windows usado nas operações de arquivo (vault, `group_vars/all`).
- `cmd` e `opts`: comando e opções de rsync, usados pela parte Linux (hoje desativada).

## Segurança

Nenhuma credencial fica em texto puro neste repositório. A senha (`pass`) fica em `group_vars/all`, criptografada com `ansible-vault`.
