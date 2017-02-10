Commonly seen errors and ways to solve them

| Seen In |  Criticality | Error  | Cause | Resolution |
| :-------------: |:-------------:| :------------:|:------------:|:------------:|
| Code Deployment in Eclipse | Low |     ???        | Roborio is looking for external dependencies that aren't on the run-time classpath | Fill out usrLibs in build.properties pointing to your external dependency  location folder |
| Driver Station - Battery bar | High |     Brownout conditions - Battery levels start going red and spiking dangerously low        | The battery is draining out. Could be faulty wiring or heavy usage | Replace the battery to begin with. If it persists, check for wiring issues like the pneumatics controller on the electrical board etc. |