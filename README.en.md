# DoculA · Diagram workspace

This frontend is Module 5 of an academic software documentation platform. It takes a pasted code sample or a selection of project files and lets users preview the diagram and export its PlantUML source. [Documentação em português](README.md)

## How a diagram is made

1. Choose a diagram type and either paste synthetic code or select authorized files from the project artifact list.
2. The browser builds a request for the gateway. The gateway coordinates the parser, diagram service and any AI processing.
3. The interface displays the returned PlantUML and offers source, SVG and PNG exports. Recent diagrams are stored in the browser. Saving a result to the project is a separate option.

The [HTML](index.html) defines the workspace. [Browser logic](src/app.js) handles integration context, file selection, gateway calls, preview and export. [Styles](src/styles.css) and [the Node server](server.js) are separate from the gateway and its services.

## Local setup

With Node.js and npm installed, run these commands in the repository root.

```sh
npm test
npm start
```

The [package scripts](package.json) use Node built-ins. The server defaults to [port 8080](http://localhost:8080). Use an isolated development environment. The test command checks JavaScript syntax only.

For an integrated session, check the gateway and sign-in URLs in [the configuration](src/config.js) before opening the page. Use authorized test services and enter through Module 1. A standalone browser session may redirect to sign-in. This repository does not include the other services.

## Data handling

Use fictional examples for demonstrations. The gateway receives the selected input or artifact references. Image previews and exports can send encoded diagram text to the public PlantUML server. Encoding does not hide source content. Keep credentials and confidential project material out of examples and shared URLs. Use an isolated browser profile for testing.
