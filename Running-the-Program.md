# Running md-template-converter
To run this program, navigate to the folder where you saved a copy of the GitHub repository. In the following steps, we will use command prompt to run this program.

## Step 1: Copy the md-template-converter Program Folder Address
Command prompt does not automatically know where and what you need to run, so you need to change your directory to the program folder. To do this, go to the file explorer and open the program folder. Then right click the folder in the address bar and click "copy address."

![copy_address-md-converter](https://github.com/user-attachments/assets/83be4bd5-4a09-4591-ab01-aaff94adebc5)

## Step 2: Navigate to the md-template-converter Program in Command Prompt
Next, open Command Prompt and type the following command

`cd /d [insert copied address here] `

For me this looks like:

`cd /d C:\source\repos\md-template-converter`

![cd-d-md-converter](https://github.com/user-attachments/assets/9d5b067b-7927-4bb4-bd02-f4b9044c6fa3)

## Step 3: Run the md-template-converter Program
After you have navigated to the md-template-converter program folder in command prompt, you need to run the python program. To run a python file in command prompt, you need to type the following:

`python [the name of the python file]`

For me this looks like:

`python markdown-templater.py`

## Step 4: State Which CSV and Which Markdown Template You Want to Use
After running the program, the program will ask which CSV and which Markdown file you wish to use with this program. I find it easiest to right click each file, click rename, control + a to select all, and then control + c to copy that file name in its entirety for the program. This process saves you from any simple spelling mistakes. After stating which files you wish to use, the program will generate 1 README per each data row in your CSV. 

![selecting-files-md-converter](https://github.com/user-attachments/assets/88cacc09-73eb-4d9d-8139-85464ed717a2)

***

# Final Steps and Outputs
Running the program as described above will generate 1 README per data row in your CSV. You can then add these README files to their correct folders and include them in the Workroom Record for cataloging. Change and updates templates as you see fit!

1. [Markdown Cheat Sheet | Markdown Guide](https://www.markdownguide.org/cheat-sheet/)
2. [Getting Started | Markdown Guide](https://www.markdownguide.org/getting-started/)
3. [Basic Syntax | Markdown Guide](https://www.markdownguide.org/basic-syntax/)
