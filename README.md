Write an assembly program that reads up to MAX_ARRAY_SZ (where we will set MAX_ARRAY_SZ = 100) guaranteed to be valid quad integers from an input file (one value per line only with no extra spaces) into an integer array, bubble sorts them in ascending order using a bubblesort() function you will create (see below), and writes the sorted list (as text) to an output file (using create and truncate). It should also output appropriate messages to the console stating the number of input values read (at most MAX_ARRAY_SZ should be accepted), the minimum integer value read, and the maximum integer value read (within the MAX_ARRAY_SZ limit), as well as detect more than MAX_ARRAY_SZ entries in the input (outputting a warning message to that effect and ignoring any input read after MAX_ARRAY_SZ). Assume that the input file has at least one data item in it.

Your bubble sort function should sort in ascending order and return once the array is sorted (i.e. detect that there was not a swap after a pass). Here is a C++/C implementation to use as a guide for your assembly implementation: 
<img width="1169" height="835" alt="image" src="https://github.com/user-attachments/assets/2e5bbfc0-1ea9-4470-8b85-7417e78deab1" />
Note that the first argument is the array variable. It should contain the address of where the array data begins is in memory  (i.e it is a pointer to the base address of the data in memory, like an array variable in C++). Also note that the second argument is not MAX_ARRAY_SZ, but the number of valid entries in the passed array (i.e. AR_SIZE <= MAX_ARRAY_SZ).

Pay attention to the fact that any function you call can technically modify registers that the Procedure Call Standard does not designate as callee preserved (callee preserved registers are X19 - X29 and SP) and push any registers your function(s) (including your "main") want preserved on the stack (probably at minimum LR/X30) before calling any other functions.

Prompts and warning/error messages

1. Input prompts:

Enter input file name  :

Enter output file name :

You can assume that file name lengths will be 62 characters or less (i.e set the read limit to 64) and are relative to the current directory.

Your program must check that all files are opened successfully and terminate if any of them are not with the following messages (where <filename> is the file name entered by the user):

Fatal error: failed to open input file <filename>
Fatal error: failed to open output file <filename>
2. Input entries exceed MAX_ARRAY_SZ warning message:

Warning: more than <MAX_ARRAY_SZ> entries found in input file <filename>. Ignoring additional entries.
where <MAX_ARRAY_SZ> is the value of the "constant" set in your source code and <filename> is the input file name entered by the user.

 

Ensure that your code conforms to the course Coding Standard which is referenced in the Program Grading Rubrics.

Submission requirements: Upload your Lab7-3.s, supporting source files (e.g. functions in their own .s files), your Makefile (with a .txt extension added to make Canvas happy), your executable named with a '.out' extension (e.g. lab7-3.out), your output files (one for each input file), and screenshots depicting assembling, linking, and executing your code with the provided input files. Please name your output files by replacing 'input' with 'output' for each input file  (e.g. for input file Lab7-3inputFile1.txt the output would be Lab7-3outputFile1.txt).

 

Input Files:

Lab7-3inputFile1.txtDownload Lab7-3inputFile1.txt

Lab7-3inputFile2.txtDownload Lab7-3inputFile2.txt

Lab7-3inputFile3.txtDownload Lab7-3inputFile3.txt

Lab7-3inputFile4.txtDownload Lab7-3inputFile4.txt

Lab7-3inputFile5.txtDownload Lab7-3inputFile5.txt

Lab7-3inputFile6.txt
