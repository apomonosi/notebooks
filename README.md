# Notebooks

List of notebook applications for interactive programming and data analysis

  * [Jupyter](#jupyter)
  * [Marimo](#marimo)
  * [Nteract](#nteract)
  * [Polynote](#polynote)
  * [Pluto](#pluto)
  * [Quarto](#quarto)
  * [Zeppelin](#zeppelin)

### Jupyter

Jupyter has several subprojects, Lab, Notebook, Voila, and number of related projects.

  * [Home](https://jupyter.org/install)
  * [Installation](https://jupyter.org/install)
  * [Docs](https://jupyterlab.readthedocs.io/en/latest/)
  * [Book](https://jupyterbook.org/stable/get-started/)
      - [Installation](https://jupyterbook.org/stable/get-started/install/)

### Marimo

  * [Home](https://marimo.io/)
  * [Installation](https://docs.marimo.io/getting_started/installation//)
  * [Docs](https://docs.marimo.io)

### Nteract

  * [Home](https://nteract.io/)
  * [Installation](https://docs.nteract.io/getting-started-with-nteract/)
  * [Docs](https://docs.nteract.io/)

### Pluto

  * [Home](https://plutojl.org/)
  * [Installation](https://plutojl.org/#install)
  * [Docs](https://plutojl.org/en/docs)

### Polynote

  * [Home](https://polynote.org/)
  * [Installation](https://polynote.org/docs/installation/)
  * [Docs](https://polynote.org/docs)

### Quarto

  * [Home](https://quarto.org/)
  * [Installation](https://quarto.org/docs/get-started/)
  * [Docs](https://quarto.org/docs)

### Zeppelin

  * [Home](https://zeppelin.apache.org/)
  * [Installation](https://zeppelin.apache.org/docs/0.12.0/quickstart/install.html)
  * [Docs](https://zeppelin.apache.org/docs/latest/)

## Requirements


## Role Variables

  * `notebook_type`:        # jupyter, marimo, nteract, pluto
  * `notebook_profile`:     # os, podman, docker
  * `notebook_home_dir`:
  * `notebook_home_type`:   # local, nfs, sshfs
:
## Dependencies


## Example Playbook

Including an example of how to use your role (for instance, with variables passed in as parameters) is always nice for users too:

    - hosts: servers
      roles:
         - { role:rithpc.notebooks, 'notebooks_type': 'jupyter', 'notebooks_profile': 'os' }

## License

MIT

## Author Information

L. M. Jensen (melwyn@dtu.dk)
