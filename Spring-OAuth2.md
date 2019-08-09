## Quick Start

https://www.baeldung.com/sso-spring-security-oauth2

Simple Spring OAuth2 Tutorial
* setup an authorization server
* setup the client ui

---

https://spring.io/guides/tutorials/spring-boot-oauth2/#_social_login_simple

The app you just wrote, in OAuth2 terms, is a Client Application and it uses the authorization code grant to obtain an access token from Facebook (the Authorization Server). It then uses the access token to ask Facebook for some personal details (only what you permitted it to do), including your login ID and your name. In this phase facebook is acting as a Resource Server, decoding the token that you send and checking it gives the app permission to access the user’s details. If that process is successful the app inserts the user details into the Spring Security context so that you are authenticated.


What the configuration of spring-security-oauth2 authorizedGrantTypes means in practice?

https://stackoverflow.com/questions/45579623/what-the-configuration-of-spring-security-oauth2-authorizedgranttypes-means-in-p



https://medium.com/@akourtim.ahmed/oauth-2-centralized-authorization-with-spring-boot-2-0-2-and-spring-security-5-and-jdbc-token-store-8dbc063bd5d4


https://hackernoon.com/build-your-own-oauth2-server-in-go-7d0f660732c3

https://github.com/authlete/java-oauth-server

https://blog.marcosbarbero.com/centralized-authorization-jwt-spring-boot2/

## Resources

https://www.cnblogs.com/cjsblog/p/9296361.html



