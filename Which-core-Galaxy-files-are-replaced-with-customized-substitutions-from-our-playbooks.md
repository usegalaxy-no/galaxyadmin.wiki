For the old NeLS Galaxies, we made a fork of the Galaxy codebase in order to incorporate our custom NeLS-specific modifications. This meant that it was a hassle to upgrade to new Galaxy versions, since we had to merge our own code with the new release on GitHub every time. To make things easier with UseGalaxy.no, we now use the standard repository directly so we don't have to maintain our own fork. However, we still need to make a few customizations, and this is done by using Ansible to replace some code files on the server with versions we have in our playbooks after Galaxy is installed/upgraded.

These files are:
* [`client/src/style/scss/theme/blue.scss`](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/common/templates/galaxy/client/blue.scss)

  This file defines the _NeLS style_ applied to the user interface, such as colors, fonts, drop-shadows on menus, _etc._

* [`client/src/mvc/history/options-menu.js`](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/common/files/galaxy/client/options-menu.js)

  The original purpose of this file was to 

* [`client/src/components/login/Login.vue`](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/common/templates/galaxy/auth/Login.vue)

* [`lib/galaxy/authnz/psa_authnz.py`](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/common/templates/galaxy/auth/psa_authnz.py)

* [`{{ galaxy_venv_dir }}/lib/python3.6/site-packages/social_core/backends/nels.py`](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/common/templates/galaxy/auth/nels.py.j2)

  This file is not part of Galaxy itself but is added to the [`social-auth-core`](https://github.com/python-social-auth/social-core) required package which is installed in the virtual environment. The file defines a class for our NeLS OIDC authorization backend.