## Setup the github repository secrets to include:

* SVN_USERNAME - wordpress repo username
* SVN_PASSWORD - wordpress repo password

## Setup a new github action with the following main.yml file content

	name: Deploy to WordPress.org
	on:
	  push:
	    tags:
	    - "*"
	jobs:
	  tag:
	    name: New tag
	    runs-on: ubuntu-latest
	    steps:
	    - uses: actions/checkout@master
	    - name: Build
	      run: |
	        npm install
	        npm run build
	    - name: WordPress Plugin Deploy
	      uses: 10up/action-wordpress-plugin-deploy@master
	      env:
	        SVN_PASSWORD: ${{ secrets.SVN_PASSWORD }}
	        SVN_USERNAME: ${{ secrets.SVN_USERNAME }}
	        SLUG: xcloner-backup-and-restore


## Prepare an XCloner release:

1. Merge all code changes to master branch
2. Make sure README.txt and xcloner.php have the correct version number
3. Prepare a new release and create a tag with the new version name
4. Once done, an automatic github action should be triggered to push code to svn, please watch for errors there

## Adding an issue

* An issue can be opened as normal and it should include basic steps to reproduce the issue; if it’s a bug, marked with Label Bug, if it’s a feature, mark it with Bug Label
* After an issue is created, we should check to see if we can include it in a release cycle and decide to which milestone we should assign it to
* If we want to include that issue title inside the XCloner changelog, we should tag with label “changelog”


## Making  a release
	
* Each release code should live inside a separate branch, for instance, if we prepare release 4.1.4, then we should put all new code inside milestone4.1.4 branch, all additional feature branches should be merged to it
* When release is prepared, a PR should be made against that milestone branch, check for error and publish it
* Before PR is approved, all issues related to that should be closed or postponed to the new release
* Once approved, changes will go into the master branch and a new release tag can be prepared

