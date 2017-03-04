Welcome to the codersconfusion wiki!

This is the first post for the brief modifications.
Basic Modifications from python2 => 3.6

#printing
1. print "Hello" => print ("Hello")


#seperator
2. print ("Hello",)
	print ("world")

	output	
	PYTHON 3:		
	Hello			
	world
        
        PYTHON 2:
        Hello world

	Here no modification acquired by "," as it did in python2. 
        For printing in same line, we can use 
	print ("Hello", end = ' ')
	print ("world")

	output:
	Hello world


#prompt/user input
3. raw_input is replaced by just input
       user = raw_input(">>") [python2] => user = input() [python3]
