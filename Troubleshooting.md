# Alma 9 WSL

First time (internet connection?):

```
==> Unpacking Python@v3.9.16: done
==> Downloading tarball for FairLogger@v1.11.1: done
==> Unpacking FairLogger@v1.11.1: done
==> Downloading tarball for GEANT4@v11.2.0 [32%] .2024-10-11@21:39:36:ERROR:O2Physics:GEANT4:0: GET https://s3.cern.ch/swift/v1/alibuild-repo/TARS/slc9_x86-64/store/e4/e44bf2c6957f9543727fcd77abd8a1b83e7a03b7/GEANT4-v11.2.0-9.slc9_x86-64.tar.gz failed: only 632414076 out of 1945537668 bytes downloaded
: done
==> Compiling GEANT4@v11.2.0 (use --debug for full output): failed
2024-10-11@22:17:29:ERROR:O2Physics:GEANT4:0: Error while executing /root/alice/sw/SPECS/slc9_x86-64/GEANT4/v11.2.0-9/build.sh on `BBarsch-NB1'.
2024-10-11@22:17:29:ERROR:O2Physics:GEANT4:0: Log can be found in /root/alice/sw/BUILD/GEANT4-latest/log
2024-10-11@22:17:29:ERROR:O2Physics:GEANT4:0: Please upload it to CERNBox/Dropbox if you intend to request support.
2024-10-11@22:17:29:ERROR:O2Physics:GEANT4:0: Build directory is /root/alice/sw/BUILD/GEANT4-latest/GEANT4.
[root@BBarsch-NB1 alice]# aliBuild build O2Physics

==> Packages will be built in the following order:
     - O2-customization@v1.0.0
     - alibuild-recipe-tools@v0.2.5
     - Alice-GRID-Utils@0.0.7
```

Second time:

```
==> Updating repositories: done
==> Downloading tarball for VecGeom@v1.2.6 [13%] .....==> Downloading tarball for GEANT4@v11.2.0 [32%] .2024-10-11@21:39:36:ERROR:O2Physics:GEANT4:0: GET https://s3.cern.ch/swift/v1/alibuild-repo/TARS/slc9_x86-64/store/e4/e44bf2c6957f9543727fcd77abd8a1b83e7a03b7/GEANT4-v11.2.0-9.slc9_x86-64.tar.gz failed: only 632414076 out of 1945537668 bytes downloaded
: done
==> Compiling GEANT4@v11.2.0 (use --debug for full output): failed
2024-10-11@22:17:29:ERROR:O2Physics:GEANT4:0: Error while executing /root/alice/sw/SPECS/slc9_x86-64/GEANT4/v11.2.0-9/build.sh on `BBarsch-NB1'.
2024-10-11@22:17:29:ERROR:O2Physics:GEANT4:0: Log can be found in /root/alice/sw/BUILD/GEANT4-latest/log
2024-10-11@22:17:29:ERROR:O2Physics:GEANT4:0: Please upload it to CERNBox/Dropbox if you intend to request support.
2024-10-11@22:17:29:ERROR:O2Physics:GEANT4:0: Build directory is /root/alice/sw/BUILD/GEANT4-latest/GEANT4.
[root@BBarsch: done
==> Unpacking VecGeom@v1.2.6: done
==> Downloading tarball for bookkeeping-api@v0.93.0: done
==> Unpacking bookkeeping-api@v0.93.0: done
==> Downloading tarball for GEANT4@v11.2.0: done
```

Third time:

```
==> Unpacking FairRoot@v18.4.9-alice3: done
==> Compiling O2@daily-20241011-0200 (use --debug for full output): done
==> Compiling O2Physics@master (use --debug for full output): failed
2024-10-12@05:44:26:ERROR:O2Physics:O2Physics:0: Error while executing /root/alice/sw/SPECS/slc9_x86-64/O2Physics/master-local1/build.sh on `BBarsch-NB1'.
2024-10-12@05:44:26:ERROR:O2Physics:O2Physics:0: Log can be found in /root/alice/sw/BUILD/O2Physics-latest/log
2024-10-12@05:44:26:ERROR:O2Physics:O2Physics:0: Please upload it to CERNBox/Dropbox if you intend to request support.
2024-10-12@05:44:26:ERROR:O2Physics:O2Physics:0: Build directory is /root/alice/sw/BUILD/O2Physics-latest/O2Physics.
2024-10-12@05:44:26:ERROR:O2Physics:O2Physics:0:
2024-10-12@05:44:26:ERROR:O2Physics:O2Physics:0: Note that you have packages in development mode.
2024-10-12@05:44:26:ERROR:O2Physics:O2Physics:0: Devel sources are not updated automatically, you must do it by hand.
2024-10-12@05:44:26:ERROR:O2Physics:O2Physics:0:
2024-10-12@05:44:26:ERROR:O2Physics:O2Physics:0: This problem might be due to one or more outdated devel sources.
2024-10-12@05:44:26:ERROR:O2Physics:O2Physics:0: To update all development packages required for this build it is usually sufficient to do:
2024-10-12@05:44:26:ERROR:O2Physics:O2Physics:0:
2024-10-12@05:44:26:ERROR:O2Physics:O2Physics:0:   ( cd O2Physics && git pull --rebase )
[root@BBarsch-NB1 alice]# ==> Downloading tarball for GEANT4@v11.2.0 [32%] .2024-10-11@21:39:36:ERROR:O2Physics:GEANT4:0: GET https://s3.cern.ch/swift/v1/alibuild-repo/TARS/slc9_x86-64/store/e4/e44bf2c6957f9543727fcd77abd8a1b83e7a03b7/GEANT4-v11.2.0-9.slc9_x86-64.tar.gz failed: only 632414076 out of 1945537668 bytes downloaded
bash: ==: command not found
[root@BBarsch-NB1 alice]# : done
[root@BBarsch-NB1 alice]# ==> Compiling GEANT4@v11.2.0 (use --debug for full output): failed
bash: syntax error near unexpected token `('
[root@BBarsch-NB1 alice]# 2024-10-11@22:17:29:ERROR:O2Physics:GEANT4:0: Error while executing /root/alice/sw/SPECS/slc9_x86-64/GEANT4/v11.2.0-9/build.sh on `BBarsch-NB1'.
> 2024-10-11@22:17:29:ERROR:O2Physics:GEANT4:0: Log can be found in /root/alice/sw/BUILD/GEANT4-latest/log
> 2024-10-11@22:17:29:ERROR:O2Physics:GEANT4:0: Please upload it to CERNBox/Dropbox if you intend to request support.
> 2024-10-11@22:17:29:ERROR:O2Physics:GEANT4:0: Build directory is /root/alice/sw/BUILD/GEANT4-latest/GEANT4.

```

Then chose `-j 6` and it worked