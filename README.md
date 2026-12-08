# SkillPledge
Erasmus BIP CrowdApp

## How to run

The app is an ASP.NET Core MVC app (.NET 10) with Entity Framework Core and SQL Server.
On the first start in Development it creates the database and adds demo data
(12 skills, 2 demo users, 4 projects). The demo logins are in `SkillPledge/Data/DbSeeder.cs`.

### Windows lab computer (Visual Studio 2026)

1. Open `SkillPledge.slnx` in Visual Studio 2026.
2. Press **F5**. The app uses SQL Server LocalDB from `appsettings.json` – nothing to configure.
3. LocalDB needs the Visual Studio workload **"Data storage and processing"**
   (Visual Studio Installer → Modify).

### Mac (SQL Server in Docker + .NET user secrets)

1. Start **Docker Desktop** and wait for "Engine running".
2. Create the SQL Server container once (replace `[PASSWORD]` with your own strong password –
   at least 8 characters with upper and lower case letters, a digit and a symbol;
   do not use `;`, `'` or `!`, because they break the connection string or the zsh command):

   ```zsh
   docker run --platform linux/amd64 -e 'ACCEPT_EULA=Y' -e 'MSSQL_SA_PASSWORD=[PASSWORD]' \
     -p 127.0.0.1:1433:1433 --name sql2025 -v sql2025-data:/var/opt/mssql \
     -d mcr.microsoft.com/mssql/server:2025-latest
   ```

   Later you only need `docker start sql2025`.
3. Store the connection string as a user secret (outside the repository).
   In zsh, keep the single quotes around the connection string:

   ```zsh
   cd SkillPledge
   dotnet user-secrets set 'ConnectionStrings:DefaultConnection' 'Server=localhost,1433;Database=SkillPledgeDb;User Id=sa;Password=[PASSWORD];TrustServerCertificate=True;MultipleActiveResultSets=true'
   ```

4. Run the app from the folder `SkillPledge`:

   ```zsh
   dotnet run
   ```

   Open http://localhost:5134 in the browser. Stop with **Ctrl + C**, then `docker stop sql2025`.

### Common problems

| Problem | What to do |
|---|---|
| Cannot connect to the database | Windows: check that the LocalDB workload is installed. Mac: run `docker start sql2025` and check the password in the user secret (`dotnet user-secrets list`). |
| Tables are missing | Start the app once in Development – it applies the migrations itself. If the `dotnet-ef` tool is installed, you can also run `dotnet ef database update` in the folder `SkillPledge`. |
| Port already in use | Another instance is still running. Stop it with Ctrl + C, or close the other terminal or Visual Studio session. |
