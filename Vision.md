User Story No 1 - regular work
==============================

Login
-----

You seat in front of your computer/notebook and click cheshirenet icon
on the desktop. New browser window appeared pointing to some URL at
localhost, where cheshirenet node, running as Unix daemon/windows
service answers to user http requests.

You see collection of userpics of the local users (your, your spouse's and
your cat's), and click on one. Password prompt pops up and you type in
your password.

System greets you "Welcome *nickname*".

If you mistype password some completely different nickname appears, and
you have to press back button in your browser to reenter password.

Really it is possible to for several users to share same userpic and
just have different passwords.

Work with system
----------------

After you've logged in, your home screen appears. It should be divided
in two areas — newsfeed and library. Newsfeed is where some volatile
content, downloaded by your cheshirenet node while you haven't checked
it, appears — news items, answers to your comments  in the discussions,
friend blog entries and so on.

Library is some permanent content which you intent to keep at hand, such
as books of favorite authors or manuals for software you use daily. 

They are organized into some thematic topics. You can reorganize them by
adding your own tags, which your system honor more than tags, set by
other people.

This content is like regular web pages. It can contain hyperlinks, which
point to other cheshirenet documents, and if you click on such link, it
wouldb be followed, provided that target document is in the cache
storage of your node.

Same for newsfeed - It is your node and you can reorganize content. 

You also can find some person whose decisions you trust, and tell system to
honor his tags more, than others. 

By default, your tags, your likes and your comments would be propagated
to other people's nodes.

Request info
------------

Once you click on the link on some page and there comes message from
your cheshirenet node, that this document is not found locally and was
never seen before.

You have a option to just close this message, and go on, or ask your
node `please find your document for me'. In later case, next time when
your node connects to some other node (which happen invisible for user
if your computer is connected to the internet) it would ask peer node if
it has this document. It would in turn ask its peers and sooner or later
document would be found and passed to you over chain of peers.

Subscribing to the news feeds
-----------------------------

One day you somehow discover that there is interesting news feed or blog
somewhere in the cheshirenet. You want to read it. So, you hit link
`subscribe' and enter name of the feed you found out. Somewhen later,
when it would be found on one of your peers and downloaded, its
information would appear among your new item.

User story No 2 - Got a new device
==================================

When you buy a new device, be it smartphone or tablet or notebook, you
want to bring your customized information environment to it.
So, you download and setup chesirenet software. Then you bring your
userpic (with your private signing key steganographically embedded in
it) from old device to new one, and instead of picking existing userpic
on the startup page, hit `Browse' button and upload your one.

Then you log in and initiate synchronization of your new node with
existing one in the local network. It would download set of encrypted
user prefrences along with content, and you get set of your
subscriptions and so on.

User story No 3 - Exchange with stranger
========================================

Suppose you walk into cafe and get your notebook from your bag. It wakes
up from sleep, connects to local Wi-Fi, cheshirenet service running in 
the background sniffs around, and you recieve a notification message in
the system tray
`another cheshirenet node with id ... found in the neigbourhood. Sync?'.

You can choose to sync or not to sync, and can choose whether you expect
this node be your regular peer or just casual contact which never
repeats. In later case you'll not accept this peer request for search of
info among your other peers, and peer wouldn't accept your request.
 
If as with nicknames, node names are generated programmatically from
public keys, so if your meet some person you know in the crowded place
where several cheshirenet nodes available on local WiFi network, he can
easily point it out on your screen `this is mine'.

User store No 4 - Oppressive government
=======================================

Suppose that some authority, i.e. US border guards, forces you to
reveal your cheshirenet password and you know that your radical
political views would prevent you from entering US. 

You obediently give them some password, and show which userpic to click.
They log in as `you', see some nickname and search content of your
cheshirenet spool for messages authored with this nickname. They find
some photos of nice furry kittens, some photos of you making barbecue
and nothing more.

Idea is that entering ANY password into cheshirenet node would decrypt
any userpic into some working secret key. Just different passwords
produce different secret keys (and same password applied to different
userpics too). If you expect IRGC people to pay you sudden late visit, you
should take some preparations. Just invent other password for you
regular userpic, memorize nickname, generated when logging in with this
password, and post some innocent content using this identity. 

Then you can more or less plausibly deny than political opinions posted 
by your main identity is yours. 

Of course if you post photos from barbecue from this identity too or
wear badge with your cheshirnet nickname on some Sci-Fi convent, they'll
possibly be able to incriminate you anyway.

User story No 5 - Natural disaster
==================================

Suppose there is some region where internet and cellular 
connectivity disappeared and is not expected to appear soon. 
May be due to flooding or due to war.

But people still live here and still have their notebooks mobile phones
and wi-fi routers working. May be there even is some public transport
which goes on regular schedule.

Bus driver drives into some town which is not affected by disaster and
syncs cheshirenet node on his mobile to some internet-connected node,
say on bus station or nearest cafe. (It propbably would be faster to
sync with local node than connect to internet and find nodes there).

Then he drives into internet deprived area and in each village someone
waits him with wifi routier ready to connect and sync, say local postman
or shop keeper. Other people in the village than get news from this wifi 
network. 

Thus people stay connected to the outside world although no internet
provider can provide them connectivity, and also can run some local
newsgroups.

People in outside world which are interested in events in this
problematic region can also get this news, because bus driver's node
pushes them to node in the internet-connected place where they are
distributed further.







