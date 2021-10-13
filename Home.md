Step 1

Create your Github Repository:

The first thing to do if you want to deploy your Angular App on Github pages is to create a repo for your project.

After creating the repo, commit all your changes and push your project files to the repository you have created.
Step 2

Install Angular CLI gh-pages:

There is a tool at your disposal that you can use to easily deploy your angular app to gh-pages, the angular-cli-pages tool.

The angular-cli-pages tool is used as a command on the angular CLI for the purpose of deployment. To install it, let us run this command on our terminal:

    $ npm i angular-cli-ghpages — save-dev

Note: This command will install angular-cli-ghpages globally in your operating system. You don’t have to install it again in case you need to use it in the future.
Step 3

Run Build :

Before you can deploy an Angular App, you need to build your angular app for use in production.

This simply means configuring your app to be useable on a remote server like gh-pages.

Usually, while creating your App, you had it running on your local server, but unfortunately the configuration for the local server will not serve the application when it is deployed on the gh-pages remote server, which is why you need to build your app.

Run this command on your terminal to build the application:

$ ng build --prod --base-href "https://GithubUserName.github.io/GithubRepoName/"

Note: Make sure you put in your Github username in “GithubUserName” and the repository name you created in “GithubRepoName” sections of the URL.
Step 4

Deploy to gh-pages:

After building the App, you can now deploy it to Github Pages using the angular-cli-ghpages tool.

Run the command below in your terminal to deploy the App:

    $ npx angular-cli-ghpages — dir=dist/Project-name

Note: Make sure you put the name of the project in the place of “Project-name” in the command above.

You can find this in the angular.json file under defaultProject which is at the bottom of the file. If the project name is wrong, your App will not work; so if you are seeing any errors, check the angular.json to confirm if you used the correct project name.
Step 6

Visit the App Page:

Visit the URL to your App gh-pages, it is the same URL you created earlier on our terminal; https://GithubUserName.github.io/GithubRepoName/

You should see your application running remotely, which means it has successfully been published on gh-pages.
