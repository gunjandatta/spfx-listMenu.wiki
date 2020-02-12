### [[Previous Step|Step 1]]

# Configure Project

## [Update the SPFx Configuration](https://gunjandatta.github.io/extras/bs/spfx)

### config/config.json

Update the project configuration to reference the ```jslink-menu.js``` from the [previous example's](https://github.com/gunjandatta/sp-jslinkmenu/wiki) library as an external resource. This will ensure we do not duplicate the code.

```
  "externals": {
    "jslinkMenu": {
      "globalName": "JSLinkMenu",
      "path": "https://dattabase.sharepoint.com/clientsideassets/jslinkMenu/jslink-menu.js"
    }
  },
```

_Although the path should be the CDN url, it may take time for the file to be available. For this example, we will use the actual path to ensure it's loaded. The url should be ```https://publiccdn.sharepoint.com/dattabase.sharepoint.com/clientsideassets/sp-banner/sp-banner.js```._

### config/serve.json

We will reference the list created in the [sp2013 solution](https://github.com/gunjandatta/sp-jslinkmenu/wiki).

```
"serveConfigurations": {
  "default": {
    "pageUrl": "https://dattabase.sharepoint.com/sites/demo/lists/JSLinkDemo/AllItems.aspx",
    "customActions": {
      "28417b84-019e-4563-bc68-fbfb21a8d914": {
        "location": "ClientSideExtension.ListViewCommandSet.CommandBar"
      }
    }
  },
  "navBar": {
    "pageUrl": "https://dattabase.sharepoint.com/sites/demo/lists/JSLinkDemo/AllItems.aspx",
    "customActions": {
      "28417b84-019e-4563-bc68-fbfb21a8d914": {
        "location": "ClientSideExtension.ListViewCommandSet.CommandBar"
      }
    }
  }
}
```

### [[Next Step|Step 3]]