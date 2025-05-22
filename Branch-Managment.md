# main
### purpose :
production branch, represent the latest stable version of the project.  
### workflow :
Every change to main should come with a version release.  
### commit policy : 
No commits should ever be made on main.  
### CI/CD : 
* Integration test => blocking
* Performance test => blocking
* Security => blocking

# dev
### purpose :
Development branch, meant as a base to branch off for new feature development.
### workflow :

### commit policy : 
Commits on dev should be avoided as much as possible prefer making a feature or fix branch instead.
### CI/CD : 
* Coding style => blocking
* Compilation => blocking
* Security => not blocking

# feature / fix
### purpose :
used to create or fix a feature.
### workflow :
a branch should only contain one feature or fix.
### commit policy : 
commits should follow the [git karma norm](https://karma-runner.github.io/6.4/dev/git-commit-msg.html) 
### CI/CD : 
* Coding style => not blocking

# Branch naming convention

when creating a new branch the name should be as follow :   
`feature/<subject>/<issue number>`  
`fix/<subject>/<issue number>`  

