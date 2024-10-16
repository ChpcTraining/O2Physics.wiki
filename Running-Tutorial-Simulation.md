# Tutorial 1

## Setup
Download: https://cernbox.cern.ch/index.php/s/10kHA1hlHVL5Tad

```
cd ~/alice
alienv enter O2Physics/latest
cd O2Physics/Tutorials/PWGMM/
cp ~/Documents/AO2D.root .
```

## Run

```
o2-analysistutorial-mm-my-example-task --aod-file AO2D.root
```

Output:

```
[O2Physics/latest] ~/alice/O2Physics/Tutorials/PWGMM $> o2-analysistutorial-mm-my-example-task --aod-file AO2D.root 
[INFO] Loading metadata from file AO2D.root in PID 107157
[INFO] Metadata for file "AO2D.root":
[INFO] - O2Version: 1.2.0
[INFO] - LPMProductionTag: LHC23zzh
[INFO] - ROOTVersion: 6.30/01
[INFO] - RecoPassName: apass4
[INFO] - Run: 3
[INFO] - AnchorPassName: 
[INFO] - DataType: RAW
[INFO] - AnchorProduction: 
[INFO] Initialising O2 Data Processing Layer. Driver PID: 107157.
[INFO] Driver listening on port: 25237
[INFO] Rate limiting set up at 500MB distributed over 1 readers
[INFO] O2 Data Processing Layer initialised. We brake for nobody.
[INFO] Optimised build. O2DEBUG / LOG(debug) / LOGF(debug) / assert statement will not be shown.
[INFO] Redeployment of configuration asked.
[INFO] Starting internal-dpl-clock on pid 107170
[INFO] Starting internal-dpl-aod-reader on pid 107171
[INFO] Starting internal-dpl-aod-spawner on pid 107172
[INFO] Starting my-example-task on pid 107173
[INFO] Starting internal-dpl-aod-global-analysis-file-sink on pid 107174
[INFO] Starting internal-dpl-injected-dummy-sink on pid 107175
[INFO] Redeployment of configuration done.
[107170:internal-dpl-clock]: [INFO] Instrumenting crash signals
[107170:internal-dpl-clock]: [INFO] Spawing new device internal-dpl-clock in process with pid 107170
[107170:internal-dpl-clock]: [09:46:39][INFO] 
[107170:internal-dpl-clock]:       ______      _    _______  _________ 
[107170:internal-dpl-clock]:      / ____/___ _(_)_______   |/  /_  __ \    version 1.8.4
[107170:internal-dpl-clock]:     / /_  / __ `/ / ___/__  /|_/ /_  / / /    build RELWITHDEBINFO
[107170:internal-dpl-clock]:    / __/ / /_/ / / /    _  /  / / / /_/ /     https://github.com/FairRootGroup/FairMQ
[107170:internal-dpl-clock]:   /_/    \__,_/_/_/     /_/  /_/  \___\_\     LGPL-3.0  © 2012-2023 GSI
[107170:internal-dpl-clock]: 
[107170:internal-dpl-clock]: [09:46:39][STATE] Starting FairMQ state machine --> IDLE
[107170:internal-dpl-clock]: [09:46:39][STATE] IDLE ---> INITIALIZING DEVICE
[107170:internal-dpl-clock]: [09:46:39][STATE] INITIALIZING DEVICE ---> INITIALIZED
[107170:internal-dpl-clock]: [09:46:39][STATE] INITIALIZED ---> BINDING
[107170:internal-dpl-clock]: [09:46:39][STATE] BINDING ---> BOUND
[107170:internal-dpl-clock]: [09:46:39][STATE] BOUND ---> CONNECTING
[107170:internal-dpl-clock]: [09:46:39][STATE] CONNECTING ---> DEVICE READY
[107170:internal-dpl-clock]: [09:46:39][STATE] DEVICE READY ---> INITIALIZING TASK
[107170:internal-dpl-clock]: [09:46:39][STATE] INITIALIZING TASK ---> READY
[107170:internal-dpl-clock]: [09:46:39][STATE] READY ---> RUNNING
[107170:internal-dpl-clock]: [09:46:39][INFO] fair::mq::Device running...
[107170:internal-dpl-clock]: [09:46:39][INFO] LHCPeriod is not available, using current month OCT
[107171:internal-dpl-aod-reader]: [INFO] Instrumenting crash signals
[107171:internal-dpl-aod-reader]: [INFO] Spawing new device internal-dpl-aod-reader in process with pid 107171
[107171:internal-dpl-aod-reader]: [09:46:39][INFO] 
[107171:internal-dpl-aod-reader]:       ______      _    _______  _________ 
[107171:internal-dpl-aod-reader]:      / ____/___ _(_)_______   |/  /_  __ \    version 1.8.4
[107171:internal-dpl-aod-reader]:     / /_  / __ `/ / ___/__  /|_/ /_  / / /    build RELWITHDEBINFO
[107171:internal-dpl-aod-reader]:    / __/ / /_/ / / /    _  /  / / / /_/ /     https://github.com/FairRootGroup/FairMQ
[107171:internal-dpl-aod-reader]:   /_/    \__,_/_/_/     /_/  /_/  \___\_\     LGPL-3.0  © 2012-2023 GSI
[107171:internal-dpl-aod-reader]: 
[107171:internal-dpl-aod-reader]: [09:46:39][STATE] Starting FairMQ state machine --> IDLE
[107171:internal-dpl-aod-reader]: [09:46:39][STATE] IDLE ---> INITIALIZING DEVICE
[107171:internal-dpl-aod-reader]: [09:46:39][STATE] INITIALIZING DEVICE ---> INITIALIZED
[107171:internal-dpl-aod-reader]: [09:46:39][STATE] INITIALIZED ---> BINDING
[107171:internal-dpl-aod-reader]: [09:46:39][STATE] BINDING ---> BOUND
[107171:internal-dpl-aod-reader]: [09:46:39][STATE] BOUND ---> CONNECTING
[107171:internal-dpl-aod-reader]: [09:46:39][STATE] CONNECTING ---> DEVICE READY
[107171:internal-dpl-aod-reader]: [09:46:39][STATE] DEVICE READY ---> INITIALIZING TASK
[107171:internal-dpl-aod-reader]: [09:46:39][STATE] INITIALIZING TASK ---> READY
[107171:internal-dpl-aod-reader]: [09:46:39][STATE] READY ---> RUNNING
[107171:internal-dpl-aod-reader]: [09:46:39][INFO] fair::mq::Device running...
[107171:internal-dpl-aod-reader]: [09:46:39][INFO] LHCPeriod is not available, using current month OCT
[107172:internal-dpl-aod-spawner]: [INFO] Instrumenting crash signals
[107172:internal-dpl-aod-spawner]: [INFO] Spawing new device internal-dpl-aod-spawner in process with pid 107172
[107172:internal-dpl-aod-spawner]: [09:46:39][INFO] 
[107172:internal-dpl-aod-spawner]:       ______      _    _______  _________ 
[107172:internal-dpl-aod-spawner]:      / ____/___ _(_)_______   |/  /_  __ \    version 1.8.4
[107172:internal-dpl-aod-spawner]:     / /_  / __ `/ / ___/__  /|_/ /_  / / /    build RELWITHDEBINFO
[107172:internal-dpl-aod-spawner]:    / __/ / /_/ / / /    _  /  / / / /_/ /     https://github.com/FairRootGroup/FairMQ
[107172:internal-dpl-aod-spawner]:   /_/    \__,_/_/_/     /_/  /_/  \___\_\     LGPL-3.0  © 2012-2023 GSI
[107172:internal-dpl-aod-spawner]: 
[107172:internal-dpl-aod-spawner]: [09:46:39][STATE] Starting FairMQ state machine --> IDLE
[107172:internal-dpl-aod-spawner]: [09:46:39][STATE] IDLE ---> INITIALIZING DEVICE
[107172:internal-dpl-aod-spawner]: [09:46:39][STATE] INITIALIZING DEVICE ---> INITIALIZED
[107172:internal-dpl-aod-spawner]: [09:46:39][STATE] INITIALIZED ---> BINDING
[107172:internal-dpl-aod-spawner]: [09:46:39][STATE] BINDING ---> BOUND
[107172:internal-dpl-aod-spawner]: [09:46:39][STATE] BOUND ---> CONNECTING
[107172:internal-dpl-aod-spawner]: [09:46:39][STATE] CONNECTING ---> DEVICE READY
[107172:internal-dpl-aod-spawner]: [09:46:39][STATE] DEVICE READY ---> INITIALIZING TASK
[107172:internal-dpl-aod-spawner]: [09:46:39][STATE] INITIALIZING TASK ---> READY
[107172:internal-dpl-aod-spawner]: [09:46:39][STATE] READY ---> RUNNING
[107172:internal-dpl-aod-spawner]: [09:46:39][INFO] fair::mq::Device running...
[107172:internal-dpl-aod-spawner]: [09:46:39][INFO] LHCPeriod is not available, using current month OCT
[107173:my-example-task]: [INFO] Instrumenting crash signals
[107173:my-example-task]: [INFO] Spawing new device my-example-task in process with pid 107173
[107173:my-example-task]: [09:46:39][INFO] 
[107173:my-example-task]:       ______      _    _______  _________ 
[107173:my-example-task]:      / ____/___ _(_)_______   |/  /_  __ \    version 1.8.4
[107173:my-example-task]:     / /_  / __ `/ / ___/__  /|_/ /_  / / /    build RELWITHDEBINFO
[107173:my-example-task]:    / __/ / /_/ / / /    _  /  / / / /_/ /     https://github.com/FairRootGroup/FairMQ
[107173:my-example-task]:   /_/    \__,_/_/_/     /_/  /_/  \___\_\     LGPL-3.0  © 2012-2023 GSI
[107173:my-example-task]: 
[107173:my-example-task]: [09:46:39][STATE] Starting FairMQ state machine --> IDLE
[107173:my-example-task]: [09:46:39][STATE] IDLE ---> INITIALIZING DEVICE
[107173:my-example-task]: [09:46:39][STATE] INITIALIZING DEVICE ---> INITIALIZED
[107173:my-example-task]: [09:46:39][STATE] INITIALIZED ---> BINDING
[107173:my-example-task]: [09:46:39][STATE] BINDING ---> BOUND
[107173:my-example-task]: [09:46:39][STATE] BOUND ---> CONNECTING
[107173:my-example-task]: [09:46:39][STATE] CONNECTING ---> DEVICE READY
[107173:my-example-task]: [09:46:39][STATE] DEVICE READY ---> INITIALIZING TASK
[107173:my-example-task]: [09:46:39][STATE] INITIALIZING TASK ---> READY
[107173:my-example-task]: [09:46:39][STATE] READY ---> RUNNING
[107173:my-example-task]: [09:46:39][INFO] fair::mq::Device running...
[107173:my-example-task]: [09:46:39][INFO] LHCPeriod is not available, using current month OCT
[107174:internal-dpl-aod-global-analysis-file-sink]: [INFO] Instrumenting crash signals
[107174:internal-dpl-aod-global-analysis-file-sink]: [INFO] Spawing new device internal-dpl-aod-global-analysis-file-sink in process with pid 107174
[107174:internal-dpl-aod-global-analysis-file-sink]: [09:46:39][INFO] 
[107174:internal-dpl-aod-global-analysis-file-sink]:       ______      _    _______  _________ 
[107174:internal-dpl-aod-global-analysis-file-sink]:      / ____/___ _(_)_______   |/  /_  __ \    version 1.8.4
[107174:internal-dpl-aod-global-analysis-file-sink]:     / /_  / __ `/ / ___/__  /|_/ /_  / / /    build RELWITHDEBINFO
[107174:internal-dpl-aod-global-analysis-file-sink]:    / __/ / /_/ / / /    _  /  / / / /_/ /     https://github.com/FairRootGroup/FairMQ
[107174:internal-dpl-aod-global-analysis-file-sink]:   /_/    \__,_/_/_/     /_/  /_/  \___\_\     LGPL-3.0  © 2012-2023 GSI
[107174:internal-dpl-aod-global-analysis-file-sink]: 
[107174:internal-dpl-aod-global-analysis-file-sink]: [09:46:39][STATE] Starting FairMQ state machine --> IDLE
[107174:internal-dpl-aod-global-analysis-file-sink]: [09:46:39][STATE] IDLE ---> INITIALIZING DEVICE
[107174:internal-dpl-aod-global-analysis-file-sink]: [09:46:39][STATE] INITIALIZING DEVICE ---> INITIALIZED
[107174:internal-dpl-aod-global-analysis-file-sink]: [09:46:39][STATE] INITIALIZED ---> BINDING
[107174:internal-dpl-aod-global-analysis-file-sink]: [09:46:39][STATE] BINDING ---> BOUND
[107174:internal-dpl-aod-global-analysis-file-sink]: [09:46:39][STATE] BOUND ---> CONNECTING
[107174:internal-dpl-aod-global-analysis-file-sink]: [09:46:39][STATE] CONNECTING ---> DEVICE READY
[107174:internal-dpl-aod-global-analysis-file-sink]: [09:46:39][STATE] DEVICE READY ---> INITIALIZING TASK
[107174:internal-dpl-aod-global-analysis-file-sink]: [09:46:39][STATE] INITIALIZING TASK ---> READY
[107174:internal-dpl-aod-global-analysis-file-sink]: [09:46:39][STATE] READY ---> RUNNING
[107174:internal-dpl-aod-global-analysis-file-sink]: [09:46:39][INFO] fair::mq::Device running...
[107174:internal-dpl-aod-global-analysis-file-sink]: [09:46:39][INFO] LHCPeriod is not available, using current month OCT
[107175:internal-dpl-injected-dummy-sink]: [INFO] Instrumenting crash signals
[107175:internal-dpl-injected-dummy-sink]: [INFO] Spawing new device internal-dpl-injected-dummy-sink in process with pid 107175
[107175:internal-dpl-injected-dummy-sink]: [09:46:39][INFO] 
[107175:internal-dpl-injected-dummy-sink]:       ______      _    _______  _________ 
[107175:internal-dpl-injected-dummy-sink]:      / ____/___ _(_)_______   |/  /_  __ \    version 1.8.4
[107175:internal-dpl-injected-dummy-sink]:     / /_  / __ `/ / ___/__  /|_/ /_  / / /    build RELWITHDEBINFO
[107175:internal-dpl-injected-dummy-sink]:    / __/ / /_/ / / /    _  /  / / / /_/ /     https://github.com/FairRootGroup/FairMQ
[107175:internal-dpl-injected-dummy-sink]:   /_/    \__,_/_/_/     /_/  /_/  \___\_\     LGPL-3.0  © 2012-2023 GSI
[107175:internal-dpl-injected-dummy-sink]: 
[107175:internal-dpl-injected-dummy-sink]: [09:46:39][STATE] Starting FairMQ state machine --> IDLE
[107175:internal-dpl-injected-dummy-sink]: [09:46:39][STATE] IDLE ---> INITIALIZING DEVICE
[107175:internal-dpl-injected-dummy-sink]: [09:46:39][STATE] INITIALIZING DEVICE ---> INITIALIZED
[107175:internal-dpl-injected-dummy-sink]: [09:46:39][STATE] INITIALIZED ---> BINDING
[107175:internal-dpl-injected-dummy-sink]: [09:46:39][STATE] BINDING ---> BOUND
[107175:internal-dpl-injected-dummy-sink]: [09:46:39][STATE] BOUND ---> CONNECTING
[107175:internal-dpl-injected-dummy-sink]: [09:46:39][STATE] CONNECTING ---> DEVICE READY
[107175:internal-dpl-injected-dummy-sink]: [09:46:39][STATE] DEVICE READY ---> INITIALIZING TASK
[107175:internal-dpl-injected-dummy-sink]: [09:46:39][STATE] INITIALIZING TASK ---> READY
[107175:internal-dpl-injected-dummy-sink]: [09:46:39][STATE] READY ---> RUNNING
[107175:internal-dpl-injected-dummy-sink]: [09:46:39][INFO] fair::mq::Device running...
[107175:internal-dpl-injected-dummy-sink]: [09:46:39][INFO] LHCPeriod is not available, using current month OCT
[107170:internal-dpl-clock]: [09:46:39][INFO] Correctly handshaken websocket connection.
[107171:internal-dpl-aod-reader]: [09:46:39][INFO] Correctly handshaken websocket connection.
[107172:internal-dpl-aod-spawner]: [09:46:39][INFO] Correctly handshaken websocket connection.
[107173:my-example-task]: [09:46:39][INFO] Correctly handshaken websocket connection.
[107174:internal-dpl-aod-global-analysis-file-sink]: [09:46:39][INFO] Correctly handshaken websocket connection.
[107175:internal-dpl-injected-dummy-sink]: [09:46:39][INFO] Correctly handshaken websocket connection.
[107172:internal-dpl-aod-spawner]: /local/workspace/DailyBuilds/DailyO2-ubuntu2204/daily-tags.5v3z73pGkk/BUILD/5ed8fd940e1ca14369b127add023931c8f2e2f38/arrow/src_tmp/cpp/src/gandiva/cache.cc:61: Creating gandiva cache with capacity of 5000
[107172:internal-dpl-aod-spawner]: /local/workspace/DailyBuilds/DailyO2-ubuntu2204/daily-tags.5v3z73pGkk/BUILD/5ed8fd940e1ca14369b127add023931c8f2e2f38/arrow/src_tmp/cpp/src/gandiva/engine.cc:276: Detected CPU Name : sandybridge
[107172:internal-dpl-aod-spawner]: /local/workspace/DailyBuilds/DailyO2-ubuntu2204/daily-tags.5v3z73pGkk/BUILD/5ed8fd940e1ca14369b127add023931c8f2e2f38/arrow/src_tmp/cpp/src/gandiva/engine.cc:277: Detected CPU Features: [ -prfchw -cldemote +avx +aes +sahf +pclmul -xop +crc32 -xsaves -avx512fp16 -usermsr -sm4 +sse4.1 -avx512ifma +xsave -avx512pf +sse4.2 -tsxldtrk -ptwrite -widekl -sm3 -invpcid +64bit -xsavec -avx10.1-512 -avx512vpopcntdq +cmov -avx512vp2intersect -avx512cd -movbe -avxvnniint8 -avx512er -amx-int8 -kl -avx10.1-256 -sha512 -avxvnni -rtm -adx -avx2 -hreset -movdiri -serialize -vpclmulqdq -avx512vl -uintr -clflushopt -raoint -cmpccxadd -bmi -amx-tile +sse -gfni -avxvnniint16 -amx-fp16 +xsaveopt -rdrnd -avx512f -amx-bf16 -avx512bf16 -avx512vnni +cx8 -avx512bw +sse3 -pku -fsgsbase -clzero -mwaitx -lwp -lzcnt -sha -movdir64b -wbnoinvd -enqcmd -prefetchwt1 -avxneconvert -tbm -pconfig -amx-complex +ssse3 +cx16 -bmi2 -fma +popcnt -avxifma -f16c -avx512bitalg -rdpru -clwb +mmx +sse2 -rdseed -avx512vbmi2 -prefetchi -rdpid -fma4 -avx512vbmi -shstk -vaes -waitpkg -sgx +fxsr -avx512dq -sse4a]
[107171:internal-dpl-aod-reader]: [09:46:51][INFO] No input files left to read for reader 0!
[107171:internal-dpl-aod-reader]: [09:46:51][INFO] Read info: lfn=AO2D.root,size=2077790626,total_df=36,read_df=36,read_bytes=661276104,read_calls=669,io_time=6.2,wait_time=5.3,level=0
[107171:internal-dpl-aod-reader]: [09:46:51][INFO] Sending end-of-stream message to channel from_internal-dpl-aod-reader_to_internal-dpl-aod-spawner
[107171:internal-dpl-aod-reader]: [09:46:51][INFO] Sending end-of-stream message to channel from_internal-dpl-aod-reader_to_internal-dpl-injected-dummy-sink
[107172:internal-dpl-aod-spawner]: [09:46:54][INFO] Sending end-of-stream message to channel from_internal-dpl-aod-spawner_to_my-example-task
[107173:my-example-task]: [09:46:55][INFO] Sending end-of-stream message to channel from_my-example-task_to_internal-dpl-aod-global-analysis-file-sink
[INFO] Quitting
[INFO] QUIT_REQUESTED
[107175:internal-dpl-injected-dummy-sink]: [09:46:56][INFO] Received device shutdown request (signal 15).
[107175:internal-dpl-injected-dummy-sink]: [09:46:56][INFO] Waiting for graceful device shutdown. Hit Ctrl-C again to abort immediately.
[107175:internal-dpl-injected-dummy-sink]: [09:46:56][INFO] New state requested. No timeout set, quitting immediately as per --completion-policy
[107175:internal-dpl-injected-dummy-sink]: [09:46:56][STATE] RUNNING ---> READY
[107175:internal-dpl-injected-dummy-sink]: [09:46:56][STATE] READY ---> RESETTING TASK
[107175:internal-dpl-injected-dummy-sink]: [09:46:56][STATE] RESETTING TASK ---> DEVICE READY
[107175:internal-dpl-injected-dummy-sink]: [09:46:56][STATE] DEVICE READY ---> RESETTING DEVICE
[107170:internal-dpl-clock]: [09:46:56][INFO] Received device shutdown request (signal 15).
[107170:internal-dpl-clock]: [09:46:56][INFO] Waiting for graceful device shutdown. Hit Ctrl-C again to abort immediately.
[107170:internal-dpl-clock]: [09:46:56][INFO] New state requested. No timeout set, quitting immediately as per --completion-policy
[107170:internal-dpl-clock]: [09:46:56][INFO] Sending end-of-stream message to channel from_internal-dpl-clock_to_internal-dpl-aod-reader
[107170:internal-dpl-clock]: [09:46:56][STATE] RUNNING ---> READY
[107175:internal-dpl-injected-dummy-sink]: [09:46:56][STATE] RESETTING DEVICE ---> IDLE
[107170:internal-dpl-clock]: [09:46:56][STATE] READY ---> RESETTING TASK
[107175:internal-dpl-injected-dummy-sink]: [09:46:56][STATE] IDLE ---> EXITING
[107170:internal-dpl-clock]: [09:46:56][STATE] RESETTING TASK ---> DEVICE READY
[107170:internal-dpl-clock]: [09:46:56][STATE] DEVICE READY ---> RESETTING DEVICE
[107175:internal-dpl-injected-dummy-sink]: [09:46:56][STATE] Exiting FairMQ state machine
[107170:internal-dpl-clock]: [09:46:56][STATE] RESETTING DEVICE ---> IDLE
[107170:internal-dpl-clock]: [09:46:56][STATE] IDLE ---> EXITING
[107170:internal-dpl-clock]: [09:46:56][STATE] Exiting FairMQ state machine
[107172:internal-dpl-aod-spawner]: [09:46:56][INFO] Received device shutdown request (signal 15).
[107172:internal-dpl-aod-spawner]: [09:46:56][INFO] Waiting for graceful device shutdown. Hit Ctrl-C again to abort immediately.
[107173:my-example-task]: [09:46:56][INFO] Received device shutdown request (signal 15).
[107173:my-example-task]: [09:46:56][INFO] Waiting for graceful device shutdown. Hit Ctrl-C again to abort immediately.
[107171:internal-dpl-aod-reader]: [09:46:56][INFO] Received device shutdown request (signal 15).
[107171:internal-dpl-aod-reader]: [09:46:56][INFO] Waiting for graceful device shutdown. Hit Ctrl-C again to abort immediately.
[107174:internal-dpl-aod-global-analysis-file-sink]: [09:46:56][INFO] Received device shutdown request (signal 15).
[107174:internal-dpl-aod-global-analysis-file-sink]: [09:46:56][INFO] Waiting for graceful device shutdown. Hit Ctrl-C again to abort immediately.
[107171:internal-dpl-aod-reader]: [09:46:56][INFO] New state requested. No timeout set, quitting immediately as per --completion-policy
[107172:internal-dpl-aod-spawner]: [09:46:56][INFO] New state requested. No timeout set, quitting immediately as per --completion-policy
[107173:my-example-task]: [09:46:56][INFO] New state requested. No timeout set, quitting immediately as per --completion-policy
[107174:internal-dpl-aod-global-analysis-file-sink]: [09:46:56][INFO] New state requested. No timeout set, quitting immediately as per --completion-policy
[107171:internal-dpl-aod-reader]: [09:46:56][STATE] RUNNING ---> READY
[107172:internal-dpl-aod-spawner]: [09:46:56][STATE] RUNNING ---> READY
[107174:internal-dpl-aod-global-analysis-file-sink]: [09:46:56][STATE] RUNNING ---> READY
[107173:my-example-task]: [09:46:56][STATE] RUNNING ---> READY
[107171:internal-dpl-aod-reader]: [09:46:56][STATE] READY ---> RESETTING TASK
[107174:internal-dpl-aod-global-analysis-file-sink]: [09:46:56][STATE] READY ---> RESETTING TASK
[107171:internal-dpl-aod-reader]: [09:46:56][STATE] RESETTING TASK ---> DEVICE READY
[107171:internal-dpl-aod-reader]: [09:46:56][STATE] DEVICE READY ---> RESETTING DEVICE
[107172:internal-dpl-aod-spawner]: [09:46:56][STATE] READY ---> RESETTING TASK
[107172:internal-dpl-aod-spawner]: [09:46:56][STATE] RESETTING TASK ---> DEVICE READY
[107173:my-example-task]: [09:46:56][STATE] READY ---> RESETTING TASK
[107173:my-example-task]: [09:46:56][STATE] RESETTING TASK ---> DEVICE READY
[107173:my-example-task]: [09:46:56][STATE] DEVICE READY ---> RESETTING DEVICE
[107174:internal-dpl-aod-global-analysis-file-sink]: [09:46:56][STATE] RESETTING TASK ---> DEVICE READY
[107174:internal-dpl-aod-global-analysis-file-sink]: [09:46:56][STATE] DEVICE READY ---> RESETTING DEVICE
[107172:internal-dpl-aod-spawner]: [09:46:56][STATE] DEVICE READY ---> RESETTING DEVICE
[107172:internal-dpl-aod-spawner]: [09:46:56][INFO] Cleaning up for shared memory id 'ab48176a'...
[107172:internal-dpl-aod-spawner]: [09:46:56][INFO] Found 0 unmanaged regions...
[107172:internal-dpl-aod-spawner]: [09:46:56][INFO] Found 1 managed segments...
[107172:internal-dpl-aod-spawner]: [09:46:56][INFO] Successfully removed 'fmq_ab48176a_m_0'.
[107172:internal-dpl-aod-spawner]: [09:46:56][INFO] Successfully removed 'fmq_ab48176a_mng'.
[107174:internal-dpl-aod-global-analysis-file-sink]: [09:46:56][STATE] RESETTING DEVICE ---> IDLE
[107174:internal-dpl-aod-global-analysis-file-sink]: [09:46:56][STATE] IDLE ---> EXITING
[107174:internal-dpl-aod-global-analysis-file-sink]: [09:46:56][STATE] Exiting FairMQ state machine
[107173:my-example-task]: [09:46:56][STATE] RESETTING DEVICE ---> IDLE
[107173:my-example-task]: [09:46:56][STATE] IDLE ---> EXITING
[107173:my-example-task]: [09:46:56][STATE] Exiting FairMQ state machine
[107171:internal-dpl-aod-reader]: [09:46:56][STATE] RESETTING DEVICE ---> IDLE
[107171:internal-dpl-aod-reader]: [09:46:56][STATE] IDLE ---> EXITING
[107171:internal-dpl-aod-reader]: [09:46:56][STATE] Exiting FairMQ state machine
[107172:internal-dpl-aod-spawner]: [09:46:56][STATE] RESETTING DEVICE ---> IDLE
[107172:internal-dpl-aod-spawner]: [09:46:56][STATE] IDLE ---> EXITING
[107172:internal-dpl-aod-spawner]: [09:46:56][STATE] Exiting FairMQ state machine
[INFO] ## Processes completed. Run summary:
[INFO] ### Devices started: 6
[INFO]  - Device internal-dpl-clock: pid 107170 (exit 0)
[INFO]  - Device internal-dpl-aod-reader: pid 107171 (exit 0)
[INFO]  - Device internal-dpl-aod-spawner: pid 107172 (exit 0)
[INFO]  - Device my-example-task: pid 107173 (exit 0)
[INFO]  - Device internal-dpl-aod-global-analysis-file-sink: pid 107174 (exit 0)
[INFO]  - Device internal-dpl-injected-dummy-sink: pid 107175 (exit 0)
[INFO] ## Analysis Run Summary ##
[INFO] ### Files read stats ###
[INFO] lfn=AO2D.root,size=2077790626,total_df=36,read_df=36,read_bytes=661276104,read_calls=669,io_time=6.2,wait_time=5.3,level=0
[INFO] Dumping used configuration in dpl-config.json
[O2Physics/latest] ~/alice/O2Physics/Tutorials/PWGMM $> ls
AnalysisResults.root  CMakeLists.txt   imgui.ini	  README.md
AO2D.root	      dpl-config.json  myExampleTask.cxx
```

You will see this as will as its running:

![image](https://github.com/user-attachments/assets/7be1f5f0-b76f-4e9b-a940-1c82299c9f3c)


## View in Root Browser

```
[O2Physics/latest] ~/alice/O2Physics/Tutorials/PWGMM $> root
   ------------------------------------------------------------------
  | Welcome to ROOT 6.32.06                        https://root.cern |
  | (c) 1995-2024, The ROOT Team; conception: R. Brun, F. Rademakers |
  | Built for linuxx8664gcc on Oct 09 2024, 03:14:57                 |
  | From tags/v6-32-06-alice1@v6-32-06-alice1                        |
  | With c++ (GCC) 13.2.0                                            |
  | Try '.help'/'.?', '.demo', '.license', '.credits', '.quit'/'.q'  |
   ------------------------------------------------------------------

root [0] 
root [2] new TBrowser
```

![image](https://github.com/user-attachments/assets/858c6de0-24cd-4091-b87d-6ae2c15d335e)
