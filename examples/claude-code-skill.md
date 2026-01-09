---
description: Execute database operations via MCP (MySQL, PostgreSQL, SQLite)
tags: [database, sql, crud, mcp]
---

# SQLx MCP

Multi-database operations via MCP tools (MySQL, PostgreSQL, SQLite).

## Tools

| Tool | Use For |
|------|---------|
| `db_query` | SELECT queries |
| `db_insert` | INSERT records |
| `db_update` | UPDATE records |
| `db_delete` | DELETE records |
| `db_list_tables` | List tables |
| `db_describe_table` | Table schema |
| `db_list_connections` | Show connections |
| `db_health_check` | Test connectivity |

## Examples

| Request | Tool | JSON |
|---------|------|------|
| Get active users from mysql_main | `db_query` | `{"query":"SELECT * FROM users WHERE status = ?","params":["active"],"connection":"mysql_main"}` |
| Show last 10 orders from postgres | `db_query` | `{"query":"SELECT * FROM orders ORDER BY created_at DESC LIMIT ?","params":[10],"connection":"postgres"}` |
| List tables in sqlite_cache | `db_list_tables` | `{"connection":"sqlite_cache"}` |
| Describe users table in mydb | `db_describe_table` | `{"table":"users","connection":"mydb"}` |
| Add user John to mysql_main | `db_insert` | `{"query":"INSERT INTO users (name) VALUES (?)","params":["John"],"connection":"mysql_main"}` |
| Update user id=5 to Jane in postgres | `db_update` | `{"query":"UPDATE users SET name = ? WHERE id = ?","params":["Jane",5],"connection":"postgres"}` |
| Delete order id=10 from mydb | `db_delete` | `{"query":"DELETE FROM orders WHERE id = ?","params":[10],"connection":"mydb"}` |

## Workflow

1. **Parse** → Extract connection name, operation, table, conditions
2. **Tool** → query/insert/update/delete based on intent
3. **Build** → Use `?` placeholders, pass values via `params` array
4. **Execute** → Report results or affected rows

## Connection Detection

Extract connection name from user request. If omitted, use default. Unclear? List connections first.

## Parameters

- **query/insert/update/delete**: `{"query":"SQL ? placeholders","params":[],"connection":"name"}`
- **list_tables/health_check**: `{"connection":"name"}`
- **describe_table**: `{"table":"name","connection":"name"}`

## Security

- `?` placeholders required for dynamic values
- Blocked: DROP, TRUNCATE, ALTER, CREATE, GRANT
- Single statement only (no semicolons)
