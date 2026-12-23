# Clínica Integrada

API de um projeto acadêmico que digitaliza o atendimento em uma clínica universitária. A aplicação reúne cadastro de pacientes, agendamentos, lista de espera, triagem e consultas.

## O que a API cobre

- Gestão de pacientes, profissionais, equipes, usuários e salas.
- Agendamento e cancelamento de atendimentos, com consulta à agenda do dia.
- Acompanhamento de triagem e consulta, com registro de observações e geração de relatórios.

O back-end usa C#, ASP.NET Core no .NET 8, Entity Framework Core, MySQL, Swagger e Docker Compose. A solução separa a [Web API](src/Apps/WebApi) do [código de domínio, aplicação e infraestrutura](src/Common).

## Como executar localmente

Com Git e Docker Compose instalados, execute:

```bash
git clone https://github.com/caio-arthur/api-clinica-integrada.git
cd api-clinica-integrada
docker compose up --build
```

O Compose sobe a API e o MySQL. Abra [http://localhost:8080/swagger](http://localhost:8080/swagger) para ver os esquemas e testar as operações. Use um ambiente local e cadastros fictícios para a demonstração.

## Demonstração do atendimento

1. Autentique-se com um usuário local com as permissões exigidas pelo endpoint. Na demonstração, use um paciente fictício, como Maria Exemplo, e os identificadores de profissionais e salas cadastrados no seu ambiente.
2. No Swagger, use `POST /api/agendamentos/consulta-triagem` para criar o agendamento e consulte `GET /api/agendamentos/hoje` para acompanhar a agenda do dia.
3. Consulte `GET /api/consultas` para localizar a consulta e use seu identificador nas operações de triagem e atendimento. Os endpoints `PUT /api/consultas/{id}/triagem/iniciar` e `PUT /api/consultas/{id}/triagem/finalizar` registram a triagem. Os endpoints `PUT /api/consultas/{id}/iniciar` e `PUT /api/consultas/{id}/finalizar` registram o atendimento.

Veja os [controllers](src/Apps/WebApi/Controllers) para consultar as permissões e os casos de uso acionados em cada etapa.

## Migrações do banco

Para gerar uma nova migração com o SDK .NET 8 e a ferramenta `dotnet-ef` da mesma versão principal, execute na raiz:

```bash
dotnet ef migrations add NomeDaMigracao --project src/Common/Infrastructure --startup-project src/Apps/WebApi --output-dir Migrations
```
