# Technology 

## Tech used 
- Postgres
- Docker
- Clerk
- React
- Node JS
- Stripe JS
- Express
- TailwindCSS

## Installation and Set-up Guide

### Installation
We need to install a few programs before we can get started. Here are the links to all the programs required:
- [Node JS](https://nodejs.org/en/) - click yes if it asks you to install 
- [Docker](https://docs.docker.com/get-docker/) - To run the containerised database
- [Git](https://git-scm.com/downloads)
- [GitHub Desktop](https://desktop.github.com/) - recommended but not required
- [VS Code](https://code.visualstudio.com/) - recommended IDE
- If you have PGAdmin installed, it can cause problems, troubleshooting information bellow

1. Install all required programs
2. Open a terminal and navigate to where you would like to save the files, using the command `cd "{directory where you want to save the files}"`
3. Clone the repository using `git clone https://github.com/UoaWDCC/auis-portal.git`
4. Navigate to correct directory by typing `cd auis-portal` (we will require four terminals open in this directory, for the rest of this guide I will label them Terminal 1-4)
5. Open Docker
6. In Terminal 1 run the following commands `cd database`, `docker compose up` this will turn on the docker container. In Docker you should be able to see the container running.
7. In Terminal 2 run the following commands `cd strapi`, `yarn`, `yarn develop` then click the link in terminal to go to the strapi page
8. Create an account, this is local, so don't need to worry too much. Next time you run it, you can use it to login locally. You can now add data and remove data from the CMS, add types and make other modifications
9. On Strapi, click "Settings" on the sidebar, click "Roles" under "User & Permission Plugin" under "Authenticated" click the edit button and enable the permission required. This allows the admin user that you are logged in as, to make modifications to those certain areas. This needs to be done everytime a new account is created or a new field is added - this is mostly relevant to the backend team
10. In Terminal 3 run the following commands `cd api`, ``



For TailwindCSS, on VS Code install the extension TailwindCSS Intellisense

## Deployment
For our project, we have our deployment set up in three environments. The first one is developer, this is the main one you will be using, it is hosted locally. The second one is a production developer environment, this is hosted on a server and you can access it with a website link. This is able to be seen by everyone but it is not the production release, this gets updated every time main branch is updated. The third environment is production, this will be updated manually at every milestone and it is open to everyone. You don't need to worry about the details for this, if you need further clarification, please contact the tech lead. In summary, you just need to worry about your own local development environment. 