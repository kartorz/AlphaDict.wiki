AlphaDict don't support some dict formats directly but provides some tools to convert these third-party dictionaries to AlphaDict's front-end xml. 

It's a little annoy, does it? Anyway,These tools are all python scripts, pretty simple, They are easy to use or modify, they are at 
   * /usr/local/share/alphadict/tools  -- linux, unix
   * 'installing direcotry'/tools -- win32. 

I will make some dictionaries previously, but the best way is to convert by yourself, 
because these dictionaries will update from time to time.

$ python xx_toaldictxml.py     
  will show usage.

stardict
--------
* Put all the dictionary files to a directory, like foo.    
   foo/ [foo_xx.idx, foo_xx.ifo, foo_xx.dict]
* $ python stardict_to_aldictxml.py -i foo/foo_xx  -o  foo_xx.xml
* $ AlConvert -o foo_xx   foo_xx.xml      
     you will get foo_xx.aldict

Dictionaries of stardict [*download*](http://abloz.com/huzheng/stardict-dic)

cedict
------
Cedict dictionaries [*download*](http://www.mdbg.net/chindict/chindict.php?page=cedict)       
Currently, only support 'text' format, please download 'text' insteadof 'xml' format.

* $ python cedict_to_aldictxml.py -i foo.txt
* $ AlConvert -o foo  foo.xml    
    you will get foo.aldict

dicts.info
----------    
Bilingual dictionaries [download](http://www.dicts.info/uddl.php)    
Select "File format: UTF-8 plain text", then "Download dictionary".

Here is a example for coverting.
* $ ./dictsinfo_to_aldictxml.py  -i english-chinese-xx.txt
* $ AlConvert -o dictsinfo_english-chinese   english-chinese-xx.xml


IDP
---
Dictionary files [download] (http://www.june29.com/IDP/IDPfiles.html)
Lookup "Dictionary Files"

Here is a example for coverting.
* $ ./idp_to_aldictxml.py  -i French.txt
* $ AlConvert -o idp_french   French.xml