https://docs.microsoft.com/en-us/dotnet/core/tools/custom-templates
https://docs.docker.com/compose/compose-file/

- Extension points
  - Module constants for any extensions
  - "docker-composable" parts for containers
  - Autofac modules for any code extensions
  - xUnit tests for unit-tests
  - CLI commands
  - ASP.NET Core for middleware
    - ASP.NET Core MVC for MVC extensions

- Modules
  - Container management module
    - Portainer
    - secrets vault
  - Scheduler module
    - cron container
  - Data backup module
    - volume backup ( https://github.com/blacklabelops/volumerize )
  - Https module
    - nginx with LetsEncrypt certificates
  - Database module
    - PostgreSql cluster
  - Testing module
    - xUnit
  - Logging module
    - NLog
    - container logs integration
  - Identity Server
