By default, the Jupyter Notebooks upon which the pipeline is based are accessible only from the machine that is running them.  This is inconvenient when one is running them on a remote server that has no local browser available, so users who want to view the notebooks on their AWS machine from an external browser (such as that on their local machine) need to do an extra step to enable "remote access" to the Jupyter Notebook server on the AWS instance.

First, ensure that the security group you are using for your AWS instance includes TCP access to the port 8888 from any source (i.e., 0.0.0.0/0).  This ensures the machine will even accept external connection requests to the notebook server.  Next, to enable the notebook server to allow remote access, run the following commands:

	cd ~/dual_crispr
	bash set_up_jupyter_server.sh

This does the work of creating a security certificate and setting up the configuration files that will enable Jupyter server to use it. However, to actually access the notebooks, the Jupyter server itself must be started.

	screen # this is very important!
	cd ~/dual_crispr/notebooks
	jupyter notebook

If you receive a message including the statement 

	The Jupyter Notebook is running at: https://[all ip addresses on your system]:8888/

then congratulations--you now have a remotely accessible notebook server! The Jupyter server will run in the ssh window you have open; it must remain running for as long as you want to be able to access your notebooks remotely, so if you need to return to your command prompt to do other work, don't shut it down--just type `ctrl + A` followed by `C` to create a new `screen` window.  If you *do* want to shut down the notebook server, go back to the window in which it is running (`ctrl + A` then `N` will cycle you through all the `screen` windows) and then type `ctrl + C` and answer `y` when asked if you want to shut the server down.

To actually access a notebook remotely, go to `https://myinstancespublicdns.com:8888/`, such as `https://ec2-34-209-115-142.us-west-2.compute.amazonaws.com:8888/`.  **NOTE that the URL must specify *https*, not the more usual http.**  You will then receive a large, scary security message from your browser--for example, Chrome shows the following sort of warning: