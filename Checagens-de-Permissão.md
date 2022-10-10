#### Java
- Considerando a permissão `SIGA-GI-CAD_ORGAO_USUARIO` (ID #342, coluna `sigla_servico` na tabela `cp_servico`), a checagem de permissões no Java pode ser feita chamando o código desta forma:

```java
// `getTitular()` e `getLotaTitular()` estão disponíveis em qualquer `SigaController`
DpPessoa titular = getTitular();
DpPessoa lotaTitular = getLotaTitular();

CpConfiguracaoBL bl = Cp.getInstance().getComp().getConfiguracaoBL();


boolean temPermissaoSiglaSimples = bl.podeUtilizarServicoPorConfiguracao(titular, lotaTitular, "SIGA-GI-CAD_ORGAO_USUARIO");
boolean temPermissaoSiglaComDescricao = bl.podeUtilizarServicoPorConfiguracao(titular, lotaTitular, "SIGA:Comentário qualquer sobre SIGA;GI:Comentário qualquer sobre GI;CAD_ORGAO_USUARIO:Meu comentário sobre CAD_ORGAO_USUARIO");		
```
