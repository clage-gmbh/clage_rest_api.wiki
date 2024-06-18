<p align="center"><img src="https://www.clage.com/assets/gfx/logo.svg" alt="CLAGE GmbH" width="150"> <i>REST</i></p>

# CLAGE GmbH Devices REST API Usage Examples

For the following examples to work, these environment variables must first be set to the appropriate values:

```bash
  # IP or Hostname
  IP="192.168.204.204"

  # busId or DeviceId 
  # NOTE: often "1", but using the unique device identifier (e.g. "2049FF1122") is recommended
  ID="1"

  # Http Basic Authentication Header with default credentials
  AUTH="Authorization: Basic YWRtaW46Z2VoZWlt"
```

If you are using a shell other than `bash`, please adjust the settings accordingly.

Further requirements:

* curl
* jq _(for http long polling example)_

## Change setpoint temperature

Set the desired outlet temperature of the selected device to 32 °C:

```bash
  curl -k -H "${AUTH}" -X PUT "https://${IP}/devices/setpoint/${ID}" -d "data=320"
```

## Change flow rate limit

Reduce the maximum water flow rate of the selected device to 4.5 l/min:

```bash
  curl -k -H "${AUTH}" -X PUT "https://${IP}/devices/setup/${ID}" -d "flowMax=45"
```

Set the valve control to automatic mode:

```bash
  curl -k -H "${AUTH}" -X PUT "https://${IP}/devices/setup/${ID}" -d "flowMax=254"
```

Disable the valve control and open the valve completely:

```bash
  curl -k -H "${AUTH}" -X PUT "https://${IP}/devices/setup/${ID}" -d "flowMax=255"
```

## Set temperature limit

Set the maximum allowed temperature to 41 °C:

```bash
  curl -k -H "${AUTH}" -X PUT "https://${IP}/devices/setup/${ID}" -d "scaldProtection=410"
```

Disable temperature limit:

```bash
  curl -k -H "${AUTH}" -X PUT "https://${IP}/devices/setup/${ID}" -d "scaldProtection=0"
```

## Set system time

Set the system date and time to `2024/06/18 12:00:00 UTC`:

```bash
  curl -k -H "${AUTH}" -X PUT "https://${IP}/system" -d "time=1718712000"
```

## Software update

Start an automatic update:

```bash
  curl -k -H "${AUTH}" -X POST "https://${IP}/system/update" -d "task=all"
```

* The process is fully controlled by the device.
* All available updates are installed and activated.

## Reboot system

Restart the currently active firmware version:

```bash
  curl -k -H "${AUTH}" -X POST "https://${IP}/system/update" -d "task=reboot"
```

Boot into the specified firmware version if installed on one of the partitions (e.g. `0.5.1`):

```bash
  curl -k -H "${AUTH}" -X POST "https://${IP}/system/update/app/0.5.1" -d "task=reboot"
```

## Use of HTTP long polling

Implementation of a simple loop as a `bash` script to detect changes using long polling:

```bash
# API deviceList
API_ENDPOINT="https://${IP}/devices"
API_ARGS="?showErrors=true&showLogs=true&showTotal=true&lp="

rev=1
while true; do
    rev_old=$rev
    json=$( curl -s -k -H "${AUTH}" "${API_ENDPOINT}${API_ARGS}${rev}" )
    rev=$( echo ${json} | jq '.rev' )
    if [ $rev != $rev_old ]; then
        setpoint=$( echo ${json} | jq -r '.devices[0].info.setpoint' )
        energy=$( echo ${json} | jq -r '.devices[0].logs[0].power' )
        volume=$( echo ${json} | jq -r '.devices[0].logs[0].water' )
        err_text=$( echo ${json} | jq -r '.devices[0].errors[0].text' )
        echo "revision    : $rev"
        echo "setpoint    : $setpoint"
        echo "status      : $err_text"
        echo "total volume: $volume"
        echo "total energy: $energy"
    else
        echo "*** no changes ***"
    fi
done
```
