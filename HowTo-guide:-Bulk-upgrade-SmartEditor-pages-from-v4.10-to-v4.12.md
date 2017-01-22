Due to several changes in Smart Editor component, there are several changes required when upgrading from v4.10 to v4.12.

## Previous typical tag:
```asp.net
			<cammWebEdit:SmartWcms MarketLookupMode="0" runat="server" id="mainEditor"
				SecurityObjectEditMode="Website - General - Edit" 
				Docs="docs"
				DocsReadOnly="docs,~/docs,/docs"
				Media="~/media"
				MediaReadOnly="media,~/media,/media"
				Images="images"
				ImagesReadOnly="images,~/images,/images"
			>{Insert content here...}</cammWebEdit:SmartWcms>
```

## Exemplary new typical tag
```asp.net
			<cammWebEdit:SmartCommonMarkEditor MarketLookupMode="0" runat="server" id="mainEditor" CssWidth="100%" CssHeight="280px"
				SecurityObjectEditMode="Website - General - Edit" 
				Docs="docs"
				DocumentsUploadFormUrl="~/se-webupload/docsupload.aspx"
				Images="images"
				ImagesUploadFormUrl="~/se-webupload/imagesupload.aspx" 
			>{Insert content here...}</cammWebEdit:SmartCommonMarkEditor>
```

## Bulk update from old to new typical tag using GrepWin

GrepWin is a search and replace tool and can be downloaded from e.g. https://sourceforge.net/projects/grepwin/

Execute following search & replace queries with GrepWin at your root folder inclusive all sub-folders (or any other directory that makes sense to you)

### Text search 

- Search string: `<%@ Register TagPrefix="cammWebEdit" Namespace="CompuMaster.camm.WebManager.Modules.WebEdit.Controls" Assembly="cammWM" %>`
  * Replace string: `<%@ Register TagPrefix="cammWebEdit" Namespace="CompuMaster.camm.SmartWebEditor.Controls" Assembly="cammWM.CommonMarkEditor" %>`
- Search string: `<cammWebEdit:SmartWcms MarketLookupMode="0" runat="server" id="mainEditor"`
  * Replace string: `<cammWebEdit:SmartCommonMarkEditor MarketLookupMode="0" runat="server" id="mainEditor" CssWidth="100%" CssHeight="280px"`
- Search string: `</cammWebEdit:SmartWcms>`
  * Replace string: `</cammWebEdit:SmartCommonMarkEditor>`
- Search string: `DocsReadOnly="docs,~/docs,/docs"`
  * Replace string: `DocumentsUploadFormUrl="~/se-webupload/docsupload.aspx"`
- Search string: `ImagesReadOnly="images,~/images,/images"`
  * Replace string: `ImagesUploadFormUrl="~/se-webupload/imagesupload.aspx" `

### Regular expression search

- Search string: `\s*Media="~/media"\s*MediaReadOnly="media,~/media,/media"`
  * Replace string: `` (empty string)
