### Install dependencies

- **Install a .NET and C#–compatible IDE**<br>
Microsoft Visual Studio, JetBrains Rider, etc.

- **Install [Node.js 20+](https://nodejs.org/en/download)** 

- **Install the [Angular CLI](https://angular.dev/installation) globally**

- **Install and configure [Microsoft SQL Server 15+](https://learn.microsoft.com/en-us/sql/database-engine/install-windows/install-sql-server?view=sql-server-ver17)**

- **Install and configure [PostgreSQL 18+](https://www.postgresql.org/download/)**

- **Install and configure MongoDB ([with replication](https://www.mongodb.com/docs/manual/tutorial/deploy-replica-set/))**

- **Install [OpenSSL](https://openssl-library.org/source/)**

### Configure User Secrets Storage
> This works only in Visual Studio. You can use another convenient [method](https://learn.microsoft.com/en-us/aspnet/core/security/app-secrets?view=aspnetcore-9.0&tabs=windows) for managing application credentials

- Review the `appsettings.json` file inside each _”*.API”_ project
- Add connection strings to User Secrets Storage (for your local databases and other projects)
- Request additional credentials from team members, such as SMTP server credentials (if necessary)

### Generate SSL certificates
> [!IMPORTANT]
> For correct work application needs SSL certificates (_`server.crt`_ and _`server.key`_ files).<br>
Place SSL certificates in the SPAs/ssl folder

**For certificate generation you can use following instructions:**
- [Linux](https://linuxconfig.org/how-to-generate-a-self-signed-ssl-certificate-on-linux) 
- [MacOS](https://calvin.my/posts/using-a-self-signed-ssl-cert-on-macos) 
- Windows 10/11 users can use the generate-cert.ps1 script in repo:

    <details>
    <summary>How to use</summary><br>

    - Launch PowerShell as Administrator
    - Navigate to the script’s folder
    - Execute the following commands: <br><br>

    ``` powershell	
    Set-ExecutionPolicy Bypass -Scope Process -Force
    ```
    ```powershell
    .\generate-cert.ps1
    ```
    </details>


### Launch application

For debugging purposes, we recommend launching all APIs simultaneously.

Angular SPAs should be started from within their respective SPA folders with next command:
``` bash
npm start
```
<br>

After launching all projects you can find them on your next localhost ports (for Windows: `https://localhost:{PORT}`):
Service name | Port
-- | --
Auth API | 10036
Appointments API | 12287
Documents API | 9096
Offices API | 8269
Profiles API | 7036
Services API | 11398
Client UI | 4200
Employee UI | 4300
