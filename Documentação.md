## Configuração Banco local SqlLite

Na aplicação Volvo.Teste.API e Volvo.Teste.MVC abrir o arquivo appsettings.json e alterar o caminho de criação do banco.

```sh
"ConexaoSqlite": {
    "SqliteConnectionString": "Data Source=D:\\Workspace\\Volvo.Teste\\Base\\TesteVolvo.db"
  }
```

Ao iniciar aplicação o banco será criado automaticamente.

## Documentação API 

```sh
http://localhost:12239/documentation/index.html
```

## Fluxograma Banco

 ![](https://github.com/DiegoBexa/Volvo.Teste/blob/main/ER.JPG)

