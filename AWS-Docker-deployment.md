### Install Simple Photosite in Ruby on Rails use SQLite database onto an Amazon EC2 instance 

## Section 1: Introduction 
The main purpose of doing this project is to deploy photo sharing website on Amazon web service EC2. Docker is used for creating packages for cross environments. Rather then these how to deploy rails application into cloud and learn to use docker deployment are key take away from this project.

Project Link: https://github.com/shahapurva2610/WebSystem_R1

Docker Hub Link: https://hub.docker.com/repository/docker/apurva2610/my_photosite

Youtube Link: https://www.youtube.com/watch?v=oJdYZtW-wI8

Regarding Docker: Initially , we read all the commands that are used for build the image , display the images and run the image. Later, we created id in the docker hub which only accepting the college emails. They are not sending verification code to personal emails.Later we also went through how to install docker in local system as well as in AWS EC2.We also discussed about issues that we are got while working with docker.I wrote docker file and docker-compose.yaml files where I specified all the dependencies that are required for application to run. Then I build image and pushed it to docker hub by creating a repository. I installed docker in aws ec2 ubuntu server and pulled the repository and ran the application.

## Section 2: Demonstration of Application working
First of all I gave follwing commands to create the image:

![](https://github.com/shahapurva2610/WebSystem_R1/blob/master/app/assets/images/1.PNG)
![](https://github.com/shahapurva2610/WebSystem_R1/blob/master/app/assets/images/2.PNG)

We use the following commands to push the created image to the docker hub repository

1.docker login

2.docker build -t xyz .

3.docker-compose up

4.docker tag xxxxxxx name/repository:latest

5.docker push name/repository

![](https://github.com/shahapurva2610/WebSystem_R1/blob/master/app/assets/images/3.PNG)
![](https://github.com/shahapurva2610/WebSystem_R1/blob/master/app/assets/images/4.PNG)

Then I created Amazon Instance:
![](https://github.com/shahapurva2610/WebSystem_R1/blob/master/app/assets/images/5.PNG)
![](https://github.com/shahapurva2610/WebSystem_R1/blob/master/app/assets/images/6.PNG)
![](https://github.com/shahapurva2610/WebSystem_R1/blob/master/app/assets/images/7.PNG)
![](https://github.com/shahapurva2610/WebSystem_R1/blob/master/app/assets/images/8.PNG)
![](https://github.com/shahapurva2610/WebSystem_R1/blob/master/app/assets/images/9.PNG)
![](https://github.com/shahapurva2610/WebSystem_R1/blob/master/app/assets/images/10.PNG)

Using these commands we install docker onto the instance and then pull it from the docker hub

1.sudo snap install docker

2.docker run -d -p 3000:3000 name/repository:latest

3.docker pull name/repository

![](https://github.com/shahapurva2610/WebSystem_R1/blob/master/app/assets/images/11.PNG)
![](https://github.com/shahapurva2610/WebSystem_R1/blob/master/app/assets/images/12.PNG)
![](https://github.com/shahapurva2610/WebSystem_R1/blob/master/app/assets/images/13.PNG)
![](https://github.com/shahapurva2610/WebSystem_R1/blob/master/app/assets/images/14.png)
![](https://github.com/shahapurva2610/WebSystem_R1/blob/master/app/assets/images/15.png)

## Section 3:

The Application deployed Successfully.

## Section 4: 

YouTube Link: 

## Section 5: Special issue 1
What happens when instance stop working?
Answer: When an instance stops running your data is lost hence we create image so that the data is not lost and can be retained for that instance.

![](https://github.com/shahapurva2610/WebSystem_R1/blob/master/app/assets/images/16.PNG)

## Section 6: Special issue 2
what happens when you reboot an instance and what can you do?
Answer: It's change its ip address. The solution to this is creating Elastic IPs. In EC2 we can create elastic IPs and allocate them to one instance. This way we can have the same IP even if the Instance stops or reboots.

![](https://github.com/shahapurva2610/WebSystem_R1/blob/master/app/assets/images/17.PNG)
![](https://github.com/shahapurva2610/WebSystem_R1/blob/master/app/assets/images/18.PNG)