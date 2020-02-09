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
5. Go to the heroku dashboard to set up auto update and click `Deploy` --> Connect to GitHub button, pick your repo and check box to automatically deploy from master. 

# Resources:
Frontrow Java401d9 Jan23, 3:30ishpm
* Michelle speaks about environmental variables so postgresql credentials not shipped live