## Objective 
Complete the first initial assignment:
* Set up my Student Wiki in the course repo and add links to the main Student Wiki page. 
* Install docker and create a new image and container.

Started: 2023-01-09 \
Completed: 2023-01-09 \
Estimated time: 2 hrs \
Actual time:  

## Procedure
* Set up my Student Wiki Page. 
    * Submitted an issue in the Student Wiki repo.
    * Received invitation.
* Start my Journal. 
    * This is my first entry.
* Add links to my wiki and repo to the main Student Wiki page.
* Downloaded and installed Docker through the [docker website](https://www.docker.com/products/docker-desktop).
* Create a new Docker image and container.
    * Run `docker run -e PASSWORD=changeit -v "$(pwd)":/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2023`
    * Checked if access the container by going to localhost:8787 on Google Chrome – I was able to log into RStudio.

## Results
* Successfully set up my student wiki and repo, and started my first journal entry.
* Managed to install Docker and create a container to run the course image with no issues. 
    * Although, after creating the container, Docker seems to overwhelm my machine, with > 100% CPU usage
## Conclusion

## References

## Copyright
Steipe, B., & Isserlin, R. (Edited). (2021). Chapter 2 Installing R and RStudio. https://bcb420-2022.github.io/R_basics/r-install.html#r_docker.
