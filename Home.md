Welcome to **svyPDFViewer**! 

This wiki provides comprehensive documentation for using the **svyPDFViewer** web-component, which makes viewing PDF documents in Servoy's NGClient easy and intuitive.

# Getting Started

It's easy to get started. Simply import the [web package](https://github.com/Servoy/svyPDFViewer/releases/download/v1.0.0/pdfviewer.zip) via Servoy's Web Package Manager.

If you like to see a sample, install the example solution, [**svyPDFViewerExample.servoy**] (https://github.com/Servoy/svyPDFViewer/releases/download/v1.0.0/svyPDFViewerExample.servoy)

## Example Usage

Load document using **absolute** URL
```
elements.pdfViewer.loadDocument('http://www.cbu.edu.zm/downloads/pdf-sample.pdf');
```


Load document using URL which is **relative** to the web application's root context. For example:
- http://my-host:8080/myApplication/reports/test.pdf - this would be in production server)
- http://localhost:8080/reports/test.pdf - this would be in developer
```
elements.pdfViewer.loadDocument('reports/test.pdf'); 
```

# API Documentation

## Method Summary
Return Type | Method | Description
----------- | ------ | -----------
void|[**loadDocument**](#loaddocument)|(Re)Loads the document in the viewer


## Method Details

### loadDocument
---
Loads the specified document in the viewer. The URL can be absolute or relative. When using a relative URL, it will be resolved to the web application context

**Params** 

| Type | Name | Summary | Required
| ---- | ---- | ------- | --------
[String](https://wiki.servoy.com/display/DOCS/String) | **url** | The URL of the document | Required	