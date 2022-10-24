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

#### Buscar Documento pelo seu código interno `LOT-TPD-AAAA/NNNNN`

```sql
SELECT
  cpou.sigla_orgao_usu || '-'
    || exfd.sigla_forma_doc || '-'
    || TO_CHAR(exd.dt_reg_doc, 'YYYY') || '/'
    || LPAD(exd.num_expediente::TEXT, GREATEST(LENGTH(exd.num_expediente::TEXT), 5), '0') "numero_processo"
 ,exd.id_doc
 ,'DOCUMENTOS/'
    || cpou.sigla_orgao_usu || '/'
    || exfd.sigla_forma_doc || '/'
    || exd.ano_emissao || '/'
    || exd.id_doc::TEXT
    || '.zip' "arquivo_documento"
FROM siga.ex_documento exd
  INNER JOIN siga.ex_forma_documento exfd
    ON exfd.id_forma_doc = exd.id_forma_doc
  INNER JOIN corporativo.dp_lotacao dpl
    ON dpl.id_lotacao = exd.id_lota_titular
  INNER JOIN corporativo.cp_orgao_usuario cpou
    ON cpou.id_orgao_usu = dpl.id_orgao_usu
WHERE
  cpou.sigla_orgao_usu || '-'
    || exfd.sigla_forma_doc || '-'
    || TO_CHAR(exd.dt_reg_doc, 'YYYY') || '/'
    || LPAD(exd.num_expediente::TEXT, GREATEST(LENGTH(exd.num_expediente::TEXT), 5), '0') = 'LOT-TPD-AAAA/NNNNN' -- EX.: "SEG-OFI-2022/00058"
```

#### Buscar Anexos de um Documento pelo seu código interno `LOT-TPD-AAAA/NNNNN`

```sql
SELECT
  cpou.sigla_orgao_usu || '-'
    || exfd.sigla_forma_doc || '-'
    || exd.ano_emissao || '/'
    || LPAD(exd.num_expediente::TEXT, GREATEST(LENGTH(exd.num_expediente::TEXT), 5), '0') "numero_processo"
 ,cpou.sigla_orgao_usu
 ,exfd.sigla_forma_doc
 ,TO_CHAR(exmv.dt_mov, 'YYYY') "ano"
 ,exmv.conteudo_tp_mov
 ,exmv.id_mov
 ,CASE
    WHEN exmv.conteudo_tp_mov IS NOT NULL
    THEN 'ANEXOS/'
      || cpou.sigla_orgao_usu || '/'
      || exfd.sigla_forma_doc || '/'
      || exd.ano_emissao || '/'
      || exmv.id_mov::TEXT
      || '.zip'
  END "arquivo_anexo"
 ,exd.id_doc
 ,'DOCUMENTOS/'
    || cpou.sigla_orgao_usu || '/'
    || exfd.sigla_forma_doc || '/'
    || exd.ano_emissao || '/'
    || exd.id_doc::TEXT
    || '.zip' "arquivo_documento"
FROM ex_movimentacao exmv
  INNER JOIN dp_lotacao dpl
    ON dpl.id_lotacao = exmv.id_lota_titular
  INNER JOIN cp_orgao_usuario cpou
    ON cpou.id_orgao_usu = dpl.id_orgao_usu
  INNER JOIN ex_mobil exmb
    ON exmb.id_mobil = exmv.id_mobil
  INNER JOIN ex_documento exd
    ON exd.id_doc = exmb.id_doc
  INNER JOIN ex_forma_documento exfd
    ON exfd.id_forma_doc = exd.id_forma_doc
WHERE
  cpou.sigla_orgao_usu || '-'
    || exfd.sigla_forma_doc || '-'
    || exd.ano_emissao || '/'
    || LPAD(exd.num_expediente::TEXT, GREATEST(LENGTH(exd.num_expediente::TEXT), 5), '0') = 'LOT-TPD-AAAA/NNNNN' -- EX.: "SEG-OFI-2022/00058"
  AND exmv.conteudo_tp_mov IS NOT NULL
ORDER BY exmv.id_mov DESC
```

