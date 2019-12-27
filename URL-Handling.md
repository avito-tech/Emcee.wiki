When fetching remote files from your HTTP server, Emcee expects to fetch ZIP archive. Since usually you want to specify what file you are referring to, Emcee allows you to specify an exact file inside your ZIP archive via URL fragments.

For example, the following URL means fetch ZIP from `http://example.com/archive.zip`, extract it and use the file `MyApp.app` under `apps` folder.

```
http://example.com/archive.zip#apps/MyApp.app
```