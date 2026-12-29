andrewrothstein.{{ cookiecutter.galaxy_name }}
===========================
![Build Status]({{ cookiecutter.github_root }}/{{ cookiecutter.github_org }}/{{ cookiecutter.project_slug }}/actions/workflows/build.yml/badge.svg)

{{ cookiecutter.role_desc_md }}

Installation
------------

From git, without contacting Ansible Galaxy. Add this to your `requirements.yml` and run `ansible-galaxy role install -r requirements.yml`:

```yml
- name: {{ cookiecutter.galaxy_fq_name }}
  src: {{ cookiecutter.github_root }}/{{ cookiecutter.github_org }}/{{ cookiecutter.project_slug }}.git
  scm: git
  version: <commit sha>
```

Use the commit of the [release]({{ cookiecutter.github_root }}/{{ cookiecutter.github_org }}/{{ cookiecutter.project_slug }}/tags) you want. A tag name also works, but a tag can be moved and a commit cannot.

From Ansible Galaxy:

```sh
ansible-galaxy role install {{ cookiecutter.galaxy_fq_name }}
```

Requirements
------------

See [meta/main.yml](meta/main.yml)

Role Variables
--------------

See [defaults/main.yml](defaults/main.yml)

Dependencies
------------

See [meta/main.yml](meta/main.yml)

Example Playbook
----------------

```yml
- hosts: servers
  roles:
    - {{ cookiecutter.galaxy_org }}.{{ cookiecutter.galaxy_name }}
```

License
-------

MIT

Author Information
------------------

{{ cookiecutter.mit_license_holder }} <{{ cookiecutter.mit_license_email }}>
