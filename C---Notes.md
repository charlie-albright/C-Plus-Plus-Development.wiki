# C-Plus-Plus-Development wiki

## Exploration Notes & Findings

### std::cout
cout does not have an inherent flush to the buffer. Creating a simple program to test this may _appear_ as though it does because terminating a program has a call to flush the buffer. 

cin, cerr, and clog actually do have inherent calls to the buffer.

Using \n is more economical than using std::endl;

### std::cin
If cin is expecting an integer it considers a non integer type like a char a terminating character as well, just as it would an end-of-file state. An example user input of 2 8 a 10, with the cin only expecting integers would terminate after reading 2 and 8. It would never have read the number 10. However, if the third cin storing variable is a string, and the fourth cin storing variable is again an integer, it will read all input parameters appropriately. Refer to simple-sum-program-custom.cpp for an example.


