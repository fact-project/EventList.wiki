There are two excecutables for this job: `noisedb` and `noisedb_condition`   

* `noisedb` - 
Gets all pedestal events coordinates (meaning: night, run, event_num, event_type, runtype) from the EventList database. Then it delivers a subset according to the provided conditions

* `noisedb_condition` - 
Gets pedestal events coordinates (meaning: night, run, event_num, event_type, runtype) from the EventList database according to the provided conditions. Example call      
```noisedb_condition -c eventlist.yaml -f 20131001 -l 20140203 --source Crab --condition no_moonlight 20132014crab_no_moonlight.json```

In both cases the output is a json lines file containing the a database with theses values.