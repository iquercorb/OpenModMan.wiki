A **Network Repository** is essentially an online server that provides a list of Mods that users can download into their local Library. In this page we will see how to create and manage a **Network Repository** as a provider/manager (rather than as client/user) to provide your own list of downloadable Mods to users. 

### Basic functioning

Technically speaking, a **Network Repository** is XML data (called Definition) that Open Mod Manager will download then parse. Open Mod Manager download these data through the HTTP protocol, the same used from common web navigation. That's why configuring a **Network Repository** in client side require to provide an URL, either full raw address or with prefix and suffix coordinates.

In summary, Open Mod Manager more or less act as a (very rudimentary) internet browser that request an URL and get data from a distant http server (ie. Web server), except that here, data is not usual the HTML, but XML.

### Prerequisite

In order to host/provide a **Network Repository** you need a place where to host Repository XML Definition so Open Mod Manager users can download this XML Definition at a suitable http(s) URL.

Depending your needs, you have several options as the only thing you need is that when Open Mod Manager will *ask* data at the supplied URL, the other side (the server) directly respond by the Repository XML Definition as raw text data. 

Here are the common options:

#### A private server with FTP access
The ideal case is a server you own where you can upload files via FTP. This can be a web space provided by your ISP (as this was usual back in the day) or an hosting platform where you host a web site. In that case, you simply have to upload Repository XML Definition file via FTP in the proper folder to make it available in internet. This option also make you able to upload downloadable Mods in a more suitable way.

#### A Web hosting with Content Management System
If you own a Web hosting with Content Management System such as WordPress, you also may be able to make the Repository XML Definition file available as downloadable file via a suitable URL. In this case, you will probably need to provide a raw URL address to users, since generated URL by these web site engines are often not suitable for the Repository Coordinates mechanism.
