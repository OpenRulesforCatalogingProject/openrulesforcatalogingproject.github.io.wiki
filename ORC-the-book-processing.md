How do i install Anaconda Navigator?

    Download the [Anaconda Navigator installer](https://www.anaconda.com/products/individual) that is compatible with your operating system.
    Refer to the official [Anaconda install docs](https://docs.anaconda.com/anaconda/install/) for your operating system.

How do i check which packages are in my current Anaconda environment?

    After Anaconda Navigator is installed, open the application from your Start menu.
    Select Environments.
    Scroll down and review the current list of installed packages on the right.

Which packages do i need to run DCRMR the book.ipynb?

You will need the following packages to run the script.

    pip (usually comes pre-installed)
    os (usually comes pre-installed)
    python-docx
    pypandoc
    docxcompose

How do i install the packages i need?

    In the left-hand navigation pane, select "Environments".
    Locate the triangular "play" button next to the words "base (root)".
    Click the play button.
    Click "Open iPython".
    At the command prompt, type "[package name] -V" (without the brackets) to see if the package is already installed and its version.
    If the package is not already installed, you will need to install it using the following commands respectively:

    install pip
    install os
    pip install python-docx
    conda install -c anaconda pypandoc
    pip install docxcompose
    (Optionally) pip install pymarc

    You should see the packages downloading to your environment and installing followed by a success message. If this doesn't happen, stop and seek help.

Where do i put the *.md files and script?

    Using Github, sync the most current version of the *.md files FROM THE APPROPRIATE BRANCH. The Markdown files are located within the _pages folder and organized by chapter subfolders.
    Create a temporary folder on your local desktop or other preferred location.
    Copy and paste the contents of the GitHub-synced chapter folders to this temporary folder. Reminder: We recommend copy/pasting these files out of the GitHub-synced location because we do not want the "*.docx" files created through this process accidentally pushed to GitHub.
    Copy/paste the DCRMRthebook.ipynb out of the GitHub desktop repository directory into that same temporary folder. Remember: the script has to reside in the same folder as the ALL of the *.md files you want to process. Also, if you right-click and save-as in a browser, the script may not work.
    Make sure the *.md hierarchy is flat (i.e., all the *.md files of the various chapter subfolders must be organized into a root folder).

How do i get started with Jupyter Notebook?

    In Anaconda Navigator, launch Jupyter Notebook.
    Use Jupyter Notebook to navigate to the folder with the script and *.md files.
    Double click DCRMRthebook.ipynb to open the file.

How do i create the *.docx files?

    (If necessary) Put your cursor in the first cell (starts with "import pypandoc") and click the "Run" button (or press Cntl+Enter).
    Run the second cell. The output from the second cell will be the location of the folder you're in; for example, "C:\Users\username\Desktop\CurrentFolder".
    In the third cell, change 'path\to\directory' to your current location by copy and pasting the output from the second cell; for example, change "directory = 'path\to\directory'" to "directory = 'C:\Users\username\Desktop\CurrentFolder'".
    Run the third cell.
    Run the fourth cell. As the fourth cell runs, an alphabetical printout of the files created will display below. Wait until all files have been created. The last one is usually "Year-degree-granted".

How do i combine all *.docx files into one?

    Before running the fifth cell, update the list of files so it matches the current Order of the Text. The Order of the Text changes over time. You will want to check all the list entries to make sure all files are accounted for and that the file names (including capitalization and hyphens) are correct. If the script chokes, it probably will choke because a file the script is anticipating is either missing from the folder or named incorrectly (that is, there will be an error message regarding a missing package). All filenames should end in '.md.docx', be surrounded by single quotes, and a comma needs to between each entry. You are able to add a hard return if it helps with the lengthy display.
    After the Order of the Text is updated, run the fifth cell.
    Wait patiently. The composer that combines all the files can take up to 3 or more minutes to complete.
    If the script is successful, a new file will appear in the same directory as the individual *.docx files called '_composed.docx'.

What do i do next?

See [DCRMR the book post processing](https://github.com/rbms-bsc/DCRMR/wiki/DCRMR-the-book-post-processing) for next steps.