Instructions provided by Michelle F. during a lecture for Code Fellows Java-d9 on January 31, 2020

# How To:
In terminal, go to project folder. Open project in IntelliJ.

AWS has command line tools, like Heroku command line tools... but they're not that good. They require you to make more expilicit configuration than deploying manually. The following is a manual deployment to AWS using Elastic Beanstalk.

Go to application.properties. 
* Your server should always be on port 5000 for the beanstalk to work, so add in this information. 
```
spring.datasource.url=${DATABASE_URL}
spring.jpa.hibernate.ddl-auto=update
server.port=5000
```

Go to the AWS Management Console online. 
* AWS is one broad set of services, maybe 300 different services that are all part of what AWS means. 
* Knowing AWS means knowing some services and what/when services to run. 
* Elastic beanstalk is the tool where Amazon wants to be more like Heroku, as in they want to be as easy as Heroku. However, it doesn't do a good job with the automation, compared to Heroku. We'll have to do a lot more manually.
* Within Elastic beanstalk, we have different applications. One can deploy the beta version and/or the production version. 
* Elastic beanstalk creates an EC2 instance. It can serve a website or anything else you'd want to do from a server. Elastic beanstalk is a wrapper. It will also handle some of the work involved in putting the source code to work. 

Select environment tier - for a web server
Create a web server environment
* environment name is the name of the app
* platform - Java
* Application code - sample application (at least to get started)
Hit next

Modify Database
* postgres
* choose username and password (can be super simple)
* Retention - if you don't choose Delete, it will eventually cost money... but if you want an app's database to continue existing beyond a demo, don't choose delete.
  * Might cost 10-15 a month for a relational database
* Availability - low (might crash and go down, but it's okay, and it's cheap)
* Hit save

Once it's all created (it'll take about 10 min), we can go to the Dashboard and see info about deployment, including a URL.


Go to Environment Properties to check username/password
* DATABASE_USERNAME
* DATABASE_PASSWORD
* DATABASE_URL
  * Have to figure out where the database URL is... it will be postgress://.... /databasename
  * Check DB instance for information on this info

Now, upload and deploy
* Given the app is a bunch of files, not a single file, we need to use jars... a single file that can be run in other places.
* Go to terminal
```
./gradlew tasks
```
This will show all the tasks that can be run. Note `bootJar` to make a file for us.
```
./gradlew bootJar
```
You'll find the file in `build/libs/`

can make environment variables available in the terminal with:
```
export DATABASE_URL=postgresql://localhost:5432/app-name
export DATABASE_PASSWORD=postgres-password
export DATABASE_USERNAME=cool-username
```
Can then run the jar file just within the terminal :) 

Back in the AWS request to upload a file:
* Upload the jar file
* Give it a label (its title)
* Deploy

Note that just because you're using elastic beanstalk, it's not necessarily scalable, but it's more likely able to scale... once you tell it to.

## Domains
* Amazon Route 53
  * Can also have a domain name from somewhere else, point it to Route 53, which interacts then with your AWS site. 

# Resources
* [Amazon Route 53](https://aws.amazon.com/route53/)
* [Front row for Jan 31, 2020, Java-d9](https://frontrowviews.com/Home/Event/Play/5e19299beee6d91a18542a94)