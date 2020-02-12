Pre-Deployment:
Make sure your application.properties is reading the database from the system, not the file.

```
spring.datasource.url=jdbc:${DATABASE_URL}  <--- DATABASE_URL=postgresql://localhost:5432/codefellowship
#spring.datasource.username=${USERNAME} <--- USERNAME=postgresql-username-for-non-Mac-users
#spring.datasource.password=${PASSWORD} <--- PASSWORD=postgresql-password-for-non-Mac-users
```

Check gitignore for application properites - it should not be in there. 

## Deployment from Spring
If you have the Heroku CLI installed: 

1. `heroku create`
2. `heroku addons:create heroku-postgresql` (makes the free version of heroku postgres)
3. `heroku config` - shows the postgress env 
4. `git push heroku master` (because it's a Spring boot, it looks at everything and does a ton for you)
5. Go to the heroku dashboard (to set up auto update) 
6. Click on `Deploy` tab
7. Choose `Connect to GitHub` button`
8. Within the `Connect to GitHub` form, pick your repo, hit `Search`, and then `Connect`. 
9. The section Automatic deploys is just below: click on button `Enable Automatic Deploys` (from master branch). 
10. Now you can open your app (upper right hand tab)

You may find that the deployed app is from an older commit. It's okay! Just do another quick ACP to Github, and the automatic deployment will update the site fairly quickly.

# To Rename the Heroku-deployed app
You can easily rename the app via the command line. This not only renames the app over on Heroku, but it also communicates with Git. This is especially necessary when it's not a static website. See the Heroku docs [Renaming Apps from the Command Line](https://devcenter.heroku.com/articles/renaming-apps#updating-git-remotes).

# When Dumpster Fires Happen, and you Need to Delete...
If bad things happen, and you need to remove all trace of Heroku in your Git (for example, you delete your Heroku app, then later realize you need it, so you re-create it, but Git just remembers the old name of the app...), check out [this stackoverflow discussion](https://stackoverflow.com/questions/23160131/renamed-herokus-hostname-now-it-cant-find-the-application) that says to do the following:
```
git remote rm heroku
git remote add heroku git@heroku.com:yourappname.git
```

# Resources:
Frontrow Java401d9 Jan23, 3:30ishpm
* Michelle speaks about environmental variables so postgresql credentials not shipped live

[Rename the Heroku-deployed app](https://devcenter.heroku.com/articles/renaming-apps#updating-git-remotes)