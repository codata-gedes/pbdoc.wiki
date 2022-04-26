### Queries Úteis

- Alterar senha de usuários

```sh
$ echo -n '123456' | md5sum
```

```sql
UPDATE cp_identidade
SET senha_identidade = 'e10adc3949ba59abbe56e057f20f883e -- MD5 HASH DE '123456'
WHERE id_pessoa IN (
  SELECT p.id_pessoa
  FROM dp_pessoa p
  WHERE (p.sesb_pessoa || p.matricula) IN ('MAT123456') -- MATRÍCULA
    AND p.id_pessoa = id_pessoa
)
```