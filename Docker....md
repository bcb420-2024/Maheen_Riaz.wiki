Pulled the image provided by the professor and the container ran fine. 

However, when I was unable to reach localhost:8787. Currently trying to sort the issue out.

Update: The issue seems to be from the lack of access to the whole directory on Mac. I deleted all the previous containers and ran a new one while allowing Docker to have access to all files. 
* I ran the following command and specified the tag to be winter2024-arm64. The tag was advised to be used by mac users.
`docker run -e PASSWORD=changeit  -v "$(pwd)":/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2024-arm64`

* Container ran fine and this time I was able to connect to localhost:8787.

** Ran a test file to see if it works and remains present in the directory. It works!

* Changed the container name using the `docker rename` command