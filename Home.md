Welcome to the sdrangel-rxtx-sync wiki!

## Usage

Run continuously

_python3 rxtxsync.py --verbose_

Apply a fixed frequency offset

_python3 rxtxsync.py --offset 500 --verbose_

Run once and exit

_python3 rxtxsync.py --once --verbose_

Show all available options

_python3 rxtxsync.py --help_

## Command-line Options

--offset <Hz>: Fixed frequency shift offset applied to Tx (can be negative).

--host <hostname>: SDRangel host (default: localhost).

--port <port>: SDRangel Reverse API port (default: 8091).

--delay <seconds>: Delay between sync iterations (default: 0.3).

--once: Run one sync cycle and exit.

--verbose: Print logs to stdout (otherwise, only errors are shown).

## Configuration

Default device/channel mapping in rxtxsync.py:

R0_DEVICE_SET = 0     # Rx device set

R0_CHANNEL = 0        # Rx channel (SSB demodulator)

R1_DEVICE_SET = 1     # Device to align center frequency to R0

T1_DEVICE_SET = 1     # Tx device set (SSB modulator)

T1_CHANNEL = 0        # Tx channel (SSB modulator)

SYNC_DELAY = 0.3      # seconds between iterations


## Example

* Start SDRangel with one Rx and one Tx device.

* Add SSB Demodulator on R0:0.

* Add SSB Modulator on T1:0.

* Run the script:

_python3 rxtxsync.py --offset -1500 --verbose_

**Result:**

* The Rx frequency shift (inputFrequencyOffset) is mirrored to Tx.

* Tx center frequency is kept aligned with Rx center frequency.

* A constant offset of -1500 Hz is applied.

