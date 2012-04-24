Changes in the API
------------------

* If you are using::

        m.run(mpi=True, n_cores=<n_cores>)

    you will need to change to::

        m.run(mpi=True, n_processes=<n_processes>)

* The minimum temperature and specific energy are no longer specified in
  ``add_density_grid``, but instead are set by dedicated methods. To set a
  minimum temperature for all dust files, do::

        m.set_minimum_temperature(10.)

    To set a different minimum temperature for each dust type, specify a list
    with as many elements as dust types::

        m.set_minimum_temperature([10., 8., 6.])

    Similarly, for the minimum specific energy, you can either set a common
    value for all dust types::

        m.set_minimum_specific_energy(1.e-4)

    or one value per dust type::

        m.set_minimum_specific_energy([1.e-4, 1.e-5, 2.e-4])
