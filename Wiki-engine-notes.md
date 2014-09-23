# MediaWiki
## List of wikis
Already exists.
## Dump algorithm
Already exists.
## Dump format.
MediaWiki XML dump + extras. Notes:
* https://meta.wikimedia.org/wiki/Help:Export
* https://www.mediawiki.org/wiki/Manual:Importing_XML_dumps

# DokuWiki
## List of wikis
* https://www.dokuwiki.org/dokuinstall
* https://wappalyzer.com/applications/dokuwiki
* http://wikiindex.org/Category:DokuWiki
* More: Google "Powered by DokuWiki" or inurl:doku.php
## Dump algorithm
Sketch:
* Check (XML-RPC)[https://www.dokuwiki.org/devel:xmlrpc] API availability.
* Generate list of titles (XML-RPC)
** Use 'wiki.getAllPages'. (TODO: determine if this is usable)
* Generate list of titles (do=index or ajax.php)
** Try to load https://www.dokuwiki.org/lib/exe/ajax.php?call=index or https://www.dokuwiki.org/?do=index
** Recursively, for each namespace, load the appropriate sub-index, adding each title to a list.
** Add root pages to list.
* Generate list of media/files/uploads
** Check for /lib/exe/mediamanager.php or (do=media)[https://www.dokuwiki.org/?do=media]
*** If it exists, use it recursively in each namespace, collecting a list of all file names (or just downloading each) e.g. https://www.dokuwiki.org/lib/exe/mediamanager.php -> https://www.dokuwiki.org/lib/exe/mediamanager.php?ns=plugin -> https://www.dokuwiki.org/lib/exe/mediamanager.php?ns=plugin:data
*** Extract file details from (/lib/exe/detail.php)[https://www.dokuwiki.org/lib/exe/detail.php?media=aclexample.png] or (do=media)[https://www.dokuwiki.org/start?do=media&image=aclexample.png&ns=]
*** Or /lib/exe/ajax.php call=medialist on each namespace?
*** Or (XML-RPC)[https://www.dokuwiki.org/devel:xmlrpc#wikigetattachments]?