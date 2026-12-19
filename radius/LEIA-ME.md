# RADIUS do NovaCore

É o "atendente" que responde ao NE8000 se um cliente pode entrar na internet.

Regra: o cliente só conecta se tiver contrato **ativo** no NovaCore, com login, senha
e **MAC do roteador** iguais aos do cadastro. A velocidade sai do plano (ex.: "300 MB" = 300 Mbps).

## O que precisa
1. Uma máquina Linux ligada 24 horas que o NE8000 alcance pela rede (um mini PC no POP serve).
2. Docker instalado nela.
3. Liberar o login do usuário `radius_novacore` no Supabase e definir a senha dele.
4. Copiar `.env.exemplo` para `.env` e preencher.
5. `docker compose up -d`

## No NE8000
Cadastrar este servidor como RADIUS **em teste**, num domínio separado, sem tirar o SGP.
Só trocar de vez quando todos os clientes estiverem no NovaCore.