#### Buscar usuários/lotações/órgãos com determinada permissão

```sql
SELECT
  CASE
    WHEN cpc.id_orgao_usu IS NOT NULL THEN 'ÓRGÃO'
    WHEN cpc.id_lotacao IS NOT NULL THEN 'LOTAÇÃO'
    WHEN (cpc.id_pessoa IS NULL OR cpc.id_identidade IS NULL) THEN 'USUÁRIO'
    ELSE 'OUTRO'
  END "Tipo Permissão"
 ,COALESCE(
    dpp.nome_pessoa
   ,dpl.nome_lotacao
   ,cpou1.nm_orgao_usu
 ) "Nome"
 ,CASE
    WHEN cpc.id_orgao_usu IS NOT NULL THEN cpou1.acronimo_orgao_usu
    WHEN cpc.id_lotacao IS NOT NULL THEN (cpou2.acronimo_orgao_usu || '/' || dpl.sigla_lotacao)
    WHEN (cpc.id_pessoa IS NULL OR cpc.id_identidade IS NULL) THEN COALESCE(cpi1.login_identidade, cpi2.login_identidade)
    ELSE 'OUTRO'
  END "Código"
 ,COALESCE(
    cpou1.nm_orgao_usu
   ,cpou2.nm_orgao_usu
   ,cpou3.nm_orgao_usu
   ,cpou4.nm_orgao_usu
 ) "Órgão"
 ,CASE
    WHEN cpc.id_sit_configuracao = 1 THEN 'PODE'
    WHEN cpc.id_sit_configuracao = 2 THEN 'NÃO PODE'
    WHEN cpc.id_sit_configuracao = 3 THEN 'OBRIGATÓRIO'
    WHEN cpc.id_sit_configuracao = 4 THEN 'OPCIONAL'
    WHEN cpc.id_sit_configuracao = 5 THEN 'DEFAULT'
    WHEN cpc.id_sit_configuracao = 6 THEN 'NÃO DEFAULT'
    WHEN cpc.id_sit_configuracao = 7 THEN 'PROIBIDO'
    WHEN cpc.id_sit_configuracao = 8 THEN 'SÓ LEITURA'
    WHEN cpc.id_sit_configuracao = 9 THEN 'IGNORAR CONFIGURAÇÃO ANTERIOR'
    ELSE 'N/A'
  END "Permissão"
FROM cp_configuracao cpc
  LEFT JOIN cp_identidade cpi1
    ON cpi1.id_identidade = cpc.id_identidade
  LEFT JOIN dp_pessoa dpp
    ON dpp.id_pessoa = cpc.id_pessoa
  LEFT JOIN cp_identidade cpi2
    ON dpp.id_pessoa = cpi2.id_pessoa
  LEFT JOIN cp_orgao_usuario cpou1
    ON cpou1.id_orgao_usu = cpc.id_orgao_usu
  LEFT JOIN dp_lotacao dpl
    ON dpl.id_lotacao = cpc.id_lotacao
  LEFT JOIN cp_orgao_usuario cpou2
    ON cpou2.id_orgao_usu = dpl.id_orgao_usu
  LEFT JOIN cp_orgao_usuario cpou3
    ON cpou3.id_orgao_usu = cpi1.id_orgao_usu
  LEFT JOIN cp_orgao_usuario cpou4
    ON cpou4.id_orgao_usu = cpi2.id_orgao_usu
WHERE
  EXISTS (
    -- QUERY BUSCA SERVIÇO POR SIGLA
    SELECT 1
    FROM cp_servico s
    WHERE s.id_servico = cpc.id_servico
      AND s.sigla_servico ILIKE '%EXEMPLO_CODIGO_PERMISSAO%' -- Ex.: "SIGA-GI-CAD_ORGAO_USUARIO"
  )
  AND cpc.his_dt_fim IS NULL -- PERMISSÃO ATIVA
GROUP BY
  "Tipo Permissão"
 ,"Nome"
 ,"Código"
 ,"Órgão"
 ,"Permissão"
ORDER BY
  "Nome" ASC
```
