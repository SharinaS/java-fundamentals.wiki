# Resources
[Spring Documents](https://spring.io/guides/topicals/spring-security-architecture/)

[Securing a Web App](https://spring.io/guides/gs/securing-web/)

[Michelle's Spring Auth Cheat Sheet](https://github.com/codefellows/seattle-java-401d2/blob/master/SpringAuthCheatSheet.md)

[My edited and more fleshed out Cheat Sheet (orig from Michelle)]((https://github.com/SharinaS/codefellowship))

My own webapp, [Codefellowship](https://github.com/SharinaS/codefellowship), using Spring Security

[Class demo on dragons app](https://github.com/codefellows/seattle-java-401d9/tree/master/class-16) from Java-d9 in January 2020 on how to set up basics of authentication, with signup and login and all the wiring.

[Class demo from Java-d6](https://github.com/codefellows/seattle-java-401d6/tree/master/class-16) on Oct 7, 2019.

[Class demo on dragons app](https://github.com/codefellows/seattle-java-401d9/tree/master/class-17) with how to display username back to user, how to account for a username being taken by a user already, how to autologin after login, how to add dragons for each user and doing cool things only if the person is logged in (websecurity configs)

# Spring Web Security
In the web tier, "Servlet" `Filters` deal with Spring Security. There are multiple handlers for a single HTTP request, with a thick layering of filters between the Client and the "Servlet, plus filters that exist inside other filters as layers of "indirection."

All filters inside Spring Security are unknown to the container. 

@Bean is involved.

Spring Security works with threads, because there are many downstream consumers.

# Authentication and Authorization
These are two independent problems that are huge in application security. In Spring, these two things are separated, secondary the the architecture of Spring. 

## Authentication (who are you?)
### AuthenticationManager
```
public interface AuthenticationManager {

  Authentication authenticate(Authentication authentication)
    throws AuthenticationException;

}
```
1. Returns an `Authentication` if the input is valid
2. Throws an `AuthenticationException` if the input is invalid
3. Returns null if it's uncertain

To get common authentication manager features set up in the application, you can use the: `AuthenticationManagerBuilder`
* Uses @Autowired

### AuthenticationException
A runtime exception


## Authorization (what are you allowed to do?)
Build this after creating authentication. 

Use `AccessDecisionManager`.

# Demo
From lecture Oct 7, 2019 - https://github.com/codefellows/seattle-java-401d6/tree/master/class-16

## WebSecurityConfig.java (within config file)
(Pulled directly from: https://spring.io/guides/gs/securing-web/)

csrf() = cross site reinforced forgery
* must disable it

Add @Bean code from demo to decrypt the password.
```
    @Bean
    public PasswordEncoder passwordEncoder() {
        BCryptPasswordEncoder bCryptPasswordEncoder = new BCryptPasswordEncoder();
        return bCryptPasswordEncoder;
    }
```
Allows people to access the site through the home page = ("/"), past the login page. it also specifies you can log out of the app
```
@Configuration
@EnableWebSecurity
public class WebSecurityConfig extends WebSecurityConfigurerAdapter {
    @Override
    protected void configure(HttpSecurity http) throws Exception {
        http
            .authorizeRequests()
                .antMatchers("/").permitAll()  <--------- check demo code
                .anyRequest().authenticated()
                .and()
            .formLogin()
                .loginPage("/login")
                .permitAll()
                .and()
            .logout()
                .permitAll();
    }
```

### Full Copy of Basic Web Config File
To correctly configure Spring Security, make a package named `security` within the com.stubbs.coolapp project folder, and make a file named WebSecurityConfig.java within it. Paste the following into this file:
```
// TODO: put your package name here

import com.mycode.securedemo.appuser.UserDetailsServiceImpl;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.config.annotation.authentication.builders.AuthenticationManagerBuilder;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.config.annotation.web.configuration.WebSecurityConfigurerAdapter;
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
import org.springframework.security.crypto.password.PasswordEncoder;

@Configuration
@EnableWebSecurity
public class WebSecurityConfig extends WebSecurityConfigurerAdapter {

    @Autowired
    private UserDetailsServiceImpl userDetailsService;

    @Bean
    public PasswordEncoder passwordEncoder() {
        BCryptPasswordEncoder bCryptPasswordEncoder = new BCryptPasswordEncoder();
        return bCryptPasswordEncoder;
    }

    @Override
    protected void configure(final AuthenticationManagerBuilder auth) throws Exception {
        auth.userDetailsService(userDetailsService).passwordEncoder(passwordEncoder());
    }

    @Override
    protected void configure(final HttpSecurity http) throws Exception {
        http
            .cors().disable()
            .csrf().disable()
            .authorizeRequests()
                .antMatchers("/").permitAll()
                .antMatchers("/signup").permitAll()
                .anyRequest().permitAll()
            .and()
                .formLogin()
                .loginPage("/login")
                .defaultSuccessUrl("/")
            .and()
                .logout();
    }
}
```


## Make a class called ApplicationUser
Put it within models package (next to config package)

This is step1 of the cheatsheet

## Make a repository called ApplicationUserRepository
Put it within models package

This is step1 of the cheatsheet

## Make a package for controllers
Put home controller in this package

### Make ApplicationUserController.java
Create users - use a Post request with ("/signup")
```
@PostMapping("/signup")
```
Takes in a username and a password.
* create a user + salt * hash the password
* save it to a database
* send user back to homepage

Use Postman to see if it works 

## We now get to make the login page at "/login"
### Go to ApplicationUsersController.java again
```
@Mapping
```
### Create a template called login.html
* It has a form with "POST" as the method - this creates a new session for the user. 
* You must have a POST, because you want the login information far from the URL (which would be GET)

## Step 4 - ApplicationUser implements UserDetails
Make a class in config called UserDetailsServiceImpl

Make a model called ApplicationUser.java

## Step 5 - WebSecurityConfig extends WebSecurityConfigurerAdapter
### Go back to WebSecurityConfig.java
Work in protected void configure(AuthenticationManagerBuilder auth) {}

Copy paste public AuthenticationManager authenticationManagerBean() method with decorators.

## Go to HomeController
Add in Principal p, Model m in argument for public String getHome
* Displays who's actually logged in. 

Go to home.html view and add in a <h2> Hello, [[${username}]]... 
