How to make a CultURIze spreadsheet:

1. Use CSV format. For column names use the exact names as stated here below.
2. The __obligatory columns__ are:
    * _PID_ - contains a persistent identifier for the object
    * _URL_ - contains a webadres to where the PID should redirect
    * _enabled_ - contains only __1__ and __0__, indicating if the link that is set up in that row is active or not. This makes it possible to disable a link, for example when copyright issues appear.
3. The __optional column__ is _document type_ - contains the document type that will be linked to the PID (URL for data, a URL for a representation and so on). Must contain only one document type (so one word). Subcategory of document types like _data/detail/_ are not permitted.
4. You can add other columns to your CSV file for information, but they will be all ignored by the tool.
5. Download a csv-template [here](https://github.com/PACKED-vzw/CultURIze/blob/master/doc/cultURIze-csv-import-template.csv)

The persistent URI’s that are created by this conversion look as follows: `http://domainnameofserver/subdirectory/subsubdirectory/.../documenttype/PID` and redirect to the URL given in the CSV-file.
