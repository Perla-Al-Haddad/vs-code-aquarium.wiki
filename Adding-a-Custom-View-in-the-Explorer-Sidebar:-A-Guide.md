# Adding a Custom View in the Explorer Sidebar: A Guide
## Creating the basic view
We need to start by provisionning for the view in the package.json file

``` json
  "contributes": {
    "views": {
      "explorer": [
        {
          "type": "webview",
          "id": "aquariumView",
          "name": "VS Code Aquarium"
        }
      ]
    }
  }
```

Here, we add a view in the explorer side bar of type webview, with the id aquariumView, and the title VS Code Aquarium.
This will create an empty section in the explorer side bar titled VS Code Aquarium. We can then add elements to this side bar through the extension.ts script.

[[https://github.com/Perla-Al-Haddad/vs-code-aquarium/blob/main/docs/images/vs-code-aquarium_basic_view.PNG]]

## Adding the custom HTML

We will need to pass the view Id and the webview provider to the `registerWebviewViewProvider` function. This function is responsible for creating a webview in the side bar of vscode.

``` typescript
vscode.window.registerWebviewViewProvider(
	AquariumWebviewViewProvider.viewId,
	webviewViewProvider
)
```

A basic webview provider would look like the following:

``` typescript
var webviewViewProvider = {
	resolveWebviewView: function(thisWebview, thisWebviewContext, thisToken){
		thisWebviewView.webview.options = { enableScripts:true }
		thisWebviewView.webview.html = "<!doctype><html>[etc etc]";
	}
};
```

We must include a `resolveWebviewView` that sets the `options` and the `html` of the webview. 

We've created a hierachy of classes to create the webview provider.

[[https://github.com/Perla-Al-Haddad/vs-code-aquarium/blob/main/docs/images/AquariumWebviewClassDiagram.svg]]

``` typescript
// initialize the webview provider
let webviewViewProvider = new AquariumWebviewViewProvider(context.extensionUri);
```

The `resolveWebviewView` method in the `AquariumWebviewViewProvider` class looks like the following:

``` typescript	
resolveWebviewView(webviewView: vscode.WebviewView): void | Thenable<void> {
	this._webviewView = webviewView;

	webviewView.webview.options = getWebviewOptions(this._extensionUri);
	webviewView.webview.html = this._getHtmlForWebview(webviewView.webview);
}
```

This method sets the private webview object and sets the options and HTML of the webview. All of this code can be found in the [extension.ts file](https://github.com/Perla-Al-Haddad/vs-code-aquarium/blob/main/src/extension.ts).

## Adding custom css and html to the view

The `_getHtmlForWebview` method formats and returns the html of our view:
``` typescript
/**
 * This function formats the HTML for the webview
 * 
 * It imports the style sheets and background images and sets up the structure of the HTML
 * 
 * @param webview 
 * @returns HTML string for the webview
 */
protected _getHtmlForWebview(webview: vscode.Webview) : string {
	const stylesPathMainPath = vscode.Uri.joinPath(
		this._extensionUri,
		'media',
		'style.css',
	);
	const backgroundPathMainPath = vscode.Uri.joinPath(
		this._extensionUri,
		'media',
		'background.png',
	);

	const stylesMainUri = webview.asWebviewUri(stylesPathMainPath);
	const backgroundImageUri = webview.asWebviewUri(backgroundPathMainPath);

	return `<!DOCTYPE html>
		<html lang="en">
			<head>
				<meta charset="UTF-8">
				<meta name="viewport" content="width=device-width, initial-scale=1.0">
				<link href="${stylesMainUri}" rel="stylesheet">
				<style>
					.aquarium-view {
						background-image: url('${backgroundImageUri}');
					}
				</style>
				<title>VS Code Aquarium</title>
			</head>
			<body>
				<div class='aquarium-view'>
				</div>
			</body>
		</html>
	`;
}
```

