* Make sure the pagmo version number is set to the correct value. The version number is at the top of the root ``CMakeLists.txt`` file, where it reads something like ``project(pagmo VERSION 2.0)``. If the version number is not the correct one, rectify it and **commit and push** the changes to the pagmo repository.

* Create a new release via the webpage https://github.com/esa/pagmo2/releases. It is **very** important that the "Tag version" field in the new release form starts with a ``v``. That is, if you are releasing version ``2.3.4``, the "Tag version" field **must** read ``v2.3.4``. Also, there must be at least one major and one minor version number in the release number (e.g., ``2.3``, ``2.3.4``, ``2.3.4.5`` are all fine, ``3`` is not :) )

* The other fields in the new release form are not crucial, but please try at least to be consistent with previous releases :)

* After the new release has been created, patiently wait for the CI builds to run. If everything went ok, the new pypi pygmo packages will show up at https://pypi.org/project/pygmo/

* After the pypi packages have been published, it's time to update the conda packages at https://github.com/conda-forge/pagmo-feedstock and https://github.com/conda-forge/pygmo-feedstock. For both pagmo and pygmo you need to:
  * fork the feedstock and create a new PR (just like you fork & create PRs in the usual github workflow)
  * update the file ``recipe/meta.yaml``. In normal circumstances, you need only to update the ``{% set version = ... %}`` line at the very beginning, 

