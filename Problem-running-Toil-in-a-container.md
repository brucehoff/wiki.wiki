## Problem running Toil in a container (and solution)

Here's a simple CWLTool that runs 'cat', i.e., it prints out the contents of a file to stdout.  The file is `hello-world.cwl`:
```
#!/usr/bin/env cwl-runner
#
#  This tool simply echos its input
#
cwlVersion: v1.0
class: CommandLineTool
baseCommand: cat
inputs:
  infile:
    type: File
    inputBinding:
      position: 1
      
      
stdout: stdout.txt

outputs:
  - id: stdout
    type: File
    outputBinding:
      glob: stdout.txt
```

and here is an input file, `hello-world-input.txt`:
```
Hello world!
```
We can run the CWL Tool from toil in a container:

```
export PATH_TO_CWL_FILES=/path/to/cwl/files
docker run -it --rm -v ${PATH_TO_CWL_FILES}:/work -w /work \
quay.io/ucsc_cgl/toil toil-cwl-runner --defaultMemory 10M  --defaultDisk 1M --retryCount 0 \
hello-world.cwl --infile hello-world-input.txt
```
This works fine and creates a file `stdout.txt` containing:
```
Hello world!
```
But now let's trying running the tool in a container:  Here's a file, `hello-world-in-container.cwl`:
```
#!/usr/bin/env cwl-runner
#
#  This tool simply echos its input
#
cwlVersion: v1.0
class: CommandLineTool
baseCommand: cat

hints:
  DockerRequirement:
    dockerPull: ubuntu

inputs:
  infile:
    type: File
    inputBinding:
      position: 1
      
      
stdout: stdout.txt

outputs:
  - id: stdout
    type: File
    outputBinding:
      glob: stdout.txt

```
Note the 'DockerRequirement' which says to run 'cat' in a 'ubuntu' container.  In order to run Docker from Toil we need to add the Docker client.  We create this Dockerfile:

```
FROM python:2.7

# install toil
RUN apt-get update && apt-get install -y libssl-dev libffi-dev
RUN pip install toil[all]
RUN pip install boto
RUN pip install pandas
RUN pip install synapseclient
# now install docker, following the instructions here: https://docs.docker.com/install/linux/docker-ce/ubuntu/#install-docker-ce-1
RUN apt-get update   

RUN apt-get install -y \
    apt-transport-https \
    ca-certificates \
    curl \
    software-properties-common

RUN curl -fsSL https://download.docker.com/linux/ubuntu/gpg |  apt-key add -

RUN add-apt-repository \
   "deb [arch=amd64] https://download.docker.com/linux/debian \
   $(lsb_release -cs) \
   stable"

RUN apt-get update   

RUN apt-get install -y docker-ce
```

and we run it like so:
```
docker build -t toil-and-docker .
```
Make sure that the first tool, `hello-world.cwl` runs with this image:
```
docker run -it --rm -v ${PATH_TO_CWL_FILES}:/work -w /work \
-v /var/run/docker.sock:/var/run/docker.sock \
toil-and-docker toil-cwl-runner --defaultMemory 10M  --defaultDisk 1M --retryCount 0 \
hello-world.cwl --infile hello-world-input.txt
```

Again, looks great!  But now let's try running `hello-world-in-container.cwl`:
```
docker run -it --rm -v ${PATH_TO_CWL_FILES}:/work -w /work \
-v /var/run/docker.sock:/var/run/docker.sock \
toil-and-docker toil-cwl-runner --defaultMemory 10M  --defaultDisk 1M --retryCount 0 \
hello-world-in-container.cwl --infile hello-world-input.txt
```
This fails with the message:
```
...
cat: /var/lib/cwl/stgfb850f42-1c18-4135-a8f1-0af53de234b5/hello-world-input.txt: Is a directory
...
```
What's going on here?  Well Toil sees the input file `/work/hello-world-input.txt` and wants to mount it to the Ubuntu container running the `cat` command, so it adds an option something like `-v /work/hello-world-input.txt:/path/to/input` to the Docker run command that it executes.  But this path does not exist on the host running the container and Docker instead creates an empty directory on the host.  Instead of seeing the input file, the tool just sees an empty dir.  @stain explained that this is a [known gotcha](https://toil.readthedocs.io/en/3.15.0/contributing/contributing.html#developing-with-docker ) when running Toil in Docker.  To be fair the issue isn't specific to Toil. Any system seeking to share a file with another process on the host would expect to encounter this problem if the system were running in a container on the host rather than on the host directly.

### Solution
The core of the solution is to mount the working directory in the Toil container using exactly the same path as on the host as shown in the first `-v` option below.  (Thanks @stain for this suggestion!)  Of course we have to modify the Docker working directory (the `-w` option) accordingly.   Two last settings get us to a working solution:  (1) pass Toil the path as its working directory using the `--workDir` option; (2) include the `--noLinkImports` option.  Here's the working solution:

```
docker run -it --rm -v ${PATH_TO_CWL_FILES}:${PATH_TO_CWL_FILES} -w ${PATH_TO_CWL_FILES} \
-v /var/run/docker.sock:/var/run/docker.sock \
toil-and-docker toil-cwl-runner --defaultMemory 10M  --defaultDisk 1M --retryCount 0 --workDir ${PATH_TO_CWL_FILES} --noLinkImports \
hello-world-in-container.cwl --infile hello-world-input.txt 

```