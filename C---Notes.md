# C-Plus-Plus-Development wiki

## Exploration Notes & Findings

### std::cout
cout does not have an inherent flush to the buffer. Creating a simple program to test this may _appear_ as though it does because terminating a program has a call to flush the buffer. 

cin, cerr, and clog actually do have inherent calls to the buffer.

Using \n is more economical than using std::endl;



