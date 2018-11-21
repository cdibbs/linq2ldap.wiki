## Code coverage 

To setup free code coverage analysis in VS Code, see this:

https://medium.com/bluekiri/code-coverage-in-vsts-with-xunit-coverlet-and-reportgenerator-be2a64cd9c2f

If not using Visual Studio Code, please see .vscode/tasks.json for examples to run the build and tests.

## End-to-end testing

In VS Code, open a terminal, then launch a second pane (the icon to the right of the plus sign).
In that pane:

```bash
cd e2e-helpers
npm install
npm run serve
```

After the LDAP test server is running, you can use the other pane to run integration tests.

```
dotnet test .\Linq2Ldap.IntegrationTest\
```