# AGENTS.md

## Cursor Cloud specific instructions

This repo is a .NET 8 real-estate CRUD demo (Turkish UI) consisting of two ASP.NET Core apps in `Project.sln`:

- **`Project.Api`** — REST API + EF Core (SQL Server), serves Swagger in Development.
- **`Project.Web`** — MVC UI that calls the API over HTTP via RestSharp.

Dependency chain: **Web → Api → SQL Server**. Standard commands live in `README.md` and each project's `Properties/launchSettings.json`.

### Database (SQL Server) — must be started manually

There is no Docker Compose in the repo. SQL Server runs as a Docker container; Docker is installed in the image but the daemon and container do **not** auto-start on a fresh VM. Start them each session:

```bash
sudo dockerd &                     # start Docker daemon (backgrounded; needs a few seconds)
sudo docker start mssql            # if the container already exists
# ...or create it the first time:
sudo docker run -d --name mssql -e "ACCEPT_EULA=Y" \
  -e "MSSQL_SA_PASSWORD=YourStrong!Passw0rd" \
  -p 1433:1433 mcr.microsoft.com/mssql/server:2022-latest
```

### Connection string / API URL are overridden via env vars (do NOT edit tracked config)

`Project.Api/appsettings.json` points `ConnectionStrings:ProjectDb` at the original author's private VM IP (`192.168.1.10`), which is unreachable here. `Project.Web/appsettings.json` `ApiUrl` defaults to `https://localhost:7091`. Instead of editing these tracked files, override them with environment variables (ASP.NET Core config binding):

- API: `ConnectionStrings__ProjectDb='Server=localhost,1433;Database=ProjectDb;User Id=sa;Password=YourStrong!Passw0rd;TrustServerCertificate=True;MultipleActiveResultSets=true;'`
- Web: `ApiUrl='http://localhost:5114'` (point at the API's HTTP URL so the RestSharp call avoids self-signed HTTPS cert issues).

Gotcha: the SA password contains `!`, which triggers bash history expansion in interactive shells. Wrap the value in **single quotes** (or run from a script file) so the `!` is preserved.

### Apply EF Core migrations (once, after the DB is up)

`dotnet-ef` is installed as a global tool at `~/.dotnet/tools` (add it to `PATH`). The schema is not auto-created on startup:

```bash
export PATH="$PATH:$HOME/.dotnet/tools"
ConnectionStrings__ProjectDb='Server=localhost,1433;Database=ProjectDb;User Id=sa;Password=YourStrong!Passw0rd;TrustServerCertificate=True;MultipleActiveResultSets=true;' \
  dotnet ef database update --project Project.Api
```

### Run the apps (development)

Run each in its own shell/tmux session; use the `http` launch profiles to avoid HTTPS dev-cert friction between Web and Api:

```bash
# API (http://localhost:5114, Swagger at /swagger)
ConnectionStrings__ProjectDb='...' dotnet run --project Project.Api --launch-profile http

# Web (http://localhost:5121). Routes are controller/action based, e.g. /Home/Workplace, /Customer/Customer.
ApiUrl='http://localhost:5114' dotnet run --project Project.Web --launch-profile http
```

### Build / lint / test

- Build (also serves as the lint/compile check): `dotnet build Project.sln`
- There are **no automated test projects** in this repository.
- No seed data: list endpoints return HTTP 404 ("... not found") until records are created.
