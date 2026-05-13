# Docker


🐳 Why Docker?
Docker is a containerization platform that helps developers build, ship, and run applications consistently across different environments.

With docker we can run each service in a different container , each container is an isolated env , which has its own process , network , mounts , on the same kernel 



🚀 Key Benefits of Docker
✅ 1. Consistency Across Environments
One of the biggest challenges in development is:

“It works on my machine, but not in production.”

Docker solves this by packaging:
Application + Dependencies + Runtime + Configuration

So your app runs exactly the same everywhere.

✅ 2. Easy Setup & Faster Onboarding
No need to manually install and configure dependencies.
Shelldocker run my-appShow more lines
Get your application running in seconds.

✅ 3. Isolation
Each application runs in its own container:

No dependency conflicts
Multiple apps can run with different versions

Example:

App A → Node.js v16
App B → Node.js v20


✅ 4. Lightweight & Fast
Unlike Virtual Machines:

Containers share the host OS
Use less memory
Start almost instantly


✅ 5. Reliable Deployment
Docker ensures:

Same app runs in development, testing, and production
Eliminates environment-related issues


✅ 6. Supports Microservices Architecture
Modern applications are split into smaller services.
Docker allows you to:

Run services independently
Deploy them separately
Scale them easily


✅ 7. DevOps & CI/CD Friendly
Docker integrates seamlessly with pipelines:

Build → Test → Deploy automation
Works well with tools like Jenkins, GitHub Actions, Azure DevOps


✅ 8. Easy Scaling
Run multiple instances of your app:
Shelldocker run my-appdocker run my-appdocker run my-app``Show more lines
Perfect for handling high traffic.

📌 Summary
Docker helps you:

✅ Ensure consistency across environments
✅ Simplify setup and deployment
✅ Isolate applications
✅ Improve scalability and performance
✅ Enable modern DevOps practices


💡 Analogy
Docker is like a portable environment:

Instead of adjusting to every new system, you carry your entire setup with you.

Docker commands:

docker run nginx : runs the image availble in nginx 

docker ps : shows contianer id and info 

docker ps -a : shows status of the container 

docker ps 

docker stop " container name"

docker rm : remove the container complettely 

docker images : check the images present 

docker rmi "image" : to remove image but remove all the dependecies 

docker pull : pulls the image 

docker run ubuntu : pulls ubuntu image 

to keep a container alive we need to run an image 
eg: docker run -it centos bash 
this logs into the centos 
you are now logged into the docker container 

to confirm the os you are working on the command we can use is 
cat /etc/*release*

docker ps -a : all the containers that we ran in the past and exited 

docker stop "name" : to kill the container forcefully 

docker rm "containerid" : removes it from docker ps -a to reclaim disk space this is a good practice 

docker images : to see the images which i currently have on my docker 

docker rmi "imagename" : removes the image 

get rid of all the containers first before removing the image 

run -d : to get back to the command prompt , container is running in the bg 

docker exec "container id" cat/etc/*release*




