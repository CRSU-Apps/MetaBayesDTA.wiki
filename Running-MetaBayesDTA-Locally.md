To run MetaBayesDTA locally, we provide a docker image. Instructions on how to use this image are detailed below.

## Step One Install Docker Desktop

Install docker desktop. This can be done on [Mac](https://docs.docker.com/desktop/setup/install/mac-install/), [Windows](https://docs.docker.com/desktop/setup/install/windows-install/) or [Linux](https://docs.docker.com/desktop/setup/install/linux/).

## Step Two Download (pull) the Docker Container
 
Within docker there is a terminal button in the bottom right corner

<img width="361" height="127" alt="image" src="https://github.com/user-attachments/assets/cd8a5b10-b54c-4214-a68c-dc4be969ed77" />
 
If you click this you will get a terminal, you may need to click allow.
 
In this terminal, run the following command by typing it into the terminal and pressing enter to download MetaBayesDTA:
 
`docker pull ghcr.io/crsu-apps/metabayesdta:latest`
 
**Note** if you are using a Mac with apple silicone (M1, M2, M3…) you will need to run the following command:

`docker pull --platform linux/amd64 ghcr.io/crsu-apps/metabayesdta:latest`

## Step Three Run the Docker Container
 
You can then run MetaBayesDTA by running the following command:

`docker run --rm -it --user shiny -p 3838:3838 ghcr.io/crsu-apps/metabayesdta:latest`
 
**Note** if you are using a Mac with apple silicone (M1, M2, M3…) you will need to run the following command:

`docker run --platform linux/amd64 --rm -it --user shiny -p 3838:3838 ghcr.io/crsu-apps/metabayesdta:latest`
 
## Step Four Access MetaBayesDTA
 
You can now access MetaBayesDTA from your web browser by typing the following address:
[http://127.0.0.1:3838](http://127.0.0.1:3838) and clicking the metabayesdta link. It may take a moment to load MetaBayesDTA.
 
MetaBayesDTA is now running locally.

## Stopping MetaBayesDTA
 
To stop MetaBayesDTA in the terminal window of docker desktop, press either:
Control and C on Windows / Linux
Or Command and C on Mac