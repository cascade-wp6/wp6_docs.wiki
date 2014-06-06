> Welcome to the wp6_docs wiki!

# How to build the wp6_docs website

To update the website after you made changes to your local clone of the wp6_docs repository, you will have to proceed the following steps. 

1. make sure you have the most recent version of the wp6_docs repository,  Make sure there are no file conflicts. Then commit all your own edits

   ```
      git pull origin master 
      git add .
      git commit -m "note on what you changed"
   ```
2. switch on your local clone to the new orphan branch called gh-pages

    ```
      git checkout --orphan gh-pages
    ```
3. build the gitbook website into the directory '_book' (You need to have gitbook installed for that)

    ```
      gitbook build
    ```
4. delete all files from the directory *except* the directory '_book'. You can do that manually in the explorer window. 
5. commit everything to the branch gh-pages, including the deletions. 

    ``` 
    git add . --all
    git commit -m "updated website"
    ``` 
6. push the branch to GitHub

    ```
    git push origin gh-pages    
    ```
