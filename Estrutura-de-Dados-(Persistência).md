### Armazenamento de Dados
Para este projeto, optou-se pela utilização de ficheiros **JSON** para garantir a persistência dos dados sem a necessidade de uma base de dados complexa nesta fase.

#### 1. Utilizadores (usuarios.json)
Armazena as credenciais de acesso. O nome de utilizador é utilizado como chave única.
* **Formato:** `{"utilizador": "password"}`

#### 2. Eventos (eventos.json)
Armazena os detalhes dos eventos criados pelo organizador.
* **Campos armazenados:**
    - `data`: Data do evento.
    - `preco`: Valor do bilhete (€).
    - `total_bilhetes`: Capacidade máxima.
    - `vendidos`: Contador de bilhetes já adquiridos.