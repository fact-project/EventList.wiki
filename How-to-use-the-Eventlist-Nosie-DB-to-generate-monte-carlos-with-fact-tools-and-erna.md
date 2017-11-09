This should give a brief overview on how to use the tools from EventList (and additional projects) to create a Monte Carlo Sample for FACT with different light conditions by superimposing MCs, without NSB (aka LONS) Noise, with pedestal measurements of the night sky background in the field of view. 

Note: The location of the mentioned tools is not fixed to this repo yet and might change.
 
# What (Software) do you need?

* fact-tools - Processes the MCs and samples the pedestals from a given nsb database, superimposes the time series and writes the output to fits.
* erna - Processes fact-tools on a cluster
* EventList - Contains tools to create the eventlist data bases, which works as an index for all of FACTs events, giving their coordinates e.g their night, run_id, event_id. Furthermore it provides tools to crate a json lines based database containing all those events that fullfil a given filter criterion (e.g. pedestal events above 6uA Currents). 

# What data will you need?

* Ceres Monte Carlo Simulations of CORSIKA produced airshowers, containing all camera related simulations but no simulations of NSB photons, Darkcounts, el. Noise. These properties are provided by the pedestal events
* Pedestal Events: from FACT data (either from direct pedestal measurements or interleaved pedestal or both. 

# How to generate a noise db file?
Eventlist provides two executables for this purpose. [detail here](How-to-create-a-Noise-Database)

* noiseDB - is the path to you noise db file
* noiseDB - should point to the fact raw data directory containing e.g. all pedestal files you need.

# How to generate MCs with fact-tools
fact-tools provides processors for this job:

* `fact.utils.SamplePedestalEvent` - allows to sample a pedestal event from a given noise data base (from the EventList package) this event will be superimposed with a given MC event.

For reference see: `add_noise_mc.xml` in the examples directory of the fact_tools repo

The key properties in this example are:
```
<property name="noiseDB" value="file:noisedb.json" />
<property name="dataFolder" value="/path/to/data/" />
```
* noiseDB - is the path to you noise db file
* dataFolder - should point to the fact raw data directory containing e.g. all pedestal files you need.

An example call of erna would look like this:
```
process_fact_mc PedestalSuperpositionMCGeneration/fact-tools-0.18.1-SNAPSHOT.jar PedestalSuperpositionMCGeneration/add_noise_mc.xml /gpfs0/scratch/fact/PedestalSuperpositionMCGeneration/gamma_gustav/20132014crab_no_moonlight.hdf5 --walltime 04:00:00 --num_jobs 200 --vmem 10000 --local_output --local_output_format "{basename}_{num}_Events.fits.gz" --mcwildcard "*_Events.fits.gz" /gpfs0/fact/monte-carlo/dortmund/ceres_no_nsb/gamma_gustav/*/
```
