Based on Michelle's cheat sheat

# Spring Auth Cheat Sheet
Remember to add in the WebSecurity Configs

## Step 1: set up a user model and repo
* make class - ApplicationUser
* make Interface - ApplicationUserRepository

## Step 2: create a controller for that model
* make class - HomeController
  * contains GetMapping for "/"
  * contains GetMapping for "/signup"
  * make PostMapping for "/signup" which return redirectview - params for RedirectView signup method include the values user submitted in form.
  * Add autowiring to the Bean that's in the WebSecurityConfig.java - this is the encoder for the password (`encoder.encode(password)`)
  * Add a GetMapping for "/login" that contains a form that POSTs to "/login" - this essentially create a new login session for the app.
* make view - home.html
* make view - signup.html
  * contains a form that POSTs to /signup
* make view - login
* autowire the repo and set up a database
  * note that password is not yet hashed and salted - we'll use [bcrypt](https://en.wikipedia.org/wiki/Bcrypt) to do this.

## Step 3: UserDetailsServiceImpl implements UserDetailsService
gets a User from the database by username (make sure your repository has the method to make this easy!)
* Within security package, make a class called UserDetailsServiceImple, and that that class say it implements UserDetailsService.
  * tell intelliJ to implement those methods
  * Autowire the ApplicationUserRepository

## Step 4: ApplicationUser implements UserDetails
* use IntelliJ to implement the methods; make the boolean ones all return true. 
* Change getPassword() method to reuturn this.password;
* Change getUsername() method to return this.username (or whatever it specified in the constructor).
* Then, remember to comment back in whatever you commented out in the security configs during setup.


The following has not yet been edited ....
## Step 5: WebSecurityConfig extends WebSecurityConfigurerAdapter

- has a UserDetailsService
- passwordEncoder bean
- configure AuthManagerBuilder
    - `auth.userDetailsService(userDetailsService).passwordEncoder(passwordEncoder());`
- configure HttpSecurity
    - cors? csrf?
    - matchers for URLs that are allowed
        - ensure that login and signup URLs allowed; also consider homepage etc.
    - formLogin with login page set up
    - logout

```
    @Override
    @Bean
    public AuthenticationManager authenticationManagerBean() throws Exception {
        return super.authenticationManagerBean();
    }
```

## Step 6: registration page
- create it w/ form
- ensure it posts to a route your controller is ready for
- check it's saving in the DB
```
    // maybe autologin?
    Authentication authentication = new UsernamePasswordAuthenticationToken(newUser, null, new ArrayList<>());
    SecurityContextHolder.getContext().setAuthentication(authentication);
```

## Step 7: login page
- create it w/ form
- ensure it posts to the route you specified in web config
- try it out!
- add to a template w/ things about the Principal