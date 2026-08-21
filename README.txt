
 
Paragraph 1 – Description of Commands
The commands above were used to create and set up the Python lab project from the PowerShell command line. The cd command moved into the home directory and then into the python_lab directory. The mkdir command created the src, tests, and docs folders. The New-Item commands created the Python files main.py, utils.py, and config.py. The echo command with output redirection (>) created README.md and wrote My Python Lab Project into it without opening an editor. The .gitkeep file was added so Git could track the otherwise empty tests directory. Finally, tree /F displayed the complete directory structure and files.
Paragraph 2 – Why Project Separation Is Good Practice
Separating a project into src, tests, and docs is good practice because it keeps different types of project files organized. The src directory contains the main Python source code, the tests directory is used for testing the code, and the docs directory contains documentation and information about the project. Even for a small project, this structure makes the project easier to understand, maintain, test, and expand as it becomes larger.
 
