# Welcome to the Fermilab_Grid wiki!

When running Fermilab grid jobs you need to use the default reconstruction .fcl file with a PandoraSettings file that has a writer.  It's fine to turn off the processes running after Pandora if you are only interested in the .pndr/.xml files.

## The following lines need to be added for the protoDUNE use case:
physics.producers.pandora.ConfigFile:                       "My_PandoraSettings_Write.xml"
physics.producers.pandora.EnableMCParticles:                true
physics.producers.pandora.GeneratorModuleLabel:             "generator"

Alongside:
physics.producers.pandora.HitFinderModuleLabel:             "linecluster"

The EnableMCParticles command tells the job to pass the mc particles to LArPandora and the GeneratorModuleLabel allows Pandora to access the true beam information.