## journal entry
In this week I have connected to the course repository with my personal git hub. 
I looked through the modules on Quercus and git hub familiarize or otherwise reacquaint myself with the material we will be studying.
I downloaded docker for Apple silicon, working with docker so far has been fairly straight forward the website provided clear assistance.
I pulled the base image by running the following command docker pull risserlin/bcb420-base-image and then I ran this one docker run -e PASSWORD=changeit  -v "$(pwd)":/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2024.
it did not give me much trouble and I opened it in a container called wonderful_rosalind?