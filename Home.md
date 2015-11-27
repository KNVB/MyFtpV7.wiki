#MyFtpV7

Build a FTP server software is my dream!!!
I cannot found a open source ftp server which is both support UTF-8 and quota feature, so I built one.

##Configuration
/conf/server-config contains server parameter such as:

In order to provide flexibility to user to implement their own file access control,
"fileManager.classname" parameter is used to specified an object that control the file access.
The object must implement myftpserver.interfaces.FileManager interface.

"userManager.classname" parameter is used to specified the object that perform user authentication.
The object must implement myftpserver.interfaces.UserManager interface.

This package include a sqlite DB (which is resided at /user.db) that store user and file access information.
All ftp server return message are stored in res.Messages.properties file.   