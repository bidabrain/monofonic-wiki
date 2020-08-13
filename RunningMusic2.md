# Running the code

You can view the compiled in plugins by executing the code without any parameters, i.e. by calling
```
$ ./monofonic
```

This will not create any other output. To actually run the code, you need to specify the configuration file you want to use (and whose contents [are explained here](https://bitbucket.org/ohahn/monofonic/wiki/ConfigurationFile)) by running
```
$ ./monofonic <name_of_configfile.conf>
```

If you want to run on a distributed memory machine, you need to execute the code through the batch system or by calling it with `mpi_run`, e.g.
```
$ mpirun -np 16 ./monofonic <name_of_configfile.conf>
```
if you want to run with 16 tasks, e.g. The number of threads per task can be controlled via the config file.