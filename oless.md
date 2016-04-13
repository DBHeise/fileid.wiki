# OLE Structured Storage
Additional information about OLESS format is available here: [Wikipedia](https://en.wikipedia.org/wiki/COM_Structured_Storage) or [MSDN](https://msdn.microsoft.com/en-us/library/windows/desktop/aa378734(v=vs.85).aspx)

It uses the [POLE Library](https://bitbucket.org/dimin/pole) to access the storage.

It then determines the filetype/extension based on the stream/storage names, and (when available) can get further detailed information (i.e. VBA macros, version information, etc) depending on the specific format.

It can identify the following OLESS types:
* irm - Microsoft Office Information Rights Managed file (IRM/DRM)
* ppt - Microsoft Powerpoint Document
* xls - Microsoft Excel Workbook
* doc - Microsoft Word Document
* pub - Microsoft Publisher Document
* vsd - Microsoft Visio Document
* msg - Microsoft Outlook Mail Message
* mpp - Microsoft Project File
* bup - AV Encapsulated container
* vba - Generic OLESS file (could be many other filetypes) with known VBA data
