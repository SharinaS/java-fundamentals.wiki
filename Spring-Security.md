# Resources
### Spring Documents
https://spring.io/guides/topicals/spring-security-architecture/

Securing a Web App:
* https://spring.io/guides/gs/securing-web/

### Spring Auth Cheat Sheet
https://github.com/codefellows/seattle-java-401d2/blob/master/SpringAuthCheatSheet.md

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
## WebSecurityConfig.java (within config file)
Pulled directly from: https://spring.io/guides/gs/securing-web/

Allows people to access the site through the home page = ("/"), past the login page. it also specifies you can log out of the app
```
@Configuration
@EnableWebSecurity
public class WebSecurityConfig extends WebSecurityConfigurerAdapter {
    @Override
    protected void configure(HttpSecurity http) throws Exception {
        http
            .authorizeRequests()
                .antMatchers("/").permitAll()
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

