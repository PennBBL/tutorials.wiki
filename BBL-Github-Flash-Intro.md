#  Goal

The goal of this wiki is to introduce the reader to git, github, and associated commands. Knowing these tools is important for best practices in reproducible and transparent science.

## What is Git

Git is a set of tools that allows tracking of changes made to code. The appeal for git is that it allows changes to be made across several users. It was developed by [Linus Torvalds](https://en.wikipedia.org/wiki/Linus_Torvalds) to support linux kernel development. The appeal of git is that it is low weight, and a distributed tracking system i.e. each user has git on their user, in their terminal, and it can be incorporated with their code in a non-obtrusive manner.


## What is a repository
1. 
re·pos·i·to·ry   
/rəˈpäzəˌtôrē/
_noun_  
a place, building, or receptacle where things are or may be stored.  
"a deep repository for nuclear waste"  

2.  
A github repository is the specific file location that holds the data and the associated metadata. The metadata associated changes to the data. The data are the associated files, which can range from scripts, data, and binaries that exist within the repository.    
  
### What is GitHub  
Other then the source of the URL you are reading this wiki on, it can be described as an online service that holds git repositories.

## How to get git (basic git commands)
 
1. git init - Used to initialize a local repository
  * Example: `git init .`   
2. git clone - used to clone a repository, can be a remote or local repository
  * Local Example: `git clone /path/to/repo`  
  * Remote example: `git clone git@github.com:PennBBL/yourRepo`
3. git add - used to index changes made to a file **this is the first step in the basic git workflow**
  * Example: `git add the/name/of/your/file.extension`
4. git commit - used to commit the added files to the HEAD, but not to the remote repository.
  * Example: `git commit -m "I have added these files"`
5. git push - Sends the changes made to HEAD to a remote repository
  * Example: `git push origin master`

## Popular git/github introductions

1. [Github.com interactive tutorial](https://try.github.io/levels/1/challenges/1)
2. [Github.com Git handbook](https://guides.github.com/introduction/git-handbook/)
3. [git - the simple guide](http://rogerdudler.github.io/git-guide/)
4. [A visual git reference](http://marklodato.github.io/visual-git-guide/index-en.html)

## Git and chead

Git repositories are amorphous in nature, that is the appeal of keeping a remote repository, you can clone the repo and store your code anywhere and work on it from any machine. However given that in the past version control has been an issue working within and across projects, the BBL has instigated several best practice rules for projects. Find them below: 

1. Code should live in the following directory: `/data/joy/bbl/projects/`  
2. PHI should *NEVER* be stored in a repo, this has historically been an issue with date of scan being included in paths and pushed into the remote repository  
3. Data, should sparingly be uploaded to the remote repository. Neuroimages are considered PHI and require IRB approval in order to be uploaded, this is an example but displays the careful steps required in order to upload data to a public repository.
