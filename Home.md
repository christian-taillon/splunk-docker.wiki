## Splunk Docker Home Lab 
### Splunk lab made simple.

Splunk is a powerful tool. With a free license or a Developer License, you can support some pretty neat projects and training. Docker is a great way to run Splunk, particularly for developing new apps with manual data uploads. However, for a home lab or range, you may wish for persistent storage and a uf for various collections purposes. This is a simple project to perform just that. 

# Podman 
To run Splunk on Podman: 

1. Make the run-podman shell script executable. 

`chmod +x ./run-podman.sh`

2. Run the run-podman shell script. 

`./run-podman.sh` 

3. Verify that the container is running in podman. 

`podman ps`

# Docker 
To run Splunk on Docker:

1. Make the run-docker shell script executable. 

`chmod +x ./run-docker.sh`

2. Run the run-docker shell script. 

`./run-docker.sh` 

3. Verify that the container is running in docker. 

`docker ps`

# Portainer
To run Splunk from Portainer: 

1. Navigate to `Stacks` and select `Add stack`
![image](https://user-images.githubusercontent.com/43155813/158002679-e50ff6d5-fda0-48ee-b9cc-5af7ce9dbf77.png)

2. Select `git Respository` for the Build method

3. Use the following options: 
*Git repositorY* <br>
*Repository URL*: `https://github.com/christian-taillon/splunk-docker` 

*Repository reference*: `refs/heads/main` 

*Compose path*: `docker-compose.yml`

![image](https://user-images.githubusercontent.com/43155813/158002815-77fde98b-d62a-49ed-8017-ed3861c4a31b.png)


4. Add a password in the environment variables

Click `Add an environment variable`

*name*: `password`
*value*: `<strong-password>`

![image](https://user-images.githubusercontent.com/43155813/158002862-90375e13-1baf-498b-ae05-9d63f85358fc.png)

5. Deploy stack by selecting `Deploy the stack` 


## Developer License

### For those working at a company that is a Splunk Customer who wish to contribute to Splunk's App store Splunkbase. 

[Request a Developer License here](https://dev.splunk.com/enterprise/dev_license/)


## Free License

### To switch to a Free License via the web interface:

1. Log in to Splunk Web as a user with admin privileges and navigate to Manager > License.
2. Review the text below the License and usage area, find the switch to a free license link, and click it. A login page is displayed.
3. Select Switch to Free License and click Continue.
4. You are prompted to reboot.

### To switch to a Free License via the command line:

`Copy the $SPLUNK_HOME/etc/splunk-free.license to $SPLUNK_HOME/etc/splunk.license` <be>
`Restart Splunk (./splunk restart)`


# Upgrade Container's Images

To upgrade, pull down the latest images. Remove the containers, and re-run docker-compose or rebuild the stack. 

1. Run `docker pull splunk/splunk:latest` and  `docker pull splunk/universalforwarder:latest`
2. Remove existing containers: <br>
`docker ps` <br>
Identify the container ids for `so1` and `uf1`<br>
`docker stop [container_id]`<br>
`docker rm [container_id]`<br>
3. Rebuild the stack by re-runing the deploy script or rebuilding
example: `docker-compose up -d`
