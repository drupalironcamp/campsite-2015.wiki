
#### Development

1. [Fork](http://help.github.com/fork-a-repo/) the official repository: https://github.com/drupalironcamp/campsite-2015
2. Clone the project to own computer. (the USERNAME is a placeholder, please change it for your github username)
     
	```
	$ git clone git@github.com:USERNAME/campsite-2015.git
	```
	
3. Add the official repository as a new remote. Its name will be "upstream" in the example below.

	```
	$ cd campsite-2015
	$ git remote add upstream git://github.com/drupalironcamp/campsite-2015.git
	```

4. Create a new branch for your work.

	```
	$ git checkout -b my_feature
	```

5. Develop in your branch.

6. Commit your changes into your branch.

	```
	$ git add .
	$ git commit -m "Use full sentences that describe the change."
	```

7. Push your code to your Github repository.

	```
	$ git push origin my_feature
	```

8. Repeat steps 5-7 until the work is done.

9. Pull down the upstream code. (multiple contributors are working simultaneously on the project, so the code in the official repository might have changed since your last pull)

	```
	$ git fetch upstream
	```

10. Update the local stable code.

	```
	$ git checkout dev
	$ git pull upstream dev
	```

11. Rebase your branch on top of dev branch of the upstream remote.

	```
	$ git checkout my_feature
	$ git rebase dev
	```

12. Some conflicts can easily occur during the rebease process. After you solved the conflict use the ``git add .`` command to refreshes the index. After that you can continue the rebase process:

	```
	$ git rebase --continue
	```

13. Push your code to your origin repository. After the rebase pulled the commits, probably you need use the --force command to push.

    ```
    $ git push --force origin my_feature
    ```

14. Create a new Pull Request to the official repository from your my_feature branch to dev branch.