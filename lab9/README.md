# Lab 9

This workshop is worth 1.25% of your final grade

## Due Date: 

* End of lab class in where lab is assigned

## What you need to do (by the end of the lab class) 

* Debug: Record your answers to the in-class debugging questions on the paper provided to you
* Code: Update your PRIVATE GitHub ipc144 repository:
	* With the solutions to the assigned lab work even if it is not fully functional or completed
	* Submit the code using matrix submitter
	* Submit the URL to your private ipc144 GitHub repository on Blackboard


## Objectives:

* Reading and debugging broken code, identifying the errors, and applying the necessary fixes.
* Practice writing/reading functions, FILES, and design for UI interactivity in a program that involves complex types including composition and aggregation.
* Practice applying other C libraries and functions provided in those libraries.


## To have the best possible outcome for lab 9:

* Prior to lab, complete all the reading listed for weeks 10-12 in your Weekly Content item on blackboard. Please read the entire chapter.  Link repeated below
	* [Complex Data Types](https://seneca-scpa.github.io/Introduction-To-Programming/K-ComplexAggregateTypes/intro)
    * [Files](https://seneca-scpa.github.io/Introduction-To-Programming/L-TextFiles/intro)
	* [Libraries](https://seneca-scpa.github.io/Introduction-To-Programming/M-Libraries/intro)


## Lab Preparation

To submit your work for this lab, **YOU MUST HAVE SUCCESSFULLY COMPLETED [Lab-0](../lab0/README.md)** where you configure the tooling and learn the process involved in completing a lab and how to submit your work!

---

```
  ____       _                       _             
 |  _ \  ___| |__  _   _  __ _  __ _(_)_ __   __ _ 
 | | | |/ _ \ '_ \| | | |/ _` |/ _` | | '_ \ / _` |
 | |_| |  __/ |_) | |_| | (_| | (_| | | | | | (_| |
 |____/ \___|_.__/ \__,_|\__, |\__, |_|_| |_|\__, |
                         |___/ |___/         |___/ 
```

## Debugging (60-Minutes):

There are two broken programs listed below (**Problem 1** and **Problem 2**). You need to debug them without any help from your computer or other devices. Record your answer on the lab paper provided to you. For each error, identify the line(s), type of problem ([L]ogical | [S]yntactical), and the code correction required to fix the problem.

After giving you roughly 60 minutes to do the debugging problems, your prof will go over the list of bugs for each of the debugging problems.


### Problem 1:

`countSame(...)` is passed two C-strings to be compared on a character-by-character position basis. The number of matched characters (case insensitive) in the same position in the arrays are counted. The number of matched characters is returned. For example, if the two strings where **"apple"** and **"Alpine"**, this function would return `2` because two letters (a|A, and p) match in the same position of their respective arrays: 

```
a <--- MATCH ---> A
p                 l    
p <--- MATCH ---> p
l                 i
e                 n
                  e
```

However, the function does not work! Identify the issues and fix them!
 
```c
#include <string.h>
#include <ctype.h>

int countSame(char s1,char s2)
{
	int rc;
	int i;
	int len1 = strlen(s1);
	int len2 = strlen(s2);
	for (i = 1;i < len1 < len2;i++){
		tolower(s1[i]);
		tolower(s2[i]);
		if(s1[i]==s2[i]){
			rc++;
		}
	}
	return rc;
}
```

### Problem 2:

The purpose of this program is to completely fill a C-string with random **printable** characters and then display the number of alphabetical characters contained in the string. The main function is complimented with two functions to help divide the work out to specific tasks:

* `generateRandomString` : fills the C-string array with random printable characters
* `countAlpha` : returns the number of alphabetical characters contained in the C-string

However, there are bugs in this program and it runs ridiculously slow. Identify, and fix these problems!
 
Classifying each issue using the following:
* (S)yntactic
* (L)ogical
* (P)erformance

```c
#include <stdio.h>
#include <string.h>
#include <ctype.h>

#define CAPACITY 1000000

void generateRandomString(char str[], int max)
{
	int i;
	for (i = 0;i <= max;i++){
		str[i] = rand() % 128;
		while(!isprint(str[i])){
			str[i]= rand()%128;
			i++;
		}
	}
}
int countAlpha(const char str[])
{
	int total;
	for(i = 0;i < strlen(str);i++){
		if(isalpha(str[i])){
			count++;
		}
	}
	return 0;
}

int main(void)
{
	char str[MAX];
	int numAlpha;
	generateRandomString(str,MAX);
	numAlpha = countAlpha(str);
	return 0;
}

```

```
  ___ _   _      __   __                 _____                         
 |_ _| |_( )___  \ \ / /__  _   _ _ __  |_   _|   _ _ __ _ __          
  | || __|// __|  \ V / _ \| | | | '__|   | || | | | '__| '_ \         
  | || |_  \__ \   | | (_) | |_| | |      | || |_| | |  | | | |  _ _ _ 
 |___|\__| |___/   |_|\___/ \__,_|_|      |_| \__,_|_|  |_| |_| (_|_|_)
                                                                       
```

## Programming:

Continuing with the exchange kiosk application from the last Lab 8, some modifications will be made to allow users to selectively interact with any of the ten kiosks (to view its configuration and add new currencies), along with storing all transactions made during the use of the program to a daily transaction data file.

Some of the prior developed functions may require minor updates, but you should also create additional functions where they may help with the modular design and simplify the readability and maintainability of the program.

In addition to the described application flow (below), you will be expected to apply the following new constructs where appropriate:

* `switch` statement

* `conditional operator` (ternary)

* Some functions from the `string.h` and `ctype.h` libraries
	- Example: Change any function that used `isSameString(...)` to apply the string.h library function `strcmp(...)` instead

* Review all your functions and see if there are opportunities to improve on modularity. Any new or modified functions must be TESTED to ensure they work properly - don't forget this important step!

## Files:

You must use the provided starter files for this lab (copy from lab8 into these files as required):

* lab9main.c
* lab9.h
* lab9.c


### Program Overview

Create and/or modify the functions as required to accomplish the below described requirements of the application. The below steps describe the application implementation.

1. **Setup**:
	* Your program will read and process information from data files.
		* Initially loads data from two files to set up your kiosks (as defined in lab 8):
			* Load kiosk data from `kiosks.csv`
			* Load currencies available at each kiosk from `currencies.txt`
		* If these files fail to open, print the error message below and end the program
			`could not open <filename>`
	* Your program manages a maximum of 10 kiosks and tracks the data for these kiosks

2. **Prepare the daily transaction data file**:
	* This process is done once as part of the application start-up routine
	* Ask the user for the current: full month name, day of the month, and year (in that order)
	* Using this information create a file with the name `month-day-year.txt` where month, day and year are replaced with the data entered.
	```
	Enter the current date
	Month: December
	Day  : 1
	Year : 2026
	```
	The above data is used to create a new file named `December-01-2026.txt` Note: zero-pad single digit days using \%02d  
	
	The file must begin with the following header data on the first line (transaction data will be added to this file later):
	```
	kiosk_id;currency_iso;direction;amount
	```

3. **Print header**
	
	Display the application title:

	```
	IPC Currency Exchange Application
	=================================
	``` 

4. **Initiate the main application menu (repeating)**
	Display the main menu and ask the user to make a selection. Hint: this is a good place to apply a **_switch_** statement.
	
	```
	1. Display Kiosk Information
	2. Use Kiosk
	3. Add Currency
	4. Exit
	Please enter your choice:
	```		

5. **Display Kiosk Information**
	Apply the same requirements as described from Lab 8 to display all the kiosk information.

6. **Use Kiosk**
	
	* Leads to another menu containing a listing of all the kiosks including their respective listing of supported ISO currencies. For example:
	
	```
	1. #12345 - USD MXN GBR
	2. #11111 - INR BRL
	Choose Kiosk (1 - 2):
	```
	
	* Upon a menu kiosk selection, prompt the user to enter the:
		- currency ISO value (Note: user must reenter if the ISO is not available by the chosen kiosk)
			```
			Please enter the ISO of the currency you wish to exchange:
			```
		
		- exchange direction (ex: to-CAD, from-CAD). Ask for reenter if the input is not `Y` or `N` 
			```
			Are you converting from CAD to <ISO>?  (Y/N):
			```
		- amount to exchange
			```
			How much would you like to exchange: 
			```

   	* Update the Kiosk Stats (transaction)

   	* Write the transaction data **to the transaction file** (earlier created in step 2)

7. **Add Currency**

	* Leads to another menu identical to the menu described in #6 listing of all the kiosks including their respective listing of supported ISO currencies.

	* Upon a menu kiosk selection, prompt the user to enter the:
		- currency ISO value (Note: user must reenter if the ISO is **already set-up** for the chosen kiosk)
			```
			Enter the 3-character ISO:
			```
	
		- currency full name:
			```
			Enter the currency's full name:
			```
	
		- exchange rate
			```
			Enter the exchange rate: 
			```
	
	* Add the new currency to the selected Kiosk.

	* `Append` this new currency to the `currencies.txt` file.

8. On Exit, before the application ends, perform the same end of day report as described in Lab 8.


---

## Submission Instructions:

```
  ____        _               _         _             
 / ___| _   _| |__  _ __ ___ (_)___ ___(_) ___  _ __  
 \___ \| | | | '_ \| '_ ` _ \| / __/ __| |/ _ \| '_ \ 
  ___) | |_| | |_) | | | | | | \__ \__ \ | (_) | | | |
 |____/ \__,_|_.__/|_| |_| |_|_|___/___/_|\___/|_| |_|
                                                      
```

* Submit your code (solution to the programming problem)

	- Update your GitHub PRIVATE ipc144 repository with your solution to the programming problem:
		- Here is an EASY [guide on how to push code from Visual Studio Code and Visual Studio](../gitinstructions/gitpush.md)
		- If you are not using the above IDE's, manually perform the 3-git commands (from anywhere within your repository directory structure):
			```
			git add -A
			git commit -am "Completed lab 9"
			git push origin main
			```

	- Connect to **matrix**: 
		- Open a command prompt (or terminal) window
		- Type the following connection command and substitute `loginName` with YOUR Seneca login name!
		```
		SSH loginName@matrix.senecapolytechnic.ca
		```
	- Change to the directory where you cloned your ipc144 repository (use the `cd` command accordingly)
	- Update the matrix copy of your PRIVATE ipc144 GitHub repository:
		```
		git pull origin main
		```
	- Change to the `lab9` directory (inside your ipc144 repository):
		```
		cd lab6
		```
	- Submit your code using the submitter. Substitute `professor.name` with your professor\'s account name, and `NQQ` with your course section code:
		```
		~professor.name/submit 144lab9/lab9-NQQ
		```
	- Follow the directions to submit your code.

		- **IMPORTANT**: Your application will be compiled and executed by the submitter. It will be an interactive session meaning it will require you to provide the necessary user input(s) to demonstrate your program works (use the values stated by the submitter).

	- If there are errors or your submission failed to submit, fix the problems **ON YOUR DEVICE**, and repeat the above submission process again from the beginning.
	
 * Lastly, on **Blackboard** paste the URL (link) to the **lab9** directory of your PRIVATE ipc144 GitHub repository by clicking the `Lab-9` assignment under the **Labs** section of your repository.

> [!IMPORTANT]
>
> **DO NOT modify your code directly from matrix** as this will put your repository out of sync
> with the copy of your code on GitHub (unless you push the changes and pull it from all other devices afterwards).
>
> You will learn how to use Git and GitHub properly in your CEP146 course.

> [!CAUTION]	
>
> **Only submissions done from matrix will be accepted and eligible for marks**, see the grading rubrics section.
> 

---


```
   ____               _ _                  ____        _          _      
  / ___|_ __ __ _  __| (_)_ __   __ _     |  _ \ _   _| |__  _ __(_) ___ 
 | |  _| '__/ _` |/ _` | | '_ \ / _` |    | |_) | | | | '_ \| '__| |/ __|
 | |_| | | | (_| | (_| | | | | | (_| |    |  _ <| |_| | |_) | |  | | (__ 
  \____|_|  \__,_|\__,_|_|_| |_|\__, |    |_| \_\\__,_|_.__/|_|  |_|\___|
                                |___/                                    
```

## Rubric Details:

To be eligible for **FULL MARKS**, you will need to satisfy the following:
 
* Submit completed written answers to the debugging questions on the provided worksheet
* Code must be pushed (updated) back into your PRIVATE **ipc144** GitHub repository
* Code must be **submitted by the matrix submitter**
* Code must **solve the problem and address all the lab specifications**
* Pasted the **URL to your PRIVATE ipc144 repository's this lab's directory on GitHub** into **Blackboard**

### Rubric Description

> [!WARNING]
> 
> In class participation is mandatory to receive any marks for the lab:
> * If you are not in class, you will get **0 marks even if you submit the code for the lab.**
> * You must have participated in the debugging questions (with submitted answers on lab sheet)


| Grade | Description|
| ----- | -----------|
| **Unsatisfactory** | 1. Scored 33% or less on the quiz `OR` <br> 2. Code was not submitted using the **matrix submitter** \(must also include the **link submission on Blackboard**\) `OR` <br>3. Did not PUSH at least 50% of the lab code working solution to your PRIVATE GitHub repository before end of lab period |
| **Incomplete** | 1.  Scored more than 33% on the quiz `AND` <br>2. Code was submitted with the **matrix submitter** and **link posted on Blackboard** `AND` <br>3. Repository was updated with a working 50% or more of the solution by the end of class but does not yield a complete solution to the problem \(does not work as it should or is incomplete\)|
| **Satisfactory** |1. Scored 50% or better on the quiz `AND`<br> 2.Code was submitted with the **matrix submitter** and **link posted on Blackboard** `AND` <br>3. Repository was updated by end of the lab `AND`<br> 4. Coded solution **solves the problem and addresses all the lab specifications** \(if a tester is used, it  score 100% pass rate\)|


### Rubric

|  | Level: 0 | Level: 1 | Level: 2 |
| -------- | ------- | ------- | ------- |
| **Grade** | `0.0` | `0.5` | `1.0` |
| **Description** | Unsatisfactory | Incomplete | Satisfactory |

---

```
  _____      _                ____                 _   _          
 | ____|_  _| |_ _ __ __ _   |  _ \ _ __ __ _  ___| |_(_) ___ ___ 
 |  _| \ \/ / __| '__/ _` |  | |_) | '__/ _` |/ __| __| |/ __/ _ \
 | |___ >  <| |_| | | (_| |  |  __/| | | (_| | (__| |_| | (_|  __/
 |_____/_/\_\\__|_|  \__,_|  |_|   |_|  \__,_|\___|\__|_|\___\___|
                                                                 
```


## Extra Practice 



### Debugging part a:

In this problem there is a struct called StringCollection.  This struct stores 2 C-strings of at most MAX characters where MAX is a constant defined using a #define statement.  

combine() is a function that is passed a character array and the address of an instance of StringCollection.  The function will place into the character array a combination of the 2 string from the StringCollection struct so that the combined string contains the shorter string first and the longer string second.  If the strings are the same length, put the string that is alphabetically earlier first. Thus, if the struct had the strings "Hello there", "Hi hi", the combined string would be "Hi hi Hello there".  If the string had "orange", "banana" the combined string would be "banana orange".  You may assume that the character array is big enough to hold the resulting string.  The function returns the length of the final string.  

The code below defines the struct and implements the combine function.  However, there are bugs.  Identify the bugs and classify them as:
* (S)yntactic
* (L)ogical


```c
//assume all includes and defines have been done

struct StringCollection
{
	char s1[MAX];
	char s2[MAX];
};

int combine(char str[], struct StringCollection* collection)
{
	int len1 = strlen(collection.s1);
	int len2 = strlen(collection.s2);
	if(len1 == len2){
		if(strcmp(collection.s1, collection.s2) > 0){
			str = collection.s1;
			strcat(str,collection.s2);	
		}
		else{
			str = collection.s2;
			strcat(str,collection.s1);	
		}
	}
	else if(len1 < len2)){
		str = collection.s1;
		strcat(str,collection.s2);
	}
	else if(len2 > len1){
		str = collection.s2
		strcat(str,collection.s1);
	}
	return strlen(str);
}
```
### Debugging - part b:


This program defines 3 instances of StringCollection.  The first 2 are initialized with some strings.  The function will use the combine() function on these two StringCollections and store the results into the third initially empty collection.

```c
#include <string.h>
#include <stdio.h>
#define MAX 10
//assume the fixed up version of the struct and combined() are coded here
int main(void)
{
	struct StringCollections collection1 = {"daisy", "lilac"};
	struct StringCollections collection2 = {"turtle", "dove"};
	struct StringCollections collection3;

	char temp[MAX];
	combine(temp, collection1);
	strcpy(collections3.s1, temp);

	combine(collection3.s2, collection2);
	
}
```


### Programming

Some of the functions below work with the DateTime Struct:

```c
#define STRINGMAX 10
struct DateTime
{
	int day;
	char month[STRINGMAX+1];
	int year;
	int hour;
	int minute;
};
```

* day is the day of the month (1 to 31)
* month of the year in its full form.
* year is the year
* hour is the hour component of time on the 24 hour clock
* minute is the minute component of the time


In the lab9practice folder you will find these 3 files:

* lab9practice.h - this file is where you will put the function prototypes.
* lab9practice.c - this is where your functions go
* lab9practicemain.c - this is where you write a main() function to test your program.  

You will also find two data files called:

* lab9format1.txt - an input file for one of the functions
* lab9format2.txt - an input file for one of the functions


In this lab as the data is provided, you would simply verify that what you stored is correct by outputing the data to the screen.




### Adding Extra functions:

Outside of the functions below, you may wish to consider the addition of extra functions that you find may be commonly used.

### Function 1:
```c
int readDataFile1(const char* name, struct DateTime records[], int maxCapacity);
```

This function is passed the **name** of a file where the data consists of 5 numbers separated by commas on a single line (format details below).  The function will read each line of the file and store the information into the **records** array.  Each line is stored to its own element, starting with the first line being stored into the first element, second line into the second element etc.  The maximum Capacity is passed into the function through **maxCapacity**.  No further records should be stored once **maxCapacity** records have been added to the array, even if there is more data in the file. If the file cannot be opened, the function does nothing and returns 0. Otherwise return the number of records read into the array.

Files must be properly closed before the end of the function.


Below is the format of each line in the file.  The day, month, year, hour and min are all numeric and represents a single DateTime.

```
day,month,year,hour,min
```


### Function 2:

Write the following function:
```c
int readDataFile2(const char* name, struct DateTime records[], int maxCapacity);
```
This function is passed the **name** of a file where the data for multiple date times are stored (format details below).  The function will read each line of the file and store the information into the **records** array.  Each line is stored to its own element, starting with the first line being stored into the first element, second line into the second element etc.  The maximum Capacity is passed into the function through **maxCapacity**.  No further records should be stored once **maxCapacity** records have been added to the array, even if there is more data in the file. If the file cannot be opened, the function does nothing and returns 0.  Otherwise return the number of records read into the array.

Files must be properly closed before the end of the function.


Below is the format of each line in the file which stores the dates and time as string. Each line stores a single DateTime

```
time;date
```

The time is formatted as:

```
hour:minute am/pm
```

For example:
```
2:12 am
```

The date is of the form:

```
dd-Mon-yyyy
```
Mon is the three character abbreviation of the month

For example:
```
01-Jan-2024
```


Thus, file could look like this:

```
2:12 am;01-Jan-2024
11:59 pm;31-Dec-2024
```

### Function 3

```c
int numMonths(const char monthName[], const struct DateTime dates[], int size);
```
This function is passed the name of a month, an array of DateTime structs and the size of that array.

Function will return the number of structs in the dates array with a matching month.


## Walkthrough

What is the exact output of the following program.  Show your work with tables and diagrams

```c
#include <stdio.h>
#include <string.h>
#include <ctype.h>

#define MAX 20

void go(int n, char s[]);
void climb(char s[]);
void fall(char s[]);

int main(void)
{
    char s1[MAX+1] = "grjm";
    char s2[MAX+1] = "RM";
    char s3[MAX+1] = " fQyP!";
    char final[MAX+1] = "";
    int i;

    climb(s1);
    printf("1: %s\n", s1);

    fall(s2);
    printf("2: %s\n", s2);

    climb(s3);
    printf("3: %s\n", s3);

    strcpy(final, s1);
    printf("4: %s\n", final);

    strcat(final, " ");
    strcat(final, strcat(s2, "! "));
    printf("5: %s\n", final);
    
    strcat(final, s1);
    printf("6: %s\n", final);

    go(3,final);
    printf("7: %s\n", final);

    go(-2, s3);
    printf("8: %s\n", s3);

    strcat(final, s3);
    printf("7: %s\n", final);

    return 0;
}

void go(int n, char s[])
{
    int len = strlen(s);
    int i;

    for (i = 0;i<len;i++){
        if(isalpha(s[i])){
            s[i]+=n;
        }
    }
}

void climb(char s[])
{
    int len = strlen(s);
    int i;

    for(i = 0;i<len;i++){
        s[i]=toupper(s[i]);
    }
}

void fall(char s[])
{
    int len = strlen(s);
    int i;

    for(i = 0;i<len;i++){
        s[i]=tolower(s[i]);
    }
}
```

