# Week 1 -  9 January 2018
###
* Mishra's interests 
  * Green computing - create algorithms that reduce energy of programs 
  * Creating programs that reduces energy consumption of building as as example   
* Make sure to use the email address with no numbers (mishraa@seattleu.edu)
* Course requirements 
  * 4-6 homework assignments 
  * midterm (20%)  
  * cumulative final (30%)   
* Late submissions: 
  * Each person has 3
  * Email Mishra when you use late days, stating how many you are using and the balance left


* C++ programming in Linux
  * Why C++?
    * Performance: C++ is faster, C++ can "talk to" hardware of a machine using pointers 
    * Flexibility: C++ is available for Windows and Linux
    
*** Imperative-style programming **
  * Imperative programming focuses on describing HOW a program operates (specifying the details) 
  * Declarative programming focuses on describing WHAT the program should do 

* Linux Programming Environment 
  * Skipped for now due to technical difficulties 

* Our first C++ Program 
  *  // in line comment 
  *  /* comments in here */
  * #include <iostream> --> the # is a preprocessor directive, need in order to print or receive input 
  * int main() --> the entry point for your program, the first line of main is where your program begins  
  * "cout" --> outputs text to screen 
  * "std" is a namespace in which many standard C++ identifiers are defined
  * "::" is a scope resolution operator 
  * "std::" tells the compiler to look for identifiable "cout" in the namespace "std"
  * << or >> --> the arrow points to the destination
  * namespace --> a declarative region that provides scope

* Passing array in a function 
  * In C++, when an array is passed to a function, the array is not totally passed to the function! One the first element is passed. 
  * Arrays are passed as pointers!! Passed as a pointer to the first element
  * The entire array is not completely copied

* Classes 
  * a way to specify user defined data types (vs. primitive data types that are built in) 
  * classes and structs are ALMOST the same thing except... 
     * STRUCTS are PRIVATE by default
     * CLASSES are PUBLIC by default 

* File handling
  * Reading and writing from files requires C++ library fstream 
  * include header files <iostream>, <fstream> is C++ source file 
  * fstream defines the following data types: 
    * ofstream --> the output file; to create files and write into files 
    * ifstream --> the input file; to read information from files 
    * fstream  --> represents the file stream generally; has capability of both ofstream and ifstream 
  * Before reading or writing into a file, it must be opened 
    * filename specifies the name and location of the file 
    * The mode specifies the mode in which to open such as read, or write, etc. 
* first open to file, then write into the file 
* cin.getline (a more proper way of taking string inputs) 
  * the example says you are reading a maximum size of 100 characers 
* outfile << data --> in this case the outfile is the destination, data variable is the source of data
* when you are done with the file, close it
* open file in read mode 
  * infile >> data; --> the file's data reads in to the data variable, which is the destination 
 

# Week 2 -  16 January 2018  
###
* Outline
  * pointers
  * parameter passing using pointers 
  * pointer arithmetic 
  * dynamic memory allocation  
* 
* 
* 
* 
* 
* 
* 
* 

# Week 3 -  23 January 2018  
###
* Multi core processors 
  * dual care has 2 processing units
  * quad core has 2 processing units
  * a multipliable processors holds two full execution units integrated on one, single chip
  * This means that multiple processes that can be executed at the same time 
  * As long as your program is on a single thread, it will only use more processor at a time 
  * faster than having multiple processors each on their own chip because communication with off-chips are slow; processing elements are "closer" and has a higher bandwidth. 

* Processors are everywhere! 
  * Ex: disposable computers (RFID greeting cards), micro-controllers (watches, cars), portable computers (cell phones, tablets), video game systems(XBOX), personal computers (desktop, laptop), specialized processors, servers, collection of workstations 

Data representation
* bit: most basic unit of information in a computer 
  * two states
    * 1: on, true, low
    * 0: off, false, high 
* byte: a group of eight bits (1B = 8-bits) 
* word: a contiguous group of bytes
* nibble: 4 bits

Converting binary numbers into decimals 
* 
* 
* 
* 
* 

# Week 4 -  30 January 2018  
# Week 5 -  6 February 2018   
# Week 6 -  13 February 2018  
# Week 7 -  20 February 2018  
# Week 8 -  27 February 2018   
# Week 9 -  6 March 2018   
# Week 10 - 13 March 2018  