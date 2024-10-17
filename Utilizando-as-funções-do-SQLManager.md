# Como usar

### Para utilizar o SQLManager é bem simples e intuitivo. Aonde todas as suas funções e parâmetros são autoexplicativos.

## Como posso criar uma tabela?

### Para criar uma tabela é bem simples. Sendo necessário apenas configurar o "TableModel" de acordo com suas necessidades.

<br/>

```java
public static void main(String[] args) {
    try {
        TableModel tableModel = new TableModel("Users"); //Instanciando a classe "TableModel" passando apenas como parâmetro o nome da tabela
        tableModel.appendPrimaryKey("id", "INT", true, true, true); //Coluna primary key, aonde recebe valores do tipo INT, são auto incrementados, são únicos e não podem ser nulo
        tableModel.appendColumn("nome", "VARCHAR(64)", true); //Coluna aonde recebe valores do tipo VARCHAR, com limite de 64 caracteres e não pode ser nula
        tableModel.appendColumn("email", "VARCHAR(32)", true); //Coluna aonde recebe valores do tipo VARCHAR, com limite de 32 caracteres e não pode ser nula
        tableModel.appendColumn("idade", "TEXT", true); //Coluna aonde recebe valores do tipo TEXT, aonde não pode ser nula
        SQLManager.createTable(tableModel); //Executando o código SQL para criar a tabela
    } catch (Exception e) {
        throw new RuntimeException(e);
    }
}
```

## Como posso deletar uma tabela?

### Para deletar uma tabela, basta apenas que você informe o nome da tabela, utilizando a função "dropTable".

<br/>

```java
public static void main(String[] args) {
    try {
        SQLManager.dropTable("Users");
    } catch (Exception e) {
        throw new RuntimeException(e);
    }
}
```

## Como posso inserir valores em minha tabela?

### Para inserir valores, é necessário que você configure o "InsertModel", passando seus devidos parâmetros.

<br/>

```java
public static void main(String[] args) {
    try {
        InsertModel insertModel = new InsertModel("users"); //Instanciando a classe "InsertModel" passando apenas como parâmetro o nome da tabela
        insertModel.appendValue("nome", "João Victor"); //Desta forma, você insere o valor na tabela. Sendo a chave o nome da coluna e o valor o valor a ser inserido.
        insertModel.appendValue("email", "joaovictor17082006@gmail.com");
        insertModel.appendValue("idade", "18");

        SQLManager.insertValue(insertModel); //Executando  o código SQL para inserir na tabela
    } catch (Exception e) {
        throw new RuntimeException(e);
    }
}
```

## Como posso selecionar um determinado valor na minha tabela?

### Para selecionar valores na tabela, não é necessário configurar nenhum model. Aonde é necessário informar nessa sequência, o nome da tabela, coluna no qual você quer receber o valor, coluna de pesquisa (Qual você quer utilizar para fazer a filtragem), valor para comparação (O valor pelo qual vai ser igual ou diferente da condicional usada) e a condicional pela qual vai ser usada na comparação (=, >, <, >= ou <=). Dependendo da condicional apresentada, pode ser que retorne mais de um valor, então por isso essa função retorna uma lista de objetos. Neste exemplo, a função retornará o valor da coluna "nome", em todas as linhas que possui a coluna "id" com o valor correspondente a "1".

<br/>

```java
public static void main(String[] args) {
    try {
        List<Object> values = SQLManager.selectValue("users", "nome", "id", "1", "=");
        System.out.println(values.toString());
    } catch (Exception e) {
        throw new RuntimeException(e);
    }
}
```

### Caso precise selecionar todos os valores, basta utilizar a função "selectAll". Aonde só é necessário informar qual o nome da tabela. A função retorna uma lista de maps, do tipo Map<String, Object>. Aonde a chave do map seria a coluna e o value, seria o valor correspondente a essa coluna. 

<br/>

```java
public static void main(String[] args) {
    try {
        List<Map<String, Object>> values = SQLManager.selectAll("users");
        System.out.println(values.toString());
    } catch (Exception e) {
        throw new RuntimeException(e);
    }
}
``` 

## Como posso deletar linhas na minha tabela?

### Para deletar uma linha, é bem parecido com o insert. Sendo necessário informar nessa sequência, o nome da tabela, coluna de pesquisa (Qual você quer utilizar para fazer a filtragem), valor para comparação (O valor pelo qual vai ser igual ou diferente da condicional usada) e a condicional pela qual vai ser usada na comparação (=, >, <, >= ou <=). Neste exemplo, a função irá deletar todos os usuários que tiverem o valor da coluna "id", igual a "1".

<br/>

```java
public static void main(String[] args) {
    try {
        SQLManager.deleteRow("users", "id", "1", "=");
    } catch (Exception e) {
        throw new RuntimeException(e);
    }
}
```

### Caso precise deletar todas as linhas, basta utilizar a função "deleteAllRow". Aonde só é necessário informar qual o nome da tabela.

<br/>

```java
public static void main(String[] args) {
    try {
        SQLManager.deleteAllRow("users");
    } catch (Exception e) {
        throw new RuntimeException(e);
    }
}
```

## Como posso atualizar um valor de uma coluna?

### Para atualizar o valor de um coluna, é bem simples. Aqui também não é necessário informar nenhum model, sendo necessário as seguintes informações nessa sequência, nome da tabela, coluna no qual vai ter seu valor atualizado, o novo valor dessa coluna, coluna de pesquisa (Qual você quer utilizar para fazer a filtragem), valor para comparação (O valor pelo qual vai ser igual ou diferente da condicional usada) e a condicional pela qual vai ser usada na comparação (=, >, <, >= ou <=). Neste exemplo, a função irá atualizar a coluna "nome", em todas as linhas no qual o valor da coluna "id", for igual a "1".

<br/>

```java
public static void main(String[] args) {
    try {
        SQLManager.updateColumn("users", "nome", "João Pedro", "id", "1", "=");
    } catch (Exception e) {
        throw new RuntimeException(e);
    }
}
```