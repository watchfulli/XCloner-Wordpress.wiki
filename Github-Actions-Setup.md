## Setup the github repository secrets to include:

* SVN_USERNAME - wordpress repo username
* SVN_PASSWORD - wordpress repo password

## Setup a new github action with the following main.yml file content

```````name: Deploy to WordPress.org```````
```````on:```````
  ```````push:```````
    ```````tags:```````
    ```````- "*"```````
```````jobs:```````
  ```````tag:```````
    ```````name: New tag```````
    ```````runs-on: ubuntu-latest```````
    ```````steps:```````
    ```````- uses: actions/checkout@master```````
    ```````- name: Build```````
      ```````run: |```````
        ```````npm install```````
        ```````npm run build```````
    ```````- name: WordPress Plugin Deploy```````
      ```````uses: 10up/action-wordpress-plugin-deploy@master```````
      ```````env:```````
        ```````SVN_PASSWORD: ${{ secrets.SVN_PASSWORD }}```````
        ```````SVN_USERNAME: ${{ secrets.SVN_USERNAME }}```````
        ```````SLUG: xcloner-backup-and-restore```````

## To release an XCloner package, the steps would be:
1. Merge all code changes to master branch
2. Make sure README.txt and xcloner.php have the correct version number
3. Prepare a new release and create a tag with the new version name
4. Once done, an automatic github action should be triggered to push code to svn, please watch for errors there
