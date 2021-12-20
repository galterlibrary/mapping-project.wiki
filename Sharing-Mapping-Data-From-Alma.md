Prior to beginning this work, make sure you have an active GitHub account with access to the mapping-project repository, and the GitHub Desktop application installed, which is available here - [https://desktop.github.com/](https://desktop.github.com/).

You will also want to download a copy of the mapping repository to this desktop application after it has been installed. This is called "cloning," and instructions for doing so can be found here - [https://docs.github.com/en/desktop/contributing-and-collaborating-using-github-desktop/cloning-a-repository-from-github-to-github-desktop](https://docs.github.com/en/desktop/contributing-and-collaborating-using-github-desktop/cloning-a-repository-from-github-to-github-desktop). You will need to be logged in to GitHub to see the private repository, and the URL to get there is here - [https://github.com/galterlibrary/mapping-project](https://github.com/galterlibrary/mapping-project).

1. As local authority records are modified as part of the mapping workflow, they should be added to an itemized set in Alma. Catalogers can maintain their own personal record sets and add records as frequently as needed.

2. Records should be exported on a regular basis (i.e. daily, weekly) so that the shared mapping data can be updated.
    - Use Alma's Export Authority Records job (Admin--Run a Job--Export Authority Records) on your itemized record set
    - Select binary as the physical format, "MARC21 Authority" for authority record formats to include, and export the records as one file
    - Alma will output a .mrc file

3. Use MarcEdit's MarcBreaker (located in Marc Tools menu) to convert the file to the Mnemonic (.mrk) text format, and note the location where this .mrk file will be stored.

    ![MarcEdit MarkBreaker](https://github.com/galterlibrary/mapping-project/blob/master/images/marc_breaker.png)

4. Navigate to the location of the new .mrk file.
    - Make sure you are able to view file extensions in Windows.
        - From the File Explorer, select View, and make sure "File name extensions" is checked.

        ![File explorer view file extensions](https://github.com/galterlibrary/mapping-project/blob/master/images/extensions.png)

5. Change the file extension from .mrk to .txt. This will not change the contents of the file, but will allow GitHub to recognize it as a text file so that it can track changes.

6. Open the .txt file in your preferred text editor of choice (such as [Notepad++](https://notepad-plus-plus.org/))

7. Open the GitHub Desktop application
    - Make sure the Current repository is set to "mapping-project"
    - Make sure Current branch is set to "master"
    - Click on "Fetch origin" to search for any new changes to the repository
    - If changes are available, select "Pull origin" to update the files on your local computer

        ![Github desktop fetch origin](https://github.com/galterlibrary/mapping-project/blob/master/images/fetch.png)

8. From GitHub Desktop, select "View the files of your repository in Explorer" to show the mapping files, and select the file you would like to add the changes to. You will work with MeSH and LCSH data separately, so be sure to select the correct file.
    - After your changes have been committed, you can see these commits in the main window of GitHub Desktop.

        ![Github desktop view files in Explorer](https://github.com/galterlibrary/mapping-project/blob/master/images/view_files.png)

> > OPTIONAL ALTERNATIVE
> > - It is possible to open files from the mapping repository online by navigating to the file you want to work on in GitHub.
> > - Click on the monitor icon to open your selected file using the GitHub Desktop application. Note that the mapping files are too large to edit directly using GitHub's web interface.

![Github open files](https://github.com/galterlibrary/mapping-project/blob/master/images/open_files.png)

9. Open the file in your preferred text editor, and navigate to the last record in the file.
 
10. Copy the new authority records from the text file you exported from Alma, and paste into the mapping data file from GitHub. Save your changes.
    - Upon saving your changes, GitHub Desktop will recognize that the text file has been changed, and highlight those changes for you. 
    - Although your changes have been saved, it is important at this stage to note that these changes only exist on your local computer. It is still necessary to update the master repository.

        ![Github desktop changes view](https://github.com/galterlibrary/mapping-project/blob/master/images/changes.png)

11. From GtiHub Desktop, it is now necessary to commit your changes. Commits are like snapshots of changes to your file, and you can add a comment and descriptive information with each commit. It is best to make a commit after each major file change, and you can make multiple commits before updating the main repository.
    - Use the box in the lower left-hand corner to make a commit. Add a comment and description as appropriate, and click "Commit to master" when you are done.

        ![Github desktop commit box](https://github.com/galterlibrary/mapping-project/blob/master/images/commit.png)

    - After your changes have been committed, you can see these commits in the main window of GitHub Desktop.

        ![Github desktop view commits](https://github.com/galterlibrary/mapping-project/blob/master/images/commits.png)

12. It is necessary to push these changes to the main GitHub repository, or "origin," for them to be shared with others. You can do this either from the top menu, or the main window of GitHub Desktop, by clicking "Push origin." GitHub will connect with the main repository, where your changes will be saved.

    ![Github desktop push commits](https://github.com/galterlibrary/mapping-project/blob/master/images/push1.png)

    ![Github desktop push commits](https://github.com/galterlibrary/mapping-project/blob/master/images/push2.png)

    - You can confirm the change went through by viewing the repository's commits online - [https://github.com/galterlibrary/mapping-project/commits/master](https://github.com/galterlibrary/mapping-project/commits/master)

        ![Github repository commits](https://github.com/galterlibrary/mapping-project/blob/master/images/committed.png)