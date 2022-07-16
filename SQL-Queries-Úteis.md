### SQL Queries Úteis

#### Identificação de Usuários com Órgãos e Lotações

```sql
-- Considerando um usuário 'José da Silva', vamos procurar com ILIKE '%jose%silva%' sem acentos

SELECT
  dpp.sesb_pessoa || dpp.matricula "Código"
 ,dpp.nome_pessoa
 ,cpou.sigla_orgao_usu_completa
 ,dpl.sigla_lotacao
FROM dp_pessoa dpp
  INNER JOIN cp_identidade cpi on cpi.id_pessoa = dpp.id_pessoa
  INNER JOIN dp_lotacao dpl ON dpl.id_lotacao = dpp.id_lotacao
  INNER JOIN cp_orgao_usuario cpou ON cpou.id_orgao_usu = dpl.id_orgao_usu
WHERE dpp.nome_pessoa_ai ILIKE '%jose%silva%'
  AND cpi.his_ativo = 1 -- Ativos
  AND dpp.data_fim_pessoa is null -- Não expirados
;
```

#### Alterar senha de usuários

- Shellscript para gerar senha

```sh
# Considerando a senha '123456':

$ echo -n '123456' | md5sum | cut -d' ' -f1

# e10adc3949ba59abbe56e057f20f883e
```

- SQL para atualizar hashes das senhas no banco de dados (por código)

```sql
UPDATE cp_identidade
SET senha_identidade = 'e10adc3949ba59abbe56e057f20f883e' -- HASH MD5 DE '123456'
WHERE id_pessoa IN (
  SELECT p.id_pessoa
  FROM dp_pessoa p
  WHERE (p.sesb_pessoa || p.matricula) IN ('MAT123456') -- MATRÍCULA
    AND p.id_pessoa = id_pessoa
)
```

- SQL para atualizar hashes das senhas no banco de dados (todos)

```sql
UPDATE cp_identidade
SET senha_identidade = 'e10adc3949ba59abbe56e057f20f883e' -- HASH MD5 DE '123456'
```