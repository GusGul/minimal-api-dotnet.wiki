## User Secrets
### Passo 1
`dotnet user-secrets init`
### Passo 2
`dotnet user-secrets set "ConnectionStrings:MySql" "Server=mysql-dotnet-api-gustavosalgadolima-2001.l.aivencloud.com;Port=16360;Database=defaultdb;Uid=avnadmin;Pwd=AVNS_UJqVlg2kwemzZq2Xj3K;"`

## Migrations
### Add
`dotnet ef migrations add [Migration_Name] --project Infraestructure/MinimalApi.Infraestructure.csproj --startup-project Api/minimal-api.csproj`
### Update
`dotnet ef database update --project Infraestructure/MinimalApi.Infraestructure.csproj --startup-project Api/minimal-api.csproj`
