#### `com.thoughtworks.paranamer.BytecodeReadingParanamer`

- **`java.lang.ArrayIndexOutOfBoundsException`**
  - Embora a aplicação já dê suporte ao Java 8, algumas classes como os _Controllers_, são incrementados via _bytecode_ por frameworks que suportam apenas classes do Java 7. Considerando este cenário, ao se deparar com o problema acima, considere a possibilidade de não utilizar API do Java 8 nestas classes.
  - Ex.: Este erro apareceu ao tentar utilizar a API `java.util.Optional` no `ExDocumentoController`, já que a classe é incrementada em _runtime_.

#### Como o PBdoc adiciona QRCode as documentos?

- Existe um processo chamado "stamp" que utiliza API de manipulação PDF para adicionar detalhes aos documentos do PBdoc. Os detalhes podem ser encontrados na classe `br.gov.jfrj.itextpdf.Stamp`, especificamente o método `stamp()`.