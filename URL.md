Cheshirenet URL formats
=======================

Cheshirenet supports following URL formats:

Document link
-------------

chn://uuid

Refers to the latest available version of document with given uuid

Document part link
------------------

chn://uuid/uuid

Refers to the particular part with given content id in the document

Document version link
---------------------

chn://uuid?v=uuid

chn://uuid/uuid?v=uuid

Document version list
---------------------

chn://uuid?v=list

Produces list of all versions of given document ever seen by given node.

Whereever uuid is mentioned above it is 128-bit [RFC
4122](http://www.ietf.org/rfc/rfc4122.txt) UUID
in hexadecimal form.


User link
---------

    chn:\<uuid\>

    chn:Nickname=\<uuid\>

Where UUID is first 128 bits of the SHA-256 hash of user primary key.

Where URLs can appear
=====================

Cheshirenet URLs can appear inside HTML content of cheshirenet messages.
when cheshirenet node displays message to the user, these URLs are
converted to HTTP URLs poiting to local cheshirenet node. Something like

replacing chn:// with http://localhost:port/doc/ and chn:< with
http://localhost:port/users

URL can appear in the text of documents entered by user into cheshirenet
node. Although node should recognize HTTP URLs to itself and convert
them into chn: urls, which allows users to cut'n'paste document urls
from browser to ensure link validity.
