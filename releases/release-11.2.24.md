# New Features
* ekf baro status
* add shutter module
* imu auto sampling freq adjust
* gravity vector fusion
* VCP data via UDP
* fix position via external observation
* gyro bias adjustment
* launcher platform attitude hold
* camera triggers in mapping mission
* simulation id option for sim node
* verify every write by read-back in StorageDeviceFile (all devices)
* BusSpi CS pulse without bus release
* acc limits for airframe always active
* lost link landing action in safety module
* simple parachute launch procedure
* parachute baro altitude source
* datalink report action
* launcher option to enable the ins launch hold
* launcher gnss option hold/on, hold by default
* L1 trim
* restore sim ident.id parameter
* no automatic ERS launch with sns.ers.block on
* gyro bias check by shell command `calib`
* warn on missing runway when mission is uploaded

# Bug Fixes
* start swiwin
* improve engine control
* gps detect recovery
* icm hw filters
* camera PubSub
* address PR review comments
* dependencies in shutter module
* build
* proc event
* engine rpm
* const mag
* uid and callsign for sim
* display magnetometer status
* manual mag status
* launcher proc
* check speed accuracy for gps
* derr for guide module
* inair state in launcher proc
* ground speed limit for AGL usage
* remove EKF debug vars
* update LPF parameters
* configure EstAirspeed and EstEngine via conf watcher
* spoofing detection
* adjust gyro bias
* runway update for TAKEOFF proc
* no at rest detection in nomag fixed
* restore EKF aux global position sources in CMake
* publish camera shot
* camera shot rate limit and pulse handling
* debug mode for cam module
* restart camera distance and time
* clarify evt_wp_done comment (waypoint or POI)
* read cam action payload
* don't use vspeed on TECS alt priority
* detect spoofing
* remove unused m_engine_idle_rpm
* remove accidentally added external/esp-idf gitlink
* extend TECS TE rate limits
* storage write verify per block in device write()
* nvram multi-command sequences under one bus select, drop device mutex
* nvram RDSR after READ
* baro status
* reg engine to glider transitions
* nvram status without bus access
* source selection altitude and vspeed
* rename parachute menu to ERS
* ERS ins source by default
* ERS uses INS when takeoff ground pressure is unknown
* orbits counter report value type
* atomic baro state in EstBaro
* baro zero reference
* remove deprecated vscode extensions
* sim node identity
* isolate posix drivers from mcu sources
* lost link landing and ERS launch in ProcLD
* sim gcs link compiled out by stale module defines
* include config_node.h in Identity
* RUN may be left by operator 'next' before cdelay expires,
* no ERS launch in the cycle of proc mode change
* posix platform.h includes config_node.h
* sim ident.id parameter, use -i only
* EstBaro vspeed reset on baro source change
* helipad landing holds position over the runway point
* restore PubSub for baro status in EstBaro
* swiwin cooling hysteresis, protocols do not publish eng mode
* identity pkt error
* init engine spin when throttle cut
* callsign limited to 4 chars
* script bundle with zero uid, loss of queued bundle packets
* report missing runway in any mode
* L1 trim group title and order
* gyro calib by samples count, no hrt time

# Refactoring
* baro zero reference and vspeed in EstBaro
* move sim identity overrides from Identity to sim node
* safety estimators set health flags, actions in proc
* ERS default launch in ProcBase
* ERS action and block flags in Proc
* ERS confirmation time in EstERS
* Proc::ers_launch() private non-static
* Proc::block_safety(mask) instead of separate block flags
* EstBaro vspeed window on hrt::time_t
* EstBaro vspeed by Derivative2 and LowPassFilter2p
* Safety static module, safety actions moved out of Proc
* ERS uses INS altitude and vspeed

# Documentation Changes
* landing proc manual
* comment TECS TE rate limits extension

# Comments

**feat: camera triggers in mapping mission**

Cam shot
