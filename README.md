# WordPress em Docker – CV

Instância WordPress (com MySQL e phpMyAdmin) criada na Ficha 6 de Engenharia de Software.

## Acesso

| Serviço    | URL                         | Utilizador | Password           |
|------------|-----------------------------|------------|--------------------|
| WordPress  | http://localhost            | –          | –                  |
| wp-admin   | http://localhost/wp-admin/  | `josem`    | `moBFlRo2rsfYawOU` |
| phpMyAdmin | http://localhost:8081/      | `root`     | valor de `MYSQL_ROOT_PASSWORD` no `.env` |

- Porta do WordPress: **80**
- Porta do phpMyAdmin: **8081**

## Estrutura

```
WordPress/
|-- docker-compose.yml
|-- db/
|   `-- backup.sql      <- mysqldump da base de dados
|-- wp-content/         <- temas, plugins e uploads
`-- README.md
```

## Como repor

1. Criar o ficheiro `.env` (não está no repositório) com:
   ```
   MYSQL_ROOT_PASSWORD=...
   MYSQL_USER=wp_user
   MYSQL_PASSWORD=...
   ```
2. Arrancar os contentores:
   ```bash
   docker compose up -d
   ```
   Na primeira execução, o MySQL importa automaticamente `db/backup.sql`
   (a pasta `db/` está montada em `/docker-entrypoint-initdb.d`).
   A pasta `wp-content/` está montada diretamente no contentor do WordPress.
