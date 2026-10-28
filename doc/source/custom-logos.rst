=========================
Customizing Skyline Logos
=========================

Set ``skyline_custom_logos_map`` in ``user_variables.yml`` to copy replacement
images from the Ansible controller into the Skyline console's static files.
Each list item maps a controller source path to a relative static destination.
The default is an empty list.

.. code-block:: yaml

   skyline_custom_logos_map:
     - dest: favicon.ico
       src: /etc/openstack_deploy/skyline/favicon.ico
     - dest: asset/image/logo.png
       src: /etc/openstack_deploy/skyline/logo.png
     - dest: asset/image/loginRightLogo.png
       src: /etc/openstack_deploy/skyline/loginRightLogo.png
     - dest: asset/image/cloud-logo.svg
       src: /etc/openstack_deploy/skyline/cloud-logo.svg
     - dest: asset/image/cloud-logo-white.svg
       src: /etc/openstack_deploy/skyline/cloud-logo-white.svg

The ``dest`` value is relative to the installed console static directory, and
``src`` is a path on the Ansible controller. Use ICO, PNG and SVG files
matching their target formats; the role copies files unchanged. Confirm target
paths against the installed Skyline console version.

Run the normal Skyline playbook to apply changes:

.. code-block:: console

   openstack-ansible openstack.osa.skyline

The role copies the files during post-install on each run, as root with mode
``0644``. Apache serves these static files directly, so no service restart is
needed. Browser caching, especially of favicons, may delay the visible change.

Removing entries or setting ``skyline_custom_logos_map: []`` stops further
replacement but does not restore files already replaced. Restore those from
the console package or another operator-managed source.
