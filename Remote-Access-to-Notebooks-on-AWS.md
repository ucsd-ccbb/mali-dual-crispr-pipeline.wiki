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

To actually access a notebook remotely, go to `https://myinstancespublicdns.com:8888/`, such as `https://ec2-34-209-115-142.us-west-2.compute.amazonaws.com:8888/`.  **NOTE that the URL must specify *https*, not the more usual http.**  

The first time you access the jupyter server on your instance, you will almost certainly receive a large, scary security message from your browser--for example, Chrome shows a warning saying "**Your connection is not private**  Attackers might be trying to steal your information from [myinstancespublicdns.com]", etc.  This is because the security certificate we created by running the set_up_jupyter_server.sh script, above, has not been officially blessed by a third-party security company like Symantec.  Ignore the enticing exhortations to give up and instead forge ahead against your browser's advice (again, for example, in Chrome this means clicking "Advanced" and then "Proceed to [myinstancespublicdns.com] (Unsafe)".

You should be rewarded with a mostly empty screen with a discreet "Jupyter" logo at the top left and a "Password" box right in the middle.  The password set up by the script above is `crispr` so type that into the box, remembering that it is case-sensitive.  After clicking the `Log in` button, you will see a list of the notebooks for the pipeline and can click on any one of them to open and run it (remotely, on your AWS server) in a new tab of your browser.