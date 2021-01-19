Welcome to the aiffel wiki!


$ git config --global user.email "my-email@gmail.com"
$ git config --global user.name "my-username"
$ git config -l

$ git init
$ ls -a
.  ..  .git
$ cd .git
$ ls 
HEAD  branches  config  description  hooks  info  objects  refs

$ git status
$ git add README.md
$ git commit -m “new readme file”

$ cd ~/workplace
$ git remote add origin https://github.com/Jeonda/aiffel.git
$ git push origin master