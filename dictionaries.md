How to make dictionaries
------------------------
AlphaDict has a open dictionary format, see "doc/(dictionary_inner.pdf,front-end_format.xml)" of source code,for more detail, encourage you to make your own dictionary.      
Usually, you only need to know the 'front-end_format.xml',There are two steps to make a dictioanry.
* Create a xx.xml accoring to front-end_format.xml format.
* Use AlConvert(.exe) to convert xx.xml to xx.aldict.    
    * $ AlConvert -o xx xx.xml    
    * AlConvert shall create a dictionary: xx.aldict.        
    
AlConvert supports multi-xml files. You can split a large xml into a few files, or merge a few xml files into a dict.    
* $ AlConvert -o xx xx.xml  xx_2.xml  xx_3.xml 

doc/alphadict_en-ch.xml is a example, You can refrence them to build your dictionary.

Where to Put Dictionaries
-------------------------

* For windows    :  'installing direcotry'/dicts
* For linux, unix:  /usr/local/share/alphadict/dicts
