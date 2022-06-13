### SQL Queries Úteis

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