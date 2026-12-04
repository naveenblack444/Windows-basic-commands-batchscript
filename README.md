# Windows-basic-commands-batchscript
Ex08-Windows-basic-commands-batchscript

# AIM:
To execute Windows basic commands and batch scripting

# DESIGN STEPS:

### Step 1:

Navigate to any Windows environment installed on the system or installed inside a virtual environment like virtual box/vmware 

### Step 2:

Write the Windows commands / batch file . Save each script in a file with a .bat extension. Ensure you have the necessary permissions to perform the operations. Adapt paths as needed based on your system configuration.
### Step 3:

Execute the necessary commands/batch file for the desired output. 




# WINDOWS COMMANDS:
## Exercise 1: Basic Directory and File Operations
Create a directory named "my-folder"

## COMMAND AND OUTPUT
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/a2ad2fc7-9dec-41f3-a73a-82776cc5ab35" />


Remove the directory "my-folder"

## COMMAND AND OUTPUT
<img width="1917" height="235" alt="image" src="https://github.com/user-attachments/assets/79027b59-79e1-49f5-9a82-085cbfaadae3" />



Create the file Rose.txt

## COMMAND AND OUTPUT
<img width="1706" height="832" alt="image" src="https://github.com/user-attachments/assets/8afe1043-013b-4d67-977f-bb58c2c2215e" />


Create the file hello.txt using echo and redirection

## COMMAND AND OUTPUT
<img width="1486" height="335" alt="image" src="https://github.com/user-attachments/assets/69793665-7a0f-41fb-8b9a-ba11fe1acc2f" />

Copy the file hello.txt into the file hello1.txt

## COMMAND AND OUTPUT
<img width="1192" height="257" alt="image" src="https://github.com/user-attachments/assets/d43ab44b-36d5-4514-9ec7-bac35d10edd6" />


Remove the file hello1.txt

## COMMAND AND OUTPUT
<img width="1300" height="566" alt="image" src="https://github.com/user-attachments/assets/cec49195-c1c4-40f1-804b-9777712e3f96" />

List out the file hello1.txt in the current directory

## COMMAND AND OUTPUT
<img width="966" height="275" alt="image" src="https://github.com/user-attachments/assets/62e0f4ff-74d1-4f82-9f9d-5a5ceb9e01ae" />

List out all the associated file extensions 

## COMMAND AND OUTPUT
<img width="1121" height="975" alt="image" src="https://github.com/user-attachments/assets/9e17c1fd-76c8-49e1-a245-2a39eac71181" />


Compare the file hello.txt and rose.txt

## COMMAND AND OUTPUT
<img width="1257" height="402" alt="image" src="https://github.com/user-attachments/assets/a7cebdb3-dcf1-4131-bb9f-f41cf1e3f3a7" />


## Exercise 2: Advanced Batch Scripting
Create a batch file named on the desktop. The batch file need to have a variable assigned with a desired name for ex. name="John" and display as "Hello, John".





## OUTPUT
<img width="807" height="186" alt="image" src="https://github.com/user-attachments/assets/9b879093-8870-476e-a2b5-d38fca5549f8" />



Create a batch file  on the desktop that checks whether a user-input number is odd or not. The script should:
Prompt the user to enter a number.
Calculate the remainder when the number is divided by 2.
Display whether the number is odd or not.
Ask the user if they want to check another number.
Repeat the process if the user enters Y, and exit with a thank-you message if the user enters N.
Handle invalid inputs for the continuation prompt (Y/N) gracefully.



## OUTPUT
<img width="1540" height="393" alt="image" src="https://github.com/user-attachments/assets/f421aa3e-dc42-4bc1-bb42-ab43fb74c941" />




Write a batch file that uses a FOR loop to iterate over a sequence of numbers (1 to 5) and displays each number with the label Number:. The output should pause at the end.




## OUTPUT

<img width="1253" height="368" alt="image" src="https://github.com/user-attachments/assets/ec81fa54-4a37-4172-a946-68935f863759" />



Write a batch script to check whether a file named sample.txt exists in the current directory. If the file exists, display the message sample.txt exists. Otherwise, display sample.txt does not exist. Pause the script at the end to view the result.

Instructions:
Use the IF EXIST conditional statement.
Make sure the script works for files located in the same directory as the batch file.
Use pause to keep the command window open after displaying the message.
Expected Output (if the file exists):

## OUTPUT
<img width="1127" height="388" alt="image" src="https://github.com/user-attachments/assets/83154ed3-92ce-4bb9-9aa8-d0187968e3cf" />


Write a batch script that displays a simple menu with three options:
Say Hello – Displays the message Hello, World!
Create a File – Creates a file named newfile.txt with the content This is a new file
Exit – Exits the script with a goodbye message
The script should repeatedly display the menu until the user chooses to exit. Use goto statements to handle menu navigation.


## OUTPUT

<img width="897" height="772" alt="image" src="https://github.com/user-attachments/assets/a80359e1-a9c0-4ecb-9b8d-7461483d4416" />


# RESULT:
The commands/batch files are executed successfully.

