

## Edit content on the wp6_docs website

If you are a member of the GitHub group *cascade-wp6*, you can simply use the Button **Edit and Contribute** on the website to modify the content of the currently opened chapter. You just need to be logged in with your GitHub account (given that you are a registered member of WP6 on GitHub).

You can edit and add pages to the book by editing content of the repository. Two possibilities to do that: 

-  in the webbrowser via GitHub
  Use the build in web-editor on GitHub that allows you to edit or add files on [the repository page](https://github.com/cascade-wp6/wp6_docs). To make a new file show up on the website, you will have to edit the SUMMARY.md file as well. 

- On your computer with your favourite editor

  To do that, you have to  
  1. clone the repository,
  2. add a Markdown document and linking it in the SUMMARY.md file
  3. push the repository back to GitHub 

  Please make sure that you write valid Markdown, e.g. by using a Markdown editor with live preview such as [MarkdownPad2](), [RStudio](http://www.rstudio.com) or [GitBook editor](https://github.com/GitbookIO/editor). The latter also provides a preview of the website.

Note that your edits will not show up immediately on the website. They need to be built and uploaded manually (see below). 

## How to update the wp6_docs website
The website is hosted via GitHub Pages. This free service is set up to host anything that is in a branch called `gh-pages` to the URL [http://cascade-wp6.github.io/wp6_docs](). <sup>[1]</sup>

To update the website after you made changes to your local clone of the wp6_docs repository, you will have to proceed the following steps (requirement: [gitbook](https://github.com/GitbookIO/gitbook) must be installed, which requires [node.js](http://nodejs.org/download/) for installation).

1. make sure you have the most recent version of the wp6_docs repository,  Make sure there are no file conflicts. Then commit all your own edits

   ```
      git pull origin master 
      git add .
      git commit -m "note on what you changed"
      git push origin master
   ```
2. On your local clone, first delete any branch called gh-pages. Then create a new orphan branch called gh-pages

    ```
      git branch -d gh-pages
      git checkout --orphan gh-pages
    ```
3. update your gitbook installation and build the gitbook website into the directory '_book' (You need to have gitbook installed for that)

    ```
      npm install gitbook -g
      gitbook build
    ```
4. delete all files from the directory *except* the directory '_book' and the hidden directory '.git' (never delete that!!!). Make sure that the hidden .gitignore file is deleted as well! (Careful in Windows: those files won't be hidden anyway). Then move everything in the directory '_book' to the root directory of the repository (in other words: move it one level up). Delete the empty '_book' directory. You can do all that manually in the explorer window or by using a series of terminal commands (which depends on your operating system). On Linux it would be:

    ```
    rm !(_book) -r .gitignore
    mv _book/* .
    rm _book -r
    ```
 
5. commit everything to the branch gh-pages, including the deletions. 

    ``` 
    git add . --all
    git commit -m "updated website"
    ``` 
6. Delete the old branch gh-pages on GitHub, otherwise there will be conflicts. 

    ```
    git push origin --delete gh-pages
    ```

7. push the branch to GitHub

    ```
    git push origin gh-pages    
    ```

All of that can be put in a batch file that is executed via a hook each time you do a commit. 

[1]: https://help.github.com/articles/creating-project-pages-manually