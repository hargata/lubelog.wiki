## How to Run
1. Download latest published release on GitHub
2. Extract zip file
3. Run CarCareTracker.exe
4. Navigate to the URL the console app claims to be listening on.

By default this application will launch at http://localhost, and because it runs on localhost, you might not be able to hit it from other devices connected to your network without doing some configuration.

## Configuration.
This app runs on Kestrel so all you need to do is configure appSettings.json to use either your IPv4 address or even implement https.
Examples will be provided below for sample https implementation, but if you need more information you can refer to [MSDocs](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/servers/kestrel/endpoints?view=aspnetcore-8.0#configure-http-protocols-in-appsettingsjson)
