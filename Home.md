

# SpiderBot

Yo can download SpiderBot(1.60.007) through the official GitHub repository.

. . After you download SpiderBot, with "tar zxvf SpiderBot.tar.gz" you can uncompress source code.  
. . Then, "cd WebUtilities" and "make -f Makefile.linux"  
. . Finally "make -f Makefile.linux install"  

If you want a w95/w98 version, you need Cygnus Develop Kit (cdk.exe).  

. . See in any web search like http://ftpsearch.ntnu.no for a mirror or go directly to http://www.cygnus.com.

SpiderBot.tgz is a "pack" with several robots:

* WCAT

  - % wcat -url www.linuxhq.com/index.html -maxurls 1  | more

      It will send the page index.html to the stdout.

      warnings:
        - -delay params don´t work !  (1.60.004 fix it)
        - -maxurls 2 download only 1  (1.60.004 fix it)


  - % wcat -url http://www.linuxhq.com

      It will send all pages from www.linuxhq.com to stdout.

      warnings:
        - binary file will also be sent, if you want to avoid it please use -skipbin.


  - ( %wcat -url www.linuxhq.com -in1page > index.html )

      It will send the full web site to a single one page (index.html here), leaving binaries inside of a directory tree.
       ( ./www.linuxhq.com/icons/... )

      warnings:
        - errors (like not found pages) are saved in files
          umm, i need study error handler deeper... (:->)


* WDIR

  - % wdir -url www.linux.org | grep http

    It will print all URLs that this site has.
