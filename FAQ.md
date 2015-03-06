  1. My notebook is not working!

     You might want to try each of these in order:

     1. Removing the Perl IPython profile:

        ```shell
        rm -Rfv ~/.ipython/profile_perl
        ```
     2. Reinstalling the IPython notebook:

        ```shell
        sudo pip uninstall "ipython[notebook]"
        sudo pip install "ipython[notebook]" --upgrade
        ```
     If either of those don't fix the problem, feel free to create an issue!
     Be sure to include the version of IPython you have installed (by running
     `ipython --version`) and any output that you think is relevant. We need to know
     about problems like these!

