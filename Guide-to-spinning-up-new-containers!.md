So you want to make and assign a new docker container? Or ideally multiple? That can be spun up after a server crash without much trouble at all?

Here are the steps to follow:
### Find the yaml files!
You'll find the yaml files for docker-compose used by SDAD in the infrastructure/dev/ folder

### Add your container info to the yaml file!
Here is an example:
```
anaconda3_acabezas:
    image: jupyter/datascience-notebook
    container_name: anaconda3_acabezas
    volumes:
        - /home/acabezas:/home/acabezas
        - /home/sdad/project_data/iarpa:/home/sdad/project_data/iarpa
        - /mnt/volume_nyc1_01:/mnt/volume_nyc1_01
        - /mnt/volume_nyc1_02:/mnt/volume_nyc1_02
    ports:
        - "31029:8888"
    command: "start-notebook.sh \
      --NotebookApp.password='sha1:5f7fc587b3fd:3ac25ceb838c1b49072155839b64ddf5ada90b58'"
    user: root
    cpus: 2.5
    mem_limit: 10000000000
    environment:
      - NB_USER=acabezas
      - NB_UID=1029
```

**image** is the docker image to be used from dockerhub.
**ports** refer to the port mapping - external port on the left, internal port on the right. This means that if you map port x to port y `(x:y)` when you visit port x on the server, it redirects you to port y inside this container. So port x needs to be distinct to avoid network errors.

**container_name** is the unique name assigned to the container.
**NB_USER** is usually the computing ID and **NB_UID** is the unique ID number for each user.
Make sure the volumes are correct, with the users folders mapped.
To generate the NotebookApp **password**, you need to run the following Python code:


```
import IPython
x='yourpassword'
password=IPython.lib.passwd(x)
print(x)
print(password)
```

and copy the resulting value of password.

### Change folder permissions! (chmod 777)
Make sure you change permissions (chmod 777) on the following folders of the user, if you don't, the jupyter instance will crash immediately.

```
/home/userid/.ipython
/home/userid/.local/share/jupyter/runtime
/home/userid/.ipynb_checkpoints
```

### Run Docker Compose!

Clone the infrastructure repo, cd to the .yml file you want to use, and run
```
docker-compose -f filename.yml up -d container_name
```

the -f flag means you are passing a filename parameter and the -d stands for daemon which means the process of spinning up the containers occurs in the background. In case you are encountering errors, removing the -d flag will let you see the errors and help diagnose the issue