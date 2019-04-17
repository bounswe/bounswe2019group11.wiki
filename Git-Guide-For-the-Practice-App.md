# Setting Up The Locale Repository

1. Fork the [bounswe2019group11](https://github.com/bounswe/bounswe2019group11) repository. Now, you should have a copy of the repository on your account.
2. Clone the repository using the following command. This command will download the contents of the repository to a folder named bounswe2019group11 on your working directory.
    ```
    git clone https://github.com/bounswe/bounswe2019group11.git
    ```
3. Go into the bounswe2019group11 folder.
   ```
   cd bounswe2019group11 
   ```
4. Add your fork as a remote using the following command. You may rename your remote as you wish but generally something short (like the initials of your name) is preferred. I will use md as the name of the remote. Please note that, you should use your own fork's link in the command.
    ```
    git remote add md https://github.com/mdumandag/bounswe2019group11.git
    ```
5. Now, you should see an output similar for the following command.
    ```
    git remote -v
    ```
    ```
    md      https://github.com/mdumandag/bounswe2019group11.git (fetch)
    md      https://github.com/mdumandag/bounswe2019group11.git (push)
    origin  https://github.com/bounswe/bounswe2019group11.git (fetch)
    origin  https://github.com/bounswe/bounswe2019group11.git (push)
    ```
6. You only need to do these steps above once. After seeing an output like above, you may use this folder for the rest of your development process for this course. 

# Making Changes In The Remote Repository

1. Create a branch for your feature/bugfix/enhancement with the following command.
    ```
    git checkout -b practiceAppTest origin/master
    ```

2. This command wil create a branch named practiceAppTest that points its HEAD to the HEAD of the master branch of the origin (bounswe/bounswe2019group11/master). So, you created branch that originates from origin/master that you can make changes on the code safely. You may use other branches (both local and remote) as your base with this command. If you are going to use a remote branch (like origin/master) it is best to fetch the latest version of the remote with the following command before creating a local branch.
    ```
    git fetch origin 
    git checkout -b practiceAppTest origin/master
    ```
3. Now, edit something. For example, add a dot to the README.md at he practice-app folder.
    ```
    echo . >> practice-app/README.md
    ```
4. Running the following command should produce an output like that.
    ```
    git status
    ```

    ```
    On branch practiceAppTest
    Your branch is up to date with 'origin/master'.
    
    Changes not staged for commit:
      (use "git add <file>..." to update what will be committed)
      (use "git checkout -- <file>..." to discard changes in working directory)
     
            modified:   practice-app/README.md
    
    no changes added to commit (use "git add" and/or "git commit -a")
    ```

5. Now, add the README file to your commit with the following command
    ```
    git add practice-app/README.md
    ```

6. You are ready to commit your changes. Run the following command
    ```
    git commit -m "added dot to the README file as test"
    ```

7. Now, push your commit to your forked remote. Please be careful to not push directly to the origin. Always push to your remote first and then create a pull request when you think that your changes are ready to be merged to the origin. (If you are doing your first push, this command may request you to enter your username and password. To not do this everytime you push, save your credentials by running the ``git config --global credential.helper store`` before running the push command below. It will only ask your username and password once and save it.)

    ```
    git push md practiceAppTest
    ```
8. Now you should see your branch on your fork. For example, [here](https://github.com/mdumandag/bounswe2019group11/tree/practiceAppTest) is mine. Then, you may create a pull request.