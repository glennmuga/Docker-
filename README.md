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


🚀 Basic Commands
▶️ Run a container
Shelldocker run nginxShow more lines
Runs the nginx image as a container (downloads it if not present).
Shelldocker run ubuntu``Show more lines
Runs an Ubuntu container (pulls image automatically if not available).

📋 List containers
Shelldocker psShow more lines
Shows currently running containers with details like ID and name.
Shelldocker ps -aShow more lines
Shows all containers (running + stopped + exited).

🛑 Stop a container
Shelldocker stop <container_name>Show more lines
Stops a running container safely.

❌ Remove a container
Shelldocker rm <container_id>Show more lines
Deletes a container permanently (helps free disk space).
👉 Best practice: Remove unused containers after stopping them.

🖼️ Image Commands
Shelldocker images``Show more lines
Lists all Docker images available on your system.
Shelldocker pull <image_name>``Show more lines
Downloads an image from Docker Hub.
Shelldocker rmi <image_name>Show more lines
Deletes an image from your system.
👉 Note: You must remove all containers using the image before deleting it.

🧑‍💻 Working Inside Containers
▶️ Run interactive container
Shelldocker run -it centos bash``Show more lines

Starts a CentOS container
Opens a terminal inside it
👉 You are now inside the container


🔍 Check OS inside container
Shellcat /etc/*release*Show more lines
Displays OS details of the container you are currently using.

🔄 Run in background
Shelldocker run -d nginx``Show more lines
Runs container in detached mode (background) so your terminal is free.

🔍 Execute command inside running container
Shelldocker exec <container_id> cat /etc/*release*Show more lines
Runs a command inside a running container without logging in

⚠️ Important Tips

Always stop containers before removing them
Always remove containers before deleting images
Use docker ps -a to clean up old containers
Use -d when you don’t want to block your terminal


✅ Example Workflow

Shelldocker run -d nginx      
# Start nginx in backgrounddocker
ps 
# Check running containers
docker stop nginx  
# Stop containerdocker 
rm nginx 
# Remove containerdocker 
rmi nginx   
# Remove imageShow more lines

💡 Summary
Docker commands help you:

Run applications in containers
Manage containers (start, stop, remove)
Manage images (download, delete)
Work inside containers easily

✅ Running specific image versions
Shelldocker run redis:4.0``Show more lines
👉 Runs a specific version of Redis (4.0 instead of latest)
💡 Useful when your app depends on a particular version

🔍 Where to find versions?
👉 Check versions (called tags) on Docker Hub
Example: redis:4.0, redis:6.2, etc.

✅ Interactive & Input Mode
Shelldocker run -i ubuntu``Show more lines
👉 Runs container in interactive mode (accepts input)
Shelldocker run -it ubuntuShow more lines
👉 Runs container with:

-i → input
-t → terminal

💡 This lets you log into the container like a normal machine

✅ Port Mapping
Shelldocker run -p 80:5000 my-app``Show more lines
👉 Connects:

Port 80 (your laptop)
To port 5000 (inside container)

💡 So when you open:
http://localhost:80

It actually hits the app running on port 5000 inside container

✅ Volume Mounting (Data Persistence)
Shelldocker run -v /opt/datadir:/var/lib/mysql mysql``Show more lines
👉 Connects:

Folder on your system → /opt/datadir
Folder inside container → /var/lib/mysql

💡 This ensures:

Data is saved outside the container
Data is not lost when container is deleted


✅ Inspect Container Details
Shelldocker inspect <container_name>``Show more lines
👉 Shows complete technical details like:

IP address
Environment variables
Network info

💡 Think of it as deep debugging info

✅ View Container Logs
Shelldocker logs <container_name>Show more lines
👉 Shows app output / logs
💡 Very useful for:

Debugging errors
Checking why container failed


✅ MySQL Important Note
Shelldocker run mysqlShow more lines
👉 Just running MySQL container is not enough ❌
💡 You should always:

Use volumes to save data
Otherwise data is lost when container stops


💡 Interview Tips

✅ Tags → control version (redis:4.0)
✅ -it → interactive terminal access
✅ -p → connects container to host (port mapping)
✅ -v → persistent storage (very important in real world)
✅ logs & inspect → debugging tools


✅ One-Line Summary
👉 These commands help you:

Run specific versions
Interact with containers
Connect apps to your system
Store data safely
Debug issues easily
v





