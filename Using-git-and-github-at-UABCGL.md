We use Git and Github extensively in our projects. You need to be very comfortable in using Git to work efficiently. 

# Github directory layout

1. Each project starts with a private repository with two mandetory branches: "master" and "staging". 
1. Each task on the project is first entered as a gihub issue with the date like this "20151011-create the data file". Github automatically assigns an issue number to the issue.
1. You should now clone the repository and checkout the "master" branch

        git clone project
        git checkout master

1. Create a issue branch. Use the issue number assigned by the github issue as the branch name. Remember to create the issue branch always from the current master. 

        git branch issue01
        git add .
        git commit -m "Solved issue #1"
        git push origin issue01
        
1. Now checkout the staging branch and merge your issue branch to it.

        git fetch        
        git checkout -b staging origin/staging
        git merge origin/issue01
        git push origin staging

Now create a pull request on github from the `staging` branch to `master` and wait for pull request to be merged on the master. Remember NEVER PUSH ANYTHING TO MASTER DIRECTLY. Push everything to the staging branch and pull request should be always between the `staging` branch to `master`. Once the pull request has been merged to master the original issue branch can be deleted. 
        
