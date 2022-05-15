## Configuração de par de chaves RSA _(Rivest-Shamir-Adleman)_

### Geração do arquivo de chave privada (algoritmo RS256):

```bash
ssh-keygen -t rsa -P "" -b 4096 -m PEM -f jwt-rs256.key
```

> Não adicione senha na geração desta chave!

### Geração do arquivo de chave pública:

```sh
ssh-keygen -e -m PEM -f jwt-rs256.key > jwt-rs256.key.pem.pub
```

