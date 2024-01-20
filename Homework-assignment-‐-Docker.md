### Create my own Docker image

I created a custom docker image based on `risserlin/bcb420-base-image:winter2024-arm64` following the [instructions](https://docker-curriculum.com/#docker-images) (Prakhav, 2024)


* After setting the directory, I made a Dockerfile in TextEdit with the following commands;

* Pull base image `FROM risserlin/bcb420-base-image:winter2024-arm64`

* Set a working directory `WORKDIR /app`

* Copy files to the container `COPY . /app`

* [Install](https://stackoverflow.com/questions/45289764/install-r-packages-using-docker-file) libraries `RUN install2.r --error --deps TRUE \
                     BiocManager \
                     && R -e "BiocManager::install('DESeq2')" \
                     && install2.r --error \
                     pheatmap`

* Add port `EXPOSE 8787`

* [Build ](https://docs.docker.com/get-started/02_our_app/) image `docker build -t bcb420_myimage:latest .`
* Run container `docker run -p 8787:8787 -v /Users/maheenriaz/Desktop/BCB420:/app -it bcb420_myimage:latest`
   > Specificy the file path 
* Container properties: 
   * `container ID 0fb6adb1c1a9`
   * Container name: Homework_Assignment 
* [Docker image](https://hub.docker.com/repository/docker/maheenriaz00/maheen_bcb420/general) `docker pull maheenriaz00/maheen_bcb420:latest`

###  RNotebook and Computing 

* Create a matrix `fold <- matrix(sample(1:50), nrow = 5, ncol = 10)` 
* Set column and row names `cols <- c('cond1', 'cond2', 'cond3', 'cond4', 'cond5', 'ctrl1', 'ctrl2', 'ctrl3', 'ctrl4', 'ctrl5') /
rows <- c('gene1', 'gene2', 'gene3', 'gene4', 'gene5')`
* Set condition to the column names 
`conditions <- data.frame(c('Conditions','Controls', each = 5))`
* Compute the fold change for each gene.
`library('DESeq2')`
  * `genefold <- DESeqDataSetFromMatrix(countData = fold, colData = conditions, design = ~ condition)`

* Computation did not run successfully

### Add files to Git Repo
* Docker file was first pushed to Docker Hub Repo 
  * [Docker image](https://hub.docker.com/repository/docker/maheenriaz00/maheen_bcb420/general)

* Was unable to push RNotebook as it was running through the container. 
   * After doing some research, I suspect that it would have been easier to do it through the terminal if the container consisted of Git. Since I did not install git when building the image and container, it would be risky to edit the Docker File. I am guessing it will probably be safe to start with a new container with Git installed in it.


### Next steps and future considerations
1. Complete and debug the gene expression analysis 
2. Make sure to install Git when building new containers and images



Notes: 
> ` --deps TRUE` is required to make sure that [all dependencies are installed as well for the packages](https://stackoverflow.com/questions/45289764/install-r-packages-using-docker-file/71079625?r=SearchResults&s=1%7C21.0506#71079625) according to [Agustín Díaz](https://stackoverflow.com/users/13229340/agust%c3%adn-d%c3%adaz) 

> DeSeq2 was installed using the commands [provided](https://bioconductor.org/packages/release/bioc/html/DESeq2.html)
