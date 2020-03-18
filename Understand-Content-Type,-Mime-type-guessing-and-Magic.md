When a file is uploaded to a S3 server, the client can indicate its **media type** (MIME type) the `Content-Type` header.

(More info about media types can be found here: [MIME types definition (Mozilla docs)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Basics_of_HTTP/MIME_types)

This type info is not strictly needed, but it can be useful to render the right content when the resource is directly accessed by a web browser through it's URL.

**Often, issues are reported by users when the automatically selected "media type" is not the one that they are expecting.**  
This is the case, for example, when an user is expecting "application/javascript" to be used, but that this file is uploaded with the "text/plain" type.

