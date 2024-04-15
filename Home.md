Welcome to the IPerl wiki!

IPerl allows you to use [Jupyter](http://jupyter.org/) with the [Perl programming language](http://www.perl.org/).

## List of IPerl Notebooks

### Projects

- [HackaMol](http://nbviewer.ipython.org/github/demianriccardi/p5-IPerl-Notebooks/blob/master/HackaMol/): computational chemistry and molecular modelling

### Users

Add yourself below! You can use an [nbviewer](http://nbviewer.ipython.org/) link so that the notebooks can be viewed directly in the browser.

- [Zaki Mughal](http://nbviewer.ipython.org/github/zmughal/zmughal-iperl-notebooks)

## Installation tips

### kernel.json

You need something like this in your './.pyenv/versions/3.9.6/envs/my-jupyterlab-env/share/jupyter/kernels/perl5/kernel.json' file:-

```json
{
    "argv": [
        "perl",
        "-MDevel::IPerl",
        "-e",
        "Devel::IPerl->main('{connection_file}')",
        "kernel",
        "{connection_file}"
    ],
    "display_name": "Perl 5.38",
    "language": "perl"
}
```