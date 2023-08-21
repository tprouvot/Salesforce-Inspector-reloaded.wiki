
## Use Sf Inspector with a connected app


-----
If you enabled "API client whitelisting", Sf Inspector may not work anymore.
To secure the extension usage, you can use a auth flow to get an access token linked to a connected app.

1. Create a connected app.
2. Set permissions and callback url(s).
> **Warning**
> Don't forget to replace "extensionId" and "mysandboxHost" with you current extension id and org domain
* for Chrome : (chrome-extension://extensionId/data-export.html?host=mysandboxHost&)
* for firefox : (moz-extension://extensionId/data-export.html?host=mysandboxHost&)

> :warning: **Mozilla Firefox extension id is unique for each user, so you'll have to configure one callback per firefox user.**

<img alt="Connected App" src="https://github.com/tprouvot/Chrome-Salesforce-inspector/blob/master/docs/screenshots/connectedApp.png?raw=true" height="300">

3. Get Consumer Key and save it in the export page
<img alt="Client Id" src="https://github.com/tprouvot/Chrome-Salesforce-inspector/blob/master/docs/screenshots/clientId.png?raw=true">

4. Refresh page and generate new token
<img alt="Generate Token" src="https://github.com/tprouvot/Chrome-Salesforce-inspector/blob/master/docs/screenshots/generateAccessToken.png?raw=true" height="300">
