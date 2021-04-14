## Initial Setup

### Create a conda environment with the JupyterLab software

```bash
(base) [mlb4001@pascal ~]$ mamba create -c conda-forge -n jupyter jupyterlab
(base) [mlb4001@pascal ~]$ conda activate jupyter
```

### Configure JupyterLab server

Before running JupyterLab for the first time, we are going to configure the
server to run on a different port by changing the default port number.
We will also secure the server with a password.


#### Configure server port

First, generate a default configuration script:

```bash
(jupyter) [mlb4001@pascal ~]$ jupyter lab --generate-config
```

The configuration script `.jupyter/jupyter_lab_config.py`
contains default values for all options.
The option `c.ServerApp.port` tells the JupyterLab server which port to listen on, 
and is set to 8888 by default.
We want to change this to any available port (tip: port numbers from 49152-65535 are
considered "private ports" and are not registered.)

Using a text editor, uncomment the line that sets `c.ServerApp.port`
and set it equal to your chosen port, i.e.

replace

```python
# c.ServerApp.port = 8888
```

with 

```python
c.ServerApp.port = <YOUR_PORT>
```

where `<YOUR_PORT>` is an available port.


#### Secure server with password

This command will record a hashed password in `.jupyter/jupyter_server_config.json`.

```bash
(jupyter) [mlb4001@pascal ~]$ jupyter lab password
Enter password:
Verify password:
[JupyterPasswordApp] Wrote hashed password to .jupyter/jupyter_server_config.json
```


## Step 1: Start JupyterLab server (remote)

Start the server on the remote machine using the `jupyter lab` command:

```bash
(base) [mlb4001@pascal ~]$ conda activate jupyter
(jupyter) [mlb4001@pascal ~]$ jupyter lab --no-browser
```

Output should look something like this:

```bash
[I 2021-04-13 16:40:06.077 ServerApp] jupyterlab | extension was successfully linked.
[I 2021-04-13 16:40:06.322 ServerApp] nbclassic | extension was successfully linked.
[I 2021-04-13 16:40:06.351 LabApp] JupyterLab extension loaded from <YOUR_HOME>/miniconda3/envs/jupyter/lib/python3.9/site-packages/jupyterlab
[I 2021-04-13 16:40:06.351 LabApp] JupyterLab application directory is <YOUR_HOME>/miniconda3/envs/jupyter/share/jupyter/lab
[I 2021-04-13 16:40:06.353 ServerApp] jupyterlab | extension was successfully loaded.
[I 2021-04-13 16:40:06.359 ServerApp] nbclassic | extension was successfully loaded.
[I 2021-04-13 16:40:06.359 ServerApp] Serving notebooks from local directory: <YOUR_HOME>
[I 2021-04-13 16:40:06.359 ServerApp] Jupyter Server 1.6.1 is running at:
[I 2021-04-13 16:40:06.359 ServerApp] http://localhost:<YOUR_PORT>/lab
[I 2021-04-13 16:40:06.359 ServerApp]     http://127.0.0.1:<YOUR_PORT>/lab
[I 2021-04-13 16:40:06.359 ServerApp] Use Control-C to stop this server and shut down all kernels (twice to skip confirmation).
```


The JupyterLab server is now running and listening for input on `<YOUR_PORT>`. 
The terminal used to launch the server will wait for interrupt.

TMUX

## Step 2: Start SSH tunnel (local)

On your local machine, open a new terminal window and create an SSH tunnel.
The tunnel will connect `<YOUR_PORT>` on the remote machine to
port 8080 on your local machine (`localhost` is a loopback address).


```
ssh -L 8080:localhost:<YOUR_PORT> <USERNAME>@pascal.med.cornell.edu
```

## Step 3: Use web browser to connect to JupyterLab

Either click this link or navigate to
[http://localhost:8080/lab](http://localhost:8080/lab) in your web browser.


