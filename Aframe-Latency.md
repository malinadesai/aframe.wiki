GRB latencies:

GRBs are highly energetic explosions, likely due to the death of a high mass star that decays into a neutron star or black hole. Short GRBs (< 2 seconds) are thought to be emitted from neutron star mergers. LIGO searches for gravitational wave triggers from mergers of neutron stars and black holes, providing a time of merger and a skymap localization of where the event occurred. With this information, searches for coincident triggers can take place. 

The amount of time (latency) that it takes for a GRB to be uploaded to the Gravitational-Wave Candidate Event Database (GraceDB) is shown below. Inset in orange are the GRB triggers that take place within 60 seconds, which compose 78% of all GRB triggers from all instruments.

![My plot](plots/grb_upload_latency_hist.png)

Once the event has been uploaded, analysis begins. If the data quality of the event passes, the event will gain an EXT SKYMAP READY label. Out of all GRB triggers, only 15% gain this label and produce a skymap. The latency of skymap upload is shown below, with the inset displaying skymaps with latencies under 60 seconds. These sub-minute skymap latencies compose 67% of all skymaps.

![My plot](plots/grb_skymap_latency_hist.png) 

GRBs that coincide temporally and spatially with a gravitational wave trigger are granted the label EM COINC. These events are a small fraction of all GRB triggers. Their latencies are shown below for all 67 currently uploaded EM COINC Fermi GRBs in blue, and those that have latencies under 60 seconds in orange.  

![My plot](plots/em_coinc_fermi_grb_latency_hist.png)

