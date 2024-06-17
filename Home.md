# Project Overview

- Create a **Spring Boot Security Thymeleaf** project
- Build a **.jar**
- Deploy **.jar** by `SSH` to **EC2 AWS**

# Tech stack

- [Spring Boot](https://start.spring.io/) `init`
- `Java 11`
- [IntellIJIdea IDE](https://www.jetbrains.com/idea/)
- [Thymeleaf](https://www.thymeleaf.org/)
- Security starter
- [AWS EC2](https://aws.amazon.com/pm/ec2/): Linux VM, **Ubuntu Server 22.0**
- SSH

**References**

Spring Boot Security:

- [Spring Security](https://spring.io/projects/spring-security)
- [Securing a Web Application](https://spring.io/guides/gs/securing-web)
- [Spring Boot Demo Security](https://github.com/AlbertProfe/JAVA2020-SpringBoot/tree/main/demoSecurity/src/main/java/com/example/demoSecurity)

AWS EC2 & SSH:

- [Get started with Amazon EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html)
- [What is the Secure Shell (SSH) protocol?](https://www.cloudflare.com/learning/access-management/what-is-ssh/)

Thymeleaf:

- [Thymeleaf](https://albertprofe.dev/springboot/boot-concepts-th.html)
- [Spring Boot View](https://albertprofe.dev/springboot/boot-concepts-view.html)
- [Thymeleaf](https://www.thymeleaf.org/)
- [employeeCourse project](https://github.com/AlbertProfe/employeecourse/wiki)

# Tree-folder

![image](https://github.com/AlbertProfe/securityDeploy/assets/20115148/3cd84a55-40c7-41ee-8ea5-696c308485dc)

# Step-by-step guide

**Spring Boot Deploy:**

1. Create and test `Spring Boot App`
1. Get `app–0.0.1-SNAPSHOT.jar` from target: **app.jar**
1. Create AWS EC2 VM `T2.micro Linux`
1. Login from local to EC2 VM with **SSH .pem file**
1. Install JAVA and upload **app.jar**
1. Run **app.jar**

## Create the SNAPSHOT

Ensure Maven is Installed. Make sure you have Maven installed on your system. You can check this by running:

`sh mvn -version`

Navigate to the Project Directory open a terminal or command prompt and `navigate to the root directory` of your **Spring Boot project.**

Build the Project. To build the project and package it into a `JAR` (Java Archive) file, use the following Maven command:

`mvn clean package`

![image](https://github.com/AlbertProfe/securityDeploy/assets/20115148/8e10f4bd-b6b9-4990-b00c-ae70f0dd0cae)

## AWS EC2

### Create Virtual Machine

For instance, you could create a Linux Amazon machine or a Ubuntu Server 22.0, by creating the VM you should not forget the key pair to connect to the instance from your local.

![image](https://github.com/AlbertProfe/securityDeploy/assets/20115148/a87536d0-62b3-46c9-ad57-6443286afed4)

![image](https://github.com/AlbertProfe/securityDeploy/assets/20115148/dbc99e26-b85e-4ce6-81cd-e3c1178ae74e)

![image](https://github.com/AlbertProfe/securityDeploy/assets/20115148/4dea405b-15a7-4b0d-96d6-acd3b3cde752)

![image](https://github.com/AlbertProfe/securityDeploy/assets/20115148/ee957942-9356-4450-8f6e-4e4f846ad2c3)

### Connect VM Ubuntu Linux 

#### Connect to instance: SSH client


![image](https://github.com/AlbertProfe/securityDeploy/assets/20115148/554ce93d-c162-4755-9e24-615eb14dbdba)


![image](https://github.com/AlbertProfe/securityDeploy/assets/20115148/ff6ec25e-09ca-4da0-896f-319fe359b75e)

![image](https://github.com/AlbertProfe/securityDeploy/assets/20115148/299dbdb4-1ddc-47db-957e-b8d872f8ec10)

> [!NOTE]
> Please keep the keypair handy in the same folder as a jar file: `demosecurity.jar` & `securitydeploy.pem`



Now, go to the folder where your downloaded `.pem` file is and open the terminal to connect to the `EC2` instance via `SSH`. Get the SSH command from the EC2 AWS visual console following these steps:

Instance ID (securitydeploy): [i-014b57b86a116762a](https://eu-central-1.console.aws.amazon.com/ec2/home?region=eu-central-1#InstanceDetails:instanceId=i-014b57b86a116762a)

1. Open an **SSH client.**
2. Locate your private key file. The key used to launch this instance is `securitydeploy.pem`
3. Run this command, if necessary, to ensure your key **is not publicly viewable.**

`chmod 400 "securitydeploy.pem"`

4. Connect to your instance using its Public DNS:

`ec2-3-68-82-57.eu-central-1.compute.amazonaws.com`

 

![image](https://github.com/AlbertProfe/securityDeploy/assets/20115148/15f7e40d-8921-4047-a575-63482197dd3b)

After that, copy the SSH command like it is shown in the SSH tab on **Connect to Instance**. paste it in the terminal and click enter.

`ssh -i "securitydeploy.pem" ubuntu@ec2-3-68-82-57.eu-central-1.compute.amazonaws.com`

![image](https://github.com/AlbertProfe/securityDeploy/assets/20115148/6a19beef-f784-44e7-860d-3d9e069dca1d)

#### Connect to instance: EC2 instance Connect

![image](https://github.com/AlbertProfe/securityDeploy/assets/20115148/2a3853e6-cff1-4525-bc7e-f55dae14fdac)

![image](https://github.com/AlbertProfe/securityDeploy/assets/20115148/8f1ab859-b84f-45fe-9f2f-540d2b633123)


## Install **Java**

- [How To Install Java with Apt on Ubuntu 22.04](https://www.digitalocean.com/community/tutorials/how-to-install-java-with-apt-on-ubuntu-22-04)

![image](https://github.com/AlbertProfe/securityDeploy/assets/20115148/a52f89d5-49c7-4517-8f32-09bdac78991a)

## upload & run `.jar`

You could:

1. use the `ssh` connection or
2. (if it fails) excute upload with `scp` right from your local directory:

![image](https://github.com/AlbertProfe/securityDeploy/assets/20115148/9a70dc71-aa31-426f-a580-f56ba7d89454)

`scp`: security [copy](https://support.rapyd.cloud/en/articles/8415120-what-is-the-scp-command-in-linux-with-examples)

`scp -i securitydeploy.pem demosecurity.jar ubuntu@ec2-3-68-82-57.eu-central-1.compute.amazonaws.com:~/`

Now, we need `ssh` to access **Ubuntu 22 server** on `EC2` to run our `.jar`:

![image](https://github.com/AlbertProfe/securityDeploy/assets/20115148/c94fe235-e1c0-4dd0-8130-f99a08b0f6f3)

And run it:

![image](https://github.com/AlbertProfe/securityDeploy/assets/20115148/6d355c0e-964e-4845-8062-b9c93a15317c)

`java -jar demosecurity.jar`

### Port 8088

Our **Spring Boot** is configured at **port 8088**, so we nee to edit the `inbound rules`:

![image](https://github.com/AlbertProfe/securityDeploy/assets/20115148/9c7e8ac8-9cf7-481c-9370-d21ce993e67a)


# Code

## Java Spring

### MvcConfig

![image](https://github.com/AlbertProfe/securityDeploy/assets/20115148/c9309108-af73-4b22-a075-90da62405f33)


The class `MvcConfig `that implements `WebMvcConfigurer`. The `addViewControllers` method configures simple automated **controllers** for specific URLs. It **maps**:

- the URL "/home" to the "home" view,
- the root URL "/" to the "home" view,
- the URL "/hello" to the "hello" view,
- and the URL "/login" to the "login" view.

This means when users visit these URLs, they are directed to the corresponding HTML pages **without needing a dedicated controller for each view.**


<details>
    <summary>MvcConfig v0.3.0</summary>

```java
package com.example.demoSecurity;

import org.springframework.context.annotation.Configuration;
import org.springframework.web.servlet.config.annotation.ViewControllerRegistry;
import org.springframework.web.servlet.config.annotation.WebMvcConfigurer;

@Configuration
public class MvcConfig implements WebMvcConfigurer {

	public void addViewControllers(ViewControllerRegistry registry) {
		registry.addViewController("/home").setViewName("home");
		registry.addViewController("/").setViewName("home");
		registry.addViewController("/hello").setViewName("hello");
		registry.addViewController("/login").setViewName("login");
	}

}

```
</details>


### WebSecurityConfig

![image](https://github.com/AlbertProfe/securityDeploy/assets/20115148/fc709ccd-f7d5-403c-a13c-4b6a756b984e)

This code **configures web security for an application.**

The `WebSecurityConfig` class is annotated with `@Configuration` and `@EnableWebSecurity`, indicating that it is a configuration class for web security.

**configure**

The configure method sets up `HTTP security`.

- It allows unrestricted access to the root URL ("/") and the `home` URL ("/home")
- While requiring authentication for any other requests
- Form-based login is enabled with the `login` page set to "/login": `login` and `logout` functionalities are allowed for all users.

**userDetailsService**

The `userDetailsService` method **creates an in-memory user store**.

- It defines a single user with the username "albert", password "1234", and role "USER".
- The `User.withDefaultPasswordEncoder()` method is used to create the user, which is then managed by an `InMemoryUserDetailsManager`.

This setup is mainly for development and testing purposes and not recommended for production due to the use of plain text passwords and in-memory storage.

<details>
    <summary>WebSecurityConfig</summary>

```java
package com.example.demoSecurity;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.config.annotation.web.configuration.WebSecurityConfigurerAdapter;
import org.springframework.security.core.userdetails.User;
import org.springframework.security.core.userdetails.UserDetails;
import org.springframework.security.core.userdetails.UserDetailsService;
import org.springframework.security.provisioning.InMemoryUserDetailsManager;

@Configuration
@EnableWebSecurity
public class WebSecurityConfig extends WebSecurityConfigurerAdapter {
	@Override
	protected void configure(HttpSecurity http) throws Exception {
		http
			.authorizeRequests()
				.antMatchers("/", "/home").permitAll()
				.anyRequest().authenticated()
				.and()
			.formLogin()
				.loginPage("/login")
				.permitAll()
				.and()
			.logout()
				.permitAll();
	}

	@Bean
	@Override
	public UserDetailsService userDetailsService() {
		UserDetails user =
			 User.withDefaultPasswordEncoder()
				.username("albert")
				.password("1234")
				.roles("USER")
				.build();

		return new InMemoryUserDetailsManager(user);
	}
}

```
</details>

<details>
    <summary>userDetailsService() with several users</summary>

```java
@Bean
@Override
public UserDetailsService userDetailsService() {
    UserDetails user1 = User.withDefaultPasswordEncoder()
            .username("albert")
            .password("1234")
            .roles("USER")
            .build();

    UserDetails user2 = User.withDefaultPasswordEncoder()
            .username("brenda")
            .password("5678")
            .roles("USER")
            .build();

    UserDetails admin = User.withDefaultPasswordEncoder()
            .username("charlie")
            .password("adminpass")
            .roles("ADMIN")
            .build();

    return new InMemoryUserDetailsManager(user1, user2, admin);
}
```
</details>

## HTML

### Hello

This HTML file generates a "Hello" page personalized for the **logged-in user**. It uses `Thymeleaf` and `Spring Security integration` for rendering dynamic content and handling security.


- **Thymeleaf**: A server-side Java template engine.
- **`th:inline="text"`**: Enables text inline mode for Thymeleaf.
- **`[[${#httpServletRequest.remoteUser}]]`**: Displays the username of the logged-in user.
- **Logout Form**: A form to sign out the user.

<details>
    <summary>Hello.html</summary>

```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml" xmlns:th="https://www.thymeleaf.org"
      xmlns:sec="https://www.thymeleaf.org/thymeleaf-extras-springsecurity3">
    <head>
        <title>Hello World!</title>
    </head>
    <body>
        <h1 th:inline="text">Hello [[${#httpServletRequest.remoteUser}]]!</h1>
        <form th:action="@{/logout}" method="post">
            <input type="submit" value="Sign Out"/>
        </form>
    </body>
</html>

```
</details>

### Home

This HTML file creates a home page with a welcome message and a link to the "Hello" page.

- **Welcome Message**: A simple "Welcome!" heading.
- **Link to Hello Page**: A link that navigates to the "Hello" page.

<details>
    <summary>Home.html</summary>

```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml" xmlns:th="https://www.thymeleaf.org" xmlns:sec="https://www.thymeleaf.org/thymeleaf-extras-springsecurity3">
    <head>
        <title>Spring Security Example</title>
    </head>
    <body>
        <h1>Welcome!</h1>

        <p>Click <a th:href="@{/hello}">here</a> to see a greeting.</p>
    </body>
</html>

```
</details>

### Login

This HTML file provides a **login form for users to sign in**, with messages for `invalid` login attempts and `successful` logout.

- **Error Message**: Displays if login fails.
- **Logout Message**: Displays if the user has logged out.
- **Login Form**: Contains fields for username and password, and a submit button. The form action is set to `/login`.


<details>
    <summary>Login.html</summary>

```html

<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml" xmlns:th="https://www.thymeleaf.org"
      xmlns:sec="https://www.thymeleaf.org/thymeleaf-extras-springsecurity3">
    <head>
        <title>Spring Security Example </title>
    </head>
    <body>
        <div th:if="${param.error}">
            Invalid username and password.
        </div>
        <div th:if="${param.logout}">
            You have been logged out.
        </div>
        <form th:action="@{/login}" method="post">
            <div><label> User Name : <input type="text" name="username"/> </label></div>
            <div><label> Password: <input type="password" name="password"/> </label></div>
            <div><input type="submit" value="Sign In"/></div>
        </form>
    </body>
</html>
```
</details>

# Set environment variables

- [Externalized Configuration](https://docs.spring.io/spring-boot/docs/2.1.x/reference/html/boot-features-external-config.html)
- [direnv – unclutter your .profile](https://direnv.net/)
- [Spring Boot with Docker](https://spring.io/guides/gs/spring-boot-docker): [Docker Compose Support in Spring Boot 3.1](https://spring.io/blog/2023/06/21/docker-compose-support-in-spring-boot-3-1) & [Profiles](https://docs.spring.io/spring-boot/reference/features/profiles.html)

1. Install `direnv`:

````
sudo apt update
sudo apt install direnv
````

2. Configure `direnv`:

````
echo 'eval "$(direnv hook bash)"' >> ~/.bashrc
source ~/.bashrc
````
3. Create the .envrc file:

````
cd ~/my-spring-boot-app
echo 'export DB_USERNAME="ReadOnlyUser"' > .envrc
echo 'export DB_PASSWORD="P@ssw0rd1"' >> .envrc
echo 'export API_KEY="sk-proj-oqHcx6hjqPNhRZi7MpfHT"' > .envrc

````
4. Allow `direnv` to load the `.envrc` file:

````
direnv allow
````

5. Verify the Environment Variable

````
echo $API_KEY
sk-proj-oqHcx6hjqPNhRZi7MpfHT
````
6. Configure Spring Boot to Use Environment Variables:

````
spring.datasource.username=${DB_USERNAME}
spring.datasource.password=${DB_PASSWORD}
````

# Output

## Local

Open the browser at `http://localhost:8088/`

![image](https://github.com/AlbertProfe/securityDeploy/assets/20115148/70b16cc0-3761-4b4b-a038-ad60a1387fa4)

![image](https://github.com/AlbertProfe/securityDeploy/assets/20115148/cfcdbdbe-cb33-4d16-821c-2c5e033dde18)

![image](https://github.com/AlbertProfe/securityDeploy/assets/20115148/1361b05d-3ec2-4ec6-b2d1-537632cf51e2)

![image](https://github.com/AlbertProfe/securityDeploy/assets/20115148/936a4faf-e5b5-4d5b-84c5-fb7292ee749b)


## Remote (AWS EC2 t2.mcicro Ubuntu 22.0 server)

**Spring Boot Security** executing at AWS EC2 Ubuntu 22.0 server. It publishes at URL: 

`http://ec2-3-68-82-57.eu-central-1.compute.amazonaws.com:8088/home`: [link](http://ec2-3-68-82-57.eu-central-1.compute.amazonaws.com:8088/home)

`http://ec2-3-79-242-20.eu-central-1.compute.amazonaws.com:8088/login`: [link](http://ec2-3-79-242-20.eu-central-1.compute.amazonaws.com:8088/login)

> [!NOTE]
> When an **AWS EC2 instance, such as a t2.micro**, is stopped and then started again, it receives a **new public IP address**.
> This occurs because public IP addresses are dynamically assigned from a pool of available IPs at the time the instance starts.
> Unlike `Elastic IPs`, which are static and persist across instance stops and starts, standard public IPs are released when the instance stops and a new one is assigned upon start.
> To maintain a consistent IP address, **an Elastic IP must be associated with the instance.**

![image](https://github.com/AlbertProfe/securityDeploy/assets/20115148/0d40e357-6245-4ad4-b521-2029c89f7434)

![image](https://github.com/AlbertProfe/securityDeploy/assets/20115148/eb7b58f3-a504-4e5b-84ae-c5b39cc04257)

![image](https://github.com/AlbertProfe/securityDeploy/assets/20115148/0170abdf-05e5-4820-9795-74df23e9bfe8)



