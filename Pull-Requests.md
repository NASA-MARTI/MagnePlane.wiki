
Let's say you finished a file and want to add it to the Project Master (using SmartGit)  
1) commit the changes to made  
2) set tracking branch to NASA-MARTI/master  
3) pull from NASA-MARTI/master  
3a) handle any merge conflicts if they exist  
4) set tracking branch to your_usernane/master  
5) push to your_username/master  
6) go to the github website, and initiate a new pull request with  
base fork = NASA-MARTI/MagnePlane base = master  
head fork = your_usernane/MagnePlane base = master  

Now, in the time between initiating a pull request and the time it gets approved, it’s possible that both NASA-MARTI/master or your_username/master have changed. Before a pull request gets approved, it’s up to the user (that’s you!) to make sure that your branch is up to date with master. If it happens that your branch is out of date, myself or Andi might tell you to update your repo. In this case you just need to repeat steps 2-5 above.

Thanks!
