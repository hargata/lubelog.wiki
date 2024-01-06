## Introduction to Configuration
This app runs on Kestrel and runs on localhost by default, if you wish to host it so that you can reach the app from either another device or even outside the network, you will need to modify appSettings.json within the root directory.

## Configuring for IPv4.
1. Start up a CMD window and run ipconfig /all
2. Note the IPV4 address tied to your network adapter.
3. Open up appSettings.json and locate the http endpoint configuration
4. Replace localhost with your IPv4 address.
5. Save and restart the application.

## Configuring for HTTPS
If you plan on hosting and reaching this application outside of your network, you will need to configure HTTPS. Additionally, you should also enable authentication on the app.
Required Reading: [MSDN](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/servers/kestrel/endpoints?view=aspnetcore-8.0#configure-https-in-appsettingsjson)
1. Have your cert files handy.
2. Open up appSettings.json and locate the https endpoint configuration
3. Modify the values with the location of the SSL cert.
4. Save and restart the application.

```
"Kestrel": {
    "Endpoints": {
      "https": {
        "Url": "https://localhost:5000",
	"Certificate": {
		"Path": "lubelogger.pem",
		"KeyPath": "lubelogger.key"
	}
      }
    }
  },
```

[Watch This Tutorial on YouTube](https://www.youtube.com/watch?v=3u1WMfnta04)