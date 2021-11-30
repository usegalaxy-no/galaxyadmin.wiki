For the old NeLS Galaxies, we made a fork of the Galaxy codebase in order to incorporate our custom NeLS-specific modifications. This meant that it was a hassle to upgrade to new versions, since we had to merge our own code with the new release on GitHub every time. To make things easier with UseGalaxy.no, we now use the standard repository directly so we don't have to maintain our own fork. However, we still need to make a few customizations, and this is done by using Ansible to replace some code files on the server with versions we have in our playbooks.

These files are:
* [`client/src/style/scss/theme/blue.scss`](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/common/templates/galaxy/client/blue.scss)

* [`client/src/mvc/history/options-menu.js`]()

* [`client/src/components/login/Login.vue`](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/common/templates/galaxy/auth/Login.vue)

* [`lib/galaxy/authnz/psa_authnz.py`](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/common/templates/galaxy/auth/psa_authnz.py)

* [`{{ galaxy_venv_dir }}/lib/python3.6/site-packages/social_core/backends/nels.py`](https://github.com/usegalaxy-no/infrastructure-playbook/blob/master/env/common/templates/galaxy/auth/nels.py.j2)