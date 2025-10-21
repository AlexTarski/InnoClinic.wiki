### Install a .NET and C#–compatible IDE
Microsoft Visual Studio, JetBrains Rider, etc.

### Install [Node.js 20+](https://nodejs.org/en/download) 

### Install the [Angular CLI](https://angular.dev/installation) globally

### Install and configure Microsoft SQL Server Express 15+

### Install and configure MongoDB ([with replication](https://www.mongodb.com/docs/manual/tutorial/deploy-replica-set/)) 

### Configure User Secrets Storage
> This works only in Visual Studio. You can use another convenient [method](https://learn.microsoft.com/en-us/aspnet/core/security/app-secrets?view=aspnetcore-9.0&tabs=windows) for managing application credentials

- Review the appsettings.json file inside each ”*.API” project
- Add connection strings to User Secrets Storage (for your local databases and other projects)
- Request additional credentials from team members, such as SMTP server credentials (if necessary)

### Install OpenSSL

### Generate SSL certificates for local development
_`server.crt`_ and _`server.key`_ files. 

- [Linux](https://linuxconfig.org/how-to-generate-a-self-signed-ssl-certificate-on-linux) 
- [MacOS](https://calvin.my/posts/using-a-self-signed-ssl-cert-on-macos) 
- Windows 10/11 users can use the generate-cert.ps1 script in repo:
    - Launch PowerShell as Administrator
    - Navigate to the script’s folder
    - Execute the following commands: <br><br>

    ``` powershell	
    Set-ExecutionPolicy Bypass -Scope Process -Force
    ```
    ```powershell
    .\generate-cert.ps1
    ```
- Place generated files in the SPAs/ssl folder

<br>

For debugging purposes, we recommend launching all APIs simultaneously.

Angular SPAs should be started from within their respective SPA folders with next command:
``` bash
npm start
```
<br>

After launching all projects you can find them on your next localhost ports (for Windows: `https://localhost:{PORT}`):
- Auth API: 10036
- Profiles API: 7036
- Documents API: 9096
- Offices API: 8269
- Client UI: 4200
- Employee UI: 4300
