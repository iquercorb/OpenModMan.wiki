A Network Repository is essentially an online server that provides a list of Mods that users can download into their local Library. In this page we will see how to create and manage a Network Repository as a provider/manager (rather than as client/user) to provide your own list of downloadable Mods to users. 

### Basic functioning

Technically speaking, a Network Repository is an XML data (called Definition) that Open Mod Manager will download (at the URL specified by user in its client side) and parse. This Repository XML Definition must be available for download through the HTTP protocol (the one you use daily in you Internet browser).

To summery, to poll a Network repository, Open Mod Manager act as **very rudimentary** internet browser to download data at a specified URL. The important point here

Ideally, this place is a web HTTP server that you own and manage and where you can upload files (typically using FTP transfer) to be accessible via Internet.