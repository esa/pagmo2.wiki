# Algorithm

* should we move the log/verbosity functionality into ``pagmo::algorithm``, so that we don't need to extract in order to access all the logging goodies? is it even possible?
* probably we also need a ``get_verbosity()`` method in ``pagmo::algorithm`` (regardless of everything else)
* does logging need to be tied to screen printing? wouldn't it be useful to have the two things decoupled?
* should we take the plunge and start using some proper logging library instead of doing our own stuff?