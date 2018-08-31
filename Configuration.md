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
  },
  "format": {
    "lineWidth": null
    ...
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
      },
      "format": {
        "lineWidth": 75,
        "indentationSize": 2
      }
  }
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

### Catalog

```json
{
  "catalogs": [
      "catalog.xml",
      "catalog2.xml"
  ]
}
```

### Formatting

```json
{
  ...
  "format": {
    "lineWidth": 75,
    "indentUsingSpaces": true,
    "indentationSize": 2

    TODO: ADD OTHER FORMATTING OPTIONS
  }
}
```

 * lineWidth: max amount of characters in a line
 * indentUsingSpaces: use spaces to indent instead of tab
 * indentationSize : amount of spaces when indentUsingSpaces is true
