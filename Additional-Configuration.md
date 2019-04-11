Here you will find the description for the additional configurationof bdd-web-app.

# Run on different browsers

The default browser is google chrome. 
If you want to use another browser set the system parameter: `browser=[BROWSER]`.

Supported browsers are: HtmlUnit (Headless), Firefox, Chrome, Edge, Internet Explorer (IE), Opera and Safari.
E.g. if you want to test with firefox you can use this VM-Parameter: `-Dbrowser=firefox`.

## Portable browser

You can use portable browsers by: `browser.path=[BROWSER_PATH]`.

Supported portable browsers are: Firefox, Chrome, and Opera.
E.g. if you want to use firefox portable you can use this VM-Parameters: ``` -Dbrowser=firefox -Dbrowser.path="[Base_path]\FirefoxPortable\App\Firefox\firefox.exe"```.

# Webdriver management

The instrumentation drivers will be updated automatically before running the stories.

In an intranet you will probably need a http proxy to update the drivers:
`webdriver.proxy.host=[PROXY_HOST]`
`webdriver.proxy.port=[PROXY_PORT]`

When you updating Firefox or Opera drivers you will often get the status code 403 from Github.
You can prevent this by setting a token. A description can be found here: https://github.com/bonigarcia/webdrivermanager.

# Reporting

The framework extends the reporting from JBehave by screenshots. The screenshots are linked in the JBehave Report and stored in a separate folder "target/jbehave/screenshots".

By default, screenshots are only taken in case of an error, but it can also be activated for all successful displayed pages.
You can active this by setting `screenshot.onsuccess=true`

