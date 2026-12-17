#dockerfile
FROM ubuntu:latest

# Set the working directory in the image 
WORKDIR /app

# Copy the files from the host file system to the image file system (. /app --> copy everything in current folder to /app workdir or can .. or app.py . --> copy app.py to the current workdir)
COPY . /app

# Install the necessary packages
RUN apt-get update && apt-get install -y python3 python3-pip

# Set environment variables
ENV NAME World

# Run a command to start the application
CMD ["python3", "app.py"]
