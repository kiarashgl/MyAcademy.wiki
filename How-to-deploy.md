This website is up now on myacademysut.ir. After making changes on the master branch, you could deploy the new version of website to the server. To make the deploy progress easier, we have set up some Continuous Delivery (CD).
# Deploy process
First of all, you have to set a new branch on your local project. Set the address to `ubuntu@myacademysut.ir:ProductionGit.git` and name it `production`.
```bash
git remote add production ubuntu@myacademysut.ir:ProductionGit.git
```
## Using SSH private key
Be aware that if the password authentication has been turned off, you have to set your .ssh config to use the SSH private key and use the defined host instead. This means that you have to append this piece of code to the ~/.ssh/config file:
```
Host myacademy
    HostName myacademysut.ir
    User git
    IdentityFile /path/to/the/private/key
```
And then:
```
git remote add production ubuntu@myacademy:ProductionGit.git
```

***

Then, just push the master branch to the `production` branch.
```bash
git push production
```
Done! Enjoy your changes being deployed on myacademysut.ir!😁