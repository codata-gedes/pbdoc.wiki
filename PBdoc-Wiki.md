## Configuração de Ambiente Homologado

### Sistema Operacional

Ambientes homologados incluem sistemas Linux baseados em Debian (em desenvolvimento) e MUSL (para contêineres):

- Debian: [Ubuntu 20.04 x86-64](https://releases.ubuntu.com/21.04/) e derivações (testado também no [Xubuntu 20.04 x86-64](https://xubuntu.org/release/21-04/) e no [Pop!_OS 20.04 x86-64](https://pop.system76.com));
```sh
sudo apt update
sudo apt install busybox graphviz ttf-mscorefonts-installer
```

- MUSL: [Alpine Linux 3.13](https://hub.docker.com/_/alpine);
```sh
sudo apk --update --no-cache add busybox-extras graphviz ttf-freefont
```

### Servidor de Aplicação

- [JBoss EAP 7.2](https://developers.redhat.com/content-gateway/file/jboss-eap-7.2.0.zip)

### IDE

- [Eclipse 2021‑03 R](https://www.eclipse.org/downloads/packages/release/2021-03/r/eclipse-ide-enterprise-java-and-web-developers)

#### Alterar valores de configuração no `eclipse.ini`:
Argumento `-vm` apontando para a JDK 11 (por padrão, o Eclipse vem apontando pra uma JRE e precisa ser alterado para JDK)
```
-vm
/path/to/java/11/bin
```

Argumentos `-Xms` e `-Xmx`
```
-Xms2g
-Xmx4g
```

#### Projetos no Eclipse

![Projetos abertos do Eclipse](https://raw.githubusercontent.com/codata-gedes/pbdoc-assets/main/eclipse-opened-projects.png)

#### Instalar adaptador JBoss EAP 7.2
![Instalando adaptadores Red Hat](https://raw.githubusercontent.com/codata-gedes/pbdoc-assets/main/eclipse-new-server-install-redhar-jboss-adapter.png)

![Instalando adaptador Red Hat JBoss EAP 7.2](https://raw.githubusercontent.com/codata-gedes/pbdoc-assets/main/eclipse-new-server-install-redhar-jboss-7.2-adapter-1.png)

![Configuração local padrão](https://raw.githubusercontent.com/codata-gedes/pbdoc-assets/main/eclipse-new-server-install-redhar-jboss-7.2-adapter-2.png)

![Configuração da instância com JDK 8](https://raw.githubusercontent.com/codata-gedes/pbdoc-assets/main/eclipse-new-server-install-redhar-jboss-7.2-adapter-3.png)

#### Validadores Ativos

Garantir que apenas os seguintes validadores estejam ativos. Os outros, desativar tanto no _build_ automático quanto no manual.

![Validadores ativos](https://raw.githubusercontent.com/michelrisucci-codata/pbdoc-assets/main/eclipse-active-validators.png)

#### Módulos JBoss

Configurar JBoss EAP 7.2 para carregar o módulo `siga-vraptor-module` como ZIP/WAR ao invés do padrão explodido.
Isso se faz necessário porque o empacotamento deste módulo reorganiza alguns arquivos de tags TLD nas pastas `META-INF` e `WEB-INF`.

![Módulo siga-vraptor-module como ZIP/WAR](https://raw.githubusercontent.com/codata-gedes/pbdoc-assets/main/eclipse-jboss-modules-siga-vraptor-module-as-zip.png)

### PostgreSQL 13+

- Criar um banco de dados no PostgreSQL. Nos nossos exemplos utilizamos o nome `pbdoc`;
```sql
CREATE DATABASE pbdoc;
```
- Dentro do banco `pbdoc`, executar o seguinte script para garantir a criação dos _schemas_ utilizados pela aplicação:
```sql
CREATE SCHEMA corporativo;
CREATE SCHEMA siga;
CREATE SCHEMA sigawf;

-- Assumindo que o usuário "postgres" é o usuário de acesso ao sistema, executar:
ALTER ROLE postgres SET search_path TO "corporativo", "siga", "sigawf", "public";
```
