The Flywheel Gear Exchange is a [browsable list of gears](https://flywheel.io/gear-exchange/) that any Flywheel users can access and run (as opposed to those limited for within groups/instances). The gear exchange is maintained by Flywheel, and implemented in [their Github repo](https://github.com/flywheel-io/exchange). Within this repo, there are directories for labs/users to add their gear manifests -- the `json` file that describes the gear. Being added to the gear exchange is a simple matter of adding your manifest to their repo (i.e. there is no software required for you to send or copy over to them, given that your gear already exists).

Here's how you do it:

1. **Build your gear** and test it on Flywheel

I'm going to yadda-yadda this step because building gears is its own beast that is covered extensively in other tutorials [internally](https://github.com/PennBBL/flywheel_gear_tutorial) and [in Flywheel's docs](https://docs.flywheel.io/hc/en-us/articles/360015513653-Building-Gears).

2. **Get a DockerHub account**

Assuming you went through step 1 successfully, you probably have a Docker Image of your gear on your local machine. In order to share this Docker Image, you can upload it free of charge to DockerHub, a library and community for container images. You can upload your image to the PennBBL DockerHub, but first you'll need a [DockerHub account](https://hub.docker.com/).

3. Request **"owner" level permission** to join [the PennBBL organisation on DockerHub](https://hub.docker.com/?namespace=pennbbl)

4. **Create a new repository** in the organisation to store the images of your gear, following [these instructions](https://docs.docker.com/docker-hub/repos/). 

You'll likely want to keep naming conventions the same across platforms for your gear, so if you've built a gear called `gearify`, and on Github you've a repository `PennBBL/gearify`, you'll probably also want your DockerHub repo for this project to be called `gearify` too!

5. On your local machine, **upload your docker image to the repository** on DockerHub with the following command at the command line:
```
$ docker push <hub-user>/<repo-name>:<tag>
```

In the example, you'd wanna do:
```
$ docker push pennbbl/gearify:latest 
# you can swap out "latest" for whatever version number you want to tag the image with
```
6. **Add your gear's manifest to the exchange repo.** 

You can do this without even leaving Github, by simply navigating to the [exchange repo](https://github.com/flywheel-io/exchange), and clicking "Create New File". This will automatically create a fork of the repo for you to manipulate data in without it directly affecting Flywheel's repo. Once you have the file editor page open, copy-paste your manifest into a new file in the gears directory. Again, keeping naming conventions consistent, you'll want to save this file as `exchange/gears/PennBBL/gearify.json`. Importantly, the following data must exist in your manifest, that tells Flywheel where to look for your image on DockerHub:

```
"custom": {
    "docker-image": "pennbbl/gearify:latest"
}
```

7. Save-commit your file and **open a pull request** in the exchange repo. 

Flywheel will run continuous integration testing on it to ensure that it won't break anything, and will (hopefully) merge your pull request when it's complete.


---
And that's it! Now you can navigate to the [public gear exchange](https://flywheel.io/gear-exchange/) where your gear will be available for any Flywheel customers to use.