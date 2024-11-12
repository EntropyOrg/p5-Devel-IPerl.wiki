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

In macOS Sonoma 14.6.1 same as above './/Library/Jupyter/kernels/iperl/kernel.json'. Also works very well in VScode.

```json
{
    "iperl_version":"0.012",
    "argv": [
        "/opt/local/bin/perl5.34",
        "-Mutf8",
        "-Mopen qw(:std :encoding(UTF-8))",
        "-MDevel::IPerl",
        "-e Devel::IPerl::main",
        "kernel",
        "{connection_file}"
    ],
    "language":"perl",
    "display_name":"IPerl 0.012"
}
```

<img width="984" alt="Iperl_VScode_jupyter_notebook" src="https://github.com/user-attachments/assets/e5ac807c-72d4-425d-a065-177504432a71">

 
