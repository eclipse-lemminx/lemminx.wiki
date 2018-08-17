# Configuration

## Client

TODO...

```
	java -classpath ... org.eclipse.lsp4xml.XMLServerLauncher
```

## Settings

Settings on initialize or changed must follow those JSON options:

```json
{
  "catalogs": [
    "catalog.xml",
    "catalog2.xml"
  ],
  "logs": {
    "client": true,
    "file": null
  }
}
```

Here a sample of JSON request message for "initialize": 

```json
{
  "jsonrpc": "2.0",
  "id": "1",
  "method": "initialize",
  "params": {
    "processId": 17880,
    "rootPath": "test/",
    "rootUri": "/test/",
    "initializationOptions": {
      "catalogs": [
        "catalog.xml",
        "catalog2.xml"
      ],
      "logs": {
        "client": true
      }
    }
    ...
}
```

### Logging

```json
{
  ...
  "logs": {
    "client": true,
    "file": null
  }
}
```

 * client: true if LSP message must be sent to the client when logging.
 * file : file path of the logging.