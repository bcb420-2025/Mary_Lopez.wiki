## journal entry
In this week I have connected to the course repository with my personal git hub. 
I looked through the modules on Quercus and git hub, to familiarize or otherwise reacquaint myself with the material we will be studying.
I downloaded docker for Apple silicon, working with docker so far has been fairly straight forward the website provided clear assistance.
I pulled the base image by running the following command docker pull risserlin/bcb420-base-image .
it took a long time but it did not give me much trouble and I opened it in a container called wonderful_rosalind?
and then I ran this one docker run -e PASSWORD=changeit  -v "$(pwd)":/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2024 , which I realize does the same thing now I have another container called musing_hodgkin.
I am now still learning the ways of docker and running r studio on a local host and reminding myself to learn more about privacy.