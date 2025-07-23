Alias: Azure Web Apps, Windows Azure Web Sites
- Websites were hosted on IIS 8.0 running on a custom version of Windows Server 2012.
  - it also support Linux and container environments (since 2017)

- It integrate with Github, Azure DevOps or generic Git repo

## app service style (type)
- Web apps
  - You can choose either Windows or Linux as the host OS.
- API apps
  - OpenAPI support
  - Can be published to Azure Marketplace
- **WebJobs**
- Mobile apps (back-ends)
  - Device Sync
    - local db (often SQLite) sync via SyncContext (an object in Client SDK `Microsoft.Azure.Mobile.Client`)
  - Built-in support for SSO with identity providers (Google, Facebook, X)
  - Push notifications
  - Support dev platforms (Xamarin, React Native)
  - basic API app feature
    - support nodejs and C# language


## Tier
- [Free]: up to 10 websites with 1 GB of content storage, and is limited to 165 MB of daily data egress

