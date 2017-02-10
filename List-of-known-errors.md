Commonly seen errors and ways to solve them

| Seen In|  Criticality | Error  | Cause | Resolution |
| :-------------: |:-------------:| :------------:|:------------:|:------------:|
| Code Deployment | Low |     ???        | Roborio is looking for external dependencies that aren't on the run-time classpath | Fill out usrLibs in build.properties pointing to your external dependency  location folder |