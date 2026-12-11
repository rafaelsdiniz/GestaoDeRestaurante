# Gestão de Restaurante (API)

API REST em C#/.NET para gestão de um restaurante: cardápio, pedidos, reservas de mesa, delivery e relatórios.

## Sobre

O back-end atende dois perfis de usuário: o **cliente**, que se cadastra, monta pedidos e reserva mesas, e o **administrador**, que cuida do cardápio, das mesas, dos ingredientes, das sugestões do chefe, do status de pedidos e reservas e dos relatórios de faturamento. O front-end em React fica no repositório [GestaoRestauranteFront](https://github.com/rafaelsdiniz/GestaoRestauranteFront).

## Funcionalidades

- Cadastro e login com JWT; senhas guardadas com BCrypt
- Dois perfis: `Cliente` e `Administrador` (rotas administrativas protegidas por papel)
- Cardápio separado por período (almoço e jantar) e categoria (prato e bebida), com ingredientes e imagem
- Sugestão do chefe por dia e período: itens sugeridos têm 20% de desconto no pedido
- Pedidos com três tipos de atendimento: presencial, delivery próprio (taxa fixa configurável) e delivery por aplicativo (taxa de 4% no almoço e 6% no jantar)
- Status do pedido: recebido, em preparo, pronto, entregue ou cancelado
- Reservas de mesa com janela de horário, antecedência mínima, limite de capacidade da mesa, uma reserva por mesa por dia e código de confirmação
- Endereços de entrega por usuário
- Painel do administrador: dashboard, pedidos e reservas recentes, troca do tipo de usuário
- Configuração do restaurante (horários de almoço, jantar e reservas; antecedência mínima)
- Relatórios de faturamento por tipo de atendimento e itens mais vendidos
- Migrations do Entity Framework e seed de dados de exemplo (`seed.sql`) aplicados automaticamente em desenvolvimento
- Swagger com suporte a token Bearer

## Endpoints principais

| Método | Rota | O que faz |
| --- | --- | --- |
| POST | `/api/auth/cadastro` | Cadastra um usuário |
| POST | `/api/auth/login` | Faz login e devolve o token JWT |
| GET | `/api/itemcardapio` | Lista os itens do cardápio |
| POST | `/api/itemcardapio` | Cria item do cardápio (admin) |
| GET | `/api/sugestaochefe` | Lista as sugestões do chefe |
| GET | `/api/mesa/disponiveis` | Lista as mesas disponíveis |
| POST | `/api/atendimento` | Abre um atendimento (presencial ou delivery) |
| POST | `/api/usuarios/{usuarioId}/pedidos` | Cria um pedido do usuário |
| GET | `/api/usuarios/{usuarioId}/pedidos` | Lista os pedidos do usuário |
| POST | `/api/usuarios/{usuarioId}/reservas` | Cria uma reserva de mesa |
| PUT | `/api/usuarios/{usuarioId}/reservas/{id}/cancelar` | Cancela uma reserva |
| GET | `/api/configuracoes/horarios` | Horários públicos do restaurante |
| GET | `/api/admin/dashboard` | Resumo para o painel do administrador |
| PUT | `/api/admin/pedidos/{id}/status` | Altera o status de um pedido (admin) |
| PUT | `/api/admin/reservas/{id}/status` | Altera o status de uma reserva (admin) |
| GET | `/api/relatorio/faturamento` | Faturamento por tipo de atendimento (admin) |
| GET | `/api/relatorio/itens-mais-vendidos` | Itens mais vendidos (admin) |

Também há CRUD de usuários (`/api/usuario`), endereços (`/api/usuarios/{usuarioId}/enderecos`), mesas (`/api/mesa`) e ingredientes (`/api/ingrediente`). A lista completa está no Swagger.

## Tecnologias

- .NET 10 / ASP.NET Core Web API
- Entity Framework Core 10 com SQL Server
- Autenticação JWT Bearer
- BCrypt.Net-Next
- Swashbuckle (Swagger)

## Como rodar

Pré-requisitos: .NET SDK 10 e um SQL Server (a configuração padrão usa `localhost\SQLEXPRESS` com autenticação do Windows).

```bash
git clone https://github.com/rafaelsdiniz/GestaoDeRestaurante.git
cd GestaoDeRestaurante/GestaoDeRestaurante
dotnet restore
dotnet run
```

Em ambiente de desenvolvimento a API aplica as migrations e executa o `seed.sql` sozinha ao subir. Se preferir aplicar as migrations manualmente:

```bash
dotnet ef database update
```

A API sobe em `http://localhost:5252` (ou `https://localhost:7244` no perfil https) e o Swagger fica em `/swagger`.

O seed cria um administrador (`admin@restaurante.com`) e clientes de exemplo, todos com a senha `senha123`.

## Configuração

As configurações ficam em `GestaoDeRestaurante/appsettings.json` e podem ser sobrescritas por variáveis de ambiente (use `__` no lugar de `:`):

| Chave | Para que serve |
| --- | --- |
| `ConnectionStrings:DefaultConnection` | String de conexão do SQL Server |
| `Jwt:Key` | Chave de assinatura do token (mínimo de 32 caracteres) |
| `Jwt:Issuer` | Emissor do token |
| `Jwt:Audience` | Público do token |
| `Jwt:ExpiresInHours` | Validade do token em horas |
| `Configuracoes:TaxaDeliveryProprio` | Taxa fixa do delivery próprio |

A chave JWT do `appsettings.json` é só para desenvolvimento; troque-a fora da máquina local.

## Estrutura

```
GestaoDeRestaurante/
├── GestaoDeRestaurante.slnx
├── seed.sql                  # dados de exemplo
└── GestaoDeRestaurante/
    ├── Controllers/          # endpoints da API
    ├── DTOs/                 # objetos de entrada e saída
    ├── Data/AppDbContext.cs
    ├── Enums/
    ├── Mappings/
    ├── Migrations/
    ├── Models/               # entidades (Usuario, Pedido, Reserva, Mesa, ItemCardapio...)
    ├── Repositories/
    ├── Services/             # regras de negócio
    ├── Program.cs
    └── appsettings.json
```

## Projetos relacionados

- Front-end (React): https://github.com/rafaelsdiniz/GestaoRestauranteFront

---

Desenvolvido por [Rafael Diniz](https://www.rafaeldiniz.dev).
