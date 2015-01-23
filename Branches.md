Welcome to the campsite-2015 wiki!

#### Development

1. (Fork](http://help.github.com/fork-a-repo/) the official repository: https://github.com/drupalironcamp/campsite-2015
2. Clone the project to own computer (the USERNAME is a placeholder, please change it for your github username)
     
	```
	$ git clone git@github.com:USERNAME/campsite-2015.git
	```
	
3. Create a remote from the official repository, its name is "upstream"

	```
	$ cd campsite-2015
	$ git remote add upstream git://github.com/drupalironcamp/campsite-2015.git
	```

4. Create a new branch to your work

	```
	$ git checkout -b my_feature
	```

5. Develop in your branch

6. Every changes commit in your new branch

	```
	$ git add .
	$ git commit -m "Use full sentences that describe the change."
	```

7. Pushed your code to your Github repository.

	```
	$ git push origin my_feature
	```

8. Repeat the 5-7 steps, as long as there is no ready worked on.

9. Pull down the upstream code (if other people work on this project, the official repository is possible changes).

	```
	$ git fetch upstream
	```

10. Update the local stable code.

	```
	$ git checkout dev
	$ git pull upstream dev
	```

11. Rebase-ld a te branchedben levo valtoztatasokat az upstream dev aganak tetejere

	```
	$ git checkout my_feature
	$ git rebase dev
	```

12. Some conflicts can easily occur in the rebease process. After you solve the conflict use the ``git add .`` command, its freshed the index, after that you can continue the rebase process:

	```
	$ git rebase --continue
	```

13. Push your code to your origin repository. After the rebase pulled the commits, probably you need use the --force command to push.

    ```
    $ git push --force origin my_feature
    ```

14. Create a new Pull Request to the official repository, from your my_feature branch to dev branch.
#### Branches

dev - Use this branch to development all time
master - We use only the production website, please don't commit to this branch
html - We merged the (static-2015)[https://github.com/drupalironcamp/static-2015] repository to this branch, and we use to HTML website.