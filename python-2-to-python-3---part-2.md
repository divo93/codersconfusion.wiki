#Loops
python 3.x have no xrange() it's just range now.

#Map
map(type,list)  
return values in python 2.7
return object in python 3.x. To retrieve values use loop or directly we can use like the following example -
list_string = map(str,list_num)  => return object
list_string = list(map(str,list_num))  => return list of strings.

#URL's

	urllib2.urlopen[pyhton 2] => urllib.request.urlopen(<path>)
	 urllib.request.urlopen(<path>).read() comes into bytes, to write into file =
	 convert into str

	urllib.urlencoder [python 2] => urllib.parser.urlenode

To be Cont....