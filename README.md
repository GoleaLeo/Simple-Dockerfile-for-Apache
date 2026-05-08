# Simple-Dockerfile-for-Apache
I just learning how to use Dockerfile and it's my first Dockerfile. This Dockerfile create for apache images and some customize.

🚀 How to Use This Repository
1. Clone this repository and make sure Docker is installed on your system.
(You can search online or ask AI if you don’t know how to install Docker.)
2. Navigate into the project directory:
```cd Simple-Dockerfile-for-Apache```
3. Build the Docker image:
```docker build -t <image-name> .```
4. Run the container
 <pre> docker run -d \
--name container_name \
-p 80:80 \
image-name </pre>
5. Verify that the container is running:
```docker ps```

⚠️ Known Issues
While working with this Dockerfile, I encountered the following issues:
1. Port conflict with Apache2
The web server may conflict with the Apache2 service running on the host.
To fix this, stop the Apache2 service:
```sudo systemctl stop apache2```
2. Local domain access (Ubuntu → Windows)
If you are using a local domain, and want to access it from Windows, you need to manually add the domain to your Windows hosts file.
